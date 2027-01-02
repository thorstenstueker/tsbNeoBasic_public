# Security

## In brief

- From 1.1.0 on (with tsbNeoBasic 27.0.0) the connector encrypts with **TLS** if `SSLMode` demands
  it. Without TLS (`SSLDisable`, default), anyone who can listen in on the network traffic sees
  queries and data.
- With **SCRAM-SHA-256** the password never travels over the network, and the connector checks that
  the remote end knows the password.
- Outside your own machine use `SSLMode = SSLVerifyFull` with `SSLAuthority` (see [TLS](#tls)).
- Always pass values as parameters `$n`. The connector is memory-safe (tsbNeoBasic has checked
  bounds), and the server's replies are checked for their length before reading.

## TLS

PostgreSQL encrypts with TLS like this: the client sends an unencrypted `SSLRequest`, the server
replies with `S`, then the TLS handshake begins on the **same** connection. From 1.1.0 on the
connector does exactly that, via `SSLSocket` of tsbNeoBasic 27.0.0 (switching with `Secure = True`,
ALPN „postgresql“). Up to 1.0.x there was no TLS because the `SSLSocket` of 0.43.0 could not switch
a connection and nevertheless reported `SSLConnected = True` (ROADMAP B1/B2, fixed in
tsbNeoBasic 27.0.0 as A-189).

| `SSLMode` | Behaviour |
|---|---|
| `SSLDisable`, `SSLAllow` | without TLS |
| `SSLPrefer` | TLS if the server offers it (certificate **not** checked), otherwise without |
| `SSLRequire` | TLS or no connection; the certificate is checked only with `SSLAuthority` |
| `SSLVerifyCA`, `SSLVerifyFull` | TLS; certificate checked against `SSLAuthority` (or the system's root certificates), **both** also check the host name |

- `SSLVerifyCA` checks more strictly than with libpq (there without host names): `Host` must be in
  the certificate (`subjectAltName`). If you connect via the IP address, you need it in the
  certificate.
- Only TLS 1.2 and 1.3. No client certificate (`SSLCertificate`, `SSLKey` → `Connect` fails with a
  message), no revocation lists, `SSLAuthorityDirectory`/`SSLCipher` without effect.
- If the server already sends data after the `S` and before the handshake, the connector aborts
  (protection like libpq against CVE-2021-23222).
- Direct TLS without `SSLRequest` (PostgreSQL 17, `sslnegotiation=direct`) is not used.

### Recommendations

| Situation | Recommendation |
|---|---|
| Server on the same machine | harmless, even without TLS (connection via `127.0.0.1`) |
| Company network | `SSLVerifyFull` with `SSLAuthority` (own CA) and `scram-sha-256`; `hostssl` on the server |
| foreign network, Wi-Fi, Internet | only `SSLVerifyFull`; `SSLRequire` without `SSLAuthority` does not protect against a wrong server |
| health or personal data | `SSLVerifyFull` with own CA, only `hostssl` on the server |

## Login methods

| Method in `pg_hba.conf` | What travels over the network | Assessment |
|---|---|---|
| `scram-sha-256` | random values and proofs, not the password; the server also proves that it knows the password | **recommended** |
| `md5` | `md5(md5(passwort + benutzer) + salz)`. Whoever reads this and can capture the stored hash can log in. Marked as deprecated by PostgreSQL | only as a transition |
| `password`, `ldap`, `radius`, `pam` | **the password in cleartext** | do not use without TLS |
| `trust` | nothing; anyone allowed to open the connection is logged in | only for machines you trust completely |
| `gss`, `sspi`, `cert`, `SCRAM-SHA-256-PLUS` | – | not supported, `Connect` reports it |

The connector uses the method the server demands. It cannot force the server to use SCRAM (libpq
can with `require_auth`). A fake server posing as the real one could therefore demand `password`
and obtain the password. The remedy is TLS with certificate checking (`SSLVerifyFull`).

### SCRAM in detail

Implementation according to RFC 5802 and RFC 7677 in `TsbPgScram.tsbnb`:

1. The client sends 18 random bytes (`Crypto.GenerateRandomBytes`) as nonce.
2. The server replies with its nonce (must begin with the client's, this is checked), the salt and
   the number of rounds.
3. The client derives the key with PBKDF2-HMAC-SHA256 and sends the proof
   `ClientKey XOR HMAC(StoredKey, AuthMessage)`.
4. The server replies with its signature. The connector checks it **byte-exact**. If it does not
   match or is missing (server immediately reports „OK“), it aborts: the remote end does not know
   the password.

Without channel binding (`n,,`, also with TLS: `SCRAM-SHA-256-PLUS` is not supported). No SASLprep:
the password goes into the derivation as UTF-8. Passwords with characters that the Unicode
normalisation NFKC changes (non-breaking space, ligatures, full-width characters) fail; umlauts, ß,
€ and all ASCII characters work.

The number of rounds is determined by the server and is not limited (as with libpq). A malicious
server can make the client compute for a long time this way (ROADMAP item 5).

## Passwords in the program

- Do not write them into the code as text. The compiler warns („looks like a secret“) because texts
  can be read from the program with `strings`.
- Take them from an input, a protected settings file, an environment variable or the system's
  keyring.
- Create a separate role with the necessary rights for programs, not `postgres`.

## SQL injection

- **Always** pass values as parameters: `db.SelectSQL("… WHERE name = $1", eingabe)`. The value
  goes to the server separately from the SQL text and cannot alter it.
- Names (tables, columns) that are determined at run time: `TsbPgSupport.QuoteIdent(name)`.
- `AddRow`, `Listen`, `Notify`: names that are not simple names are quoted; an already quoted name
  is only taken over if all inner quotation marks in it are doubled. This way a name from an input
  cannot inject SQL.
- `ExecuteSQL` without parameters executes **several** statements. Never insert input into this
  text.

## Robustness against a foreign remote end

- Every message from the server is checked for its length (4 bytes to 1 GiB); every access to the
  bytes is bounds-checked by tsbNeoBasic. A broken or malicious reply leads to „protocol error“ and
  to closing the connection, not to a crash or memory fault.
- Unknown message types end the connection.
- Limits: a remote end can send very large results (everything is collected in memory) or reply
  very slowly (no time limit for queries).

## Assessment

By ROADMAP (probability × impact): item 1 (missing TLS) is done with 1.1.0; remaining: connection
without TLS if `SSLMode` is not set (default `SSLDisable` like the former built-in class),
low × high; all other limits low.
