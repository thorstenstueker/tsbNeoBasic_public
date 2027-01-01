# Networking

All network classes are **event driven**: operations start in the background, and the results
arrive as events on the main thread. In desktop and web programs the event loop runs by itself.
In console programs, call `App.DoEvents` in a loop while you wait (see the examples).

* [Sockets: common members](#sockets-common-members)
* [TCPSocket](#tcpsocket)
* [SSLSocket](#sslsocket)
* [ServerSocket](#serversocket)
* [UDPSocket and Datagram](#udpsocket-and-datagram)
* [IPCSocket](#ipcsocket)
* [URLConnection](#urlconnection)
* [HTTPSocket and HTTPSecureSocket](#httpsocket-and-httpsecuresocket)
* [Xojo.Net.HTTPSocket](#xojonethttpsocket)
* [InternetHeaders](#internetheaders)
* [E-mail: EmailMessage, EmailAttachment](#e-mail)
* [SMTPSocket and SMTPSecureSocket](#smtpsocket-and-smtpsecuresocket)
* [POP3Socket and POP3SecureSocket](#pop3socket-and-pop3securesocket)
* [EasyTCPSocket, EasyUDPSocket, AutoDiscovery](#easytcpsocket-easyudpsocket-autodiscovery)
* [NetworkInterface](#networkinterface)

---

## Sockets: common members

`TCPSocket`, `SSLSocket`, `UDPSocket`, `IPCSocket` and `ServerSocket` share these members.

| Member | Signature | Description |
|--------|-----------|-------------|
| Address | `Property Address As String` | Remote host name or IP address. |
| Port | `Property Port As Integer` | Remote port (or local port when listening). |
| LastErrorCode | `Property LastErrorCode As Integer` | Code of the last error. |
| IsConnected | `Computed IsConnected As Boolean` (read-only) | A connection is open. |
| BytesAvailable | `Computed BytesAvailable As Integer` (read-only) | Bytes received and not yet read. |
| BytesLeftToSend | `Function BytesLeftToSend() As Integer` | Bytes written and not yet handed to the operating system. `Write` returns at once; a background thread sends. |
| LocalAddress | `Computed LocalAddress As String` (read-only) | This computer's first non-loopback IPv4 address. |
| RemoteAddress | `Computed RemoteAddress As String` (read-only) | The peer's address. |
| Write | `Sub Write(data As String)` | Sends bytes. On a socket that is not connected the data is lost (no exception), as in API 1; check `IsConnected` first. Each `Write` is sent at once; write a request in one piece where you can, that saves packets. |
| Read | `Function Read(count As Integer, enc As TextEncoding = Nil) As String` | Takes the first `count` received bytes; the rest stays in the buffer for the next `Read`/`ReadAll`. |
| ReadAll | `Function ReadAll(enc As TextEncoding = Nil) As String` | Takes all received bytes. |
| Lookahead | `Function Lookahead(enc As TextEncoding = Nil) As String` | Received bytes without removing them. |
| Close, Disconnect | `Sub Close()` | Closes the connection. Data written before is still sent first. |
| Flush | `Sub Flush()` | Waits until everything written is handed to the operating system (at most 60 s, or until the connection is lost). |
| Poll | `Sub Poll()` | Delivers the socket events that are due now (`DataAvailable`, `SendComplete` …) without waiting for the event loop. When the peer has sent data and closed the connection, both are reported by the same `Poll`; the data can still be read afterwards (until `Connect` or `Close`). |

| Event | Description |
|-------|-------------|
| `Connected()` | The connection is established (or an incoming connection was accepted after `Listen`). |
| `DataAvailable()` / `DataReceived()` | New data arrived. Both are raised. |
| `Error(err As RuntimeException)` | A network error; `err.ErrorNumber` and `LastErrorCode` hold the code. Also raised (code 102, "lost connection") when the peer closes the connection. What it sent before stays readable. |
| `SendComplete(userAborted As Boolean)` | All written data has been sent; `userAborted` is `True` when `SendProgress` stopped the sending. |
| `SendProgress(bytesSent As Integer, bytesLeft As Integer) As Boolean` | A piece (up to 64 KiB) was sent: `bytesSent` since the last event, `bytesLeft` still queued. Return `True` to drop the rest. |

With the `enc` argument of `Read`, `ReadAll` and `Lookahead` the received bytes are taken as
text in that encoding (as `DefineEncoding`); without it they are returned as received.

---

## TCPSocket

A TCP connection, as client or for a single incoming connection.

| Method | Signature | Description |
|--------|-----------|-------------|
| Connect | `Sub Connect()` | Connects to `Address`:`Port`. |
| Connect | `Sub Connect(addr As String, p As Integer)` | Sets address and port and connects. |
| Listen | `Sub Listen()` | Waits for **one** incoming connection on `Port`; `Connected` fires when it arrives. For many clients use `ServerSocket`. |

### Example: a line-based client in a console program

```basic
Class TimeClient Inherits TCPSocket
  Property Reply As String
  Property Done As Boolean

  Handles Sub Connected()
    Write("TIME?" + EndOfLine.Unix)
  End Sub

  Handles Sub DataAvailable()
    Reply = Reply + ReadAll
    If Reply.IndexOf(EndOfLine.Unix) >= 0 Then Done = True
  End Sub

  Handles Sub Error(err As RuntimeException)
    Done = True
  End Sub
End Class

// in App.Run
Dim c As New TimeClient
c.Connect("192.168.1.20", 7000)
Dim started As Double = Microseconds
While Not c.Done And Microseconds - started < 5000000
  App.DoEvents(20)
Wend
Print "server says: " + c.Reply.Trim
c.Close
```

The examples in this reference use the tsbNeoBasic project format, where `Handles` in front
of a method marks it as the handler of an inherited event. In API 1 text projects the same
handlers are written in the event sections of the class item.

---

## SSLSocket

A TLS-encrypted `TCPSocket`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Secure | `Computed Secure As Boolean = True` | `False` makes the socket a plain TCP socket. Setting it to `True` on a connection made with `Secure = False` switches that connection to TLS (STARTTLS): the handshake runs in the background, data written meanwhile is sent encrypted after it, `SSLConnected` becomes `True` when it is done, a failure raises `Error` and closes the connection. |
| ConnectionType | `Property ConnectionType As Integer = 2` | Protocol: `SSLv23` (2, negotiate TLS 1.2 or 1.3), `TLSv12` (5) or `TLSv13` (6) exactly. `TLSv1` (3) and `TLSv11` (4) fail with a connection error (insecure, not supported); `SSLv2`/`SSLv3` are refused (`UnsupportedOperationException`). Also available as the enumeration `SSLConnectionTypes`. |
| AcceptUntrustedCertificates | `Property AcceptUntrustedCertificates As Boolean` | `True` disables certificate and host name verification (e.g. self-signed certificates in a local network). |
| CertificateFile | `Property CertificateFile As FolderItem` | Client: PEM file with trusted root certificates (instead of the system's); the server's own (self-signed) certificate also works. Server (`Listen`): PEM file with certificate and private key. |
| CertificatePassword | `Property CertificatePassword As String` | Password of an encrypted private key (PKCS#8, `ENCRYPTED PRIVATE KEY`). |
| ALPNProtocols | `Property ALPNProtocols As String` | Application protocols offered in the handshake (ALPN), comma-separated, e.g. `"postgresql"` or `"h2,http/1.1"`; `""` offers none. |
| SSLConnected, SSLConnecting | `Computed … As Boolean` (read-only) | `SSLConnected`: `True` only after a completed TLS handshake. `SSLConnecting`: the handshake of a switch to TLS is running. |
| Connect, Listen | as TCPSocket | |

By default the server certificate and host name are verified against the operating system's
root certificates.

Switching to TLS (STARTTLS, e.g. PostgreSQL's `SSLRequest`):

```vb
' in a subclass with Secure = False before Connect
Sub DataAvailable()
  If ReadAll = "S" Then   ' the server agreed
    Secure = True         ' handshake starts; SSLConnected is True afterwards
  End If
End Sub
```

---

## ServerSocket

Accepts many connections on one port and hands each to a `TCPSocket` (or subclass) that your
code supplies.

| Member | Signature | Description |
|--------|-----------|-------------|
| Port | `Property Port As Integer` | Port to listen on. |
| Address | `Property Address As String` | Local address to bind to ("" = all). |
| Listen | `Sub Listen()` | Starts accepting connections. |
| StopListening | `Sub StopListening()` | Stops. |
| IsListening | `Computed IsListening As Boolean` (read-only) | Listening state. |
| ActiveConnections | `Function ActiveConnections() As TCPSocket()` | The sockets that are still connected. |
| MinimumSocketsAvailable, MaximumSocketsConnected | `Property … As Integer` | Accepted for compatibility. |
| AddSocket | `Event AddSocket() As TCPSocket` | Return a new socket object for an incoming connection (if you return `Nil`, a plain `TCPSocket` is used). |
| Error | `Event Error(ErrorCode As Integer)` | Listening failed (e.g. port in use). |

```basic
Class EchoSession Inherits TCPSocket
  Handles Sub DataAvailable()
    Write(ReadAll)          // send everything back
  End Sub
End Class

Class EchoServer Inherits ServerSocket
  Handles Function AddSocket() As TCPSocket
    Return New EchoSession
  End Function
End Class

Dim server As New EchoServer
server.Port = 9100
server.Listen
```

---

## UDPSocket and Datagram

| Member | Signature | Description |
|--------|-----------|-------------|
| Port | `Property Port As Integer` | Local port. |
| Connect | `Sub Connect()` | Binds the socket to `Port` so it can receive. Other programs on the computer can bind the same port the same way (each receives the multicast and broadcast datagrams; a datagram sent to one address reaches only one of them). A port held by a program that does not share it gives `Error` (105); `Write` then sends nothing. |
| Write | `Sub Write(d As Datagram)` | Sends a datagram. |
| Write | `Sub Write(address As String, data As String)` | Sends to `address` at `Port`. |
| Write | `Sub Write(port As Integer, address As String, data As String)` | Sends to another port. |
| Read | `Function Read() As Datagram` | Next received datagram, `Nil` if none. |
| PacketsAvailable | `Function PacketsAvailable() As Integer` | Number of queued datagrams. |
| JoinMulticastGroup | `Function JoinMulticastGroup(group As String) As Boolean` | Joins a multicast group. |
| LeaveMulticastGroup | `Sub LeaveMulticastGroup(group As String)` | Leaves it (IPv4 and IPv6 groups). |
| BroadcastAddress | `Property BroadcastAddress As String = "255.255.255.255"` | Address for broadcasts. |
| RouterHops | `Property RouterHops As Integer = 32` | How many routers multicast datagrams may pass (time to live). |
| SendToSelf | `Property SendToSelf As Boolean` | `True`: multicast datagrams sent are also delivered on this computer, to this socket and to other programs on it. `False` (default): they only go out to the network. |

`DataAvailable` fires when datagrams arrive.

`Datagram` has the properties `Address`, `Port` and `Data`.

```basic
Dim u As New UDPSocket
u.Port = 5005
u.Connect
u.Write("192.168.1.255", "HELLO")      // broadcast in the local network
// later, e.g. in DataAvailable:
Dim d As Datagram = u.Read
If d <> Nil Then Print d.Address + ": " + d.Data
```

---

## IPCSocket

A connection between two processes on the same computer through a socket file (a Unix domain
socket). Available on Linux and macOS; on Windows `Connect`/`Listen` report an error.

| Member | Signature | Description |
|--------|-----------|-------------|
| Path | `Property Path As String` | The socket file. |
| Connect | `Sub Connect()` | Connects to a listening process. |
| Listen | `Sub Listen()` | Waits for one connection on `Path`. The socket file gets the rights 0600 (only the user). An existing socket that nobody listens on is replaced; another file at the path, or a socket in use, is not touched and `Error` is raised. |

Reading, writing and events are as for TCPSocket.

---

## URLConnection

The 2019r2 HTTP(S) client. It follows redirects, uses the system's proxy settings and verifies
certificates. A redirect from HTTPS to HTTP is not followed (the 3xx answer is delivered), and
`Authorization`, `Cookie` and `Proxy-Authorization` are not sent along when a redirect goes to
another host, port or scheme.

| Member | Signature | Description |
|--------|-----------|-------------|
| Send | `Sub Send(method As String, URL As String, timeout As Integer = 60)` | Starts an asynchronous request; the response arrives in `ContentReceived`. |
| Send | `Sub Send(method As String, URL As String, file As FolderItem, timeout As Integer = 60)` | Asynchronous download into a file (`FileReceived`). |
| SendSync | `Function SendSync(method As String, URL As String, timeout As Integer = 60) As String` | Synchronous request; returns the body, raises `RuntimeException` on network errors. |
| SendSync | `Sub SendSync(method As String, URL As String, file As FolderItem, timeout As Integer = 60)` | Synchronous download into a file. |
| SetRequestContent | `Sub SetRequestContent(content As String, mimeType As String)` | Body for POST/PUT. |
| RequestHeader | `RequestHeader(name As String)` get/assign `String` | Request header. |
| ClearRequestHeaders | `Sub ClearRequestHeaders()` | Removes all request headers. |
| ResponseHeader | `Function ResponseHeader(name As String) As String` | Header of the response. |
| ResponseHeaders | `Function ResponseHeaders() As Pair()` | All response headers (name : value). |
| HTTPStatusCode | `Computed HTTPStatusCode As Integer` (read-only) | Status of the last response. |
| AllowCertificateValidation | `Property AllowCertificateValidation As Boolean = True` | `False` accepts any certificate. |
| Disconnect | `Sub Disconnect()` | Cancels a running request. |

| Event | Description |
|-------|-------------|
| `HeadersReceived(URL As String, HTTPStatus As Integer)` | The response headers arrived. |
| `ReceivingProgressed(bytesReceived As Int64, totalBytes As Int64, newData As String)` | A chunk of the body arrived. |
| `ContentReceived(URL As String, HTTPStatus As Integer, content As String)` | The complete response body. |
| `FileReceived(URL As String, HTTPStatus As Integer, file As FolderItem)` | A download into a file is complete. |
| `SendingProgressed(bytesSent As Int64, bytesLeft As Int64)` | Request body sent. |
| `AuthenticationRequested(realm As String, ByRef name As String, ByRef password As String) As Boolean` | The server asks for HTTP authentication (Basic, Digest with MD5/SHA-256, or NTLM – NTLMv2, also when the server offers Negotiate besides NTLM; the name as `DOMAIN\user`, `user@domain` or `user`); fill in `name`/`password` and return `True` to retry. `realm` is empty for NTLM. The 401 answer is then not delivered; if the retry fails too, its 401 is. |
| `Error(e As RuntimeException)` | Network error. |

```basic
// synchronous: fine for console tools
Dim http As New URLConnection
http.RequestHeader("Accept") = "application/json"
Dim body As String = http.SendSync("GET", "https://api.example.org/v1/status", 15)
If http.HTTPStatusCode = 200 Then
  Dim info As New JSONItem(body)
  Print info.Value("state").StringValue
End If

// POST with a JSON body
Dim post As New URLConnection
post.SetRequestContent("{""name"":""sensor-3""}", "application/json")
Call post.SendSync("POST", "https://api.example.org/v1/devices")
```

For asynchronous use, subclass `URLConnection` (or add one to a window/page) and implement
`ContentReceived` and `Error`.

---

## HTTPSocket and HTTPSecureSocket

The classic HTTP/1.1 client. Calls **with** a `timeout` argument are synchronous and return
the result; calls without it are asynchronous and report through events. Redirects are not
followed automatically (check for status 301/302 and the `Location` header).
`HTTPSecureSocket` adds TLS. The server's certificate is always checked:

| Property | Description |
|--------|-------------|
| `Secure` (default `True`) | An address without `http://` or `https://` is fetched with `https://`; `False`: with `http://`. |
| `CertificateFile` | Certificates (PEM) trusted besides the system's, e.g. a server's own self-signed certificate. |
| `ConnectionType` | `SSLv23` (default) negotiates TLS 1.2 or 1.3; `TLSv12` only TLS 1.2. `TLSv1` and `TLSv11` are refused (insecure): the request ends with `Error`. |
| `CertificatePassword`, `CertificateRejectionFile` | Stored for compatibility. |

| Method | Description |
|--------|-------------|
| `Get(url)` / `Get(url, timeout) As String` | GET request. |
| `Get(url, file)` / `Get(url, file, timeout) As Boolean` | Download into a file. |
| `GetHeaders(url)` / `GetHeaders(url, timeout) As InternetHeaders` | HEAD request. |
| `Post(url)` / `Post(url, timeout) As String` | POST with the content set before. |
| `Post(url, file)` / `Post(url, file, timeout) As Boolean` | POST, response into a file. |
| `SendRequest(method, url[, file][, timeout])` | Any method. |
| `SetRequestHeader(name, value)`, `ClearRequestHeaders()` | Request headers. |
| `SetPostContent(content, contentType)`, `SetRequestContent(content, contentType)` | Request body. |
| `SetFormData(form As Dictionary)` | URL-encoded form body from a Dictionary. |
| `EncodeFormData(form As Dictionary) As String` | The encoded form text. |
| `HTTPStatusCode() As Integer`, `ErrorCode() As Integer` | Result of the last request. |
| `PageHeaders() As InternetHeaders` | Headers of the last response. |
| `Close`, `Disconnect` | Cancels. |

Properties: `HTTPProxyAddress`, `HTTPProxyPort`, `Yield`, `RequestHeaders As InternetHeaders`.

| Event | Description |
|-------|-------------|
| `PageReceived(url, httpStatus, headers As InternetHeaders, content As String)` | Asynchronous request complete. |
| `DownloadComplete(url, httpStatus, headers, file As FolderItem)` | Download complete. |
| `HeadersReceived(headers As InternetHeaders, httpStatus As Integer)` | Headers arrived. |
| `ReceiveProgress(bytesReceived, totalBytes, newData As String)` | Progress. |
| `AuthenticationRequired(Realm, Headers, ByRef Name, ByRef Password) As Boolean` | Basic, Digest or NTLM authentication (as for `URLConnection`). |

```basic
Dim h As New HTTPSocket
Dim form As New Dictionary
form.Value("q") = "tide tables"
h.SetFormData(form)
Dim page As String = h.Post("http://intranet.local/search", 10)
Print Str(h.HTTPStatusCode)
```

---

## Xojo.Net.HTTPSocket

The namespaced HTTP socket. Write the class name with its namespace (`Xojo.Net.HTTPSocket`); it
is distinct from the classic `HTTPSocket`. Content is passed as `MemoryBlock`.

| Member | Description |
|--------|-------------|
| `Send(method, URL)`, `Send(method, URL, file)` | Asynchronous request / download. |
| `SetRequestContent(content As MemoryBlock, mimeType As String)` | Request body. |
| `RequestHeader(name)` get/assign, `ResponseHeader(name)`, `ClearRequestHeaders` | Headers. |
| `ValidateCertificates As Boolean = True` | Certificate verification. |
| `Disconnect` | Cancels. |
| Events | `PageReceived(URL, HTTPStatus, Content As MemoryBlock)`, `FileReceived`, `HeadersReceived`, `ReceiveProgress`, `SendProgress`, `AuthenticationRequired`, `Error(err As RuntimeException)` |

---

## InternetHeaders

An ordered list of header lines.

| Method | Signature | Description |
|--------|-----------|-------------|
| AppendHeader, AddHeader | `Sub AddHeader(name As String, value As String)` | Adds a header (duplicates allowed). |
| SetHeader | `Sub SetHeader(name As String, value As String)` | Replaces all headers of that name. |
| Delete | `Sub Delete(name As String)` | Removes headers of that name. |
| Value | `Function Value(name As String) As String` / `Function Value(index As Integer) As String` | Value by name or position. |
| Name | `Function Name(index As Integer) As String` | Name at a position. |
| Count | `Function Count() As Integer` | Number of headers. |
| Source | `Function Source() As String` | All headers as text. |

---

## E-mail

### EmailMessage

| Member | Signature | Description |
|--------|-----------|-------------|
| FromAddress | `Property FromAddress As String` | Sender, e.g. `"Ann Doe <ann@example.org>"`. |
| ReplyToAddress | `Property ReplyToAddress As String` | Reply address. |
| Subject | `Property Subject As String` | Subject line. |
| BodyPlainText | `Property BodyPlainText As String` | Plain text part. |
| BodyHTML | `Property BodyHTML As String` | HTML part (the message becomes multipart/alternative). |
| BodyEnriched | `Property BodyEnriched As String` | Enriched text part (`text/enriched`, between the plain and the HTML part of multipart/alternative). |
| Headers | `Property Headers As InternetHeaders` | Additional header lines. |
| Attachments | `Property Attachments() As EmailAttachment` | Attached files. |
| AddRecipient, AddCCRecipient, AddBCCRecipient | `Sub AddRecipient(address As String)` | Adds a recipient. |
| RemoveAllRecipients | `Sub RemoveAllRecipients()` | Clears all recipients. |
| ToAddress, CCAddress, BCCAddress | `Computed … As String` (read-only) | Recipients as comma-separated text. |
| Source | `Computed Source As String` | The complete MIME message as sent (Bcc recipients are not in it). Assigning a received message parses it – this is how `POP3Socket` delivers messages: headers (folded lines joined, RFC 2047 encoded words such as `=?ISO-8859-1?Q?…?=` decoded) into `Headers`, `Subject`, `FromAddress`, `ReplyToAddress`, `ToAddress`, `CCAddress`; nested `multipart/…` parts; `base64` and `quoted-printable` decoded, text converted from its `charset`; the first `text/plain`, `text/html` and `text/enriched` parts into the bodies, every other part (and parts with a file name) into `Attachments` with `Name` (also RFC 2231 `filename*=`), `MIMEType`, `ContentEncoding` and `ContentID`. |

### EmailAttachment

| Member | Signature | Description |
|--------|-----------|-------------|
| Name | `Property Name As String` | File name shown to the recipient. |
| Data | `Property Data As String` | Content. |
| MIMEType | `Property MIMEType As String = "application/octet-stream"` | Content type. |
| ContentEncoding | `Property ContentEncoding As String = "base64"` | Transfer encoding when sending: `base64`, `quoted-printable` (for text) or `7bit`/`8bit`/`binary` (the data as it is). |
| ContentID | `Property ContentID As String` | For inline images referenced from HTML (`cid:`); such a part is sent `inline`, the others as `attachment`. |
| LoadFromFile | `Sub LoadFromFile(f As FolderItem)` | Reads `Data` and `Name` from a file. |
| SaveToFile | `Sub SaveToFile(f As FolderItem)` | Writes `Data` to a file. |

---

## SMTPSocket and SMTPSecureSocket

Sends e-mail. Add messages to `Messages`, then call `SendMail`; the conversation with the
server runs in the background.

| Member | Signature | Description |
|--------|-----------|-------------|
| Address, Port | inherited | Mail server (default port 25 if 0). |
| Username, Password | `Property … As String` | Credentials for SMTP authentication (if needed). |
| Messages | `Property Messages() As EmailMessage` | Messages to send. |
| SendMail | `Sub SendMail()` | Sends all queued messages. |

| Event | Description |
|-------|-------------|
| `ConnectionEstablished(greeting As String)` | Connected; the server's greeting. |
| `MessageSent(Email As EmailMessage)` | One message was accepted. |
| `ServerError(ErrorID As Integer, ErrorMessage As String, Email As EmailMessage)` | The server rejected something. |
| `MailSent()` | All messages are done. |

`SMTPSecureSocket` adds TLS:

| Member | Description |
|--------|-------------|
| `SMTPConnectionMode As Integer` | `ModeSTARTTLS` (0, upgrade a plain connection, usually port 587) or `ModeSSLTLS` (1, TLS from the start, usually port 465). |
| `Secure As Boolean = True` | `False` sends without TLS. |
| `ConnectionType`, `SSLConnectionType` | TLS version (`SSLv23` = 1.2 or 1.3, `TLSv12`, `TLSv13`). `TLSv1` and `TLSv11` are refused (insecure): `Error` (102) before anything is sent. |
| `AcceptUntrustedCertificates As Boolean` | Skip certificate verification. |

```basic
Dim m As New EmailMessage
m.FromAddress = "Backup Robot <robot@example.org>"
m.AddRecipient("admin@example.org")
m.Subject = "Nightly backup finished"
m.BodyPlainText = "All 3 volumes were copied without errors."
Dim log As New EmailAttachment
log.LoadFromFile(SpecialFolder.Temporary.Child("backup.log"))
log.MIMEType = "text/plain"
m.Attachments.Add(log)

Dim smtp As New SMTPSecureSocket
smtp.Address = "mail.example.org"
smtp.Port = 587
smtp.SMTPConnectionMode = SMTPSecureSocket.ModeSTARTTLS
smtp.Username = "robot@example.org"
smtp.Password = mailPassword
smtp.Messages.Add(m)
smtp.SendMail
// keep the event loop running until MailSent or ServerError has fired
```

---

## POP3Socket and POP3SecureSocket

Retrieves e-mail. `POP3Socket` connects without encryption (default port 110);
`POP3SecureSocket` connects with TLS (default port 995) and adds `SSLConnectionType` (the same
as `ConnectionType`, see SSLSocket). Set
`Address`, `Username` and `Password` (and `Port` if it differs) before `Connect`.

| Method | Description |
|--------|-------------|
| `Connect()` | Connects and logs in with `Username`/`Password`. |
| `CountMessages()` | Asks for the number of messages (`MessageCount`). |
| `RetrieveMessage(id As Integer)` | Downloads a message (`MessageReceived`). |
| `RetrieveLines(id As Integer, lines As Integer)` | Headers plus the first lines (`TopLinesRetrieved`). |
| `DeleteMessage(id As Integer)` | Marks a message for deletion (`MessageDeleted`). |
| `Logout()`, `DisconnectFromServer()` | Ends the session. |

| Event | Description |
|-------|-------------|
| `ConnectionEstablished(greeting As String)` | Connected. |
| `LoginSuccessful()` | Logged in. |
| `MessageCount(count As Integer)` | Number of messages. |
| `MessageReceived(id As Integer, email As EmailMessage)` | A message, parsed into an EmailMessage. |
| `TopLinesRetrieved(id As Integer, email As EmailMessage)` | Partial message. |
| `MessageSizeRetrieved(id As Integer, size As Integer)` | Size of a message. |
| `MessageDeleted(id As Integer)` | Deletion confirmed. |
| `ServerError(errorID As Integer, errorMessage As String, messageID As Integer)` | Error reply. |
| `Disconnected()` | Session ended. |

---

## EasyTCPSocket, EasyUDPSocket, AutoDiscovery

Message-based communication between programs. Every message consists of a 32-bit **command**
number and a data string. Over TCP a message is framed as a 4-byte big-endian length
(command + data), the 4-byte big-endian command and the data; a UDP datagram carries the
4-byte command followed by the data.

### EasyTCPSocket

| Member | Description |
|--------|-------------|
| `SendMessage(command As Int32, data As String)` | Sends a message. |
| `ReceivedMessage(command As Int32, data As String)` (event) | A complete message arrived. |

### EasyUDPSocket

| Member | Description |
|--------|-------------|
| `Register(group As String)` / `Unregister(group As String)` | Joins/leaves a multicast group (an address such as "235.1.1.7"). Call `Connect` first so the socket is bound to `Port`. |
| `SendMessageToGroup(command As Integer, data As String)` | Sends to the most recently registered group (at `Port`). |
| `SendMessageToIndividual(ip As String, command As Integer, data As String)` | Sends to one computer. |
| `ReceivedMessage(fromIP As String, command As Int32, data As String)` (event) | A message arrived. |

### AutoDiscovery

Finds other instances of a program in the local network.

| Member | Description |
|--------|-------------|
| `Bind(groupID As Integer)` | Binds the socket (if `Port` is 0, port 8000 + groupID mod 1000 is used), joins the multicast group that belongs to `groupID` and announces this computer. |
| `UpdateMemberList()` | Asks all members to announce themselves again. |
| `GetMemberList() As String()` | IP addresses of the known members. |
| `SendMessageToAll(command As Integer, data As String)` | Sends to all members. |
| `Close()` | Leaves the group. |
| `MemberJoined(ip As String)`, `MemberLeft(ip As String)` (events) | Membership changes. |

The commands `kJoin` (`&hFFFF0001`) and `kLeave` (`&hFFFF0002`) are reserved. Members are known
by their IP address, so several instances on one computer count as one member. For instances on
the same computer to hear each other, set `SendToSelf = True` before `Bind`.

```basic
Class Peers Inherits AutoDiscovery
  Handles Sub MemberJoined(ip As String)
    Print "found " + ip
  End Sub
  Handles Sub ReceivedMessage(fromIP As String, command As Int32, data As String)
    If command = 1 Then Print fromIP + " says " + data
  End Sub
End Class

Dim p As New Peers
p.Port = 47123
p.Bind(17)
p.SendMessageToAll(1, "ready")
```

---

## NetworkInterface

`System.NetworkInterfaceCount` and `System.GetNetworkInterface(index)` (or
`System.NetworkInterface(index)`) describe the network adapters of the computer.

| Property | Type | Description |
|----------|------|-------------|
| Name | `String` | Adapter name. |
| IPAddress | `String` | IPv4 address. |
| SubnetMask | `String` | Subnet mask. |
| MACAddress | `String` | Hardware address. |

`Name` is the system's name of the interface: `eth0`, `wlan0` on Linux, `en0` on macOS, the
name the system settings show on Windows (`Ethernet`, `WLAN`). Android does not tell apps the hardware
address; it is `00:00:00:00:00:00` there. An interface without IPv4 address
has an empty `IPAddress` and `SubnetMask`; one without hardware address (the loopback) has
`00:00:00:00:00:00`.

```basic
For i As Integer = 0 To System.NetworkInterfaceCount - 1
  Dim n As NetworkInterface = System.GetNetworkInterface(i)
  Print n.Name + "  " + n.IPAddress
Next
```
