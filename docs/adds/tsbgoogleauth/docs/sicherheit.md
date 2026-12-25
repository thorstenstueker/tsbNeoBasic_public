# Sicherheit

## Kurzfassung

- Ein TOTP-Code hat 6 Ziffern: eine Million Möglichkeiten. Sicher wird er erst durch die Regeln um
  ihn herum: **einmal benutzbar, wenige Versuche, strenge Eingabe, geschützte Geheimnisse.** Fast
  alle bekannten Schwachstellen von TOTP-Implementierungen sind Lücken in diesen Regeln, nicht im
  Verfahren selbst (siehe [Bekannte Schwachstellen](#bekannte-schwachstellen-cves)).
- Das Modul setzt die Regeln selbst durch und lässt sich nicht so einstellen, dass sie wegfallen:
  Es gibt keine Einstellung „ohne Sperre“, „Fenster 10“, „Code mehrfach“ oder „4 Ziffern“.
- Einige Regeln kann nur das Programm einhalten. Sie stehen unter
  [Pflichten des Programms](#pflichten-des-programms) und gehören zum sicheren Betrieb.

## Bedrohungen und Schutz

Angenommen wird ein Angreifer, der **das Passwort des Benutzers schon hat** (dafür ist der zweite
Faktor da) und beliebig viele Anfragen schicken kann.

| Bedrohung | CWE | Schutz im Modul |
|---|---|---|
| Durchprobieren der Codes | CWE-307 | Sperre ab 3 Fehlversuchen (30 s, verdoppelt bis 15 min), Blockade nach 10. Höchstens 10 Versuche, Erfolgschance ≤ 10 · 3 / 10⁶ = 3·10⁻⁵. Auch falsch geformte Eingaben und benutzte Codes zählen |
| Wiederverwendung eines mitgelesenen oder abgefangenen Codes | CWE-294 | `LastStep`: nach einem angenommenen Code gelten dieser und alle älteren als verbraucht, auch im Fenster ±1 |
| Zwei Anfragen mit demselben Code gleichzeitig | CWE-367 | Zustand liegt beim Programm; **das Programm sperrt die Zeile** (siehe [unten](#gleichzeitige-prüfungen)) |
| Timing-Angriff auf den Vergleich | CWE-208 | `ConstantTimeEquals`; alle Schritte des Fensters werden berechnet und verglichen, ohne vorzeitiges Ende |
| Umgehung durch leeren, fehlenden, `Nil`- oder Sonderwert | CWE-287, CWE-697 | leerer Code → `ResultBadFormat`; `state = Nil` → Ausnahme; ungültiges Geheimnis → `ResultBadSecret`; Ergebnis ist ein `Boolean`, das nur bei Erfolg `True` ist |
| Umgedeutete Eingabe (Leerraum, Unicode-Ziffern, Vorzeichen, sehr lang) | CWE-20, CWE-1289 | nur ASCII-Ziffern und Leerzeichen; Tabulator, Zeilenende, `١٢٣`, `１２３`, `+`, `-`, `0x` werden abgelehnt, nie umgewandelt; über 64 Bytes sofort abgelehnt |
| Zu großes Zeitfenster | CWE-1390 | `Window` höchstens 2, Standard 1 |
| Schwache oder vorhersagbare Geheimnisse | CWE-330, CWE-331 | 160 Bit aus `Crypto.GenerateRandomBytes` (Zufall des Betriebssystems; liefert er nichts, gibt es eine Ausnahme statt schwacher Bytes); Geheimnisse unter 128 Bit werden nie benutzt (RFC 4226 R6) |
| Geheimnisse im Klartext in der Datenbank, in Sicherungen, in API-Antworten | CWE-312, CWE-200 | `TsbSecretVault`: verschlüsselt und an den Benutzer gebunden; ein in eine andere Zeile kopiertes Geheimnis wird abgewiesen |
| Wiederherstellungscodes mehrfach, im Klartext, durchprobierbar | CWE-294, CWE-256, CWE-307 | 80 Bit, nur gesalzener SHA-256 gespeichert, Hash wird bei Benutzung entfernt, gleiche Sperre wie Codes |
| Eingeschleuste Teile im `otpauth`-Link (`&secret=`, `#`, `:`) | CWE-74 | alle Teile prozent-kodiert; `:` und Steuerzeichen in Issuer und Konto abgewiesen |
| Geheimnis geht beim Erzeugen des QR-Codes an Dritte (Online-QR-Dienst, fremdes Skript) | CWE-200 | `TsbQRCode` erzeugt den Code im Programm, ohne Netz |
| Falsch gestellte Uhr | CWE-1254 | Uhr vor 2020 → `ResultClockInvalid`; Sperren gelten weiter |
| Beschädigter oder manipulierter Zustand | CWE-20 | `TsbOtpState.Parse` nimmt nur genau die eigene Form an, sonst Ausnahme. Ein beschädigter Zustand gilt nie als neuer |
| Fehlbedienung der Einstellungen | CWE-1188 | ungültige Werte → Ausnahme, Einstellung unverändert |

## Bekannte Schwachstellen (CVEs)

Die folgenden Schwachstellen in anderen TOTP- und 2FA-Implementierungen sind veröffentlicht. Die
Einträge wurden am 2026-12-13 über die CVE-Services-API (die Daten von cve.org, Status PUBLISHED)
abgefragt; Nummern und Ursachen stammen aus den Einträgen. Für jede steht, warum sie mit
tsbGoogleAuth nicht wirkt und wer dafür sorgt: das Modul selbst (**M**) oder das Programm nach den
Pflichten unten (**P**).

### Wiederverwendung eines Codes

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2015-7225 | devise-two-factor < 2.0.0 | benutzter Code nicht „verbrannt“ | **M**: `LastStep` |
| CVE-2021-43177 | devise-two-factor < 4.0.2 | Behebung unvollständig: Code im nächsten Intervall erneut gültig | **M**: alle Schritte ≤ `LastStep` gelten als benutzt (Test „same code again (next step, still in window)“) |
| CVE-2022-25838 | Laravel Fortify < 1.11.1 | Code im Zeitfenster wiederverwendbar | **M** |
| CVE-2024-5658 | Craft CMS Two-Factor Authentication ≤ 3.3.3 | dto. | **M** |
| CVE-2025-6014 | HashiCorp Vault TOTP < 1.20.1 | dto. | **M** |
| CVE-2025-43798 | Liferay DXP | dto. | **M** |
| CVE-2026-33473 | Vikunja < 2.2.1 | dto. | **M** |
| CVE-2026-55370 | Logto < 1.41.0 | zustandslose Prüfung mit Fenster 1, Schritt nie gespeichert | **M**: Prüfung ohne Zustand gibt es nicht (`state` Pflicht) |
| CVE-2026-82470 | Rodauth < 2.47.0 | Zeit des letzten Codes nicht gespeichert | **M** |
| CVE-2026-57574 | Misskey < 2026.6.0 | benutzte Codes nicht ungültig | **M** |

### Durchprobieren

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2026-49870 | Snipe-IT < 8.6.1 | keine Begrenzung, Fenster 1 (3 Codes gültig) | **M**: Sperre und Blockade im Zustand |
| CVE-2025-47951 | Weblate < 5.12 | keine Begrenzung | **M** |
| CVE-2026-123002 | Gitea < 28.4.0 | unbegrenzte Versuche, auch über einen zweiten Weg (Header) | **M**, **P**: jeder Weg zur Prüfung muss über `Verify` mit demselben gespeicherten Zustand gehen |

### Vergleich, Umgehung, Eingabe

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2022-29185 | totp-rs < 1.1.0 | Vergleich nicht in konstanter Zeit | **M**: `ConstantTimeEquals` |
| CVE-2026-24038 | Horilla HRMS 1.4.0 | fehlendes Feld = abgelaufener Code (`None == None`) | **M**: leer → `ResultBadFormat`; kein Code wird mit einem gespeicherten Code verglichen, sondern immer neu berechnet |
| CVE-2025-55003 | OpenBao < 2.3.2 | Leerraum im Code normalisiert: Begrenzung umgangen, Wiederverwendung | **M**: nur Leerzeichen werden entfernt, und erst nach Sperr- und Blockadeprüfung; Sperre und `LastStep` hängen am Benutzer, nicht an der Schreibweise des Codes |
| CVE-2025-55000 | OpenBao < 2.3.2 | unerwartete Normalisierung, Code mehrfach | **M**: wie oben; Fix dort („genau N ASCII-Ziffern“) entspricht `NormalizeCode` |

### Geheimnisse

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2024-8796 | devise-two-factor < 6.0.0 | Geheimnis nur 120 Bit | **M**: 160 Bit, unter 128 Bit abgelehnt |
| CVE-2026-46473 | Authen::TOTP < 0.1.1 | Geheimnis mit vorhersagbarem `rand` | **M**: Zufall des Betriebssystems |
| CVE-2026-46474 | Trog::TOTP < 1.006 | dto. | **M** |
| CVE-2026-91982 | Vikunja < 2.6.0 | Geheimnis nach der Einrichtung weiter abrufbar | **P**: Geheimnis und Link nur während der Einrichtung zeigen; nie wieder ausliefern |
| CVE-2026-62988 | Froxlor < 2.3.8 | API gibt ganze Zeilen samt Geheimnis zurück | **M**: nur versiegelt gespeichert (ohne Master-Schlüssel wertlos); **P**: Spalten nie ausliefern |
| CVE-2026-45091 | sealed-env < 0.1.0-alpha.4 | Geheimnis in Logs | **M**: Meldungen und Ausnahmen des Moduls enthalten nie Geheimnis oder Code; **P**: nicht protokollieren |
| CVE-2026-4927 | Devolutions Server | Geheimnisse anderer Benutzer über die API | **P**; **M**: versiegelt, an die Benutzer-ID gebunden |

### Wiederherstellungscodes

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2025-67507 | Filament < 4.3.1 | Codes unbegrenzt wiederverwendbar | **M**: Hash wird bei Benutzung entfernt |
| CVE-2026-31875 | parse-server < 8.6.33 | Codes nicht verbraucht | **M** |
| CVE-2022-36071 | SFTPGo < 2.3.4 | Codes vor Aktivierung erzeugbar | **P**: Codes erst nach bestätigtem ersten Code erzeugen (so im Beispiel) |
| CVE-2026-71293 | Statamic CMS ≤ 6.23.0 | Codes im Klartext abrufbar | **M**: nur Hashes gespeichert |

### Gleichzeitige Anfragen

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2026-107276 | MISP < 2.5.48 | Lesen, Prüfen, Löschen nicht atomar | **P**: Zeile sperren (siehe unten) |
| CVE-2026-48505 | Filament < 4.11.5 / 5.6.5 | derselbe Wiederherstellungscode gleichzeitig zweimal | **P**: Zeile sperren |

### Abschalten ohne Code

| CVE | Produkt | Ursache | Hier |
|---|---|---|---|
| CVE-2025-8850 | LibreChat 0.7.9 | Abschalten ohne Code | **P**: `TurnOff` im Beispiel verlangt einen gültigen Code |
| CVE-2026-45749, CVE-2026-79763 | Termix | Abschalten und neue Codes mit Passwort allein | **P** |
| CVE-2021-39879 | GitLab < 14.1.7 | Abschalten mit fremder Sitzung | **P**: Code und Passwort neu verlangen |

Für zu große Zeitfenster als eigene Ursache und für Fehler im `otpauth`-Link wurde keine CVE
gefunden. Beides ist trotzdem abgedeckt (`Window` ≤ 2, Prozent-Kodierung).

**Grenze dieser Aussage:** Die Tabellen belegen, dass die *Ursachen* dieser Schwachstellen hier
durch Code und Test ausgeschlossen sind (Modul) oder durch eine benannte Pflicht des Programms
(Programm). Für künftige, heute unbekannte Schwachstellen kann es keine solche Aussage geben. Die
Liste bei jeder Version neu abgleichen (ROADMAP, Punkt 6).

## Pflichten des Programms

Diese Punkte kann das Modul nicht durchsetzen. Ohne sie ist der Betrieb nicht sicher.

1. **Zustand nach jeder Prüfung speichern**, auch nach einer abgelehnten. Wer nur bei Erfolg
   speichert, schaltet die Sperre ab.
2. **Zeile sperren**, von Laden bis Speichern (siehe unten).
3. **Jeder Weg zur Prüfung** (Anmeldemaske, API, Passwort-Zurücksetzen, Header, Re-Authentifizierung)
   geht über `Verify` bzw. `UseRecoveryCode` mit **demselben** gespeicherten Zustand.
4. **Erst nach dem Code angemeldet.** Nach dem Passwort nur eine kurzlebige Zwischenstufe, keine
   Sitzung mit Rechten; nach dem Code neue Sitzungs-ID.
5. **Abschalten, Neueinrichten, neue Wiederherstellungscodes** nur mit gültigem Code und erneut
   eingegebenem Passwort.
6. **Einrichtung erst aktiv nach dem ersten richtigen Code**, Wiederherstellungscodes erst danach.
7. **Geheimnis, Link und Wiederherstellungscodes** nur einmal zeigen, nie protokollieren, nie über
   eine API ausliefern, nie an einen fremden QR-Dienst schicken. Auf Webseiten nur über HTTPS.
8. **Master-Schlüssel** außerhalb der Datenbank und des Quelltexts; gesichert.
9. **Uhr** über NTP stellen.
10. **Meldungen an den Benutzer** unterscheiden nur „falsch“, „gesperrt (n s)“, „blockiert“ und
    „Störung“ (Beispiel `TwoFactor.Message`), nie „fast richtig“ oder den erwarteten Code.
11. **Web: zusätzlich eine Begrenzung pro IP-Adresse** gegen Angriffe auf viele Konten zugleich
    (das Modul begrenzt pro Benutzer).
12. **Ereignisse protokollieren** (ohne Code): Fehlversuche, Sperren, Blockaden, Einrichten,
    Abschalten, benutzte Wiederherstellungscodes. Den Benutzer bei Blockade und Abschalten
    benachrichtigen.

## Gleichzeitige Prüfungen

Laden, prüfen, speichern ist ein Lese-Änderungs-Schreib-Vorgang. Laufen zwei Anfragen mit demselben
Code gleichzeitig, laden beide den alten Zustand und beide nehmen den Code an. Abhilfe ist eine
Sperre der Zeile für die Dauer der Prüfung:

```sql
BEGIN;
SELECT secret, state FROM user_totp WHERE user_id = $1 FOR UPDATE;
-- Verify im Programm
UPDATE user_totp SET state = $1 WHERE user_id = $2;
COMMIT;
```

SQLite: `BEGIN IMMEDIATE` statt `BEGIN` (sperrt die ganze Datenbank für Schreiber). Ohne Datenbank
(Datei): Sperre über eine Sperrdatei oder `Semaphore` im Programm, wenn nur ein Prozess prüft.

Ein Objekt `TsbAuthenticator` darf dagegen ohne Sperre von allen Threads benutzt werden: Es ändert
sich bei einer Prüfung nicht.

## Uhr

TOTP vergleicht die Uhr des Servers mit der Uhr des Telefons. Mit `Window = 1` darf der Unterschied
bis knapp 30 s (je nach Moment bis 59 s) betragen. Der Server muss deshalb über NTP gestellt sein.

- Geht die Uhr des Servers vor und wird dann zurückgestellt, sind Codes bis zum alten Zeitpunkt
  schon „benutzt“: Der Benutzer muss warten, bis die Zeit dort angekommen ist (oder der
  Administrator setzt `LastStep` zurück; damit gelten die alten Codes wieder).
- Eine Uhr vor 2020 erkennt das Modul und lehnt ab (`ResultClockInvalid`), ohne Fehlversuch.

## Tresor

`TsbSecretVault` verschlüsselt mit HMAC-SHA256 im Zählermodus und schützt mit HMAC-SHA256
(encrypt-then-MAC), weil tsbNeoBasic kein AES anbietet. Beides beruht nur auf der Eigenschaft von
HMAC-SHA256 als Pseudozufallsfunktion; die Konstruktion ist Standard (CTR-Modus mit PRF,
encrypt-then-MAC nach Bellare/Namprempre). Sie ist aber nicht genormt und hat daher keine fremden
Testvektoren (ROADMAP, Punkt 3). Die Benutzer-ID geht in den MAC ein: Ein Siegel, das ein Angreifer
mit Schreibrecht auf die Datenbank in die Zeile eines anderen Benutzers kopiert, wird abgewiesen.

Was der Tresor nicht schützt: Wer den Master-Schlüssel hat (z. B. den laufenden Server
übernommen hat), liest alle Geheimnisse. Wer Schreibrecht auf die Datenbank hat, kann den Zustand
zurücksetzen oder 2FA eines Benutzers leeren (`secret = ''`). Gegen den zweiten Fall: Datenbankrechte
eng halten, Änderungen protokollieren.

## Was im Speicher bleibt

Texte in tsbNeoBasic sind unveränderlich; ein geöffnetes Geheimnis lässt sich nicht gezielt
überschreiben und bleibt bis zur Freigabe im Speicher. Speicherabbilder (Core-Dumps) des Servers
deshalb abschalten oder schützen.
