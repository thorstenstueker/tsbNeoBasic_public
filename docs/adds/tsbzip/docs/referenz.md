# Referenz

## `TsbZipArchive`

Ein geöffnetes Archiv behält seine Bytes; ein Eintrag wird erst beim Lesen entpackt. Hinzugefügte,
ersetzte und entfernte Einträge wirken in `Data` und `Save`; unveränderte Einträge werden dabei
unverändert kopiert (ohne Entpacken, Entschlüsseln und neu Packen – verschlüsselte Einträge
bleiben auch ohne Passwort erhalten).

### Erzeugen und öffnen

| Member | Beschreibung |
|---|---|
| `Constructor()` | neues, leeres Archiv |
| `Constructor(data As String)` | Archiv aus seinen Bytes; `kNotZip` / `kDamaged` |
| `Shared Function Open(f As FolderItem) As TsbZipArchive` | Archivdatei lesen; `kIO` wenn nicht lesbar |
| `Shared Function FromData(content As MemoryBlock) As TsbZipArchive` | Archiv aus einem `MemoryBlock` (Upload, BLOB) |

Beim Öffnen wird nur das Inhaltsverzeichnis gelesen. Daten vor dem Archiv (selbstentpackende
Archive) werden erkannt. ZIP64 (über 65 535 Einträge, Größen/Offsets über 4 GB) wird gelesen.

### Einträge

| Member | Beschreibung |
|---|---|
| `Function Count() As Integer` | Anzahl der Einträge (Dateien und Ordner) |
| `Function Name(index) As String` | Name mit `/` zwischen Ordnern; Ordner enden auf `/`. Index ab 0 |
| `Function Size(index) As Integer` | Größe entpackt (vor dem Lesen fremder Archive prüfen) |
| `Function CompressedSize(index) As Integer` | Größe im Archiv (mit Salz, Prüfwert und MAC bei AES) |
| `Function IsFolder(index) As Boolean` | |
| `Function Modified(index) As String` | `JJJJ-MM-TT HH:MM:SS` wie gespeichert (Ortszeit, DOS-Format: 2 s genau), `""` wenn keine |
| `Function Method(index) As Integer` | 0 = gespeichert, 8 = Deflate; andere (12 bzip2, 14 LZMA, 9 Deflate64 …) sind nicht lesbar |
| `Function IsEncrypted(index) As Boolean` | |
| `Function EncryptionOf(index) As Integer` | `kEncryptNone`, `kEncryptAES128`, `kEncryptAES192`, `kEncryptAES256`, `kEncryptZipCrypto` |
| `Function IndexOf(entryName) As Integer` | −1 wenn keiner. Namen werden exakt verglichen (Groß/klein zählt), `\` gilt als `/`. Bei doppelten Namen der erste |
| `Function Contains(entryName) As Boolean` | |

Namen: mit UTF-8-Kennung oder gültiges UTF-8 → UTF-8; sonst Codepage 437 (DOS, wie es der
ZIP-Standard vorsieht; die deutschen Umlaute liegen in 437 und 850 gleich). Ein
Info-ZIP-Unicode-Pfad (Extra-Feld `0x7075`) hat Vorrang. Beim Schreiben werden Namen immer als UTF-8
gespeichert.

### Lesen und entpacken

| Member | Beschreibung |
|---|---|
| `Function Read(index) As String`, `Function Read(entryName) As String` | Inhalt (Bytes). Ordner → `""`. Prüft Größe und CRC-32 (bei AE-2 den MAC) |
| `Sub Extract(entryName, f As FolderItem)` | Eintrag in die Datei `f` (ersetzt sie); ein Ordner-Eintrag legt den Ordner an |
| `Sub ExtractAll(folder As FolderItem)` | alle Einträge unter `folder` (wird angelegt, auch Unterordner). Prüft **vorher** alle Namen: `..`, absolute Pfade, Laufwerksbuchstaben, `:` und NUL → `kUnsafeName`, nichts wird geschrieben |

Fehler beim Lesen: `kPasswordRequired` (verschlüsselt, `Password` leer), `kWrongPassword`,
`kUnsupported` (Methode), `kDamaged` (Struktur, CRC, MAC, Deflate-Daten, mehr Daten als `Size`),
`kNotFound` (Name). Beim Schreiben von Dateien `kIO`.

### Ändern

| Member | Beschreibung |
|---|---|
| `Sub Add(entryName, content As String, compress As Boolean = True)` | fügt einen Eintrag hinzu oder ersetzt den gleichnamigen (an seiner Stelle), mit der aktuellen Ortszeit. `compress` False: unkomprimiert (z. B. `mimetype` einer .epub). Daten, die Deflate nicht kleiner macht, werden ungepackt gespeichert. Mit `Password` verschlüsselt |
| `Sub AddFolder(entryName)` | Ordner-Eintrag (`/` wird angehängt) |
| `Sub AddFile(f As FolderItem, entryName = "")` | eine Datei (mit ihrem Änderungsdatum) oder einen Ordner mit allem darin, unter `entryName` (leer: eigener Name) |
| `Sub Remove(index)`, `Sub Remove(entryName)` | `kNotFound` bei unbekanntem Namen |
| `Property Password As String` | Passwort zum Lesen verschlüsselter und zum Verschlüsseln neuer Einträge. `""` = neue Einträge unverschlüsselt. Wirkt bei `Add` (der Eintrag wird sofort verschlüsselt) |
| `Property Encryption As Integer` | wie `Add` mit Passwort verschlüsselt: `kEncryptAES256` (Standard), `kEncryptAES192`, `kEncryptAES128`, `kEncryptZipCrypto` (schwach, siehe Sicherheit), `kEncryptNone` |
| `Property CompressionLevel As Integer` | 0 (nur speichern) … 9 (am kleinsten), Standard 6 |
| `Property Comment As String` | Archiv-Kommentar (Bytes, höchstens 65 535) |

### Schreiben

| Member | Beschreibung |
|---|---|
| `Function Data() As String` | das Archiv mit allen Änderungen |
| `Sub Save(f As FolderItem)` | in die Datei `f` (ersetzt sie) |

Geschrieben wird: lokaler Kopf, Daten (ohne Datendeskriptor; außer bei kopierten
ZipCrypto-Einträgen, deren Prüfbyte davon abhängt), Inhaltsverzeichnis, Ende. ZIP64 automatisch,
wo nötig (Eintrag ≥ 4 GB, Offset ≥ 4 GB, ≥ 65 535 Einträge). Einträge mit AES: Methode 99,
Extra-Feld `0x9901`, AE-2 (CRC 0, der MAC schützt). Unix-Rechte 644 für Dateien, 755 für Ordner.

## `TsbZipException`

`Inherits RuntimeException`. `Message` beschreibt den Fehler, `ErrorNumber` die Art:

| Konstante | Wert | Bedeutung |
|---|---|---|
| `kNotZip` | 1 | kein ZIP-Archiv (kein Ende des Inhaltsverzeichnisses) |
| `kDamaged` | 2 | Archiv oder Eintrag beschädigt (Struktur, CRC, MAC, Deflate, Größe) |
| `kNotFound` | 3 | kein Eintrag mit diesem Namen |
| `kUnsupported` | 4 | Kompression (bzip2, LZMA, Deflate64 …) oder Verschlüsselung (PKWARE Strong Encryption), mehrteiliges Archiv |
| `kPasswordRequired` | 5 | Eintrag verschlüsselt, `Password` leer |
| `kWrongPassword` | 6 | Passwort falsch |
| `kUnsafeName` | 7 | `ExtractAll`: Name würde außerhalb des Zielordners landen |
| `kIO` | 8 | Datei lesen/schreiben, Ordner anlegen gescheitert |
| `kArgument` | 9 | leerer Name, Name/Kommentar zu lang, unbekannte `Encryption` |

## Hilfsklassen (auch einzeln nutzbar)

| Member | Beschreibung |
|---|---|
| `TsbZipDeflate.Deflate(data As String, level = 6) As String` | rohe Deflate-Daten (RFC 1951, ohne zlib-/gzip-Kopf) |
| `TsbZipInflate.Inflate(data As String, maxSize As Integer) As String` | entpackt rohe Deflate-Daten; mehr als `maxSize` Bytes → `kDamaged` |
| `TsbZipCrc32.Compute(data As String) As Integer` | CRC-32 (wie ZIP, gzip, PNG) |
| `TsbZipCrypto.AesEncrypt(data, password, strength)` / `AesDecrypt(…)` | WinZip-AES-Daten eines Eintrags (Stärke 1/2/3) |

## Threads

Ein `TsbZipArchive` darf nicht von zwei Threads zugleich benutzt werden. Verschiedene Objekte sind
unabhängig.
