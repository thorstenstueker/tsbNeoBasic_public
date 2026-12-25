# tsbaes – Dokumentation

| Seite | Inhalt |
|---|---|
| [referenz.md](referenz.md) | alle Member von `TsbAes` mit Fehlern |
| [sicherheit.md](sicherheit.md) | richtig einsetzen: IV/Zähler, MAC, Schlüssel; Grenzen (Seitenkanal) |
| [test.md](test.md) | wie geprüft wird, Sollwerte, Messwerte |

## Einbinden

`Aes/TsbAes.tsbnb` in den Projektordner kopieren (jede `.tsbnb`-Datei unterhalb des Projektordners
gehört zum Projekt). Benutzt ein Projekt mehrere Produkte, die `TsbAes.tsbnb` mitbringen (z. B.
tsbzip), darf die Datei **nur einmal** im Projekt liegen – die neueste Version nehmen; die
Schnittstelle bleibt innerhalb einer Hauptversion gleich.

## Überblick

```basic
Dim aes As New TsbAes(key)                 ' 16, 24 oder 32 Bytes
Dim c As String = aes.EncryptCBC(text, iv)  ' PKCS#7
Dim t As String = aes.DecryptCBC(c, iv)
Dim s As String = aes.CTR(daten, zaehler)   ' Big Endian (SP 800-38A)
Dim z As String = aes.CTR(daten, zaehler, True)   ' Little Endian (WinZip-AES)
```

Daten, Schlüssel, IV und Zähler sind Strings mit beliebigen Bytes (wie bei `Crypto`). Text vor dem
Verschlüsseln ist UTF-8; nach dem Entschlüsseln mit `DefineEncoding(…, Encodings.UTF8)` wieder als
Text kennzeichnen.

Für große Datenmengen ohne Umweg über Strings gibt es die Varianten auf `UInt8`-Arrays
(`EncryptBlockAt`, `DecryptBlockAt`, `CTRAt`).
