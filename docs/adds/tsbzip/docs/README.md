# tsbzip – Dokumentation

| Seite | Inhalt |
|---|---|
| [referenz.md](referenz.md) | alle Member von `TsbZipArchive`, `TsbZipException`, Hilfsklassen |
| [beispiele.md](beispiele.md) | erstellen, lesen, entpacken, Passwort, Upload, ändern |
| [sicherheit.md](sicherheit.md) | Passwörter, AES vs. ZipCrypto, fremde Archive (Zip-Slip, Zip-Bomben) |
| [test.md](test.md) | wie geprüft wird, Referenzwerkzeuge, Messwerte |

## Einbinden

Die Dateien aus `Zip/` (ohne `Test/`, `build/`, `ZipTest.tsbnbproj`) in den Projektordner kopieren;
jede `.tsbnb`-Datei unterhalb des Projektordners gehört zum Projekt. `TsbAes.tsbnb` stammt aus
tsbaes: Liegt sie schon im Projekt (weil ein anderes Produkt sie mitbringt), nur **eine** behalten,
die neueste.

## Überblick

| Aufgabe | Aufruf |
|---|---|
| neues Archiv | `Dim z As New TsbZipArchive` |
| Archiv öffnen | `TsbZipArchive.Open(f)`, `TsbZipArchive.FromData(mb)`, `New TsbZipArchive(bytes)` |
| Einträge | `Count`, `Name(i)`, `Size(i)`, `IsFolder(i)`, `Modified(i)`, `IndexOf(name)` |
| lesen | `Read(i)`, `Read(name)` |
| hinzufügen | `Add(name, daten)`, `AddFolder(name)`, `AddFile(f)` |
| entfernen | `Remove(i)`, `Remove(name)` |
| schreiben | `Save(f)`, `Data` |
| entpacken | `Extract(name, f)`, `ExtractAll(ordner)` |
| Passwort | `Password`, `Encryption`, `IsEncrypted(i)`, `EncryptionOf(i)` |

Daten sind Strings mit beliebigen Bytes. Text vor `Add` ist UTF-8; nach `Read` mit
`DefineEncoding(…, Encodings.UTF8)` wieder als Text kennzeichnen.

Fehler lösen eine `TsbZipException` aus; `ErrorNumber` sagt, welche Art (siehe Referenz). Ein Index
außerhalb `0 … Count − 1` löst `OutOfBoundsException` aus.
