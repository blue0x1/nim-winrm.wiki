# Installation

## Nimble (from GitHub)

```bash
nimble install https://github.com/blue0x1/nim-winrm
```

Once the package is registered in the Nimble directory:

```bash
nimble install winrm
```

## Manual

Copy `winrm.nim` into your project directory and import it directly:

```nim
import winrm
```

## Requirements

| Component | Requirement |
|-----------|-------------|
| Nim | >= 1.6.0 |
| Kerberos | `libgssapi_krb5.so.2` (Linux) or `libgssapi_krb5.dylib` (macOS) |
| TLS | OpenSSL and compile with `-d:ssl` |

## Building Your Project

Standard build:

```bash
nim c -d:release myproject.nim
```

With TLS support:

```bash
nim c -d:release -d:ssl myproject.nim
```

Optimized build:

```bash
nim c -d:release --opt:speed myproject.nim
```
