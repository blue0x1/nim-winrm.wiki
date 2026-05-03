# Encryption

winrm.nim supports NTLM message encryption (sealing) and HTTPS/TLS transport encryption.

## NTLM Message Encryption

When using NTLM over HTTP (no TLS), the library can encrypt SOAP messages using NTLM session keys. This prevents eavesdropping on the wire even without HTTPS.

### MessageEncryption Enum

```nim
MessageEncryption* = enum meAuto, meAlways, meNever
```

| Value | Behavior |
|-------|----------|
| `meAuto` | Encrypt when using HTTP, skip when using HTTPS (default) |
| `meAlways` | Always encrypt regardless of transport |
| `meNever` | Never encrypt |

### Usage

```nim
# Force encryption over HTTP
var client = newClient(
  host = "192.168.1.10", user = "CORP\\admin", pass = "Pass123",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = false, port = 5985,
  msgEnc = meAlways
)
```

### How It Works

After NTLM authentication completes, the library derives signing and sealing keys from the session base key:

1. Client signing key (HMAC-MD5 of session key + magic constant)
2. Client sealing key (RC4-initialized from HMAC-MD5)
3. Server signing key and sealing key (same derivation with server magic)

Each SOAP message is:
1. Encrypted with RC4 using the sealing key
2. Signed with HMAC-MD5 using the signing key
3. Wrapped in a multipart MIME envelope with the signature prepended
4. Sequence numbers track message ordering

## HTTPS/TLS

For TLS transport, compile with `-d:ssl` and set `ssl = true`:

```nim
var client = newClient(
  host = "192.168.1.10", user = "CORP\\admin", pass = "Pass123",
  ntHash = "", spn = "", domain = "",
  auth = amNtlm, ssl = true, port = 5986
)
```

WinRM typically uses port 5986 for HTTPS.

## Kerberos Message Protection

When using Kerberos authentication, message protection is handled by GSSAPI's `gss_wrap` and `gss_unwrap` functions. This provides both confidentiality and integrity automatically.
