# Architecture

winrm.nim implements the full WinRM protocol stack in a single file with zero external Nim dependencies.

## Protocol Stack

```
┌─────────────────────────────┐
│       Application API       │  newClient, runCmd, uploadFileStream
├─────────────────────────────┤
│    Shell Management Layer   │  PSRP runspace / WinRS CMD shell
├──────────────┬──────────────┤
│     PSRP     │    WinRS     │  PowerShell Remoting / CMD execution
├──────────────┴──────────────┤
│     SOAP / WS-Management   │  XML envelope construction
├─────────────────────────────┤
│    Message Protection       │  NTLM sealing / Kerberos wrapping
├──────────────┬──────────────┤
│     NTLM     │   Kerberos   │  Authentication
├──────────────┴──────────────┤
│     HTTP / HTTPS Transport  │  Raw sockets (NTLM) / HttpClient (Kerberos/TLS)
└─────────────────────────────┘
```

## Modules (Single File)

### Authentication

- **NTLM**: Full NTLMv2 implementation with negotiate, challenge, and authenticate messages. Uses native MD4, MD5, HMAC-MD5, and RC4.
- **Kerberos**: GSSAPI FFI to system `libgssapi_krb5`. Handles SPN import, context establishment, and token exchange. Automatic lowercase SPN retry for impacket compatibility.
- **SPNEGO**: ASN.1 DER encoding for NTLM token wrapping in HTTP Negotiate headers.

### Transport

- **Raw socket HTTP**: Used for NTLM authentication to maintain connection state across the negotiate/challenge/authenticate handshake.
- **HttpClient**: Used for Kerberos and TLS connections.
- **NTLM sealing**: RC4 encryption with HMAC-MD5 signing. Derives client/server signing and sealing keys from the NTLM session key.
- **Kerberos wrapping**: `gss_wrap` / `gss_unwrap` for message confidentiality and integrity.

### SOAP / WS-Management

XML envelope construction for all WinRM operations:

- Shell create/delete
- Command execute
- Data send/receive
- Signal (terminate)

### PSRP (PowerShell Remoting Protocol)

- Session capability exchange
- Runspace pool initialization and state tracking
- Pipeline creation and execution
- Message fragmentation (large commands split into chunks)
- Message defragmentation (reassembly of multi-fragment responses)
- Output decoding (text extraction from PSRP XML, hex-encoded Unicode)

### WinRS (Windows Remote Shell)

- CMD shell creation and caching
- Command execution via `cmd.exe`
- Binary output decoding (Base64 stdout/stderr streams)

### Crypto (Native)

All crypto is implemented in pure Nim with no external dependencies:

- MD4 (NT hash computation)
- MD5 (NTLM challenge response)
- HMAC-MD5 (NTLMv2 proof, signing keys)
- RC4 (NTLM sealing, key derivation)

### Utilities

- UUID generation
- PE header parsing (.NET assembly detection)
- PowerShell UTF-16LE Base64 encoding
- XML parsing helpers
- Progress bar rendering
- Duration formatting
