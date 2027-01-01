# TsbZipArchive – ZIP in tsbNeoBasic-Programmen

Kurzanleitung. Die ausführliche Dokumentation steht in [`../docs/`](../docs/README.md).

Version 27.0.0 (seit 2026-12-30, vorher 1.0.1; mit `TsbAes.tsbnb` aus tsbaes 27.0.0). Voraussetzung: tsbNeoBasic 27.0.0 oder neuer.

## Einbinden

Diese Dateien aus diesem Ordner in das Programm-Projekt kopieren (ohne `Test/`, `build/` und
`ZipTest.tsbnbproj`):

| Datei | Inhalt |
|---|---|
| `TsbZipArchive.tsbnb` | das Archiv: lesen, ändern, schreiben, entpacken |
| `TsbZipEntry.tsbnb` | ein Eintrag (intern) |
| `TsbZipException.tsbnb` | die Ausnahme mit `ErrorNumber` |
| `TsbZipDeflate.tsbnb`, `TsbZipInflate.tsbnb` | Kompression (Deflate, RFC 1951) |
| `TsbZipCrc32.tsbnb` | CRC-32 |
| `TsbZipCrypto.tsbnb` | WinZip-AES und ZipCrypto |
| `TsbAes.tsbnb` | AES aus dem Projekt tsbaes – **nur einmal** im Projekt, falls es schon da ist |

Die Dateien laufen in Konsolen-, Desktop-, Web- und Bibliotheksprojekten (geprüft mit
`tsbneobasic check`) und werden fest in das Programm übersetzt; neben dem Programm liegt keine
weitere Datei.

## Beispiel

```basic
' erstellen, mit Passwort (AES-256)
Dim z As New TsbZipArchive
z.Password = passwort
z.Add("liesmich.txt", "Hallo")
z.AddFile(SpecialFolder.Documents.Child("Berichte"))   ' ein Ordner mit allem darin
z.Save(SpecialFolder.Desktop.Child("berichte.zip"))

' lesen und entpacken
Dim r As TsbZipArchive = TsbZipArchive.Open(SpecialFolder.Desktop.Child("berichte.zip"))
r.Password = passwort
For i As Integer = 0 To r.Count - 1
  Print r.Name(i) + " " + Str(r.Size(i))
Next
Dim text As String = DefineEncoding(r.Read("liesmich.txt"), Encodings.UTF8)
r.ExtractAll(SpecialFolder.Temporary.Child("entpackt"))
```

## Umstellen von `ZIPArchive`

`ZIPArchive` → `TsbZipArchive`, `ZIPException` → `TsbZipException`. Alle Member des eingebauten
`ZIPArchive` sind vorhanden und verhalten sich gleich (`Open`, `FromData`, `Constructor(data)`,
`Count`, `Name`, `Size`, `IsFolder`, `Modified`, `IndexOf`, `Contains`, `Read`, `Add`, `AddFolder`,
`AddFile`, `Remove`, `Data`, `Save`, `Extract`, `ExtractAll`).

**Zusätzlich:** `Password`, `Encryption` (AES-256 voreingestellt; AES-192, AES-128, ZipCrypto),
`CompressionLevel` (0–9), `Comment`, `CompressedSize`, `IsEncrypted`, `EncryptionOf`, `Method`,
`TsbZipException.ErrorNumber` (`kNotZip`, `kDamaged`, `kNotFound`, `kUnsupported`,
`kPasswordRequired`, `kWrongPassword`, `kUnsafeName`, `kIO`, `kArgument`). Verschlüsselte Archive
lesen (das eingebaute `ZIPArchive` kann das nicht).

## Was anders ist / Grenzen

- Kompression: nur **Stored** und **Deflate** (lesen und schreiben). Deflate64, bzip2, LZMA, Zstd
  usw. → `kUnsupported` beim Lesen des Eintrags.
- Verschlüsselung: WinZip-AES (AE-1 lesen, AE-2 lesen/schreiben) und ZipCrypto. Nicht: PKWARE
  „Strong Encryption“ (`kUnsupported`).
- **Passwörter für den Austausch nur aus ASCII-Zeichen**: 7-Zip lehnt bei ZIP andere Zeichen ab.
  tsbzip nimmt das Passwort als UTF-8 (wie 7-Zip/WinZip bei AES).
- Das ganze Archiv liegt im Speicher (wie bei `ZIPArchive`); Einträge über 4 GB sind darum nicht
  praktikabel. Mehrteilige Archive werden nicht unterstützt.
- Geschwindigkeit (Release-Build, Linux x64): Deflate Stufe 6 ca. 5 MB/s, Stufe 1 ca. 15 MB/s,
  Entpacken ca. 20 MB/s, AES ca. 30 MB/s.
- `ExtractAll` lehnt zusätzlich zu `..`, absoluten Pfaden und Laufwerksbuchstaben jeden Namen mit
  `:` ab (Windows: alternative Datenströme).
