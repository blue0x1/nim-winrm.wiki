# Command Execution

winrm.nim supports two execution modes: PSRP (PowerShell Remoting Protocol) and WinRS (Windows Remote Shell / CMD).

## PSRP (PowerShell)

PSRP creates a PowerShell runspace on the target and executes commands through it. This is the primary execution mode.

### runCmd

Executes a command via PSRP with streaming output to stdout:

```nim
warmSmartShell(client)
let output = runCmd(client, "Get-Process", isCmd = false)
echo output
```

### runCmdCollect

Same as `runCmd` but collects all output without printing. Supports a chunk callback:

```nim
let output = runCmdCollect(client, "Get-Service", isCmd = false)

# With streaming callback
let output = runCmdCollect(client, "Get-Service", isCmd = false,
  onChunk = proc(chunk: string) =
    # process each chunk as it arrives
    discard
)
```

### Merged Streams

Merge stdout and stderr into a single stream:

```nim
let output = runCmd(client, "Get-Process; Write-Error 'test'", isCmd = false, mergeStreams = true)
```

## WinRS (CMD)

WinRS creates a CMD shell and executes commands through `cmd.exe`. It is faster for simple commands but does not support PowerShell cmdlets.

### runCmdFast

Creates a temporary CMD shell per command:

```nim
echo runCmdFast(client, "ipconfig /all", isCmd = true)
```

### runCmdFastCached

Reuses a persistent CMD shell across calls for better performance:

```nim
echo runCmdFastCached(client, "dir C:\\", isCmd = true)
echo runCmdFastCached(client, "whoami", isCmd = true)
```

### runCmdFastOrPsrp

Tries WinRS first, falls back to PSRP if CMD execution fails or the command is too long:

```nim
echo runCmdFastOrPsrp(client, "systeminfo")
```

## Shell Management

### warmSmartShell

Initializes the best available shell. Tries WinRS first, then PSRP:

```nim
warmSmartShell(client)
```

### ensureShell

Forces a PSRP shell/runspace:

```nim
ensureShell(client)
```

### deleteShell

Closes the active shell and cleans up:

```nim
deleteShell(client)
```

### resetTransport

Resets the transport state for reconnection after errors:

```nim
resetTransport(client)
```

## Encoding

### encodePs

Base64-encodes a PowerShell command in UTF-16LE format:

```nim
let encoded = encodePs("Get-Process")
```

## isCmd Parameter

The `isCmd` parameter controls how the command is dispatched:

- `isCmd = false` : command runs as PowerShell
- `isCmd = true` : command runs through `cmd.exe /c`
