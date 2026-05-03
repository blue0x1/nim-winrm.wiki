# Getting Started

## Basic Usage

Every interaction follows the same pattern: create a client, open a shell, run commands, close the shell.

```nim
import winrm

# 1. Create client
var client = newClient(
  host   = "192.168.1.10",
  user   = "CORP\\administrator",
  pass   = "Password123",
  ntHash = "",
  spn    = "",
  domain = "",
  auth   = amNtlm,
  ssl    = false,
  port   = 5985
)

# 2. Open shell
warmSmartShell(client)

# 3. Run commands
echo runCmd(client, "whoami", isCmd = false)
echo runCmd(client, "Get-Process | Select-Object -First 5", isCmd = false)

# 4. Close shell
deleteShell(client)
```

## Shell Types

`warmSmartShell` automatically picks the best available shell. It tries WinRS (CMD) first, then falls back to PSRP (PowerShell) if CMD shell creation is denied.

You can also force a specific shell type:

```nim
# Force PSRP (PowerShell)
ensureShell(client)
echo runCmd(client, "Get-Service", isCmd = false)

# Use CMD via WinRS
echo runCmdFast(client, "ipconfig /all", isCmd = true)
```

## One-Shot Commands

For running a single command and collecting the output:

```nim
import winrm

var client = newClient(
  host = "192.168.1.10", user = "admin", pass = "Pass123",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = false, port = 5985
)

warmSmartShell(client)
let result = runCmdCollect(client, "systeminfo", isCmd = false)
echo result
deleteShell(client)
```

## Streaming Output

Use a `ChunkCallback` to process output as it arrives:

```nim
warmSmartShell(client)

let output = runCmdCollect(client, "Get-ChildItem C:\\ -Recurse", isCmd = false,
  onChunk = proc(chunk: string) =
    stdout.write(chunk)
    stdout.flushFile()
)

deleteShell(client)
```

## Error Handling

```nim
import winrm

var client = newClient(
  host = "192.168.1.10", user = "admin", pass = "WrongPass",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = false, port = 5985
)

try:
  warmSmartShell(client)
  echo runCmd(client, "whoami", isCmd = false)
  deleteShell(client)
except WinRMAuthorizationError:
  echo "Authentication failed"
except WinRMHTTPTransportError as e:
  echo "Transport error: " & $e.statusCode
except WinRMError as e:
  echo "WinRM error: " & e.msg
```
