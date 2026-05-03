# Authentication

winrm.nim supports three authentication methods: NTLM password, NTLM pass-the-hash, and Kerberos.

## NTLM Password

Standard username/password authentication using NTLMv2:

```nim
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
```

Username formats:

- `DOMAIN\user`
- `user@domain`
- `user` (local account)

## NTLM Pass-the-Hash

Authenticate using an NT hash without knowing the plaintext password:

```nim
var client = newClient(
  host   = "192.168.1.10",
  user   = "CORP\\administrator",
  pass   = "",
  ntHash = "aad3b435b51404eeaad3b435b51404ee:0123456789abcdef0123456789abcdef",
  spn    = "",
  domain = "",
  auth   = amNtlm,
  ssl    = false,
  port   = 5985
)
```

Hash formats:

- `LM:NT` (full LM:NT pair)
- `NT` (NT hash only)

## Kerberos

Authenticate using a Kerberos ticket from a ccache file. Set `KRB5CCNAME` before running your program:

```bash
export KRB5CCNAME=FILE:/tmp/user.ccache
./myproject
```

```nim
var client = newClient(
  host   = "dc01.corp.local",
  user   = "",
  pass   = "",
  ntHash = "",
  spn    = "",
  domain = "CORP.LOCAL",
  auth   = amKerberos,
  ssl    = false,
  port   = 5985
)
```

The library uses GSSAPI FFI to the system's `libgssapi_krb5` for Kerberos authentication.

### SPN Handling

By default, the library constructs the SPN as `HTTP/hostname`. If the ccache contains a lowercase SPN (common with impacket's `getST.py`), the library automatically retries with `http/hostname`.

To override the SPN manually:

```nim
var client = newClient(
  host   = "dc01.corp.local",
  user   = "",
  pass   = "",
  ntHash = "",
  spn    = "HTTP/dc01.corp.local@CORP.LOCAL",
  domain = "CORP.LOCAL",
  auth   = amKerberos,
  ssl    = false,
  port   = 5985
)
```

### Realm

The `domain` parameter sets the Kerberos realm. It is automatically uppercased.

## AuthMethod Enum

```nim
AuthMethod* = enum amNtlm, amKerberos
```

Pass `amNtlm` or `amKerberos` to the `auth` parameter of `newClient`.
