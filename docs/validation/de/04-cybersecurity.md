# 04 Cybersecurity

Analyse nach IEC 81001-5-1 und den Erwartungen der FDA an die Cybersecurity vor der
Marktzulassung (Bedrohungsmodell, Angriffsfläche, SBOM, Schwachstellenmanagement).
Betrachtet wird, was tsbNeoBasic in die erzeugten Programme einbringt (Runtime, Webserver,
Netzwerk, Krypto) und die Werkzeugkette selbst. Die Sicherheit des Medizinprodukts als Ganzes
bewertet der Hersteller.

## 1 Einsatzumgebungen

Die Bewertung der Risiken hängt stark von der Umgebung ab. Die Unterlagen unterscheiden:

| Umgebung | Beschreibung | Beispiel |
|---|---|---|
| **U1 – isoliert, ein Client** | Gerät in einem eigenen, nicht mit dem Internet verbundenen Netz; genau ein bekannter Client (z. B. ein iPad als Bedienoberfläche) | Gerät mit eigenem, geschlossenem WLAN und einem Tablet zur Bedienung |
| **U2 – Kliniknetz** | Gerät im Netz einer Einrichtung, mehrere Clients, andere Geräte und Benutzer im selben Netz | – |
| **U3 – öffentlich** | aus dem Internet erreichbar | nicht empfohlen ohne vorgeschalteten Reverse Proxy und zusätzliche Maßnahmen |

In U1 sind Angriffe über das Netz auf das Gerät und den einen Client beschränkt; Angreifer
brauchen Zugang zum isolierten Netz. Viele der verbleibenden Punkte (C-28, C-35) werden dort
gering. In U2 und U3 gelten die Empfehlungen in Abschnitt 8 vollständig.

## 2 Architektur und Vertrauensgrenzen

```text
 Browser/Client (iPad) ──HTTP/HTTPS──▶ Webserver (Runtime) ──▶ Ereignis-Handler (Anwendung)
                                                  │
 Andere Server ◀── Sockets, HTTP, SMTP, TLS ──┤ Runtime ──▶ Dateien
                                                  │
 Betriebssystem ◀── Shell, Declare, Umgebungsvariablen
```

Vertrauensgrenzen: (1) zwischen Client und Webserver – alles, was der Browser sendet, ist
nicht vertrauenswürdig; (2) zwischen dem Programm und fremden Servern; (3) zwischen dem
Programm und dem Betriebssystem bzw. lokalen Benutzern; (4) die Lieferkette des Werkzeugs.

## 3 Angriffsfläche

| Schnittstelle | Wo | Schutz in der Runtime | Offene Punkte |
|---|---|---|---|
| HTTP-Webserver (Web-Programme) | `--port`, Standard 8080, alle Adressen; `--bind` | Anfrage-Grenzen, Lese-Frist, Sitzungs-IDs mit 128 Zufallsbits, `HttpOnly`/`SameSite=Lax`-Cookie, Ressourcen je Sitzung, Security-Header, deaktivierte Controls serverseitig gesperrt, JSON-Ausgabe maskiert `<`, `Origin`-Prüfung der Ereignisse und optionale Hostnamen-Liste (`--allowedhosts`), Anwendungs-Cookies per `Set-Cookie` (`HttpOnly` möglich), HTMLViewer in einer Sandbox, Ports aus dem Projekt (A-43 bis A-45, A-59) | C-28, C-35 |
| HTTPS-Webserver | `--secureport`, Zertifikat `<programm>.crt` oder `--certificate` | rustls 0.23 (ring), TLS 1.2 + 1.3 nur mit AEAD-Suites mit Forward Secrecy, `--tls13only`; Cookie zusätzlich `Secure`; HSTS | privater Schlüssel unverschlüsselt in der Datei |
| Ausgehende Verbindungen | `TCPSocket`, `SSLSocket`, `URLConnection`, `HTTPSocket`, SMTP, POP3, UDP | TLS ≥ 1.2, Zertifikats- und Hostnamenprüfung standardmäßig an; keine Weiterleitung von HTTPS auf HTTP, Zugangsdaten nicht an andere Hosts (A-47) | C-29 |
| Lauschende Sockets | `TCPSocket.Listen`, `ServerSocket`, UDP | binden an alle Adressen, sofern nicht anders angegeben | Firewall |
| Lokale Prozess-Schnittstellen | `Shell`, `Declare`, `IPCSocket`, D-Bus-Tray (Linux) | – `Declare` mit der sicheren DLL-Suchreihenfolge unter Windows (A-48); `IPCSocket` mit Rechten 0600 (A-52) | C-31, C-32; Shell-Befehle werden ungefiltert an die Shell übergeben |
| Dateien und Datenbanken | Dateien; Datenbanken nur über einen in das Programm aufgenommenen Treiber (C-41) | die des Treibers (tsbDBsqlite: Verschlüsselung; tsbPostgres: noch kein TLS) | im Projekt des Treibers bewertet |
| Mobile Apps | Android-Berechtigungen aus dem Quelltext, iOS-Bundle | Berechtigungen nur bei Bedarf; Klartextverkehr unter Android nach der Vorgabe von Android 9+ aus (nicht auf einem Gerät geprüft) | eigene Schlüssel mit `build --sign-key` (A-49); ohne sie die Debug-Signatur |
| Umgebungsvariablen | Abschnitt 7 | – | Wer die Umgebung setzt, kann Zertifikat, Trust-Store, Proxy und Webserver-Verhalten ändern |
| Werkzeug | IDE, Compiler, zig | die IDE führt beim Öffnen eines Projekts nichts aus und nutzt kein Netz; Bauen nur auf Anweisung | Lieferkette (Abschnitt 6) |

## 4 Bedrohungsmodell (STRIDE)

| # | Bedrohung | Kategorie | Maßnahme in tsbNeoBasic | Status | Rest / Maßnahme des Herstellers |
|---|---|---|---|---|---|
| T1 | Fremder Client übernimmt eine Sitzung durch Erraten der ID | Spoofing | 128-Bit-Zufalls-IDs, `HttpOnly` | behoben (A-07) | HTTPS gegen Mitlesen im Netz |
| T2 | Client liest Bilder/Dateien einer anderen Sitzung | Information Disclosure | Ressourcen an die Sitzung gebunden, zufällige IDs | behoben (A-08) | – |
| T3 | Manipulierter Client löst gesperrte Aktionen aus (deaktivierte/versteckte Buttons) | Elevation of Privilege | serverseitig verworfen | behoben (A-10) | Berechtigungen zusätzlich in der Anwendung prüfen |
| T4 | Manipulierter Client setzt beliebige Werte in Controls (Textfelder, Listen) | Tampering | nur eigene, nutzbare Controls | Rest | **Eingaben in der Anwendung validieren** (Wertebereiche, Plausibilität) |
| T5 | Server durch langsame, übergroße oder viele Anfragen lahmlegen | Denial of Service | Lese-Frist, Größengrenzen, Vorgabe-Grenzen für Verbindungen (auch je Adresse) und Sitzungen, kein Thread für eine Verbindung über einer Grenze | behoben (A-06, C-15) | Grenzen anpassen (U2/U3); C-28 |
| T6 | Mitlesen oder Verändern im Netz | Information Disclosure, Tampering | HTTPS mit TLS 1.2/1.3, HSTS; HTTP abschaltbar (`--maxsockets=0`) | behoben (A-16) | nur HTTPS betreiben |
| T7 | Fremde Webseite im selben Browser sendet Anfragen an das Gerät (CSRF, DNS-Rebinding) | Spoofing | `SameSite=Lax`, Sitzungs-Token in einer Kopfzeile (A-32), `Origin`-Prüfung, Hostnamen-Liste `--allowedhosts` (A-43) | behoben (A-43) | `--allowedhosts` setzen (U2/U3) |
| T8 | Skript-Einschleusung über angezeigte Daten | Tampering, Elevation | Controls setzen Text als Text; JSON maskiert; Content-Security-Policy (Skript-Teil standardmäßig gemeldet, mit `TSBNB_WEB_CSP=enforce` durchgesetzt) | HTMLViewer in einer Sandbox, `javascript:`-Adressen ignoriert (A-44); auf macOS darf eine Seite aus `LoadPage(html, file)` Dateien und andere Adressen laden (A-173, einzugrenzen: Roadmap) | Rest (C-35) | keine fremden Daten in ExecuteJavaScript, PrepareSession, Viewer-HTML |
| T9 | Response Splitting über Kopfzeilen der Anwendung | Tampering | Zeilenumbrüche entfernt | behoben (A-09) | – |
| T10 | Clickjacking (Seite in fremdem Frame) | Tampering | `X-Frame-Options: SAMEORIGIN`, `frame-ancestors 'self'`, `Cross-Origin-Opener-Policy` | behoben (A-09) | – |
| T19 | Request Smuggling über einen Proxy, der eine Anfrage anders liest | Tampering, Spoofing | strenges Lesen der Anfragen, `Transfer-Encoding` abgewiesen | behoben (A-182) | – |
| T11 | Gefälschter Server bei ausgehender TLS-Verbindung | Spoofing | Zertifikats- und Hostnamenprüfung standardmäßig an | gelöst | Prüfung nicht abschalten (C-29) |
| T12 | Vorhersagbare Schlüssel | Information Disclosure | `Crypto.GenerateRandomBytes` aus dem Zufallsgenerator des Betriebssystems (`getrandom`); Fehler werden gemeldet | behoben (A-05) | keine `Rnd`/`Random` für Geheimnisse (C-30) |
| T13 | Befehlseinschleusung über `Shell` | Elevation | – | in der Verantwortung der Anwendung | Argumente nicht aus Eingaben zusammensetzen oder streng prüfen |
| T14 | Untergeschobene Bibliothek bei `Declare` | Elevation | sichere DLL-Suchreihenfolge (A-48) | behoben (A-48) | vollständige Pfade, geschützte Verzeichnisse |
| T15 | Manipuliertes Werkzeug oder Paket | Tampering (Lieferkette) | SBOM, Schwachstellenprüfung, `SHA256SUMS` | Rest (C-37) | Prüfsummen bei Installation prüfen ([08](08-anwendervalidierung.md)) |
| T16 | Verwundbare Drittbibliothek | alle | Schwachstellenprüfung je Version | keine bekannten Schwachstellen ([06](06-schwachstellenpruefung.md)) | Überwachung, Updates |
| T17 | Speicherfehler als Einfallstor | Elevation | Laufzeitprüfungen, behobene Befunde ([03](03-speichersicherheit.md)) | Rest | Codierregeln in 03 |
| T18 | Daten an Dritte (Karten-Control) | Information Disclosure | eigene Karten- und Adress-Server, Adresssuche abschaltbar (A-46) | behoben (A-46) | eigene Server oder `AddressLookup = False` bei Patientendaten |
| T20 | Fremdes Telefon in Funkreichweite steuert ein ESP32-Gerät oder liest mit (`EmbeddedBLE`) | Spoofing, Tampering, Information Disclosure | Kopplung mit LE Secure Connections, Kopplungsfenster, ein gekoppeltes Telefon, Daten nur verschlüsselt (A-198) | Rest: Voreinstellung ungesichert; Kopplung auf Hardware noch zu prüfen | **`Security` setzen**, `SecurityPasskeyDisplay` oder `SecurityNumericComparison` bevorzugen, `AllowPairing` nur nach einer Handlung am Gerät |

## 5 Kryptografie

| Funktion | Umsetzung | Hinweis |
|---|---|---|
| TLS (Server, Client) | rustls 0.23 mit ring (Rust; ring enthält C/Assembler aus BoringSSL) | Server: TLS 1.2/1.3, AEAD-Suites mit Forward Secrecy; Client: TLS 1.2/1.3 mit Prüfung (C-18) |
| Hashes, HMAC | MD5, SHA-1, SHA-256/384/512 über RustCrypto (`md-5`, `sha1`, `sha2`, `hmac`) | MD5/SHA-1 nicht für Sicherheitszwecke |
| PBKDF2 | RustCrypto `pbkdf2` | Iterationen frei wählbar (mind. 1): ausreichend hoch wählen |
| Zufall für Sicherheit | `Crypto.GenerateRandomBytes` (Betriebssystem über `getrandom`) | Fehler → Exception |
| RSA | RustCrypto `rsa` 0.10 (Rechnung mit konstanter Laufzeit, Entschlüsselung und Signatur mit Blinding), OAEP (SHA-1) zum Verschlüsseln, PKCS#1 v1.5 mit SHA-256 zum Signieren | Schlüssel ≥ 2048 Bit verwenden |
| Symmetrische Verschlüsselung | AES-256-GCM über RustCrypto `aes-gcm` (`Crypto.AESGCMEncrypt`/`AESGCMDecrypt`, neu in 27.1.0): Nonce von 12 Bytes je Aufruf aus dem Betriebssystem, Echtheit geprüft, bevor Daten zurückkommen | Schlüssel: genau 32 zufällige Bytes oder aus `PBKDF2`, außerhalb des Programms aufbewahren; höchstens 2³² Texte je Schlüssel |
| Bluetooth LE (ESP32, `EmbeddedBLE`) | LE Secure Connections (ECDH P-256, AES-CCM) des ESP-IDF (NimBLE), Legacy Pairing nicht eingebaut | Voreinstellung ungesichert: Verfahren wählen (T20) |
| Sitzungs-IDs, Ressourcen-IDs | 128 Bit aus dem Zufallsgenerator des Betriebssystems | – |
| Nicht kryptografisch | `Rnd`, `Random`, `Shuffle` | nicht für Geheimnisse |

## 6 Lieferkette

- **Komponenten:** vollständige [SBOM](../generated/sbom.md) (CycloneDX:
  [sbom.cdx.json](../generated/sbom.cdx.json)); die Runtime jedes Programms enthält davon die
  mit `runtime` markierten Pakete.
- **Schwachstellen:** Abgleich aller Pakete mit der RustSec-Datenbank je Version
  ([06](06-schwachstellenpruefung.md)).
- **Reproduzierbarkeit:** feste Versionen in `Cargo.lock`; Toolchain-Versionen in der
  [Konfigurationsidentifikation](../generated/facts.md).
- **Integrität der Pakete:** `SHA256SUMS` neben den Paketen. Signaturen: eigene Programme mit `build --sign-key` (A-49); die Pakete des Werkzeugs: C-37.
- **Werkzeug ohne Netz:** Compiler und IDE greifen nicht auf das Internet zu (außer „Im
  Browser öffnen“ und Links der Hilfe im Standard-Browser). Beim Bauen werden nur zig bzw. für
  Mobile die Werkzeuge des Android SDK oder von Xcode aufgerufen.
- **Umgebungsvariablen des Compilers:** `TSBNB_CC`, `TSBNB_LINKER` und `TSBNB_RT_DIR`
  ersetzen C-Compiler, Linker bzw. die Runtime. Auf Build-Rechnern für Produkte dürfen sie
  nicht gesetzt sein.

## 7 Sicherheitsrelevante Konfiguration der Programme

| Option / Variable | Wirkung | Empfehlung |
|---|---|---|
| `--port`, `TSBNB_WEB_PORT` | HTTP-Port (Standard 8080) | – |
| `--secureport` | zusätzlich HTTPS | in U2/U3 verwenden |
| `--maxsockets`, `--maxsecuresockets` | höchstens N Verbindungen je Port; 0 schaltet den Port ab | `--maxsockets=0` für reinen HTTPS-Betrieb |
| `--certificate`, `TSBNB_WEB_CERT` | Zertifikat und Schlüssel (PEM) | Datei nur für den Programmbenutzer lesbar |
| `--tls13only` | nur TLS 1.3 | wenn alle Clients es können |
| `--bind`, `TSBNB_WEB_BIND` | Lauschadresse (Standard alle) | in U1 die Adresse im Gerätenetz; HTTP mit Proxy auf `127.0.0.1` |
| `TSBNB_WEB_READ_TIMEOUT` | Frist für eine vollständige Anfrage (Standard 30 s) | nur für große Uploads erhöhen |
| `TSBNB_WEB_MAX_CONNECTIONS`, `TSBNB_WEB_MAX_PER_IP`, `TSBNB_WEB_MAX_SESSIONS` | Obergrenzen (Standard 512, 64 je Adresse, 4096; `0` keine) | in U1 z. B. wenige Sitzungen; in U2/U3 nach Last |
| `TSBNB_WEB_MAX_WAITING`, `TSBNB_WEB_MAX_WAITING_PER_IP` | offene Seiten, die auf Änderungen warten, gesamt und je Adresse (Standard 4096, 1024; `0` keine) | wie die Sitzungen |
| `TSBNB_WEB_CSP` | Skript-Teil der Content-Security-Policy: `report` (Standard), `enforce`, `off` | `enforce`, sobald das Programm ohne gemeldete Verstöße läuft |
| `TSBNB_WEB_SESSION_LIMIT` | Sitzungsende ohne Anfrage des Browsers (Standard 60 s) | – |
| `TSBNB_WEB_EXIT_AFTER` | beendet den Server nach N Anfragen (für Tests) | im Betrieb nicht setzen |
| `TSBNB_DEBUG` | nur Programme, die mit `--debugger` gebaut sind (F5 der IDE): Port und Schlüssel des Debuggers auf `127.0.0.1`; das Programm verbindet sich dorthin, öffnet selbst keinen Port und entfernt die Variable sofort. Wer sie setzt, steuert das Programm – wie jeder, der es startet | solche Builds nicht weitergeben; Release-Builds und gewöhnliche Debug-Builds enthalten keinen Debugger-Code |
| `TSBNB_PRINT_FILE` | Druck in eine PDF-Datei statt auf den Drucker (für Tests) | im Betrieb nicht setzen |
| `SSL_CERT_FILE`, `http_proxy`, `https_proxy`, `no_proxy` | Trust-Store und Proxy für ausgehende Verbindungen | in der Betriebsumgebung festlegen |
| `TSBNB_NO_GUI` | ohne Oberfläche | – |

Alle Variablen `TSBNB_…` werden auch als `TSBK_…` gelesen (ältere Namen).

## 8 Empfehlungen zur sicheren Inbetriebnahme

1. Nur HTTPS: `--secureport=… --maxsockets=0`, eigenes Zertifikat, privaten Schlüssel schützen.
2. `--bind` auf die Adresse des Gerätenetzes; Firewall: nur die nötigen Ports.
3. In U1: das Gerätenetz ohne Internet, nur der vorgesehene Client; den Client nicht zum
   Surfen auf anderen Seiten verwenden (A-43, C-35).
4. In U2/U3: `--allowedhosts` mit den Namen des Geräts (A-43); Reverse Proxy mit TLS;
   `TSBNB_WEB_MAX_SESSIONS`, `TSBNB_WEB_MAX_CONNECTIONS` und `TSBNB_WEB_MAX_PER_IP` anpassen;
   `TSBNB_WEB_CSP=enforce`, sobald das Programm ohne gemeldete Verstöße läuft.
5. Alle Eingaben aus dem Browser in der Anwendung validieren (T4), Berechtigungen in der
   Anwendung prüfen.
6. Keine fremden Daten in `HTMLViewer`, `ExecuteJavaScript`, Link-Adressen und
   `PrepareSession` (C-35). Hinweis: auf macOS können die Skripte einer mit
   `LoadPage(html, file)` gezeigten Seite derzeit jede Datei des Benutzers und andere Adressen
   lesen (A-173); das einzugrenzen ist ein offener Punkt der Roadmap.
7. Ausgehende Verbindungen nur mit Zertifikatsprüfung und TLS ≥ 1.2.
8. `Shell` und `Declare` nur mit festen, geprüften Argumenten und vollständigen Pfaden.
9. Pakete vor der Installation mit `SHA256SUMS` prüfen; Builds nur auf kontrollierten Rechnern
   ohne die Compiler-Variablen aus Abschnitt 6.
10. Apps und Programme mit eigenem Schlüssel signieren (`build --sign-key`, A-49).

## 9 Offene Punkte

In den [Anomalien, Abschnitt B](02-anomalien.md#b-offene-anomalien-und-einschränkungen) sind keine
Sicherheitspunkte offen; die bisherigen wurden behoben (A-43 bis A-49, A-52) oder sind
festgelegtes Verhalten (C-28 bis C-37). Es bleiben: der Skript-Teil der Content-Security-Policy
wird nur auf Wunsch durchgesetzt und erlaubt `eval` (C-35, `ExecuteJavaScript` braucht es) und
unsignierte Pakete des Werkzeugs selbst (C-37).

## 10 Schwachstellenmanagement

- Vor jeder Version: Schwachstellenprüfung aller Abhängigkeiten
  (`tools/validation-facts.py`), Bewertung in [06](06-schwachstellenpruefung.md), Aktualisierung
  betroffener Pakete.
- Gemeldete Schwachstellen in tsbNeoBasic werden bewertet, behoben und in den
  [Anomalien](02-anomalien.md) mit der Version der Korrektur geführt.
- Hersteller von Medizinprodukten sollten die SBOM ihres Produkts (eigene Komponenten plus die
  `runtime`-Pakete dieser SBOM) in ihre eigene Überwachung aufnehmen.
- Die aus dieser Analyse folgenden Risiken werden je Produkt in [09](09-cra-risikomanagement.md) bewertet und regelmäßig neu geprüft (Cyber Resilience Act); Meldung von Schwachstellen: [`SECURITY.md`](../../../SECURITY.md).
