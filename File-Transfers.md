# File Transfers

winrm.nim provides chunked file upload with progress tracking through the PSRP transport.

## Upload

`uploadFileStream` sends data in chunked Base64 fragments with adaptive retry on large envelopes:

```nim
import winrm
import std/os

var client = newClient(
  host = "192.168.1.10", user = "CORP\\admin", pass = "Pass123",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = false, port = 5985
)

warmSmartShell(client)

let data = readFile("./tool.exe")
let remotePath = "C:\\Temp\\tool.exe"
let setup = "Set-Content -Path '" & remotePath & "' -Value ([Convert]::FromBase64String($input)) -Encoding Byte"
uploadFileStream(client, data, setup, data.len)

deleteShell(client)
```

## Progress Display

`drawProgress` renders a terminal progress bar:

```nim
drawProgress("Uploading", currentBytes, totalBytes)
```

Output:

```
Uploading   [████████████████░░░░░░░░░░░░░░]  54%  1.2 MB / 2.2 MB
```

## How It Works

1. The file data is split into Base64-encoded chunks that fit within the WS-Management envelope size limit (`WSManMaxEnvelope = 153600`)
2. Each chunk is sent as a PSRP Send message
3. The remote PowerShell reassembles the chunks via the setup script
4. If a chunk fails due to envelope size, the library retries with a smaller chunk size

## Download

Downloads are implemented at the application level by running PowerShell commands to read and Base64-encode remote file content:

```nim
warmSmartShell(client)

let b64 = runCmdCollect(client, "[Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\\Temp\\out.txt'))", isCmd = false)

import std/base64
writeFile("./out.txt", decode(b64.strip()))

deleteShell(client)
```

For large files, use chunked reads:

```nim
let size = runCmd(client, "(Get-Item 'C:\\Temp\\large.bin').Length", isCmd = false).strip()
let total = parseInt(size)
let chunkSize = 1048576  # 1MB

var offset = 0
var f = open("./large.bin", fmWrite)

while offset < total:
  let ps = "[Convert]::ToBase64String([IO.File]::ReadAllBytes('C:\\Temp\\large.bin')[$(" & $offset & ")..$(([Math]::Min(" & $(offset + chunkSize - 1) & ", " & $(total - 1) & ")))]) "
  let chunk = runCmdCollect(client, ps, isCmd = false).strip()
  f.write(decode(chunk))
  offset += chunkSize
  drawProgress("Downloading", offset, total)

f.close()
```
