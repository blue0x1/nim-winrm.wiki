# In-Memory Operations

winrm.nim supports detecting managed .NET assemblies and importing PowerShell scripts into a remote runspace.

## .NET Assembly Detection

`isManagedPe` inspects PE headers to determine if a binary is a managed .NET assembly:

```nim
let data = readFile("./tool.exe")

if isManagedPe(data):
  echo "Managed .NET assembly"
else:
  echo "Native binary"
```

This checks the PE optional header for a non-zero CLR runtime directory entry. Only managed assemblies can be loaded via `System.Reflection.Assembly.Load`.

## In-Memory .NET Execution

Load and execute a .NET assembly entirely in memory:

```nim
import winrm
import std/[base64, os]

warmSmartShell(client)

let data = readFile("./tool.exe")

if not isManagedPe(data):
  echo "Not a managed .NET assembly"
else:
  let b64 = encode(data)
  let ps = "$bytes = [Convert]::FromBase64String('" & b64 & "'); " &
           "$asm = [System.Reflection.Assembly]::Load($bytes); " &
           "$asm.EntryPoint.Invoke($null, @(,@('arg1','arg2')))"
  echo runCmd(client, ps, isCmd = false)

deleteShell(client)
```

For large assemblies, use `uploadFileStream` to send the data in chunks, then load from the received bytes.

## PowerShell Script Import

Import a local `.ps1` script into the remote runspace so its functions become available:

```nim
import winrm
import std/os

warmSmartShell(client)

let script = readFile("./AdminTools.ps1")
discard runCmd(client, script, isCmd = false)

# Functions defined in AdminTools.ps1 are now available
echo runCmd(client, "Invoke-AdminTool -Target localhost", isCmd = false)

deleteShell(client)
```

The script runs in the existing PSRP runspace, so all functions, variables, and modules it defines persist for subsequent commands in the same session.
