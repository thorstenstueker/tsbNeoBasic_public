# Examples

All examples have been compiled with `tsbneobasic check` (2026-12-14).

## Backing up a folder, with password

```basic
Sub Sichern(ordner As FolderItem, ziel As FolderItem, passwort As String)
  Dim z As New TsbZipArchive
  z.Password = passwort            ' AES-256
  z.CompressionLevel = 9
  z.AddFile(ordner)                ' with all subfolders
  z.Comment = "Sicherung vom " + New Date().SQLDateTime
  z.Save(ziel)
End Sub
```

## Extracting an archive, distinguishing errors

```basic
Function Entpacken(archiv As FolderItem, ziel As FolderItem, passwort As String) As String
  Try
    Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
    z.Password = passwort
    ' foreign archives: check the size first (zip bomb)
    Dim summe As Integer
    For i As Integer = 0 To z.Count - 1
      summe = summe + z.Size(i)
    Next
    If summe > 2000000000 Then Return "zu groß"
    z.ExtractAll(ziel)
    Return ""
  Catch e As TsbZipException
    Select Case e.ErrorNumber
    Case TsbZipException.kPasswordRequired, TsbZipException.kWrongPassword
      Return "Passwort falsch"
    Case TsbZipException.kUnsafeName
      Return "Archiv enthält gefährliche Pfade, nichts entpackt"
    Case TsbZipException.kNotZip
      Return "keine ZIP-Datei"
    Else
      Return e.Message
    End Select
  End Try
End Function
```

## Reading one file from an archive

```basic
Function ConfigLesen(archiv As FolderItem) As String
  Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
  If Not z.Contains("config/settings.json") Then Return ""
  Return DefineEncoding(z.Read("config/settings.json"), Encodings.UTF8)
End Function
```

## Archive in memory (e.g. for a download or a database)

```basic
Function Paket(texte As Dictionary) As MemoryBlock
  Dim z As New TsbZipArchive
  For Each eintrag As DictionaryEntry In texte
    z.Add(eintrag.Key.StringValue, eintrag.Value.StringValue)
  Next
  Dim daten As String = z.Data
  Dim mb As New MemoryBlock(daten.LenB)
  mb.StringValue(0, daten.LenB) = daten
  Return mb
End Function

Function AusPaket(mb As MemoryBlock) As Integer
  Dim z As TsbZipArchive = TsbZipArchive.FromData(mb)
  Return z.Count
End Function
```

## Modifying an archive

```basic
Sub Aktualisieren(archiv As FolderItem)
  Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
  z.Add("liesmich.txt", "neue Fassung")    ' replaces the old entry
  If z.Contains("alt.log") Then z.Remove("alt.log")
  z.Save(archiv)                           ' remaining entries are copied unchanged
End Sub
```

## EPUB (first entry uncompressed)

```basic
Sub Epub(ziel As FolderItem, container As String, inhalt As String)
  Dim z As New TsbZipArchive
  z.Add("mimetype", "application/epub+zip", False)
  z.Add("META-INF/container.xml", container)
  z.Add("OEBPS/content.opf", inhalt)
  z.Save(ziel)
End Sub
```

## For recipients without AES (e.g. Windows Explorer)

```basic
Sub FuerExplorer(z As TsbZipArchive, passwort As String)
  ' Only if the recipient cannot open anything else: ZipCrypto is easy to break.
  z.Encryption = TsbZipArchive.kEncryptZipCrypto
  z.Password = passwort
End Sub
```

## Deflate without ZIP

```basic
Function Packen(text As String) As String
  Return TsbZipDeflate.Deflate(text, 6)
End Function

Function Auspacken(daten As String, laenge As Integer) As String
  Return TsbZipInflate.Inflate(daten, laenge)
End Function
```
