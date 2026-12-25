# Sicherheit und Verschlüsselung

## Kurz

- Außerhalb des eigenen Rechners: `SSLMode = SSLVerifyFull`, bei eigener CA mit `SSLAuthority`.
- Das geht nur mit Servern, die **TDS 8.0** können (SQL Server 2025, SQL Server 2022 unter
  Windows, Azure SQL), mit einem Zertifikat, das **nicht selbst signiert** ist.
- Ältere Server nur in einem vertrauenswürdigen Netz (siehe unten).
- Passwörter nicht als Text ins Programm schreiben (tsbNeoBasic warnt beim Bauen).

## Warum nur TDS 8.0

SQL Server verschlüsselt auf zwei Arten:

| Art | Ablauf | Server | Connector |
|---|---|---|---|
| TDS 7.x („Encrypt=yes“, auch „nur Anmeldung“) | erst unverschlüsselt PRELOGIN, dann läuft der TLS-Handshake **in TDS-Paketen verpackt** | alle | **nicht möglich** |
| TDS 8.0 („Encrypt=strict“) | TLS ab dem ersten Byte (ALPN `tds/8.0`), danach TDS wie gewohnt | 2025, 2022 (Windows), Azure SQL | **ja** |

Für die erste Art müsste das Programm die Handshake-Bytes von TLS selbst in TDS-Pakete
verpacken. `SSLSocket` von tsbNeoBasic führt den Handshake aber selbst auf der Verbindung aus
und lässt das nicht zu. Ein Umweg über eine lokale Weiterleitung wurde verworfen: `TCPSocket.Listen`
öffnet den Port auf allen Netzwerkschnittstellen, und das Zertifikat ließe sich nicht gegen den
Servernamen prüfen. Ein Vorschlag für tsbNeoBasic steht in der ROADMAP (V1).

## SSLMode

| Wert | Ohne TDS 8.0 am Server | Mit TDS 8.0 |
|---|---|---|
| `SSLDisable` (0) | unverschlüsselt | unverschlüsselt |
| `SSLPrefer` (1, Standard) | unverschlüsselt (zweiter Verbindungsversuch) | TLS, Zertifikat **nicht** geprüft |
| `SSLAllow` (2) | unverschlüsselt | unverschlüsselt |
| `SSLRequire` (3) | keine Verbindung | TLS; Zertifikat nur mit `SSLAuthority` geprüft |
| `SSLVerifyCA` (4), `SSLVerifyFull` (5) | keine Verbindung | TLS; Zertifikat und Hostname geprüft |

`SSLPrefer` schützt nur gegen Mithören, nicht gegen einen Angreifer, der sich dazwischen setzt.
Dieser kann TLS unterdrücken: Dann verbindet sich `SSLPrefer` unverschlüsselt. Wer
Verschlüsselung braucht, setzt `SSLRequire` oder höher; dann scheitert `Connect` lieber, als
unverschlüsselt zu verbinden. `IsEncrypted` zeigt, was tatsächlich gilt.

Geprüft wird gegen `SSLAuthority` (PEM-Datei mit den Wurzelzertifikaten), ohne sie gegen die
Wurzelzertifikate des Systems. `SSLVerifyCA` prüft wie `SSLVerifyFull` auch den Hostnamen
(`Host` muss im Zertifikat stehen). Nur TLS 1.2 und 1.3.

## Ohne Verschlüsselung

Der Connector sagt dem Server in PRELOGIN „Verschlüsselung nicht unterstützt“. Ein Server mit
„Force Encryption = Yes“ lehnt ab: `Connect` meldet das klar. Sonst geht **alles unverschlüsselt**:
die Anmeldung (das Passwort ist nach TDS nur mit XOR verschleiert, also für jeden lesbar, der den
Verkehr sieht), alle Anweisungen und alle Ergebnisse. Vertretbar nur auf demselben Rechner, in
einem abgeschotteten Netz oder durch einen eigenen Tunnel (VPN, SSH).

## TDS 8.0 am Server einrichten

**SQL Server 2025 unter Linux (geprüft):**

```sh
sudo /opt/mssql/bin/mssql-conf set network.tlscert /etc/ssl/mssql/server.pem
sudo /opt/mssql/bin/mssql-conf set network.tlskey  /etc/ssl/mssql/server.key
sudo /opt/mssql/bin/mssql-conf set network.tlsprotocols 1.2
sudo systemctl restart mssql-server
```

Das Zertifikat muss von einer CA stammen (eigene CA reicht), den Namen enthalten, unter dem die
Programme den Server ansprechen (`subjectAltName`), `extendedKeyUsage = serverAuth` haben, und die
Datei gehört dem Benutzer `mssql`. Mit einem selbst signierten Zertifikat schließt der Server
TDS-8.0-Verbindungen (Fehler 17821 im Log). `tests/run-tests.sh` zeigt den ganzen Ablauf mit
openssl.

**SQL Server 2022 unter Windows:** Zertifikat im SQL Server Configuration Manager hinterlegen
(nicht geprüft, Angabe von Microsoft).

**SQL Server 2022 unter Linux/Docker:** nimmt TDS 8.0 nicht an (Fehler 17821 auch mit gültigem
Zertifikat; geprüft 2026-12-12 mit 16.0.4325, bekannt als
[mssql-docker #878](https://github.com/microsoft/mssql-docker/issues/878)). Nur unverschlüsselt.

## Weitere Hinweise

- Ein Login mit wenig Rechten verwenden, nicht `sa`.
- SQL mit Werten immer über `?` bauen, nie Texte zusammensetzen (SQL-Injection). `AddRow` und
  `SaveRow` setzen Namen in `[…]`.
- Bei Schwere ≥ 20 trennt der Server die Verbindung; das Programm muss neu verbinden.
