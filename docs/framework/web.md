# Web programs (Web 1)

A web program is a self-contained HTTP server. It serves the pages of the project to the
browser and keeps the state of every user in a **session**. All program code runs on the
server; the browser shows the controls and sends user actions back. The program needs no
separate web server, although it can be run behind a reverse proxy.

tsbNeoBasic implements the Web 1 framework.

* [Running a web program](#running-a-web-program)
* [WebApplication](#webapplication)
* [WebSession](#websession)
* [Cookies](#cookies)
* [WebRequest: serving your own URLs](#webrequest-serving-your-own-urls)
* [WebControl: common members](#webcontrol-common-members)
* [WebPage](#webpage)
* [WebDialog](#webdialog)
* [WebContainer](#webcontainer)
* [WebStyle](#webstyle)
* [Controls](#controls)
* [WebTimer](#webtimer)
* [WebFile, WebPicture, file uploads](#webfile-webpicture-file-uploads)
* [Max performance mode](#max-performance-mode)
* [WebSessionContext](#websessioncontext)

---

## Running a web program

Start the compiled program; it listens on port **8080** by default. The HTTP port can be set in
the project: in the IDE in the **App properties** (choose `App` in the project tree, see
[the IDE](../ide.md#app-properties)), or as the
setting `WebPort = 8000` in the project file. The port settings of projects from the original
IDE are used as well:

| Project setting | Meaning |
|---|---|
| `WebPort`, `WebLivePort` | the HTTP port of the built program |
| `WebSecurePort` | the HTTPS port; HTTPS starts only when a certificate is found (`--certificate`, or the `.crt` file next to the program), otherwise the start message says why it did not |
| `WebProtocol` | 0 HTTP only, 1 HTTPS only (HTTP stays off as soon as HTTPS runs), 2 both |
| `WebDebugPort` | the port "Run" in the IDE uses |
| `WebMaxUpload` | the largest file a `WebFileUploader` takes, in MiB (default 256; IDE: App properties, "Largest upload") |

When the program starts, `--port=N`, `--secureport=N` and `TSBNB_WEB_PORT` take precedence over
the project settings. `App.Port` tells the program which port it serves. The start message
names the addresses the program listens on. Options (also with a single dash):

| Option / variable | Description |
|-------------------|-------------|
| `--port=N` (or environment `TSBNB_WEB_PORT`) | HTTP port (overrides the project setting `WebPort`). |
| `--secureport=N` | Additionally serve HTTPS on this port. Option names are case-insensitive (`--SecurePort`). |
| `--maxsockets=N` (also `--maxsocket`) | At most N plain HTTP connections at a time; **0 switches HTTP off**, so `--secureport=8443 --maxsockets=0` serves only HTTPS (as in Web 1). |
| `--maxsecuresockets=N` (also `--maxsecuresocket`) | At most N HTTPS connections at a time; 0 switches HTTPS off. |
| `--certificate=file` (or `TSBNB_WEB_CERT`) | PEM file with certificate (and intermediate certificates) and private key. Default: a file named like the program with the extension `.crt` next to the executable; the key may also be in a `.key` file of the same name. |
| `--tls13only` | Accept only TLS 1.3 on the secure port (default: TLS 1.2 and 1.3). |
| `--clientca=file` (or `TSBNB_WEB_CLIENT_CA`) | Mutual TLS: HTTPS clients need a certificate of a CA in this PEM file; plain HTTP is refused. See [below](#client-certificates-service-operation-and-monitoring). |
| `--clientcrl=file` (or `TSBNB_WEB_CLIENT_CRL`) | PEM certificate revocation lists for `--clientca`. |
| `--clientauth=optional` (or `TSBNB_WEB_CLIENT_AUTH`) | With `--clientca`: clients without a certificate are let in too (default `required`). |
| `--user=name` (or `TSBNB_WEB_USER`) | Linux, macOS: after opening the ports, go on as this user (started as root). |
| `--securitylog=file` (or `TSBNB_WEB_SECURITY_LOG`) | The server's security log: refused host names, requests of other sites, TLS handshakes and client certificates, plain HTTP refused (with `--clientca`), events of disabled or hidden controls, connection and session limits reached. Hash-chained like `SecurityLog` (`TSBNB_WEB_SECURITY_LOG_KEY`: key of the HMAC); the same event from the same address at most once in 10 s, with the count of the left-out ones. Default: off. |
| `TSBNB_WEB_CERT_CHECK` | Seconds between checks whether the certificate files changed (default 10); a changed certificate is used without a restart. |
| `--allowedhosts=a,b` (or `TSBNB_WEB_ALLOWED_HOSTS`) | Host names the server answers to, e.g. `--allowedhosts=device.local`. Requests with another name in the `Host` line get `421 Misdirected Request`; IP addresses and `localhost` always work. Protects against DNS rebinding. Default: every name. |
| `--bind=address` (or `TSBNB_WEB_BIND`) | Address to listen on (default `0.0.0.0`: all IPv4 addresses of the computer). `--bind=127.0.0.1` accepts only connections from the computer itself. |
| `TSBNB_WEB_SESSION_LIMIT` | Seconds without any request from the browser after which a session is closed (default 60). Open pages ping the server every 15 seconds, so with the default a session ends about a minute after its browser window was closed. |
| `--sessionmaxage=N` (or `TSBNB_WEB_SESSION_MAX_AGE`) | Seconds a session may last at most, however active its user is; then it is closed (`Close` runs) and the browser loads the page anew, which starts a new session: the user logs in again. For access systems that demand a new login every few hours. Default: no limit. |
| `TSBNB_WEB_READ_TIMEOUT` | Seconds a client has to send a complete request (default 30). A slower client is disconnected. |
| `--maxupload=N` (or `TSBNB_WEB_MAX_UPLOAD`) | The largest file a `WebFileUploader` takes, in MiB (overrides the project setting `WebMaxUpload`; default 256). A larger file is refused without being read (`413`); the uploader raises `UploadError`. Uploaded files are kept in memory until `UploadComplete`, each upload running at the same time needs its size: on a device with little memory choose a small value. Requests other than uploads stay limited to 16 MiB. |
| `TSBNB_WEB_RESOURCE_KEEP` | Seconds a served picture or file that no control shows any more is kept after it was last made or loaded (default 300). Then it is freed, so a page that shows new pictures again and again does not grow. |
| `TSBNB_WEB_MAX_CONNECTIONS` | The most connections open at the same time. Above it, new connections get `503 Service Unavailable`. Default 512, not counting pages that only wait for changes; a value you set counts every connection. `0`: no limit. |
| `TSBNB_WEB_MAX_WAITING` | The most open pages that wait for changes (each holds one connection). Default 4096, fewer if the system allows the process fewer open files. `0`: no limit. |
| `TSBNB_WEB_MAX_SESSIONS` | The most sessions at the same time. Above it, a browser that would start a new session gets `503`. Default 4096; `0`: no limit. |

```text
./shopfront --port=8000 --secureport=8443 --certificate=/etc/shopfront/site.pem
TSBNB_WEB_MAX_SESSIONS=200 ./shopfront --bind=127.0.0.1
```

### Request limits and security

The server protects itself and the sessions as follows; none of this needs configuration:

* A header line longer than 8 KiB or more than 100 header lines are answered with
  `431 Request Header Fields Too Large`; a request body over 16 MiB with `413 Content Too Large`.
  Only a file uploaded by a `WebFileUploader` of an open session may be larger (up to
  `WebMaxUpload` / `--maxupload`); it has the read time for each part instead of for the whole file.
* **Set `WebMaxUpload` / `--maxupload` as small as the program allows**, for example `--maxupload=8` for photos,
  above all on 32-bit systems and devices with little memory, and also when the program has no uploader.
  The server reserves the memory for an upload as soon as its size is announced (up to 27.2.0), so with the default of
  256 MiB a few requests made for this purpose can use up the memory and end the program. Normal use is
  not affected: 120 users at the same time need about 11 MB.
* Requests that could be read in two ways (request smuggling through a proxy) are refused: a
  `Transfer-Encoding` (`501`; browsers send bodies with `Content-Length`), a second
  `Content-Length` or one that is not only digits, white space before the colon, a header line
  without a colon, folded header lines and control characters in a header (`400`). The request
  line must be `METHOD /path HTTP/1.0|1.1` with single spaces and one of the methods `GET`,
  `HEAD`, `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH` (others: `501`).
* Limits a single client or a flood cannot exhaust: at most 512 open connections, 64 of them
  from one address (not counted for the computer itself, where a reverse proxy sends all users'
  requests from), and 4096 sessions; above, `503`. A connection over a limit gets no thread of
  its own. Open pages that only wait for changes are counted separately (4096, of them 1024 from
  one address), so they never keep out the actions of other users. See `TSBNB_WEB_MAX_CONNECTIONS`, `TSBNB_WEB_MAX_PER_IP` and `TSBNB_WEB_MAX_SESSIONS`
  in [targets.md](../targets.md) to change them.
* Every response carries `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`,
  `Referrer-Policy: same-origin`, `Cross-Origin-Opener-Policy: same-origin`,
  `Cross-Origin-Resource-Policy: same-origin` and `Permissions-Policy: geolocation=(self),
  camera=(), microphone=(), payment=(), usb=()`; responses over HTTPS also carry
  `Strict-Transport-Security: max-age=31536000`. An answer of the program's own (`HandleURL`,
  `HandleSpecialURL`) may set the last three itself, e.g. to serve files to other sites. Line
  breaks in header values set by the application are replaced by spaces.
* Content-Security-Policy of the page: always `object-src 'none'; base-uri 'self';
  frame-ancestors 'self'`. The strict script part allows only the application's scripts with
  the page's random nonce and what they load (`'strict-dynamic'`), and `eval` (the framework
  runs `ExecuteJavaScript` with it); injected inline scripts and `on…=` attributes are refused.
  `<script>` elements of the project's HTML header and of `PrepareSession` get the nonce. By
  default the script part is only reported (`TSBNB_WEB_CSP=report`): the browser runs
  everything, and each violation is printed by the server as `web: Content-Security-Policy
  would be blocked: …`. When a program runs without such lines, `TSBNB_WEB_CSP=enforce` switches
  it on; `off` keeps only the always part. With `enforce`, HTML that the program inserts with
  `onclick=` attributes and inline scripts in `HTMLViewer` content no longer run: use
  `addEventListener` in the script instead.
* Pictures and files of a session are marked `Cache-Control: private` (kept by that browser,
  never by a proxy); everything else `no-store`.
* Over HTTPS the browser's session cookie is `__Host-xjsession` (only for this host, only over
  HTTPS: neither another site nor the plain HTTP port can set it); over HTTP it is `xjsession`.
  Keys are compared in constant time.
* Session ids and the URLs of served resources (pictures, files) are 128-bit random values from
  the operating system's cryptographic random generator.
* A resource served for a session can be fetched only with that session's cookie; other
  requests get `404`. The resource is freed together with its session. Resources created
  outside a session (application-wide) can be fetched by every browser.
* Events from another web page: an event request whose `Origin` line names another site than
  the server itself is refused (`403`). Events also need the page's session token, which a
  foreign page cannot know (protection against CSRF).
* `HTMLViewer` pages run in a sandbox: scripts, forms, pop-ups and downloads work, but the
  page cannot reach the application's own page or cookies. Pages that need that set
  `window.XJ_VIEWER_SAME_ORIGIN = true` in the project's HTML header.
* `javascript:` and `vbscript:` addresses are ignored by `ShowURL` and in URL properties of
  controls.
* Events and value changes that a browser sends for a control the application has disabled or
  hidden (also through a disabled or hidden container) are ignored.
* From the browser the server takes only the values a user can change there (the text of a
  text field that is not read-only, a check box's value, the selected row of a list, popup
  menu or radio group, the selected segments, a slider's or scroll bar's value, a video's
  position and volume), and only values the control can have (a row that exists, a value
  between `Minimum` and `Maximum`). A changed browser cannot set a label's text, a URL or other
  properties.

### Client certificates, service operation and monitoring

For devices and access systems that must not be reachable without a certificate of their own
(mutual TLS):

* `--clientca=ca.pem` asks every HTTPS client for a certificate issued by one of the CAs in
  the file; a client without one, with a certificate of another CA, or with an expired one is
  refused in the TLS handshake. `--clientcrl=ca.crl` adds the CAs' certificate revocation
  lists: a revoked certificate is refused too (each CA that issues client certificates then
  needs its list in the file). Then plain HTTP is refused (`403`); `--clientauth=optional` lets
  clients without a certificate in as well and leaves the decision to the program.
* The program sees the certificate: `Session.ClientCertificateCommonName`, `…Subject`,
  `…Issuer`, `…Serial`, `…Fingerprint` (SHA-256), `HasClientCertificate`; in `HandleURL` the
  same functions of the `WebRequest`.
* A browser's session key is bound to the certificate it was first seen with: the cookie copied
  to another device, or sent over plain HTTP, gets `403` and a line in the server's output.
* The certificate check needs a correct clock on the server (validity dates).

The server certificate, its key, the client CA file and the revocation list are read again when
one of them changes (checked every 10 seconds, `TSBNB_WEB_CERT_CHECK`): a renewed certificate or
a new revocation list takes effect without a restart. A file that cannot be read leaves the
setup in use and prints why.

**Health check.** `GET /xjapi/health` answers `200 ok` from the server's main loop, so it shows
that the application still handles requests, not only that the port is open (for monitoring,
load balancers, a watchdog). With client certificates required it answers without a
certificate only to the computer itself.

**As a systemd service** (Linux) the server reports when it is ready (`Type=notify`) and feeds
the service watchdog from its main loop: if the application hangs, systemd restarts it.

```ini
# /etc/systemd/system/shopfront.service
[Unit]
Description=shopfront
After=network-online.target
Wants=network-online.target

[Service]
Type=notify
ExecStart=/opt/shopfront/shopfront --port=80 --secureport=443 --maxsockets=0 --allowedhosts=shop.example.org
WatchdogSec=30
Restart=on-failure
User=shopfront
Group=shopfront
# ports below 1024 without root
AmbientCapabilities=CAP_NET_BIND_SERVICE
CapabilityBoundingSet=CAP_NET_BIND_SERVICE
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6
RestrictNamespaces=yes
LockPersonality=yes
MemoryDenyWriteExecute=yes
SystemCallArchitectures=native
# the folders the program writes to (databases, logs)
ReadWritePaths=/var/lib/shopfront
StateDirectory=shopfront

[Install]
WantedBy=multi-user.target
```

`MemoryDenyWriteExecute=yes` fits programs of this compiler (no code is generated at run time);
leave it out if the program loads plugins that need it. Started as root without systemd,
`--user=shopfront` (`TSBNB_WEB_USER`) does the same as `User=`: after the ports are open the
server goes on as that user and its group, without supplementary groups; if the switch is not
possible it does not start. The certificate files must then be readable by that user for a
reload.

**Security log.** `--securitylog=/var/log/shopfront/security.log` writes what the server refused
(see the option above), each line on the disk at once and chained to the one before, so a
changed line can be found with `SecurityLog.Verify` (or the key in
`TSBNB_WEB_SECURITY_LOG_KEY`). A single dropped event of a disabled control can be a click that
was on its way while the program disabled it; many from one address are a changed client.

**security.txt** (RFC 9116, how to report a vulnerability) is the program's own content: serve it
from `HandleURL` for the path `/.well-known/security.txt` with the type `text/plain`.

For login forms and PIN entry there is `LoginThrottle`, for a log that shows later changes
`SecurityLog` ([system.md](system.md#loginthrottle)).

---

## Max performance mode

By default (*compatibility mode*) the code of all sessions runs one action after the other, on one
core: simple and safe, but a long action makes all other users wait. In the *max performance mode*
actions of different sessions run at the same time on several cores. Actions of the same session
still run one after the other, in the order they were triggered.

Switch it on in the IDE (*App properties → Mode*) or in the project file:

```
WebMode = MaxPerformance
```

It applies from the next build. Without this line nothing changes for a program.

**The place decides who owns data.** Nothing is marked in the source code:

| Data | Compatibility mode | Max performance mode |
|---|---|---|
| properties of `App`, its `Shared` properties and `Static` variables | all sessions | all sessions; actions that use changeable data of `App` run one after the other |
| properties of modules, `Shared` properties, `Static` variables elsewhere | all sessions | every session has its own |
| `Session`, pages, controls | the session | the session |
| a database connection in `App`, used by sessions | works | compile error |

* **`App`.** The first method of an action that uses changeable data of `App` waits until no other
  action uses it, and keeps it until the action ends. While it sleeps or waits for the network,
  other actions get their turn with `App`; its data can have changed afterwards. Numbers and texts that only `App.Open` or the
  constructor sets can be read at any time without waiting. So keep actions that use `App` short. A
  `Thread` keeps `App` only until the method that uses it returns. The compiler lists this data
  of `App`.
* **Session data.** A session starts with a copy of the values as they are after `App.Open`.
  Numbers, texts, arrays and dictionaries are copied. An object declared with `As New` is made anew
  for each session; another object set in `App.Open` is `Nil` in the sessions: create it in
  `Session.Open`. Pictures of the project are an object of each session, too. The compiler lists the variables that become session data.
* **Databases.** Open the connection in the action, read or save, close it:

  ```
  Dim db As New PostgreSQLDatabase
  db.Host = App.DBHost
  db.DatabaseName = App.DBName
  db.UserName = App.DBUser
  db.Password = App.DBPassword
  If Not db.Connect Then
    MsgBox("The database cannot be reached.")
    Return
  End If
  Try
    db.SQLExecute("UPDATE …")
  Finally
    db.Close
  End Try
  ```

  Connections are then open only while they are needed, so far fewer than there are users. If the
  server still refuses connections, raise `max_connections` in PostgreSQL. `App` may keep a
  connection for its own methods, for example to receive notifications for all sessions. The
  compiler warns about connections kept in `Session`, pages and controls.
  For several users at the same time use PostgreSQL (tsbPostgres) or MySQL/MariaDB (tsbmysql):
  SQLite allows only one writer at a time, and saving can fail with "database is locked".
* **Messages to all sessions.** Code of `App` (a `Timer`, a notification) writes to a page through a
  [WebSessionContext](#websessioncontext). Ask `Available` first: the session can end at any time.
* **References.** Do not keep an object or array of `App` in a session: later actions would change
  it at the same time as others, which can give wrong values or a crash. The compiler warns when
  it sees such an assignment, but not when the object comes from a function of `App`: return
  copies there. In the same way, do not store objects of a session in `App`.

`TSBNB_WEB_WORKERS` sets how many actions can run at the same time (default: four per core, at
least 16, at most 256). With `1`, and in the debugger, actions run one after the other, but every
session keeps its own data. Every open page holds a connection: for many users raise
`TSBNB_WEB_MAX_CONNECTIONS`.

## WebApplication

The application class of a web project inherits from `WebApplication`. There is one
application object for all users; per-user state belongs into the session.

| Member | Signature | Description |
|--------|-----------|-------------|
| Open | `Event Open(args() As String)` | The server starts; `args` are the command line arguments. |
| HandleURL | `Event HandleURL(Request As WebRequest) As Boolean` | A request for a path that is not a page of the app. Return `True` after answering it. |
| HandleSpecialURL | `Event HandleSpecialURL(Request As WebRequest) As Boolean` | A request below `/special/` or `/api/`. |
| UnhandledException | `Event UnhandledException(error As RuntimeException) As Boolean` | An exception escaped an event handler (after `Session.UnhandledException`). The server keeps running. |
| SessionCount | `Function SessionCount() As Integer` | Number of open sessions. |
| SessionAtIndex | `Function SessionAtIndex(index As Integer) As WebSession` | The open sessions, `0` to `SessionCount - 1`, in the order they were opened; `Nil` outside that range. |
| URL | `Function URL() As String` | Base URL of the current request, e.g. `"https://shop.example.org/"`. |
| LaunchMessageDelay | `Property LaunchMessageDelay As Integer` | Accepted for compatibility. |
| Theme | `Property Theme As Integer` | The look of the controls in every browser: `WebApplication.ThemeStandard` (default) or `WebApplication.ThemeGlass`; see below. |

Timers and sockets created by the application run on the server, independent of any session.
Whatever their code changes on a page (through a `WebSessionContext`, `SessionAtIndex` or
`App.Appearance`) reaches the browser at once: an open page always keeps one request waiting
for changes from the server. A page in a background tab gets them when it is shown again.

### The glass theme

`App.Theme = WebApplication.ThemeGlass`, or **Theme: Glass** in the App's properties in the IDE
(`Theme = Glass` in the project file, applies before `Open`), gives the pages a look of glass:
the page background is a soft color gradient; rectangles, text fields, text areas, popup
menus, list boxes, segmented controls and buttons are see-through, show what lies behind them
blurred and catch light on their upper edge; toolbars, dialogs, message boxes and context
menus are of a denser glass over the blurred page. Buttons are round-ended, the selected
segment and list row are tinted with the accent color.

It exists in a light and a dark variant and follows `App.Appearance` (and, for `System`, the
browser's setting) like the standard look. Assigning `Theme` while the app runs switches all
open pages at once; `ThemeStandard` goes back.

Each browser can have its own look: `Session.Appearance` and `Session.Theme` set it for one
session only, e.g. from a cookie with the user's choice when the session starts; the App's
values then no longer change that session until `ResetAppearance` / `ResetTheme`:

```basic
Handles Sub Open()   ' in the Session class
  If Cookies.Value("look") = "glass" Then Theme = WebApplication.ThemeGlass
  If Cookies.Value("dark") = "1" Then Appearance = AppearanceModes.Dark
End Sub
```

Styles you set yourself (`Style`, `WebStyle`) win over the theme, so a control with its own
background stays opaque. The browser does the blurring (`backdrop-filter`); browsers without it
show the glass as plain see-through surfaces.

---

## WebSession

The project's session class (usually `Session`, derived from `WebSession`) is instantiated once
per browser session. Inside event handlers of pages and controls the global name `Session`
refers to the session of the user who caused the event.

| Member | Signature | Description |
|--------|-----------|-------------|
| Open | `Event Open()` | A new session starts (before the first page is shown). |
| Close | `Event Close()` | The session ends (browser closed or timed out, or `Quit`). |
| PrepareSession | `Event PrepareSession(ByRef HTMLHeader As String)` | Add text to the HTML `<head>` of the page shell. |
| TimedOut | `Event TimedOut()` | The user was inactive for `Timeout` seconds. |
| HashTagChanged | `Event HashTagChanged()` | The `#…` part of the URL changed. |
| ClientTimeChanged | `Event ClientTimeChanged()` | The browser reported its clock (`ClientTime`): the first time, right before the page's first event, and again whenever the browser's clock was set (more than 30 s off). See [The browser's clock](#the-browsers-clock). |
| JavaScriptError | `Event JavaScriptError(ErrorMessage As String, UserDetails As String) As Boolean` | JavaScript the program sent (`ExecuteJavaScript`) failed in the browser: the error message, and the script stack in `UserDetails`. |
| UnhandledException | `Event UnhandledException(Error As RuntimeException) As Boolean` | An exception escaped an event handler of this session. Return `True` if handled. |
| CurrentPage | `Computed CurrentPage As WebPage` (read-only) | The page shown in this session (also for another session than the current one, e.g. one from `App.SessionAtIndex`). |
| Identifier | `Computed Identifier As String` (read-only) | Unique random ID of the session (32 hex digits), for logs and for finding a session again. It is not the session cookie and does not give access to the session. |
| Timeout | `Computed Timeout As Integer` | Seconds of inactivity before `TimedOut` (0 = never). |
| HashTag | `Property HashTag As String` | The `#…` part of the URL. The browser sends it after the first page has been built: it is still empty in the first page's `Open` and `Shown`; choose the content in `HashTagChanged`. |
| Title | `Computed Title As String` | Browser window title. |
| Appearance | `Computed Appearance As AppearanceModes` | Light or dark look of this browser only (`System`: as the browser is set). Without a value of its own the session follows `App.Appearance`; reading gives the mode in effect. While it is set, `App.IsDarkMode` in this session's code answers for it. |
| Theme | `Computed Theme As Integer` | `WebApplication.ThemeStandard` or `ThemeGlass` for this browser only; without a value of its own the session follows `App.Theme`. |
| ResetAppearance, ResetTheme | `Sub ResetAppearance()`, `Sub ResetTheme()` | Follow `App.Appearance` / `App.Theme` again. |
| ConfirmMessage | `Computed ConfirmMessage As String` | If not empty, the browser asks this question before the user leaves the page. |
| Cookies | `Computed Cookies As WebCookieManager` (read-only) | See below. |
| Header | `Function Header(name As String) As String` | HTTP request header of the current request. |
| RemoteAddress | `Function RemoteAddress() As String` | The user's IP address. |
| ClientCertificateCommonName, …Subject, …Issuer, …Serial, …Fingerprint | `Function … As String` | Mutual TLS (`--clientca`): the browser's certificate – common name, subject (`CN=…, O=…`), issuer, serial number (hex), SHA-256 fingerprint (hex); "" without one. |
| HasClientCertificate | `Function HasClientCertificate() As Boolean` | The browser showed a client certificate. |
| Secure | `Computed Secure As Boolean` (read-only) | The connection uses HTTPS. |
| Platform, Browser, RenderingEngine | `Computed … As WebSession.PlatformType / BrowserType / EngineType` | Detected from the user agent (e.g. `PlatformType.Linux`, `BrowserType.Firefox`, `EngineType.Gecko`). |
| BrowserVersion | `Function BrowserVersion() As String` | The browser's version number (e.g. `120.0.6099.71`; "" if unknown). The whole identification is in `Header("User-Agent")`. |
| GMTOffset | `Function GMTOffset() As Double` | The browser's time zone offset in hours. |
| ClientTime | `Computed ClientTime As DateTime` (read-only) | The browser's clock now, in the browser's time zone; `Nil` until the page has reported it (it has not in `Session.Open`). |
| ClientTimeZone | `Computed ClientTimeZone As String` (read-only) | The browser's time zone as an IANA name (`Europe/Berlin`); "" if the browser does not say. |
| ScaleFactor | `Computed ScaleFactor As Double` (read-only) | Pixels of the screen per pixel of the page (2 on many phones and laptops; changes with the zoom), for sharp pictures. 1 until the browser has sent its first event. |
| MsgBox | `Sub MsgBox(msg As String)` | Shows a message in the browser. |
| ExecuteJavaScript | `Sub ExecuteJavaScript(code As String)` | Runs JavaScript in the browser. |
| ShowURL | `Sub ShowURL(url As String, newWindow As Boolean = False)` | Navigates the browser (or opens a new tab). |
| Quit | `Sub Quit()` | Ends the session; the browser shows "The session has ended." and does not start a new one by itself (reloading the page does). |

The global `MsgBox(msg)` / `MessageBox(msg)` show a message in the current session.

```basic
// Session: per-user state
Property UserName As String
Property Cart() As Integer

Handles Sub Open()
  Self.Timeout = 15 * 60
  If Self.Cookies.Value("user") <> "" Then UserName = Self.Cookies.Value("user")
End Sub

Handles Sub TimedOut()
  Self.Quit
End Sub
```

### The browser's clock

Every event the page sends carries the browser's clock and time zone, and a page reports it
again when it is shown after being in the background. `Session.ClientTime` gives that clock
now: the server carries it on with its own steady clock, so it stays right between events. A
device without a clock of its own (a Raspberry Pi without RTC) can take the time from the
tablet or computer that operates it, without JavaScript of its own and without changing the
address (some browsers reload the page when the part after `#` changes).

```basic
Handles Sub ClientTimeChanged()
  Dim t As DateTime = Self.ClientTime
  // the browser's word: check it before using it (not before the program was built, not
  // far behind the last known time …)
  If t.Year >= 2026 Then App.SetDeviceTime(t)   // the program's own method
End Sub
```

`ClientTimeChanged` runs before the event that brought the time, so the handler of the page's
first `Shown` already finds `ClientTime`. The value is what the browser claims: a changed
browser can send any time, so a program that sets a clock with it checks it first.

---

## Cookies

`Session.Cookies` reads the cookies of the current request and sets or removes cookies in the
browser.

| Member | Signature | Description |
|--------|-----------|-------------|
| Value | `Function Value(name As String) As String` | Cookie value ("" if absent). |
| Count, Name | `Function Count() As Integer`, `Function Name(index As Integer) As String` | All cookies. |
| Set | `Sub Set(name As String, value As String, expiration As Date = Nil, domain As String = "", path As String = "/", secure As Boolean = False, httpOnly As Boolean = False)` | Sets a cookie; without `expiration` it lasts for the browser session. The server sends it with the answer (`Set-Cookie`, always `SameSite=Lax`); with `httpOnly` scripts in the page cannot read it. |
| Remove | `Sub Remove(name As String, domain As String = "", path As String = "/")` | Deletes a cookie. |

```basic
Dim expires As New Date
expires.Day = expires.Day + 30
Session.Cookies.Set("user", NameField.Text, expires)
```

---

## WebRequest: serving your own URLs

`HandleURL` and `HandleSpecialURL` receive a `WebRequest`; fill in the response and return
`True`. This is how a web program offers a REST API, a health check or file downloads next to
its pages.

| Member | Signature | Description |
|--------|-----------|-------------|
| Path | `Property Path As String` | Request path without the leading `/`. In `HandleSpecialURL` the `special/` or `api/` prefix is removed too (`/api/orders` gives `"orders"`). |
| Method | `Property Method As String` | `"GET"`, `"POST"`, … |
| QueryString | `Property QueryString As String` | Text after `?`. |
| Entity | `Property Entity As String` | Request body. |
| GetParameter | `Function GetParameter(name As String) As String` | Query (or form) parameter. |
| Header | `Header(name As String)` get/assign `String` | Read a request header / set a response header. |
| RemoteAddress | `Function RemoteAddress() As String` | Client address (of this request; before A-186 it could be the address of the last session's request). |
| ClientCertificateCommonName, ClientCertificateSubject, ClientCertificateFingerprint | `Function … As String` | Mutual TLS: the client certificate of this request; "" without one. |
| Status | `Property Status As Integer = 200` | Response status. |
| MIMEType | `Property MIMEType As String = "text/html"` | Response content type. |
| Print | `Sub Print(s As String)` | Appends to the response body. |

```basic
// App: answers https://host/api/ping
Handles Function HandleSpecialURL(Request As WebRequest) As Boolean
  If Request.Path = "ping" Then
    Request.MIMEType = "application/json"
    Request.Print("{""ok"":true,""sessions"":" + Str(Self.SessionCount) + "}")
    Return True
  End If
  Return False      // 404
End Function
```

### Whose request is it? Do not use Session here

`HandleURL`, `HandleSpecialURL` and the timers and sockets of `App` belong to no session. Up to 27.2.0
`Session` is **not** `Nil` there as it should be: it is the session that was active last, so possibly that of **another
user**, even if a stranger without any login sends the request. Never decide with it who may see or do
something, and do not read or change data through it. In the events of pages and controls `Session` is always the right
one.

Instead, give every session a random ticket, put it into the address, and look the session up with it:

```basic
// Session.tsbnb
Class Session Inherits WebSession
  Property Ticket As String
  Property UserName As String          // set by your login
  Handles Sub Open()
    Ticket = EncodeHex(Crypto.GenerateRandomBytes(16))
    App.Tickets.Value(Ticket) = Me.Identifier
  End Sub
  Handles Sub Close()
    If App.Tickets.HasKey(Ticket) Then App.Tickets.Remove(Ticket)
  End Sub
End Class
```

```basic
// App.tsbnb
Class App Inherits WebApplication
  Property Tickets As Dictionary
  Handles Sub Open(args() As String)
    Tickets = New Dictionary
  End Sub

  Function FindSession(ticket As String) As Session
    If ticket = "" Or Not Tickets.HasKey(ticket) Then Return Nil
    Dim id As String = Tickets.Value(ticket)
    For i As Integer = 0 To SessionCount - 1
      Dim s As WebSession = SessionAtIndex(i)
      If s <> Nil And s.Identifier = id Then Return Session(s)
    Next
    Return Nil
  End Function

  Handles Function HandleURL(Request As WebRequest) As Boolean
    If Request.Path <> "report" Then Return False
    Dim s As Session = FindSession(Request.GetParameter("t"))     // /report?t=<Ticket>
    If s Is Nil Or s.UserName = "" Then
      Request.Status = 403
      Request.Print("not allowed")
    Else
      Request.Print("report for " + s.UserName)
    End If
    Return True
  End Function
End Class
```

Whoever knows the ticket gets the data until the session ends. An address can be seen in logs and in the history of the
browser: use HTTPS and do not pass such links on. Code of `App` that has to work with a session uses a
[WebSessionContext](#websessioncontext).

---

## WebControl: common members

Every page, dialog, container and control derives from `WebControl`.

| Member | Description |
|--------|-------------|
| `Name As String` (read-only) | Name from the layout. |
| `ControlID As String` (read-only) | ID of the control in the browser, unique across all sessions. Can be passed to your own JavaScript and back (e.g. to find a page again in `HandleURL`). In JavaScript, `XJ.el(id)` gives the element of the control: `ExecuteJavaScript("XJ.el(" + Field.ControlID + ").select()")`; do not rely on class names or the structure inside. |
| `Left`, `Top`, `Width`, `Height As Integer` | Position and size. |
| `ActualWidth`, `ActualHeight As Integer` (read-only) | The size on the screen, if the control handles `Resized`; otherwise `Width` and `Height`. An anchored control grows with the browser window, `Width` and `Height` keep the values set. |
| `Visible`, `Enabled As Boolean` | State. |
| `HelpTag As String` | Tooltip. |
| `Style As WebStyle` | Appearance (see WebStyle). |
| `Cursor As Integer`, `ZIndex As Integer` | Mouse cursor and stacking order. |
| `LockLeft`, `LockTop`, `LockRight`, `LockBottom`, `LockHorizontal`, `LockVertical` | Edge anchors. The control keeps its distance to every locked edge of its parent (the page, a container or a dialog) when the browser window or the parent changes size: locked left and right, it grows with the parent; locked right only, it moves. `LockHorizontal` / `LockVertical` keep it centered. Defaults: left and top locked. A page fills the browser window and is at least as big as designed. |
| `Parent As WebControl` (read-only) | The page, dialog or container the control is on. |
| `ContextualMenu As WebMenuItem` | Right-click menu. |
| `SetFocus()` | Keyboard focus. |
| `ExecuteJavaScript(code)`, `MsgBox(msg)`, `ShowURL(url, newWindow)` | Shortcuts for the session methods. |
| `AllowTextDrag(actions)`, `AllowPictureDrag(actions)`, `AllowRawDataDrag(actions, mimeType)` | What the control offers for dragging (`WebDragItem.DragActionCopy` 1, `DragActionMove` 2, `DragActionLink` 4). |
| `AcceptTextDrop(actions)`, `AcceptPictureDrop(actions)`, `AcceptRawDataDrop(actions, mimeType)`, `DragOverStyle As WebStyle` | What it accepts. |
| `DisableDiffEngine` | Accepted for compatibility. |

| Event | Description |
|-------|-------------|
| `Open()`, `Close()` | Created / destroyed. |
| `Shown()`, `Hidden()` | The page or dialog the control is on is shown / leaves the browser (another page is shown, the dialog is closed). `Hidden` reaches the controls first, then the page or dialog; a dialog's `Dismissed` follows. |
| `MouseDown(X, Y, Details As MouseEvent)`, `MouseUp`, `MouseMove`, `DoubleClick` | Mouse; `Details` has the button, click count and modifier keys. On a `WebImageView` set `ProtectImage = True` for dragging with the mouse: otherwise the browser drags the picture itself, and `MouseMove` and `MouseUp` do not arrive. |
| `MouseEnter()`, `MouseExit()` | Hover. |
| `KeyPressed(Details As KeyEvent)` | A key; `KeyEvent` has `KeyCode`, `Character`, `ShiftKey`, `AltKey`, `ControlKey`, `MetaKey` and constants such as `KeyEnter`, `KeyEscape`, `KeyArrowUp`. |
| `Resized()` | The size on the screen is known (`ActualWidth`, `ActualHeight`): first when the control appears, then shortly after every change, e.g. of the browser window. Only sent if handled. |
| `MouseWheel(X, Y, DeltaX, DeltaY As Integer, Details As MouseEvent)` | The mouse wheel or a touch pad over the control; deltas in pixels, down and right are positive, quick turns are added up (at most ten events a second). A control that handles it takes the wheel: the page does not scroll there. |
| `JavaScriptMessage(Text As String)` | A text from your own JavaScript in the page: `XJ.message(id, text)`, with the `ControlID` of the control. Check it like every input from a browser. |
| `ContextualMenuAction(Item As WebMenuItem)` | An item of `ContextualMenu` was chosen. |
| `DropObject(Obj As WebDragItem, Action As Integer, X As Integer, Y As Integer)` | Something was dropped (`Obj.Sender` is the source control, `Obj.Tag` its tag). |

`WebMenuItem` has `Text`, `Tag`, `Enabled`, `Checked`, `Constructor(text, tag)`,
`Append`/`AddMenu`, `Insert`, `Remove`, `Count`, `Item(index)`.

---

## WebPage

A page is designed in the layout editor. Like windows, page classes have an **implicit
instance** per session: `OrderPage.Show` shows the session's instance (creating it on first
use). `New OrderPage` creates an additional instance.

| Member | Description |
|--------|-------------|
| `Show()` | Shows the page in the browser. |
| `Close()` | Discards the page; the next `PageName.Show` creates a fresh implicit instance. |
| `Title As String` | Page title. |
| `MinWidth`, `MinHeight As Integer` | Minimum size. |
| `ControlWithName(name As String) As WebControl` | A control by name. |
| `ImplicitInstance As Boolean` | From the layout settings. |

```basic
Handles Sub LoginButton.Action()
  If CheckPassword(UserField.Text, PasswordField.Text) Then
    Session.UserName = UserField.Text
    StartPage.Show
  Else
    MsgBox("Unknown user or wrong password.")
  End If
End Sub
```

---

## WebDialog

A `WebDialog` is a page-like layout shown on top of the current page.

| Member | Description |
|--------|-------------|
| `Show()` | Shows the dialog over the current page. Code continues immediately; react to the result in `Dismissed` or in the dialog's control events. |
| `Hide()` | Hides it (raises `Dismissed`). |
| `Close()` | Removes it. |
| `Width`, `Height` | The size of the dialog, also while it is open. It always stays in the middle of the page (`Left` and `Top` have no effect). |
| `Dismissed()` (event) | The dialog was hidden. |

```basic
// in the page: ConfirmDelete is a WebDialog of the project
Handles Sub DeleteButton.Action()
  ConfirmDelete.Show
End Sub

// in ConfirmDelete
Handles Sub YesButton.Action()
  DeleteSelectedOrder
  Self.Hide
End Sub
```

---

## WebContainer

A reusable group of controls, designed like a page, placed in the layout or at run time.

| Member | Description |
|--------|-------------|
| `EmbedWithin(parent As WebControl, left As Integer, top As Integer, width As Integer = -1, height As Integer = -1)` | Places the container on a page, dialog or other container. |
| `Close()` | Removes the container and its controls. |
| `ControlWithName(name) As WebControl` | A control by name. |
| `ScrollbarsVisible As Integer` | `ScrollbarsAutomatic`, `ScrollbarsAlways`, `ScrollbarsNever`. |
| `ScrollPosition As Integer` | Vertical scroll position. |
| `ScrollPositionChanged()` (event) | The user scrolled. |

```basic
For i As Integer = 0 To Session.Cart.Ubound
  Dim row As New CartRow
  row.EmbedWithin(Self, 20, 80 + i * 48, 560, 44)
  row.Load(Session.Cart(i))
Next
```

---

### Layout properties without effect

The designer writes some properties that change nothing in the browser: `HorizontalCenter`,
`VerticalCenter`, `LockedInPosition`, `TabOrder`, `Scope`, `Compatibility` (designer only),
`WebDialog.Type`, `WebDialog.Resizable`, `WebFileUploader.AlternateRowColor`/`PrimaryRowColor`/
`UploadTimeout` and `WebTextArea.ScrollPosition` (not implemented).

---

## WebStyle

Styles are defined as **style items** in the project (font, colors, borders, …) and assigned to
the `Style` property of controls in the layout or in code. The compiler turns each style item
into a class whose CSS is sent to the browser.

```basic
If total < 0 Then
  TotalLabel.Style = NegativeAmountStyle   // a style item of the project
Else
  TotalLabel.Style = Nil                   // back to the default look
End If
```

`WebListBox` also has `ColumnStyle(column) = style`, `CellStyle(row, column) = style` and
`HeaderStyle`.

---

## Controls

### Labels, buttons and links

| Control | Members |
|---------|---------|
| `WebLabel` | `Text As String`, `TextAlign` (0 default, 1 left, 2 centre, 3 right), `Multiline` (`False`, the default: one line, text that does not fit is cut off; `True`: wrapped). |
| `WebLink` | A `WebLabel` with `URL As String` and `Target As Integer` (open in the same or a new window). |
| `WebButton` | `Caption As String`, `AutoDisable` (a click disables the button until the code sets `Enabled = True`); event `Action()`. |
| `WebSeparator`, `WebRectangle` | Visual elements (use a style for colors and borders). |
| `WebImageView` | `Picture As Picture` or `URL As String`; `AlignHorizontal`/`AlignVertical` (0 default: centred, 1 left/top, 2 centre, 3 right/bottom), `ProtectImage` (no dragging out, no context menu on the picture; needed for your own dragging with `MouseDown`/`MouseMove`). |
| `WebProgressWheel` | Activity indicator (`Type`). |
| `WebProgressBar` | `Value`, `Maximum`, `Indeterminate`. |

### Text input

| Control | Members |
|---------|---------|
| `WebTextField` | `Text`, `Hint`/`CueText` (placeholder), `ReadOnly`, `Password` (hide the input), `Type` (0 normal, 1 password: hidden like `Password`), `TextAlign`, `LimitText` (most characters; 0 no limit), `AutoCapitalize`, `AutoComplete`, `AutoCorrect` (the browser's help while typing), `HasFocusRing`; `LiveUpdate` (milliseconds: `TextChanged` also comes while the user types, this long after the last key, e.g. 300 for a search; 0, the default: off); events `TextChanged()` (when the user leaves the field or presses Enter; while typing only with `LiveUpdate`), `GotFocus()`, `LostFocus()`. |
| `WebSearchField` | A text field styled as search field. |
| `WebTextArea` | Multi-line text field; adds `AppendText(s)`. |

### Choices

| Control | Members |
|---------|---------|
| `WebCheckBox` | `Caption`, `Value As Boolean`; event `ValueChanged()`. |
| `WebRadioGroup` | One column of radio buttons from the layout (`InitialValue`). `RowCount`, `ColumnCount`, `CellCaption(row[, column])`, `CellSelected(row[, column])`, `CellTag(row[, column])`, `ListIndex`/`SelectedCell`; event `SelectionChanged()`. |
| `WebPopupMenu` | `AddRow(s)`, `InsertRow(row, s)`, `RemoveRow(row)`, `DeleteAllRows`/`RemoveAllRows`, `RowCount`/`ListCount`, `LastRowIndex`, `List(row)` get/assign, `IndexOfRow(text)`, `ListIndex`/`SelectedRowIndex`, `Text`, `InitialValue`; event `SelectionChanged()` (also when the selection is changed by code). |
| `WebSegmentedControl` | `SegmentCount`, `Segment(index)` get/assign caption, `Caption(index)`, `Selected(index)` get/assign, `SelectionType`, `ListIndex`, `InitialValue`, `SelectedStyle` (look of the selected segments); event `Action(SegmentIndex As Integer)`. |
| `WebSlider`, `WebScrollBar` | `Value`, `Minimum`, `Maximum` (scroll bar also `LineStep` for the arrow keys and `PageStep` for Page Up/Page Down); event `ValueChanged()`. |

### WebListBox

| Member | Description |
|--------|-------------|
| `AddRow(ParamArray cells As String)`, `InsertRow(row, ParamArray cells)` | Adds rows. |
| `RemoveRow(row)`, `DeleteAllRows`/`RemoveAllRows` | Removes rows. |
| `RowCount`/`ListCount`, `LastRowIndex`/`LastIndex` | Row counts. |
| `Cell(row, column)` get/assign, `List(row)` get/assign | Cell text. |
| `CellPicture(row, column) = picture` | Picture in a cell. |
| `RowTag(row)` get/assign | Attached value. |
| `ColumnCount`, `ColumnWidths` (`"50,100,*"`: pixels, `%`, `*` for the rest), `Heading(column) = text`, `HasHeading` (the heading row; off: none) | Columns. |
| `InitialValue` | The layout's rows (one a line, cells separated by tabs; with `HasHeading` the first line holds the headings). |
| `ListIndex`, `Selected(row)` get/assign | Selection. |
| `ColumnStyle`, `CellStyle`, `HeaderStyle`, `SelectionStyle` | Styles. |
| `MinimumRowHeight`, `PrimaryRowColor`, `AlternateRowColor` (every second row), `Multiline` (`False`: a cell's text on one line) | Rows. |
| `DataSource As DataSource`, `ReloadData()`, `AvailableColumns()` | Rows from an object implementing the `DataSource` interface (`RowCount`, `AvailableColumns`, `CellObject(row, column) As DataCell`, `RowHeight`, `RowTag`). `DataCell` provides `StringValue`, `Tag`, `Clone`. |
| `SelectionChanged()`, `CellClick(Row, Column)`, `HeaderPressed(Column)` (events) | Interaction. |

```basic
Handles Sub Shown()
  Orders.ColumnCount = 3
  Orders.Heading(0) = "No."
  Orders.Heading(1) = "Customer"
  Orders.Heading(2) = "Total"
  Dim rs As RowSet = DB.SelectSQL("SELECT id, customer, total FROM orders ORDER BY id DESC")
  For Each r As DatabaseRow In rs
    Orders.AddRow(r.Column("id").StringValue, r.Column("customer").StringValue, Format(r.Column("total").DoubleValue, "0.00"))
    Orders.RowTag(Orders.Ubound) = r.Column("id").IntegerValue
  Next
End Sub
```

### Drawing: WebCanvas

`WebCanvas` raises `Paint(g As WebGraphics)`; call `Invalidate`/`Refresh` to repaint. The
drawing commands are sent to the browser's canvas. `WebGraphics` has `Width`, `Height`,
`ForeColor`/`DrawingColor`, `PenWidth`, `PenHeight`, `TextFont`, `TextSize`, `Bold`, `Italic`,
`TextAlignment` (`TextAlignmentLeft`, `TextAlignmentCenter`, `TextAlignmentRight`), and
`DrawLine`, `DrawRect`, `FillRect`, `DrawOval`, `FillOval`, `DrawRoundRect`, `FillRoundRect`,
`DrawPolygon`, `FillPolygon`, `ClearRect`, `DrawString`, `DrawPicture`, `StringWidth`,
`StringHeight`, `TextHeight`, `TextAscent`. Outlines (`DrawRect`, `DrawOval`, `DrawRoundRect`)
lie inside their rectangle, whatever the `PenWidth`.

```basic
Handles Sub Gauge.Paint(g As WebGraphics)
  g.ForeColor = &cEEEEEE
  g.FillRect(0, 0, g.Width, g.Height)
  g.ForeColor = &c43A047
  g.FillRect(0, 0, g.Width * Session.Progress / 100, g.Height)
  g.ForeColor = &c000000
  g.DrawString(Str(Session.Progress) + " %", 8, g.Height - 6)
End Sub
```

### Media and maps

| Control | Members |
|---------|---------|
| `WebHTMLViewer` | `LoadPage(html)`, `LoadURL(url)`, `URL`, `Print`; event `DocumentComplete()`. |
| `WebMoviePlayer` | HTML5 video: `URL`/`DesktopURL`, `MobileCellularURL`, `MobileWifiURL`, `AutoPlay`, `Duration`, `Position` (seconds), `Volume` (0–100); `Play`, `Stop`, `Reset`, `FastForward`, `Rewind`; events `Played`, `Stopped`, `Ended`, `DurationChanged`, `PositionChanged`, `VolumeChanged`. |
| `WebMapViewer` | Map shown with OpenStreetMap: `Latitude`, `Longitude`, `Zoom`, `MapType` (`TypeRoadmap`, `TypeSatellite`, `TypeHybrid`, `TypeTerrain`); `AddLocation(loc)`, `RemoveLocation(loc)`, `RemoveAllLocations`, `LocationCount`, `Location(index)`, `GoToLocation(loc, animate)` (the map shows the location it was sent to, with its marker). The events `CenterChanged`, `ZoomChanged`, `TypeChanged` and `Click(Latitude, Longitude, Location)` are declared but not raised: the embedded map page does not report what the user does in it. `MapType` has no effect (OpenStreetMap has one kind of map). Own servers (e.g. in a network without Internet): `MapURL` – the page shown, with `{bbox}` (west,south,east,north), `{lat}`, `{lon}`, `{zoom}`; `GeocoderURL` – the address lookup with `{query}`, answering like Nominatim; for the whole program also `TSBNB_WEB_MAP_URL` and `TSBNB_WEB_GEOCODER_URL`. `AddressLookup = False` sends addresses nowhere (only locations with coordinates are shown). |
| `WebMapLocation` | A marker: `Constructor(latitude, longitude, title)` or `Constructor(address)` (geocoded in the browser); `Latitude`, `Longitude`, `Address`, `Title`, `Visible`, `Tag`, `Icon`, `Animated`. |
| `WebDeviceLocation` | Browser geolocation: `RequestDeviceLocation()`; events `DeviceLocation(Latitude, Longitude, Accuracy, Altitude, AltitudeAccuracy, Heading, Speed, TimeStamp As Date)` and `Error(ErrorCode, ErrorMessage)` (the browser's code: 1 permission denied, 2 position unavailable, 3 timeout). |

### WebToolbar

Items come from the layout or from `AddItem(item)`, `InsertItem(item, index)`,
`RemoveItem(index)`; `ItemCount`, `ItemAtIndex(index)`, `ItemWithName(name)`, `Vertical`.
Item classes: `WebToolbarButton` (`Caption`, `Icon`, `ToggleButton`, `Toggled`),
`WebToolbarMenu` (a button with `Menu As WebMenuItem`), `WebToolbarSeparator`,
`WebToolbarSpace`, `WebToolbarFlexibleSpace`, `WebToolbarContainer` (`Container`); all have
`Name`, `Tag`, `Enabled`, `Visible`, `Width` (changes after the item was added show at once).
`Vertical = True` puts the items one below the other. Events: `ButtonAction(Item As WebToolbarButton)`,
`MenuAction(Item As WebToolbarMenu, Choice As WebMenuItem)`.

### WebAnimator

Animates controls with CSS transitions. Steps added between two key frames run together;
`Play` sends them to the browser.

| Member | Description |
|--------|-------------|
| `Move(c, left, top, duration = 1.0)`, `Resize(c, width, height, duration)`, `Opacity(c, percent, duration)` | Animations that also update the control's properties. |
| `RotateX`, `RotateY`, `RotateZ(c, degrees, duration)`, `Scale(c, x, y, duration)`, `SkewX`, `SkewY(c, degrees, duration)` | Transformations. |
| `AddKeyFrame(delay)`, `AddNextKeyFrame(delay = -1)` | Starts a new group of steps (at `delay` seconds after the start, or after the previous group). |
| `Play()`, `Stop()` | Runs / forgets the queued steps. |
| `MoveSupported` … `YSkewSupported` | Always `True` in current browsers. |
| `AnimationComplete()` (event) | All steps have finished. |

```basic
Animator1.Opacity(InfoBox, 0, 0)
Animator1.AddNextKeyFrame
Animator1.Opacity(InfoBox, 100, 0.4)
Animator1.Move(InfoBox, InfoBox.Left, 20, 0.4)
Animator1.Play
```

---

## WebTimer

A `WebTimer` is a control on a page that runs **in the browser** of one user: every `Period`
milliseconds the browser sends an event to the server, which raises `Action` in that user's
session. Use it to refresh the page of one user (polling for new data, a clock, a progress
display).

| Member | Description |
|--------|-------------|
| `Period As Integer` | Interval in milliseconds. |
| `Mode As Integer` | `ModeOff` (0), `ModeSingle` (1), `ModeMultiple` (2). |
| `Action()` (event) | The period has elapsed; `Session` is the page's session. |

The ordinary `Timer` class runs **on the server** and is not tied to a browser. A `Timer` keeps
running when the user closes the browser, and its events have no current session unless you
create a `WebSessionContext` (see below). Use `Timer` for server-wide background work
(cleaning up files, sending reports), `WebTimer` for anything that updates a page.

```basic
// a clock on the page: ClockTimer is a WebTimer with Period = 1000, Mode = 2
Handles Sub ClockTimer.Action()
  ClockLabel.Text = DateTime.Now.ToString(DateTime.FormatStyles.None, DateTime.FormatStyles.Medium)
End Sub
```

---

## WebFile, WebPicture, file uploads

### WebFile

A `WebFile` is data that the browser can download under a URL of its own.

| Member | Description |
|--------|-------------|
| `WebFile.Open(f As FolderItem, inMemory As Boolean = True) As WebFile` (shared) | Loads a file (file name taken from `f`). |
| `Data As String`, `Filename As String`, `MIMEType As String` | Content and metadata (set them for generated files). |
| `ForceDownload As Boolean` | The browser saves the file instead of showing it. |
| `URL() As String` | The address of the data; use it in links or `ShowURL`. It ends with `Filename`, and the browser saves the file under that name. |
| `Download() As Boolean` | Lets the browser save the file. |
| `Downloaded()` (event) | The download was started. |

Keep a reference to the WebFile (for example in a session property) as long as the URL should
work.

```basic
// Session property: Property Export As WebFile
Handles Sub ExportButton.Action()
  Session.Export = New WebFile
  Session.Export.Filename = "orders.csv"
  Session.Export.MIMEType = "text/csv"
  Session.Export.Data = BuildCSV
  Call Session.Export.Download
End Sub
```

### WebPicture

A `Picture` that the browser can load: `Constructor(p As Picture)`, `URL()`, `MIMEType`,
`Filename`, `UseCompression`, `PreLoad`, `Session`. Assign it to a `WebImageView`, or use its URL
in HTML. `FolderItem.OpenAsPicture` and `DatabaseColumn.PictureValue` load pictures;
`DatabaseRecord.PictureColumn(name) = p` stores one.

### WebFileUploader

| Member | Description |
|--------|-------------|
| `Upload()` | Uploads the files the user selected. |
| `CancelUpload()` | Cancels. |
| `FileCount`, `FileAtIndex(index) As String` | Selected files (names). |
| `MultiSelect As Boolean` | More than one file can be chosen. |
| `Limit As Integer` | The most files taken (-1: no limit); further chosen files are left out. |
| `Filter As String` | The kinds of file offered: MIME types or extensions (`"text/plain; .csv"`), separated by `;` or `,`. |
| `UploadComplete(Files() As WebUploadedFile)` (event) | The files arrived (after all of them). |
| `FileAdded(Filename, Bytes, MimeType)`, `FileRemoved(Filename)`, `UploadBegin(FileCount)`, `UploadProgress(Percent)`, `UploadError(StatusCode, StatusText)` (events) | Choice and progress: choosing other files removes the ones chosen before; `UploadProgress` or `UploadError` after each file, then `UploadComplete`. |

`WebUploadedFile` has `Name` (the file's name without folders), `Data`, `MIMEType`, `Size` and
`Save(f As FolderItem)`. A file may be as large as the project setting `WebMaxUpload` (`--maxupload`, `TSBNB_WEB_MAX_UPLOAD`; default 256 MiB); a
disabled or hidden uploader takes no files.

```basic
Handles Sub Uploader1.UploadComplete(Files() As WebUploadedFile)
  Dim inbox As FolderItem = SpecialFolder.ApplicationData.Child("uploads")
  If Not inbox.Exists Then inbox.CreateAsFolder
  For Each up As WebUploadedFile In Files
    up.Save(inbox.Child(up.Name))
  Next
  StatusLabel.Text = Str(Files.Count) + " file(s) received"
End Sub
```

**Check uploaded pictures before opening them.** A file from a visitor can be built wrong on purpose; `Filter`, the
file name and `MIMEType` come from the browser and prove nothing. Up to 27.2.0 a manipulated GIF or BMP can end
the program in `Picture.FromData`, with all sessions, and `Try … Catch` does not help. Use the Add
**tsbimagecheck**: its `TsbImageUploader` takes the place of the `WebFileUploader`, checks every file before it is
opened, hands over only pictures that passed and throws the others away. Without the Add, take PNG and JPEG only and
decide by the first bytes, before calling `Picture.FromData`:

```basic
Function MayBeOpened(data As String) As Boolean
  If LeftB(data, 4) = ChrB(&h89) + "PNG" Then Return True
  Return LeftB(data, 2) = ChrB(&hFF) + ChrB(&hD8)        // JPEG
End Function
```

---

## WebSessionContext

Code that runs outside a session event (a server `Timer`, a `Thread`, a socket event) has no
current session. Creating a `WebSessionContext` makes `Session` refer to a given session for as
long as the context object lives:

```basic
// App: push a message to every open session from a server-side Timer
Handles Sub NewsTimer.Action()
  For Each s As Session In OpenSessions      // your own list, filled in Session.Open
    Dim ctx As New WebSessionContext(s)
    s.CurrentPage.MsgBox("New data is available.")
  Next
End Sub
```

| Member | Description |
|--------|-------------|
| `Constructor(s As WebSession)` | Enters the session. |
| `Available As Boolean` | The session is still open. It can end between `App.SessionAtIndex` and here. |
| `Destructor` | Leaves it again (when the object is released). |
