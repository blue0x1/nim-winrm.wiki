# API Reference

Complete reference for all exported types and procs.

## Types

### AuthMethod

```nim
AuthMethod* = enum amNtlm, amKerberos
```

### MessageEncryption

```nim
MessageEncryption* = enum meAuto, meAlways, meNever
```

### WinRMClient

```nim
WinRMClient* = object
  shellId*: string         # Active PSRP shell ID
  remoteCwd*: string       # Current remote working directory
  cmdShellDenied*: bool    # True if WinRS shell creation was denied
```

All other fields are internal to the library.

### ChunkCallback

```nim
ChunkCallback* = proc(chunk: string)
```

Callback for streaming command output.

### PsrpDefragmenter

```nim
PsrpDefragmenter* = object
```

Reassembles fragmented PSRP messages.

### Error Types

| Type | Fields |
|------|--------|
| `WinRMError*` | Base error type |
| `WinRMAuthorizationError*` | (none) |
| `InvalidShellError*` | (none) |
| `WinRMWSManFault*` | `faultCode*, faultDescription*: string` |
| `WinRMSoapFault*` | `code*, subcode*, reason*: string` |
| `WinRMWMIError*` | `errorCode*, error*: string` |
| `WinRMHTTPTransportError*` | `statusCode*: int` |

## Client Procs

### newClient

```nim
proc newClient*(host, user, pass, ntHash, spn, domain: string,
               auth: AuthMethod, ssl: bool, port: int,
               msgEnc = meAuto): WinRMClient
```

Create a new WinRM client. Does not connect until a shell is opened.

### warmSmartShell

```nim
proc warmSmartShell*(c: var WinRMClient)
```

Initialize the optimal shell. Tries WinRS first, falls back to PSRP.

### ensureShell

```nim
proc ensureShell*(c: var WinRMClient, waitOpened = true)
```

Ensure a PSRP shell and runspace are ready.

### deleteShell

```nim
proc deleteShell*(c: var WinRMClient)
```

Close and clean up the active PSRP shell.

### closeNtlm

```nim
proc closeNtlm*(c: var WinRMClient)
```

Close the NTLM raw socket connection.

### resetTransport

```nim
proc resetTransport*(c: var WinRMClient)
```

Reset transport state. Use before reconnecting after errors.

## Command Execution Procs

### runCmd

```nim
proc runCmd*(c: var WinRMClient, cmd: string, isCmd: bool, mergeStreams = false): string
```

Execute a command via PSRP with streaming output. Returns collected output.

### runCmdCollect

```nim
proc runCmdCollect*(c: var WinRMClient, cmd: string, isCmd: bool,
                    onChunk: ChunkCallback = nil, mergeStreams = false): string
```

Execute via PSRP and collect output. Optional chunk callback for streaming.

### runCmdFast

```nim
proc runCmdFast*(c: var WinRMClient, cmd: string, isCmd: bool): string
```

Execute via a temporary WinRS CMD shell.

### runCmdFastCached

```nim
proc runCmdFastCached*(c: var WinRMClient, cmd: string, isCmd: bool,
                       onChunk: ChunkCallback = nil): string
```

Execute via a persistent WinRS CMD shell.

### runCmdFastOrPsrp

```nim
proc runCmdFastOrPsrp*(c: var WinRMClient, cmd: string, isCmd = false): string
```

Try WinRS first, fall back to PSRP on failure or command too long.

## File Transfer Procs

### uploadFileStream

```nim
proc uploadFileStream*(c: var WinRMClient, data: string, setup: string, total: int)
```

Upload data in chunked Base64 fragments via PSRP.

### drawProgress

```nim
proc drawProgress*(label: string, current, total: int)
```

Render a progress bar to the terminal.

## Utility Procs

### genUuid

```nim
proc genUuid*(): string
```

Generate a random UUID string.

### encodePs

```nim
proc encodePs*(cmd: string): string
```

Base64-encode a PowerShell command in UTF-16LE.

### isManagedPe

```nim
proc isManagedPe*(data: string): bool
```

Check if binary data is a managed .NET PE assembly.

### isConnectionLostMessage

```nim
proc isConnectionLostMessage*(msg: string): bool
```

Check if an error message indicates a lost connection.

### isRetryableFault

```nim
proc isRetryableFault*(faultCode: string): bool
```

Check if a WS-Management fault code is retryable.

### secToDur

```nim
proc secToDur*(seconds: int): string
```

Format seconds as a human-readable duration string.

### psrpTextValue

```nim
proc psrpTextValue*(v: string): string
```

Extract text content from a PSRP value XML element.

### psrpHexDecode

```nim
proc psrpHexDecode*(text: string): string
```

Decode PSRP hex-encoded Unicode text to a string.

## PSRP Procs

### newPsrpDefragmenter

```nim
proc newPsrpDefragmenter*(): PsrpDefragmenter
```

Create a new PSRP message defragmenter.

### defragment

```nim
proc defragment*(d: var PsrpDefragmenter, base64Data: string): tuple[complete: bool, msgType: uint32, data: string]
```

Feed a Base64-encoded fragment. Returns complete=true when a full message is assembled.

### fragmentMessage

```nim
proc fragmentMessage*(objectId: uint64, msg: seq[byte], maxSize = 32000): seq[string]
```

Fragment a PSRP message into Base64-encoded chunks.

## Constants

```nim
RESOURCE_URI_CMD*        = "http://schemas.microsoft.com/wbem/wsman/1/windows/shell/cmd"
RESOURCE_URI_POWERSHELL* = "http://schemas.microsoft.com/powershell/Microsoft.PowerShell"
WSManMaxEnvelope*        = 153600
WSManOperationTimeout*   = 60
WSManLocale*             = "en-US"
WSManUserAgent*          = "nimrm/1.0"
```

### PSRP Message Types

```nim
PSRP_SESSION_CAPABILITY*  = 0x00010002'u32
PSRP_INIT_RUNSPACEPOOL*   = 0x00010004'u32
PSRP_RUNSPACEPOOL_STATE*  = 0x00021005'u32
PSRP_CREATE_PIPELINE*     = 0x00021006'u32
PSRP_PIPELINE_OUTPUT*     = 0x00041004'u32
PSRP_ERROR_RECORD*        = 0x00041005'u32
PSRP_PIPELINE_STATE*      = 0x00041006'u32
```

### WS-Management Fault Codes

```nim
SHELL_TOO_MANY_COMMANDS*    = "2150859174"
SHELL_NOT_FOUND*            = "2150858843"
RECEIVE_TIMEOUT_FAULT_CODE* = "2150858793"
```
