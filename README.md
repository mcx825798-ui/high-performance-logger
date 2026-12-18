# High-Performance Logger

A high-throughput, **encrypted and compressed** C++17 logging library for Linux and Windows.
Log lines are formatted into a compact binary record, compressed with streaming Zstandard,
encrypted with AES using a key derived through ECDH, and written to memory-mapped files, so
the hot logging path stays cheap while the data at rest stays confidential and small.

A companion command-line tool (`decoder`) decrypts and decompresses the log files offline using
the server-side private key.

---

## Highlights

- **Memory-mapped double buffering.** Records are appended to an `mmap`-backed master cache; when it
  fills past a threshold the master and slave caches are swapped and the full buffer is flushed to
  disk by a background task runner, so producer threads are not blocked on file I/O.
- **Streaming Zstd compression** (level 5) with a per-chunk stream reset, giving good ratios on
  highly repetitive log text. A zlib backend is also provided behind the same `Compression` interface.
- **End-to-end encryption.** Each sink generates an ephemeral ECDH key pair on the `secp256r1` curve,
  derives a shared secret with the operator's public key, and encrypts every record with **AES-CBC**
  (Crypto++). Only the holder of the matching private key can read the logs; the client's ephemeral
  public key is stored in each chunk header.
- **Crash-tolerant.** Because the caches are memory-mapped files, un-flushed data left by a crashed
  process is recovered and written out the next time the sink is constructed.
- **Automatic file management.** Log files are rotated by size (default 4 MB per file) and old files
  are evicted by a periodic background task once the directory exceeds a total budget (default 100 MB).
- **Pluggable sinks and formatters.** A `LogSink` / `Formatter` abstraction lets one `LogHandle`
  fan out to several sinks (for example console + encrypted file).
- **Two-level filtering.** `LOGGER_ACTIVE_LEVEL` strips disabled levels out of the binary at compile
  time, and `LogHandle::SetLevel()` adjusts the threshold at runtime (default: `Info`). Macros capture
  file, line and function automatically.
- **Compact wire format.** Each record is a Protocol Buffers (`LITE_RUNTIME`) message carrying level,
  timestamp, pid, tid, source location and message text.
- **Cross-platform.** Linux (`mmap`) and Windows (file mapping) back-ends; the build fails fast on
  unsupported platforms.

---

## Architecture

```
 LOG macro / LogHandle::Log
            │
            ▼
        LogMsg ──► Formatter ──► binary record (protobuf: level, ts, pid, tid, file, func, text)
                                         │
                      ┌──────────────────┴───────────────────┐
                      ▼                                      ▼
                 ConsoleSink                           EffectiveSink
                                             Zstd compress ─► AES-CBC encrypt
                                                          │
                                                          ▼
                                          mmap master cache ⇄ slave cache
                                                          │  (swap when ~80 % full)
                                                          ▼
                                       background task runner ─► {prefix}_{datetime}.log
                                                          │
                                                          ▼
                                       periodic eviction of old files
```

On-disk layout: a file is a sequence of **chunks**; each chunk has a header (magic number, size,
client ephemeral public key) followed by **items** (magic number, size, encrypted+compressed payload).

### Source layout

| Path | Responsibility |
|------|----------------|
| `logger/logger.h`, `log_common.h` | Public macros (`EXT_LOG_*`), log levels, compile-time level switch |
| `logger/log_handle.*`, `log_factory.*` | `LogHandle` (dispatches to sinks) and a global factory/instance |
| `logger/sinks/` | `LogSink` interface, `ConsoleSink`, `EffectiveSink` (encrypted file sink) |
| `logger/formatter/` | Human-readable formatter and the binary/protobuf formatter |
| `logger/compress/` | `Compression` interface with Zstd and zlib implementations |
| `logger/crypt/` | ECDH key generation / shared secret and AES-CBC encryption |
| `logger/mmap/` | Cross-platform memory-mapped file wrapper (`MMapAux`) |
| `logger/context/` | Lightweight executor / thread pool / task runners (one-shot and repeated tasks) |
| `logger/utils/` | File and system helpers, scoped timers |
| `logger/proto/effective_msg.proto` | Wire format of a single log record |
| `decode/` | Offline decoder tool |
| `example/` | Runnable examples and micro-benchmarks |
| `script/` | Build scripts (`build_linux.py`, `build_windows.py`) and a bundled `protoc` |
| `logger/third_party/` | Vendored dependencies (see below) |

---

## Requirements

- A C++17 compiler (GCC / Clang on Linux, MSVC on Windows)
- CMake ≥ 3.20
- Python 3 (for the helper build scripts)

All libraries are vendored under `logger/third_party/`, so no package manager is needed:

| Library | Version |
|---------|---------|
| zstd | 1.5.6 |
| zlib | 1.2.13 |
| protobuf | 21.8 |
| Crypto++ | 8.9.0 (with cryptopp-cmake, master 2024-10-13) |
| fmt | 11.0.2 (header-only) |

---

## Build

### Linux

```bash
python3 script/build_linux.py
```

This generates the protobuf sources with the bundled `protoc`, then configures and builds a Debug
tree under `build/Debug`.

### Windows

```bat
python script\build_windows.py
```

### Manual CMake

```bash
# the bundled protoc must first generate effective_msg.pb.{h,cc} into the build directory
mkdir -p build/Release
./script/bin/protoc -I=logger/proto --cpp_out=build/Release logger/proto/*.proto
cd build/Release
cmake ../.. -DCMAKE_BUILD_TYPE=Release
cmake --build . --parallel
```

The build produces a static library `logger`, the example executables, and the `decoder` tool.

---

## Usage

### 1. Generate a key pair

The sink needs the **server public key** (hex, uncompressed `secp256r1` point). Keep the matching
private key offline; it is only needed to decode logs. `crypt::GenECDHKey()` can be used to
generate a pair.

### 2. Log to an encrypted file

```cpp
#include "logger/log_handle.h"
#include "logger/sinks/console_sink.h"
#include "logger/sinks/effective_sink.h"

int main() {
  logger::EffectiveSink::Conf conf;
  conf.dir      = "/var/log/myapp";           // output directory
  conf.prefix   = "myapp";                    // files are named {prefix}_{datetime}.log
  conf.pub_key  = "<server public key, hex>"; // 04... uncompressed point
  // optional tuning
  // conf.single_size = logger::megabytes{4};    // rotate every 4 MB
  // conf.total_size  = logger::megabytes{100};  // keep at most 100 MB
  // conf.interval    = std::chrono::minutes{5}; // eviction period

  auto file_sink    = std::make_shared<logger::EffectiveSink>(conf);
  auto console_sink = std::make_shared<logger::ConsoleSink>();
  logger::LogHandle handle({file_sink, console_sink});

  handle.Log(logger::LogLevel::kInfo, logger::SourceLocation(), "service started");

  file_sink->Flush();   // force pending data to disk (e.g. before exit)
}
```

### 3. Use the macros

```cpp
#include "logger/logger.h"

#include "logger/log_variadic_handle.h"

auto handle = std::make_shared<logger::VariadicLogHandle>(file_sink);
EXT_LOGGER_INIT(handle);                                       // install the global handle

EXT_LOG_INFO("connected to {}:{}", host, port);                // fmt-style formatting
EXT_LOG_ERROR("request failed, code={}", code);
```

Available macros: `EXT_LOG_TRACE / DEBUG / INFO / WARN / ERROR / CRITICAL`, plus
`LOG_LOGGER_*` variants that take an explicit handle. Define `LOGGER_ACTIVE_LEVEL` to compile out
levels below the one you need, and call `handle->SetLevel(...)` to change the runtime threshold.

### 4. Decode a log file

```bash
./decoder <encrypted_log_file> <server_private_key_hex> <output_text_file>
```

The decoder reads each chunk, recomputes the ECDH shared secret from the chunk's public key and
your private key, then decrypts and decompresses every item into plain text.

---

## Examples

| Executable | Demonstrates |
|------------|--------------|
| `logger_example` | Writes one million 2 KB records through the encrypted sink and prints the elapsed time (a simple throughput benchmark) |
| `macro_logger_example` | The `EXT_LOG_*` macros and global handle |
| `crypt_example` | ECDH key exchange and AES encrypt/decrypt round-trip |
| `zstd_example` | Streaming Zstd compression / decompression |

> **Note:** `logger_example` currently writes to `D:/logger`. Change `conf.dir` to a path that exists
> on your platform before running it. The public/private key pair embedded in the examples is for
> demonstration only — never reuse it in a real deployment.

---

## Design notes

- **Why encrypt on the client side with ECDH?** Devices can write logs without ever holding a secret
  capable of reading them back. Compromising a running process (or its log files) does not reveal
  historic logs; only the offline private key does.
- **Why double-buffered mmap?** The master cache absorbs writes at memory speed; the slave cache
  lets the previous buffer be compressed/flushed asynchronously while new records keep arriving.
- **Why compress before encrypting?** Ciphertext is incompressible, so the order is
  format → compress → encrypt.

## Limitations / possible future work

- AES-CBC provides confidentiality but not integrity; switching to an AEAD mode (AES-GCM) would add
  tamper detection.
- Only Linux and Windows are implemented (macOS is not supported yet).
- The ECDH shared secret is derived once per sink instance; periodic key rotation is not implemented.
