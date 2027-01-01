# 04 Cybersecurity

Analysis according to IEC 81001-5-1 and the FDA expectations for premarket cybersecurity
(threat model, attack surface, SBOM, vulnerability management). It covers what tsbNeoBasic
brings into the generated programs (runtime, web server, network, crypto) and the toolchain
itself. The security of the medical device as a whole is assessed by the manufacturer.

## 1 Operating environments

The risk assessment depends strongly on the environment. The documents distinguish:

| Environment | Description | Example |
|---|---|---|
| **U1 – isolated, one client** | device in its own network that is not connected to the Internet; exactly one known client (e.g. an iPad as user interface) | device with its own closed Wi-Fi network and a tablet to operate it |
| **U2 – hospital network** | device in the network of an institution, several clients, other devices and users in the same network | – |
| **U3 – public** | reachable from the Internet | not recommended without an upstream reverse proxy and additional measures |

In U1, attacks over the network are limited to the device and the one client; attackers need
access to the isolated network. Many of the remaining points (C-28, C-35) become low there.
In U2 and U3 the recommendations in section 8 apply in full.

## 2 Architecture and trust boundaries

```text
 Browser/client (iPad) ──HTTP/HTTPS──▶ Web server (runtime) ──▶ Event handler (application)
                                                  │
 Other servers ◀── sockets, HTTP, SMTP, TLS ──┤ Runtime ──▶ Files
                                                  │
 Operating system ◀── Shell, Declare, environment variables
```

Trust boundaries: (1) between client and web server – everything the browser sends is
untrusted; (2) between the program and foreign servers; (3) between the program and the
operating system or local users; (4) the supply chain of the tool.

## 3 Attack surface

| Interface | Where | Protection in the runtime | Open points |
|---|---|---|---|
| HTTP web server (web programs) | `--port`, default 8080, all addresses; `--bind` | request limits, read deadline, session IDs with 128 random bits, `HttpOnly`/`SameSite=Lax` cookie, resources per session, security headers, disabled controls locked on the server side, JSON output escapes `<`, `Origin` check of events and optional host name list (`--allowedhosts`), application cookies via `Set-Cookie` (`HttpOnly` possible), sandboxed HTMLViewer, ports from the project (A-43 to A-45, A-59) | C-28, C-35 |
| HTTPS web server | `--secureport`, certificate `<program>.crt` or `--certificate` | rustls 0.23 (ring), TLS 1.2 + 1.3 with forward-secret AEAD suites only, `--tls13only`; cookie additionally `Secure`; HSTS | private key unencrypted in the file |
| Outgoing connections | `TCPSocket`, `SSLSocket`, `URLConnection`, `HTTPSocket`, SMTP, POP3, UDP | TLS ≥ 1.2, certificate and host name verification on by default; no redirect from HTTPS to HTTP, credentials not passed to other hosts (A-47) | C-29 |
| Listening sockets | `TCPSocket.Listen`, `ServerSocket`, UDP | bind to all addresses unless specified otherwise | firewall |
| Local process interfaces | `Shell`, `Declare`, `IPCSocket`, D-Bus tray (Linux) | – `Declare` with the safe DLL search order on Windows (A-48); `IPCSocket` with rights 0600 (A-52) | C-31, C-32; shell commands are passed to the shell unfiltered |
| Files and databases | files; databases only through a driver added to the program (C-41) | the driver's own (tsbDBsqlite: encryption; tsbPostgres: no TLS yet) | evaluated in the driver's project |
| Mobile apps | Android permissions from the source code, iOS bundle | permissions only when needed; cleartext traffic on Android off according to the Android 9+ default (not checked on a device) | own keys with `build --sign-key` (A-49); without it the debug signature |
| Environment variables | section 7 | – | whoever sets the environment can change certificate, trust store, proxy and web server behavior |
| Tool | IDE, compiler, zig | the IDE executes nothing when a project is opened and does not use the network; building only on instruction | supply chain (section 6) |

## 4 Threat model (STRIDE)

| # | Threat | Category | Measure in tsbNeoBasic | Status | Remainder / measure of the manufacturer |
|---|---|---|---|---|---|
| T1 | foreign client takes over a session by guessing the ID | Spoofing | 128-bit random IDs, `HttpOnly` | fixed (A-07) | HTTPS against eavesdropping on the network |
| T2 | client reads images/files of another session | Information Disclosure | resources bound to the session, random IDs | fixed (A-08) | – |
| T3 | manipulated client triggers locked actions (disabled/hidden buttons) | Elevation of Privilege | discarded on the server side | fixed (A-10) | additionally check permissions in the application |
| T4 | manipulated client sets arbitrary values in controls (text fields, lists) | Tampering | only own, usable controls | remainder | **validate inputs in the application** (value ranges, plausibility) |
| T5 | paralyzing the server with slow, oversized or many requests | Denial of Service | read deadline, size limits, default limits of connections (also per address) and sessions, no thread for a connection over a limit | fixed (A-06, C-15) | adjust limits (U2/U3); C-28 |
| T6 | eavesdropping or modification on the network | Information Disclosure, Tampering | HTTPS with TLS 1.2/1.3, HSTS; HTTP can be switched off (`--maxsockets=0`) | fixed (A-16) | run HTTPS only |
| T7 | foreign web page in the same browser sends requests to the device (CSRF, DNS rebinding) | Spoofing | `SameSite=Lax`, session token in a header (A-32), `Origin` check, host name list `--allowedhosts` (A-43) | fixed (A-43) | set `--allowedhosts` (U2/U3) |
| T8 | script injection through displayed data | Tampering, Elevation | controls set text as text; JSON escaped; Content Security Policy (script part reported by default, enforced with `TSBNB_WEB_CSP=enforce`) | sandboxed HTMLViewer, `javascript:` addresses ignored (A-44); on macOS a page of `LoadPage(html, file)` may load files and other addresses (A-173, to be narrowed: roadmap) | remainder (C-35) | no foreign data in ExecuteJavaScript, PrepareSession, viewer HTML |
| T9 | response splitting through header lines of the application | Tampering | line breaks removed | fixed (A-09) | – |
| T10 | clickjacking (page in a foreign frame) | Tampering | `X-Frame-Options: SAMEORIGIN`, `frame-ancestors 'self'`, `Cross-Origin-Opener-Policy` | fixed (A-09) | – |
| T19 | request smuggling through a proxy that reads a request differently | Tampering, Spoofing | strict reading of requests, `Transfer-Encoding` refused | fixed (A-182) | – |
| T11 | fake server on an outgoing TLS connection | Spoofing | certificate and host name verification on by default | resolved | do not switch off verification (C-29) |
| T12 | predictable keys | Information Disclosure | `Crypto.GenerateRandomBytes` from the operating system's generator (`getrandom`); failures are reported | fixed (A-05) | no `Rnd`/`Random` for secrets (C-30) |
| T13 | command injection through `Shell` | Elevation | – | responsibility of the application | do not compose arguments from inputs, or check them strictly |
| T14 | planted library with `Declare` | Elevation | safe DLL search order (A-48) | fixed (A-48) | full paths, protected directories |
| T15 | manipulated tool or package | Tampering (supply chain) | SBOM, vulnerability scan, `SHA256SUMS` | remainder (C-37) | check checksums on installation ([08](08-user-validation.md)) |
| T16 | vulnerable third-party library | all | vulnerability scan per version | no known vulnerabilities ([06](06-vulnerability-scan.md)) | monitoring, updates |
| T17 | memory errors as an entry point | Elevation | runtime checks, fixed findings ([03](03-memory-safety.md)) | remainder | coding rules in 03 |
| T18 | data to third parties (map control) | Information Disclosure | own map and address servers, address lookup can be switched off (A-46) | fixed (A-46) | own servers or `AddressLookup = False` for patient data |
| T20 | foreign phone in radio range controls an ESP32 device or reads along (`EmbeddedBLE`) | Spoofing, Tampering, Information Disclosure | pairing with LE Secure Connections, pairing window, one paired phone, data only encrypted (A-198) | remainder: unprotected by default; pairing on hardware still to be checked | **set `Security`**, prefer `SecurityPasskeyDisplay` or `SecurityNumericComparison`, `AllowPairing` only after an action at the device |

## 5 Cryptography

| Function | Implementation | Note |
|---|---|---|
| TLS (server, client) | rustls 0.23 with ring (Rust; ring contains BoringSSL C/assembly) | server: TLS 1.2/1.3, AEAD suites with forward secrecy; client: TLS 1.2/1.3 with verification (C-18) |
| Hashes, HMAC | MD5, SHA-1, SHA-256/384/512 via RustCrypto (`md-5`, `sha1`, `sha2`, `hmac`) | MD5/SHA-1 not for security purposes |
| PBKDF2 | RustCrypto `pbkdf2` | iterations freely selectable (min. 1): choose sufficiently high |
| Randomness for security | `Crypto.GenerateRandomBytes` (operating system via `getrandom`) | failure → exception |
| RSA | RustCrypto `rsa` 0.10 (constant-time arithmetic, decryption and signing blinded), OAEP (SHA-1) for encryption, PKCS#1 v1.5 with SHA-256 for signing | use keys ≥ 2048 bits |
| Symmetric encryption | AES-256-GCM via RustCrypto `aes-gcm` (`Crypto.AESGCMEncrypt`/`AESGCMDecrypt`, new in 27.1.0): 12-byte nonce per call from the operating system, authenticity checked before data is returned | key: exactly 32 random bytes or from `PBKDF2`, kept outside of the program; at most 2³² texts per key |
| Bluetooth LE (ESP32, `EmbeddedBLE`) | LE Secure Connections (ECDH P-256, AES-CCM) of ESP-IDF (NimBLE), legacy pairing not compiled in | unprotected by default: choose a method (T20) |
| Session IDs, resource IDs | 128 bits from the operating system's generator | – |
| Not cryptographic | `Rnd`, `Random`, `Shuffle` | not for secrets |

## 6 Supply chain

- **Components:** complete [SBOM](../generated/sbom.md) (CycloneDX:
  [sbom.cdx.json](../generated/sbom.cdx.json)); the runtime of every program contains the
  packages from it that are marked `runtime`.
- **Vulnerabilities:** check of all packages against the RustSec database per version
  ([06](06-vulnerability-scan.md)).
- **Reproducibility:** fixed versions in `Cargo.lock`; toolchain versions in the
  [configuration identification](../generated/facts.md).
- **Integrity of the packages:** `SHA256SUMS` next to the packages. Signatures: own programs with `build --sign-key` (A-49); the tool's packages: C-37.
- **Tool without network:** compiler and IDE do not access the Internet (except "Open in
  browser" and links of the help in the default browser). When building, only zig is called,
  or for mobile the tools of the Android SDK or of Xcode.
- **Environment variables of the compiler:** `TSBNB_CC`, `TSBNB_LINKER` and `TSBNB_RT_DIR`
  replace the C compiler, the linker and the runtime respectively. They must not be set on
  build computers for products.

## 7 Security-relevant configuration of the programs

| Option / variable | Effect | Recommendation |
|---|---|---|
| `--port`, `TSBNB_WEB_PORT` | HTTP port (default 8080) | – |
| `--secureport` | additionally HTTPS | use in U2/U3 |
| `--maxsockets`, `--maxsecuresockets` | at most N connections per port; 0 switches the port off | `--maxsockets=0` for HTTPS-only operation |
| `--certificate`, `TSBNB_WEB_CERT` | certificate and key (PEM) | file readable only by the program user |
| `--tls13only` | TLS 1.3 only | if all clients support it |
| `--bind`, `TSBNB_WEB_BIND` | listening address (default all) | in U1 the address in the device network; HTTP with proxy on `127.0.0.1` |
| `TSBNB_WEB_READ_TIMEOUT` | deadline for a complete request (default 30 s) | increase only for large uploads |
| `TSBNB_WEB_MAX_CONNECTIONS`, `TSBNB_WEB_MAX_PER_IP`, `TSBNB_WEB_MAX_SESSIONS` | upper limits (default 512, 64 per address, 4096; `0` none) | in U1 e.g. few sessions; in U2/U3 according to load |
| `TSBNB_WEB_MAX_WAITING`, `TSBNB_WEB_MAX_WAITING_PER_IP` | open pages waiting for changes, all and per address (default 4096, 1024; `0` none) | as the sessions |
| `TSBNB_WEB_CSP` | script part of the Content Security Policy: `report` (default), `enforce`, `off` | `enforce` once the program runs without reported violations |
| `TSBNB_WEB_SESSION_LIMIT` | session end without a request from the browser (default 60 s) | – |
| `TSBNB_WEB_EXIT_AFTER` | stops the server after N requests (for tests) | do not set in operation |
| `TSBNB_DEBUG` | only programs built with `--debugger` (the IDE's F5): port and key of the debugger on `127.0.0.1`; the program connects to it, opens no port and removes the variable at once. Whoever sets it controls the program – as anyone can who starts it | do not pass such builds on; release builds and ordinary debug builds contain no debugger code |
| `TSBNB_PRINT_FILE` | printing to a PDF file instead of the printer (for tests) | do not set in operation |
| `SSL_CERT_FILE`, `http_proxy`, `https_proxy`, `no_proxy` | trust store and proxy for outgoing connections | define in the operating environment |
| `TSBNB_NO_GUI` | without user interface | – |

All `TSBNB_…` variables are also read as `TSBK_…` (older names).

## 8 Recommendations for secure deployment

1. HTTPS only: `--secureport=… --maxsockets=0`, an own certificate, protect the private key.
2. `--bind` to the address of the device network; firewall: only the necessary ports.
3. In U1: the device network without Internet, only the intended client; do not use the client
   for browsing other sites (A-43, C-35).
4. In U2/U3: `--allowedhosts` with the device's names (A-43); reverse proxy with TLS;
   adjust `TSBNB_WEB_MAX_SESSIONS`, `TSBNB_WEB_MAX_CONNECTIONS` and `TSBNB_WEB_MAX_PER_IP`;
   `TSBNB_WEB_CSP=enforce` once the program runs without reported violations.
5. Validate all inputs from the browser in the application (T4), check permissions in the
   application.
6. No foreign data in `HTMLViewer`, `ExecuteJavaScript`, link addresses and
   `PrepareSession` (C-35). Note: on macOS the scripts of a page shown with
   `LoadPage(html, file)` can at present read every file of the user and other addresses
   (A-173); narrowing this is an open point of the roadmap.
7. Outgoing connections only with certificate verification and TLS ≥ 1.2.
8. `Shell` and `Declare` only with fixed, checked arguments and full paths.
9. Check packages with `SHA256SUMS` before installation; builds only on controlled computers
   without the compiler variables from section 6.
10. Sign apps and programs with an own key (`build --sign-key`, A-49).

## 9 Open points

No security points are open in the [anomalies, section B](02-anomalies.md#b-open-anomalies-and-limitations);
the former ones were fixed (A-43 to A-49, A-52) or are defined behavior (C-28 to C-37). What
remains: the script part of the Content Security Policy is enforced only on request and allows
`eval` (C-35, `ExecuteJavaScript` needs it) and unsigned
packages of the tool itself (C-37).

## 10 Vulnerability management

- Before every version: vulnerability scan of all dependencies
  (`tools/validation-facts.py`), assessment in [06](06-vulnerability-scan.md), update of
  affected packages.
- Reported vulnerabilities in tsbNeoBasic are assessed, fixed and listed in the
  [anomalies](02-anomalies.md) with the version of the fix.
- Medical device manufacturers should include the SBOM of their product (own components plus
  the `runtime` packages of this SBOM) in their own monitoring.
- The risks that follow from this analysis are rated per product, and the review is repeated, in [09](09-cra-risk-management.md) (Cyber Resilience Act); vulnerability reports: [`SECURITY.md`](../../../SECURITY.md).
