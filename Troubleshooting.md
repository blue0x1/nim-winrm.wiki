# Troubleshooting

## Connection Refused

**Error**: Connection refused on port 5985

WinRM may not be enabled on the target. Enable it:

```powershell
winrm quickconfig
```

Or via PowerShell:

```powershell
Enable-PSRemoting -Force
```

## Authentication Failed

**Error**: `WinRMAuthorizationError`

- Verify username and password
- Check username format: `DOMAIN\user`, `user@domain`, or `user`
- For pass-the-hash, verify the hash format is `LM:NT` or just `NT`
- For Kerberos, verify `KRB5CCNAME` is set and the ccache file exists

## Kerberos: Matching Credential Not Found

**Error**: `matching credential not found` during Kerberos auth

The SPN in the ccache does not match what the library requests. Common cause: impacket's `getST.py` generates lowercase `http/` SPNs while the standard is uppercase `HTTP/`.

The library retries with lowercase automatically, but if it still fails:

```nim
var client = newClient(
  host = "dc01.corp.local",
  spn = "http/dc01.corp.local@CORP.LOCAL",  # match your ccache
  ...
)
```

Check your ccache contents:

```bash
klist -c /tmp/user.ccache
```

## Shell Not Found / InvalidShellError

The remote shell expired or was terminated. Shells have a timeout on the server side.

```nim
except InvalidShellError:
  resetTransport(client)
  warmSmartShell(client)
```

## Command Line Too Long

WinRS has a command line length limit. Long commands automatically fall back to PSRP when using `runCmdFastOrPsrp`. If using `runCmdFast` directly, switch to `runCmd`:

```nim
ensureShell(client)
echo runCmd(client, longCommand, isCmd = false)
```

## Too Many Concurrent Commands

**Fault code**: `2150859174`

The server limits concurrent commands per shell. Wait for previous commands to complete, or create a new shell:

```nim
deleteShell(client)
warmSmartShell(client)
```

## TLS / SSL Errors

Compile with `-d:ssl`:

```bash
nim c -d:release -d:ssl myproject.nim
```

Make sure OpenSSL is installed on your system.

## Kerberos Library Not Found

**Error**: Cannot load `libgssapi_krb5.so.2`

Install the Kerberos libraries:

```bash
# Debian/Ubuntu
sudo apt install libkrb5-dev

# RHEL/CentOS
sudo yum install krb5-devel

# macOS
brew install krb5
```

## Connection Drops During Execution

Use `isConnectionLostMessage` to detect and recover:

```nim
try:
  echo runCmd(client, cmd, isCmd = false)
except CatchableError as e:
  if isConnectionLostMessage(e.msg):
    resetTransport(client)
    warmSmartShell(client)
    echo runCmd(client, cmd, isCmd = false)
```

## Timeout on Large Commands

Increase the receive timeout by waiting longer between retries. The default `WSManOperationTimeout` is 60 seconds. For commands that take longer, run them asynchronously:

```nim
let ps = "Start-Job -ScriptBlock { long-running-command } | Wait-Job | Receive-Job"
echo runCmd(client, ps, isCmd = false)
```
