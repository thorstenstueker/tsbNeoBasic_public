# tsbGoogleAuth – Dokumentation

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; freigegeben 2026-12-14). Stand: 2026-12-13, geprüft mit tsbNeoBasic 27.0.0
(Linux x64, Windows x64 unter Wine).

tsbGoogleAuth ist der **zweite Faktor mit Einmal-Codes** für tsbNeoBasic-Programme: die Codes, die
Google Authenticator, Microsoft Authenticator, Aegis, FreeOTP, 1Password, Bitwarden und andere Apps
alle 30 Sekunden anzeigen (TOTP nach RFC 6238). Das Modul erzeugt die Geheimnisse, liefert den
Einrichtungs-Link (`otpauth://`) für die App und prüft Codes. Dabei setzt es durch, was eine Prüfung
sicher macht: Jeder Code gilt nur einmal, Durchprobieren wird gesperrt, die Eingabe wird streng
geprüft. Dazu kommen Wiederherstellungscodes und ein Tresor, der die Geheimnisse verschlüsselt in
der Datenbank hält.

Das Modul ist **reiner tsbNeoBasic-Code**: sechs Quelltext-Dateien, die in das Programm-Projekt
kopiert werden. Es gibt keine Bibliothek neben dem Programm, keinen Rust- oder C-Code und keinen
Netzverkehr (auch nicht zu Google). Was es tut, steht vollständig in den `.tsbnb`-Dateien und lässt
sich dort nachlesen und prüfen. Grundlage sind nur `Crypto.HMAC`, `Crypto.SHA256` und
`Crypto.GenerateRandomBytes` von tsbNeoBasic.

## Voraussetzungen

| Was | Voraussetzung |
|---|---|
| tsbNeoBasic | 27.0.0 oder neuer |
| Projektart | Konsole, Desktop, Web (geprüft mit `tsbneobasic check`) |
| Uhr | **richtig gestellte Systemuhr** (NTP), Abweichung höchstens ±30 s, siehe [sicherheit.md](sicherheit.md#uhr) |
| Speicher | eine Datenbank oder Datei, in der pro Benutzer drei Texte liegen (Geheimnis, Zustand, Wiederherstellungscodes) und die eine Zeile **sperren** kann (z. B. `SELECT … FOR UPDATE`) |
| Master-Schlüssel | 32 zufällige Bytes außerhalb der Datenbank (Umgebungsvariable, Konfiguration des Servers, Schlüsselbund) |
| App des Benutzers | jede TOTP-App; Einstellungen SHA1, 6 Ziffern, 30 s gehen mit allen |
| Bildanzeige | für den QR-Code ein `ImageViewer`/`WebImageViewer` (oder SVG, oder Text in der Konsole) |

## Die Dokumente

| Datei | Inhalt |
|---|---|
| [einbinden.md](einbinden.md) | Dateien ins Projekt nehmen, Datenbank-Tabelle, Master-Schlüssel, die vier Abläufe |
| [referenz.md](referenz.md) | Alle Klassen und Module mit allen Eigenschaften, Methoden und Konstanten |
| [beispiele.md](beispiele.md) | Einrichten, Anmelden, Wiederherstellung, Abschalten: Desktop, Web, Konsole |
| [sicherheit.md](sicherheit.md) | Bedrohungen, Schutzmaßnahmen, **bekannte CVEs und warum sie hier nicht wirken**, Pflichten des Programms im Betrieb |
| [architektur.md](architektur.md) | Wie das Modul innen arbeitet: HOTP/TOTP, Base32, Zustand, Sperre, Tresor |
| [test.md](test.md) | Das Testprogramm, der Gegencheck mit Python, der Prüfnachweis |
| [grenzen.md](grenzen.md) | Was das Modul nicht kann und nicht abnimmt |

`ROADMAP.md` im Projektordner ist das Arbeitsprotokoll mit Entscheidungen und der Bewertung aller
offenen Punkte. Die Nummern „Punkt N“ in diesen Dokumenten verweisen dorthin.

## In einer Minute

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"

' Einrichten: Geheimnis erzeugen, Link als QR-Code zeigen, ersten Code bestätigen lassen
Dim secret As String = auth.NewSecret
Dim uri As String = auth.ProvisioningURI("mueller@firma.de", secret)

' Anmelden: Zustand des Benutzers laden, prüfen, Zustand IMMER speichern
Dim st As TsbOtpState = TsbOtpState.Parse(gespeicherterZustand)
If auth.Verify(secret, eingegebenerCode, st) Then
  ' zweiter Faktor bestanden
Else
  ' st.LastResult sagt warum: falsch, schon benutzt, gesperrt …
End If
gespeicherterZustand = st.ToString
```

Ein vollständiges Beispiel mit Datenbank, Tresor, Sperre der Zeile und Wiederherstellungscodes steht
in [beispiele.md](beispiele.md) und als übersetzbare Datei in
`beispiel/TwoFactor.tsbnb.txt`.

## Was das Modul durchsetzt

- **Jeder Code nur einmal.** Nach einem angenommenen Code gelten dieser und alle älteren Codes als
  verbraucht, auch innerhalb des Zeitfensters (RFC 6238 Abschnitt 5.2).
- **Sperre und Blockade.** Nach 3 Fehlversuchen in Folge wird 30 s gesperrt, die Sperre verdoppelt
  sich bis 15 min. Nach 10 Fehlversuchen ist der Benutzer blockiert, bis ein Wiederherstellungscode
  oder ein Administrator ihn freigibt. Ein Angreifer mit dem Passwort hat damit höchstens 10 Versuche,
  Erfolgschance ≤ 3·10⁻⁵.
- **Strenge Eingabe.** Angenommen werden genau 6 (oder 8) ASCII-Ziffern, Leerzeichen dazwischen
  sind erlaubt. Alles andere (Tabulator, Zeilenende, andere Ziffern-Zeichen, Vorzeichen, zu lang)
  wird abgelehnt und zählt als Fehlversuch. Nichts wird umgedeutet.
- **Vergleich in konstanter Zeit**, jedes Zeitfenster wird ganz berechnet.
- **Geheimnisse:** 160 Bit aus dem Zufallsgenerator des Betriebssystems; zu kurze (unter 128 Bit)
  oder fehlerhafte Geheimnisse werden nie benutzt.
- **Fail-closed.** Falsche Einstellungen, ein beschädigter Zustand, ein manipuliertes
  verschlüsseltes Geheimnis und eine falsch gestellte Uhr führen zu Ablehnung oder Ausnahme, nie zu
  einem Standardwert und nie zu „angenommen“.
- **Wiederherstellungscodes** mit 80 Bit, gespeichert nur als gesalzener Hash, jeder nur einmal,
  unter derselben Sperre.
- **Tresor:** Geheimnisse verschlüsselt und an den Benutzer gebunden in der Datenbank.
- **QR-Code** für die Einrichtung, im Programm erzeugt (`TsbQRCode`, ISO/IEC 18004): als Bild, SVG
  oder Text für die Konsole. Der Link mit dem Geheimnis geht nie an einen fremden Dienst.

## Was das Programm tun muss

Das Modul kann nicht alles allein sichern. Die Pflichten des Programms (Zustand nach jeder Prüfung
speichern, Zeile sperren, 2FA nur mit Code abschalten, Uhr stellen …) stehen in
[sicherheit.md](sicherheit.md#pflichten-des-programms). Sie sind Teil des sicheren Betriebs.

## Prüfnachweis

| Test | Ergebnis |
|---|---|
| Testvektoren RFC 4226 (10), RFC 6238 (18: SHA1, SHA256, SHA512), RFC 4648 Base32 | alle gleich |
| Regeln des Moduls (Wiederverwendung, Fenster, Eingabe, Sperre, Blockade, Zustand, Einstellungen, URI, Wiederherstellungscodes, Tresor, QR-Code) | 362 Prüfungen, 0 Fehler |
| QR-Code: Kapazität gegen ISO/IEC 18004 Tabelle 7 (Versionen 1–5, 10, 40, alle Stufen) | 52 Grenzen gleich |
| QR-Code: unabhängiger Decoder (`tests/qr_reference.py`: Muster, Format-BCH, Versions-Golay, Blöcke nach Tabelle 9, Reed-Solomon-Syndrome, Text) | 130 Symbole, Versionen 1–40, L/M/Q/H, Masken 0–7, alle gelesen |
| Gegencheck mit unabhängiger Implementierung (Python `hmac`) | 3000 zufällige Codes (alle Algorithmen, 6/8 Ziffern, 30/60 s, Geheimnisse 16–64 Bytes) gleich |
| Übersetzen in Konsolen-, Desktop- und Webprojekt, Beispiel `TwoFactor` | ohne Fehler und ohne Warnung |
| Windows x64 unter Wine | 362 Prüfungen, 500 Codes gleich, QR-Code gelesen |

Nicht ausgeführt: macOS, ARM, echtes Windows. Der QR-Code wurde mit Google Authenticator gescannt, der Code der App stimmte;
weitere Apps stehen noch aus (ROADMAP Punkt 1). Einzelheiten: [test.md](test.md).
