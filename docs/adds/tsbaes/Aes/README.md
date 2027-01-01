# TsbAes – AES in tsbNeoBasic-Programmen

Kurzanleitung. Die ausführliche Dokumentation steht in [`../docs/`](../docs/README.md).

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer. Die Datei `TsbAes.tsbnb` in das Programm-Projekt
kopieren (ohne `Test/`, `build/` und `AesTest.tsbnbproj`). Sie braucht keine weitere Datei und läuft
in Konsolen-, Desktop-, Web- und Bibliotheksprojekten (geprüft mit `tsbneobasic check`).

```basic
Dim key As String = Crypto.GenerateRandomBytes(32)       ' AES-256
Dim aes As New TsbAes(key)

' CBC mit PKCS#7: für jede Nachricht ein neuer, zufälliger IV
Dim iv As String = Crypto.GenerateRandomBytes(16)
Dim geheim As String = aes.EncryptCBC("Hallo Welt", iv)
Dim klar As String = DefineEncoding(aes.DecryptCBC(geheim, iv), Encodings.UTF8)

' CTR: verschlüsseln und entschlüsseln ist dasselbe
Dim zaehler As String = Crypto.GenerateRandomBytes(16)
Dim c As String = aes.CTR("Daten", zaehler)
Dim p As String = aes.CTR(c, zaehler)
```

Wichtig: AES allein schützt nicht vor Veränderung. Zu CBC und CTR gehört ein MAC
(`Crypto.HMAC` über IV und Geheimtext, erst prüfen, dann entschlüsseln). Siehe
`docs/sicherheit.md`.
