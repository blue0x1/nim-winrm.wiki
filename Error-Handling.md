# Error Handling

winrm.nim defines a hierarchy of error types for different failure modes.

## Error Hierarchy

```
CatchableError
  └── WinRMError
        ├── WinRMAuthorizationError
        ├── InvalidShellError
        ├── WinRMWSManFault
        ├── WinRMSoapFault
        ├── WinRMWMIError
        └── WinRMHTTPTransportError
```

## Error Types

### WinRMAuthorizationError

Raised when authentication fails (wrong credentials, access denied).

```nim
try:
  warmSmartShell(client)
except WinRMAuthorizationError:
  echo "Bad credentials"
```

### InvalidShellError

Raised when a command targets a shell that no longer exists on the server.

```nim
try:
  echo runCmd(client, "whoami", isCmd = false)
except InvalidShellError:
  resetTransport(client)
  warmSmartShell(client)
  echo runCmd(client, "whoami", isCmd = false)
```

### WinRMWSManFault

WS-Management protocol fault with a fault code and description.

```nim
try:
  echo runCmd(client, "bad command", isCmd = false)
except WinRMWSManFault as e:
  echo "Fault code: " & e.faultCode
  echo "Description: " & e.faultDescription
```

### WinRMSoapFault

SOAP-level fault with code, subcode, and reason.

```nim
except WinRMSoapFault as e:
  echo e.code & " / " & e.subcode & ": " & e.reason
```

### WinRMWMIError

WMI-specific error with an error code.

```nim
except WinRMWMIError as e:
  echo "WMI error " & e.errorCode & ": " & e.error
```

### WinRMHTTPTransportError

HTTP transport failure with status code.

```nim
except WinRMHTTPTransportError as e:
  echo "HTTP " & $e.statusCode
```

## Retryable Faults

`isRetryableFault` checks if a WS-Management fault code indicates a transient condition that can be retried:

```nim
try:
  echo runCmd(client, cmd, isCmd = false)
except WinRMWSManFault as e:
  if isRetryableFault(e.faultCode):
    resetTransport(client)
    warmSmartShell(client)
    echo runCmd(client, cmd, isCmd = false)
```

Known retryable fault codes:
- `2150858843` (shell not found)
- `2150858793` (receive timeout)
- `2150859174` (too many concurrent commands)

## Connection Loss Detection

`isConnectionLostMessage` checks if an error message indicates the connection was dropped:

```nim
try:
  echo runCmd(client, cmd, isCmd = false)
except CatchableError as e:
  if isConnectionLostMessage(e.msg):
    echo "Connection lost, reconnecting..."
    resetTransport(client)
    warmSmartShell(client)
```
