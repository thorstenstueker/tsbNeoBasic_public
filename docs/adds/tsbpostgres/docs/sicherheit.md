# Sicherheit

## Kurzfassung

- Ab 1.1.0 (mit tsbNeoBasic 27.0.0) verschlüsselt der Connector mit **TLS**, wenn `SSLMode` es
  verlangt. Ohne TLS (`SSLDisable`, Standard) sieht jeder, der den Netzverkehr mitlesen kann,
  Abfragen und Daten.
- Mit **SCRAM-SHA-256** geht das Passwort nie über das Netz, und der Connector prüft, dass die
  Gegenstelle das Passwort kennt.
- Außerhalb des eigenen Rechners `SSLMode = SSLVerifyFull` mit `SSLAuthority` benutzen (siehe
  [TLS](#tls)).
- Werte immer als Parameter `$n` übergeben. Der Connector ist speichersicher (tsbNeoBasic hat
  geprüfte Grenzen), und Antworten des Servers werden vor dem Lesen auf ihre Länge geprüft.

## TLS

PostgreSQL verschlüsselt mit TLS so: Der Client schickt unverschlüsselt eine `SSLRequest`, der
Server antwortet mit `S`, dann beginnt auf **derselben** Verbindung der TLS-Handshake. Ab 1.1.0
macht der Connector genau das, über `SSLSocket` von tsbNeoBasic 27.0.0 (Umschalten mit
`Secure = True`, ALPN „postgresql“). Bis 1.0.x gab es kein TLS, weil `SSLSocket` von 0.43.0 eine
Verbindung nicht umschalten konnte und dabei trotzdem `SSLConnected = True` meldete (ROADMAP B1/B2,
in tsbNeoBasic 27.0.0 als A-189 behoben).

| `SSLMode` | Verhalten |
|---|---|
| `SSLDisable`, `SSLAllow` | ohne TLS |
| `SSLPrefer` | TLS, wenn der Server es anbietet (Zertifikat **nicht** geprüft), sonst ohne |
| `SSLRequire` | TLS oder keine Verbindung; das Zertifikat wird nur mit `SSLAuthority` geprüft |
| `SSLVerifyCA`, `SSLVerifyFull` | TLS; Zertifikat gegen `SSLAuthority` (oder die Stammzertifikate des Systems) geprüft, **beide** prüfen auch den Hostnamen |

- `SSLVerifyCA` prüft strenger als bei libpq (dort ohne Hostnamen): `Host` muss im Zertifikat stehen
  (`subjectAltName`). Wer über die IP-Adresse verbindet, braucht sie im Zertifikat.
- Nur TLS 1.2 und 1.3. Kein Client-Zertifikat (`SSLCertificate`, `SSLKey` → `Connect` scheitert
  mit Meldung), keine Sperrlisten, `SSLAuthorityDirectory`/`SSLCipher` ohne Wirkung.
- Schickt der Server nach dem `S` vor dem Handshake schon Daten, bricht der Connector ab
  (Schutz wie libpq gegen CVE-2021-23222).
- Direktes TLS ohne `SSLRequest` (PostgreSQL 17, `sslnegotiation=direct`) wird nicht benutzt.

### Empfehlungen

| Lage | Empfehlung |
|---|---|
| Server auf demselben Rechner | unbedenklich, auch ohne TLS (Verbindung über `127.0.0.1`) |
| Firmennetz | `SSLVerifyFull` mit `SSLAuthority` (eigene CA) und `scram-sha-256`; am Server `hostssl` |
| fremdes Netz, WLAN, Internet | nur `SSLVerifyFull`; `SSLRequire` ohne `SSLAuthority` schützt nicht vor einem falschen Server |
| Gesundheits- oder Personendaten | `SSLVerifyFull` mit eigener CA, am Server nur `hostssl` |

## Anmeldearten

| Methode in `pg_hba.conf` | Was über das Netz geht | Bewertung |
|---|---|---|
| `scram-sha-256` | Zufallswerte und Beweise, nicht das Passwort; der Server beweist ebenfalls, dass er das Passwort kennt | **empfohlen** |
| `md5` | `md5(md5(passwort + benutzer) + salz)`. Wer das mitliest und den gespeicherten Hash erbeuten kann, kann sich anmelden. Von PostgreSQL als veraltet markiert | nur übergangsweise |
| `password`, `ldap`, `radius`, `pam` | **das Passwort im Klartext** | ohne TLS nicht verwenden |
| `trust` | nichts; jeder, der die Verbindung aufbauen darf, ist angemeldet | nur für Rechner, denen man ganz vertraut |
| `gss`, `sspi`, `cert`, `SCRAM-SHA-256-PLUS` | – | nicht unterstützt, `Connect` meldet es |

Der Connector nimmt die Methode, die der Server verlangt. Er kann nicht erzwingen, dass der Server
SCRAM benutzt (libpq kann das mit `require_auth`). Ein falscher Server, der sich als der echte
ausgibt, könnte daher `password` verlangen und das Passwort erhalten. Abhilfe ist TLS mit Prüfung
des Zertifikats (`SSLVerifyFull`).

### SCRAM im Einzelnen

Umsetzung nach RFC 5802 und RFC 7677 in `TsbPgScram.tsbnb`:

1. Der Client schickt 18 Zufallsbytes (`Crypto.GenerateRandomBytes`) als Nonce.
2. Der Server antwortet mit seiner Nonce (muss mit der des Clients beginnen, wird geprüft), dem Salz
   und der Zahl der Runden.
3. Der Client leitet mit PBKDF2-HMAC-SHA256 den Schlüssel ab und schickt den Beweis
   `ClientKey XOR HMAC(StoredKey, AuthMessage)`.
4. Der Server antwortet mit seiner Signatur. Der Connector prüft sie **byte-genau**. Stimmt sie
   nicht oder fehlt sie (Server meldet sofort „OK“), bricht er ab: Die Gegenstelle kennt das
   Passwort nicht.

Ohne Channel Binding (`n,,`, auch mit TLS: `SCRAM-SHA-256-PLUS` wird nicht unterstützt). Kein SASLprep: Das Passwort geht als UTF-8 in
die Ableitung. Passwörter mit Zeichen, die die Unicode-Normalisierung NFKC ändert (geschütztes
Leerzeichen, Ligaturen, Vollbreiten-Zeichen), scheitern; Umlaute, ß, € und alle ASCII-Zeichen gehen.

Die Zahl der Runden bestimmt der Server und wird nicht begrenzt (wie bei libpq). Ein bösartiger
Server kann den Client damit lange rechnen lassen (ROADMAP Punkt 5).

## Passwörter im Programm

- Nicht als Text in den Code schreiben. Der Compiler warnt („looks like a secret“), weil Texte mit
  `strings` aus dem Programm lesbar sind.
- Aus einer Eingabe, einer geschützten Einstellungsdatei, einer Umgebungsvariablen oder dem
  Schlüsselbund des Systems holen.
- Für Programme eine eigene Rolle mit den nötigen Rechten anlegen, nicht `postgres`.

## SQL-Injection

- Werte **immer** als Parameter: `db.SelectSQL("… WHERE name = $1", eingabe)`. Der Wert geht
  getrennt vom SQL-Text zum Server und kann ihn nicht verändern.
- Namen (Tabellen, Spalten), die zur Laufzeit feststehen: `TsbPgSupport.QuoteIdent(name)`.
- `AddRow`, `Listen`, `Notify`: Namen, die keine einfachen Namen sind, werden gequotet; ein schon
  gequoteter Name wird nur übernommen, wenn darin alle inneren Anführungszeichen verdoppelt sind. So
  kann ein Name aus einer Eingabe kein SQL einschleusen.
- `ExecuteSQL` ohne Parameter führt **mehrere** Anweisungen aus. Nie Eingaben in diesen Text
  einsetzen.

## Robustheit gegen eine fremde Gegenstelle

- Jede Nachricht des Servers wird auf ihre Länge geprüft (4 Bytes bis 1 GiB); jeder Zugriff auf die
  Bytes ist durch tsbNeoBasic grenzgeprüft. Eine kaputte oder bösartige Antwort führt zu
  „protocol error“ und zum Schließen der Verbindung, nicht zu einem Absturz oder Speicherfehler.
- Unbekannte Nachrichtentypen beenden die Verbindung.
- Grenzen: Eine Gegenstelle kann sehr große Ergebnisse schicken (alles wird im Speicher gesammelt)
  oder sehr langsam antworten (kein Zeitlimit für Abfragen).

## Bewertung

Nach ROADMAP (Wahrscheinlichkeit × Auswirkung): Punkt 1 (fehlendes TLS) ist mit 1.1.0 erledigt;
verbleibend: Verbindung ohne TLS, wenn `SSLMode` nicht gesetzt ist (Standard `SSLDisable` wie die
frühere eingebaute Klasse), niedrig × hoch; alle übrigen Grenzen niedrig.
