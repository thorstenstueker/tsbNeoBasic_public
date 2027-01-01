# TsbAuthenticator – Einmal-Codes (Google Authenticator) in tsbNeoBasic-Programmen

Kurzanleitung. Die ausführliche Dokumentation steht in [`../docs/`](../docs/README.md).

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer, richtig gestellte
Systemuhr.

Das Modul ist reiner tsbNeoBasic-Quelltext: TOTP nach RFC 6238, kompatibel mit Google
Authenticator und allen anderen TOTP-Apps, ohne Bibliothek neben dem Programm und ohne Netzverkehr.

## Einbinden

Diese Dateien aus diesem Ordner in das Programm-Projekt kopieren (ohne `Test/`, `build/` und
`AuthenticatorTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `TsbAuthenticator.tsbnb` | Einstellungen, Geheimnis, `otpauth`-Link, Prüfen, Wiederherstellungscodes |
| `TsbOtpState.tsbnb` | Zustand pro Benutzer: benutzte Codes, Fehlversuche, Sperre, Blockade |
| `TsbSecretVault.tsbnb` | Geheimnisse verschlüsselt und an den Benutzer gebunden speichern |
| `TsbRecoveryCode.tsbnb` | Wiederherstellungscodes |
| `TsbQRCode.tsbnb` | QR-Code für den Einrichtungs-Link (Bild, SVG, Text) |
| `TsbOtp.tsbnb` | Bausteine (HOTP, Base32, Vergleich in konstanter Zeit) |

Läuft in Konsolen-, Desktop- und Webprojekten.

## Benutzen

```basic
Dim auth As New TsbAuthenticator
auth.Issuer = "Firma GmbH"

' Einrichten
Dim secret As String = auth.NewSecret
Dim qr As TsbQRCode = auth.ProvisioningQR("mueller@firma.de", secret)
QRViewer.Image = qr.ToPicture                      ' oder qr.ToSVG, Konsole: Print qr.ToText
' gespeichert wird: vault.Seal(secret, userId)

' Prüfen – Zeile sperren, Zustand laden, prüfen, Zustand IMMER speichern
Dim st As TsbOtpState = TsbOtpState.Parse(gespeicherterZustand)
Dim ok As Boolean = auth.Verify(vault.Open(siegel, userId), code, st)
gespeicherterZustand = st.ToString
```

`Verify` gibt nur dann `True`, wenn der Code stimmt, **noch nicht benutzt** ist und der Benutzer
weder gesperrt noch blockiert ist. `st.LastResult` sagt, warum nicht. Nach 3 Fehlversuchen wird
gesperrt (30 s, verdoppelt bis 15 min), nach 10 blockiert (Freigabe mit Wiederherstellungscode oder
durch den Administrator).

## Pflichten des Programms

Zustand nach **jeder** Prüfung speichern, Zeile dabei sperren (`SELECT … FOR UPDATE`), 2FA erst nach
dem ersten richtigen Code aktivieren, Abschalten nur mit Code, Geheimnis und Link nie protokollieren,
Master-Schlüssel außerhalb der Datenbank, Uhr per NTP. Vollständig:
[`../docs/sicherheit.md`](../docs/sicherheit.md#pflichten-des-programms).

## Test

```sh
tests/run-tests.sh        # -v zeigt jede Prüfung
```

RFC-Testvektoren, 362 Prüfungen der Regeln, 3000 Codes gegen eine unabhängige Python-Umsetzung,
130 QR-Codes von einem unabhängigen Decoder gelesen, Übersetzen in Konsole, Desktop und Web.
