# winrm.nim

**Native WinRM client library for Nim.**

winrm.nim is the first and only WinRM library in the Nim ecosystem. It provides a complete, dependency-free implementation of the WinRM protocol stack for remote Windows command execution, file transfers, and in-memory operations.

## Wiki Contents

- [[Installation]] - Install via Nimble or from source
- [[Getting Started]] - Quick start guide with examples
- [[Authentication]] - NTLM password, NTLM hash, and Kerberos
- [[Command Execution]] - PowerShell (PSRP) and CMD (WinRS) execution
- [[File Transfers]] - Upload and download files
- [[In-Memory Operations]] - PowerShell script import and .NET assembly execution
- [[Encryption]] - NTLM message sealing and TLS
- [[Error Handling]] - Error types and retry logic
- [[API Reference]] - Complete type and proc reference
- [[Architecture]] - Internal design and protocol stack
- [[Troubleshooting]] - Common issues and solutions

## Quick Example

```nim
import winrm

var client = newClient(
  host = "192.168.1.10", user = "CORP\\admin", pass = "Password123",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = false, port = 5985
)

warmSmartShell(client)
echo runCmd(client, "whoami", isCmd = false)
deleteShell(client)
```

## Legal Notice

This library is intended for lawful administration, security testing, and research on systems you own or have explicit permission to access. The author is not responsible for misuse or damage caused by this software.
