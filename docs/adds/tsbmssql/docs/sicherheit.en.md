# Security and encryption

## In short

- Beyond your own machine: `SSLMode = SSLVerifyFull`, with your own CA with `SSLAuthority`.
- This works only with servers that support **TDS 8.0** (SQL Server 2025, SQL Server 2022 on
  Windows, Azure SQL), with a certificate that is **not self-signed**.
- Older servers only in a trusted network (see below).
- Do not write passwords as text into the program (tsbNeoBasic warns when building).

## Why only TDS 8.0

SQL Server encrypts in two ways:

| Method | Sequence | Server | Connector |
|---|---|---|---|
| TDS 7.x ("Encrypt=yes", also "login only") | first an unencrypted PRELOGIN, then the TLS handshake runs **wrapped in TDS packets** | all | **not possible** |
| TDS 8.0 ("Encrypt=strict") | TLS from the first byte (ALPN `tds/8.0`), then TDS as usual | 2025, 2022 (Windows), Azure SQL | **yes** |

For the first method the program would have to wrap the TLS handshake bytes into TDS packets
itself. `SSLSocket` of tsbNeoBasic, however, performs the handshake itself on the connection
and does not allow this. A detour via a local relay was rejected: `TCPSocket.Listen`
opens the port on all network interfaces, and the certificate could not be verified against the
server name. A proposal for tsbNeoBasic is in the ROADMAP (V1).

## SSLMode

| Value | Without TDS 8.0 on the server | With TDS 8.0 |
|---|---|---|
| `SSLDisable` (0) | unencrypted | unencrypted |
| `SSLPrefer` (1, default) | unencrypted (second connection attempt) | TLS, certificate **not** verified |
| `SSLAllow` (2) | unencrypted | unencrypted |
| `SSLRequire` (3) | no connection | TLS; certificate verified only with `SSLAuthority` |
| `SSLVerifyCA` (4), `SSLVerifyFull` (5) | no connection | TLS; certificate and host name verified |

`SSLPrefer` protects only against eavesdropping, not against an attacker who places himself in between.
He can suppress TLS: then `SSLPrefer` connects unencrypted. Anyone who needs
encryption sets `SSLRequire` or higher; then `Connect` rather fails than connects
unencrypted. `IsEncrypted` shows what actually applies.

Verification is against `SSLAuthority` (PEM file with the root certificates), without it against the
root certificates of the system. `SSLVerifyCA`, like `SSLVerifyFull`, also checks the host name
(`Host` must be in the certificate). Only TLS 1.2 and 1.3.

## Without encryption

The connector tells the server in PRELOGIN "encryption not supported". A server with
"Force Encryption = Yes" refuses: `Connect` reports this clearly. Otherwise **everything is sent unencrypted**:
the login (according to TDS the password is only obfuscated with XOR, i.e. readable by anyone who sees the
traffic), all statements and all results. Acceptable only on the same machine, in
an isolated network or through your own tunnel (VPN, SSH).

## Setting up TDS 8.0 on the server

**SQL Server 2025 on Linux (tested):**

```sh
sudo /opt/mssql/bin/mssql-conf set network.tlscert /etc/ssl/mssql/server.pem
sudo /opt/mssql/bin/mssql-conf set network.tlskey  /etc/ssl/mssql/server.key
sudo /opt/mssql/bin/mssql-conf set network.tlsprotocols 1.2
sudo systemctl restart mssql-server
```

The certificate must come from a CA (your own CA is sufficient), contain the name under which the
programs address the server (`subjectAltName`), have `extendedKeyUsage = serverAuth`, and the
file must belong to the user `mssql`. With a self-signed certificate the server closes
TDS 8.0 connections (error 17821 in the log). `tests/run-tests.sh` shows the whole procedure with
openssl.

**SQL Server 2022 on Windows:** configure the certificate in SQL Server Configuration Manager
(not tested, information from Microsoft).

**SQL Server 2022 on Linux/Docker:** does not accept TDS 8.0 (error 17821 even with a valid
certificate; tested 2026-12-12 with 16.0.4325, known as
[mssql-docker #878](https://github.com/microsoft/mssql-docker/issues/878)). Unencrypted only.

## Further notes

- Use a login with few privileges, not `sa`.
- Always build SQL with values via `?`, never concatenate strings (SQL injection). `AddRow` and
  `SaveRow` put names in `[…]`.
- With severity ≥ 20 the server drops the connection; the program must reconnect.
