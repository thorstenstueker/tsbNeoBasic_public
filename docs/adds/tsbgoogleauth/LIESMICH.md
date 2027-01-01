# tsbgoogleauth – Zweiter Faktor (TOTP, Google Authenticator) für tsbNeoBasic (Prelude-Erweiterung)

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1) · Voraussetzung: tsbNeoBasic 27.0.0 oder neuer,
Systemuhr über NTP · Projektarten: Konsole, Desktop, Web

Klasse `TsbAuthenticator` mit `TsbOtpState` (benutzte Codes, Sperre, Blockade), `TsbSecretVault`
(Geheimnisse verschlüsselt speichern), `TsbRecoveryCode`, `TsbOtp`. TOTP nach RFC 6238, kompatibel
mit Google Authenticator und anderen TOTP-Apps. Reiner tsbNeoBasic-Quelltext, ohne Netzverkehr.

## Einbinden

Den Ordner `tsbgoogleauth/` aus `addInstall/` in den Projektordner kopieren (neben die `.tsbnbproj`).
tsbNeoBasic übersetzt jede `.tsbnb`-Datei unterhalb des Projektordners automatisch.

## Abhängigkeiten – WICHTIG

- **Braucht tsbqrcode** (Klasse `TsbQRCode`, Datei `QrCode/TsbQRCode.tsbnb`) für den QR-Code des
  Einrichtungs-Links (`ProvisioningQR`). Den Ordner `tsbqrcode/` ebenfalls in den
  Projektordner kopieren.
- In diesem Paket fehlt `Authenticator/TsbQRCode.tsbnb` absichtlich. Das Quell-Repository liefert
  eine Kopie mit, `Authenticator/README.md` und `docs/einbinden.md` führen sie deshalb noch auf. Bei
  den Prelude-Erweiterungen kommt jede Klasse nur aus einem Paket, sonst wäre `TsbQRCode` doppelt im
  Projekt. Die Kopie ist byte-gleich mit `TsbQRCode.tsbnb` aus tsbqrcode 27.0.0.

## Dokumentation

| Datei | Inhalt |
|---|---|
| `Authenticator/README.md` | Kurzanleitung mit Beispiel |
| `docs/README.md` | Einstieg in die ausführliche Dokumentation |
| `docs/einbinden.md` | Einbinden, Ablauf Einrichtung und Anmeldung |
| `docs/referenz.md` | alle Klassen und Member |
| `docs/beispiele.md` | Beispiele; der vollständige Code steht in `docs/beispiel/TwoFactor.tsbnb.txt` |
| `docs/sicherheit.md` | Regeln einer sicheren Prüfung, Speicherung der Geheimnisse |
| `docs/architektur.md`, `docs/grenzen.md`, `docs/test.md` | Aufbau, Grenzen, Prüfung |
| `ROADMAP.md` | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

Das Beispiel heißt in diesem Paket `TwoFactor.tsbnb.txt` (in der Doku: `TwoFactor.tsbnb`), damit es
nicht ins Programm übersetzt wird.

Hinweis für KI-Assistenten: Vor Code mit `TsbAuthenticator` `docs/sicherheit.md`,
`docs/einbinden.md` und `docs/referenz.md` lesen. Zustand (`TsbOtpState`) pro Benutzer dauerhaft
speichern, sonst greifen Wiederverwendungsschutz und Sperre nicht.

Nicht enthalten: Testprogramm, Testskripte, Projektdateien (siehe Quell-Repository `tsbgoogleAuth`).
