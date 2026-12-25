# Beispiele

Alle Beispiele sind mit `tsbneobasic check` übersetzt (2026-12-14).

## Ordner sichern, mit Passwort

```basic
Sub Sichern(ordner As FolderItem, ziel As FolderItem, passwort As String)
  Dim z As New TsbZipArchive
  z.Password = passwort            ' AES-256
  z.CompressionLevel = 9
  z.AddFile(ordner)                ' mit allen Unterordnern
  z.Comment = "Sicherung vom " + New Date().SQLDateTime
  z.Save(ziel)
End Sub
```

## Archiv entpacken, Fehler unterscheiden

```basic
Function Entpacken(archiv As FolderItem, ziel As FolderItem, passwort As String) As String
  Try
    Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
    z.Password = passwort
    ' fremde Archive: Größe vorher prüfen (Zip-Bombe)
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

## Eine Datei aus einem Archiv lesen

```basic
Function ConfigLesen(archiv As FolderItem) As String
  Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
  If Not z.Contains("config/settings.json") Then Return ""
  Return DefineEncoding(z.Read("config/settings.json"), Encodings.UTF8)
End Function
```

## Archiv im Speicher (z. B. für einen Download oder eine Datenbank)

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

## Archiv ändern

```basic
Sub Aktualisieren(archiv As FolderItem)
  Dim z As TsbZipArchive = TsbZipArchive.Open(archiv)
  z.Add("liesmich.txt", "neue Fassung")    ' ersetzt den alten Eintrag
  If z.Contains("alt.log") Then z.Remove("alt.log")
  z.Save(archiv)                           ' übrige Einträge werden unverändert kopiert
End Sub
```

## EPUB (erster Eintrag unkomprimiert)

```basic
Sub Epub(ziel As FolderItem, container As String, inhalt As String)
  Dim z As New TsbZipArchive
  z.Add("mimetype", "application/epub+zip", False)
  z.Add("META-INF/container.xml", container)
  z.Add("OEBPS/content.opf", inhalt)
  z.Save(ziel)
End Sub
```

## Für Empfänger ohne AES (z. B. Windows-Explorer)

```basic
Sub FuerExplorer(z As TsbZipArchive, passwort As String)
  ' Nur wenn der Empfänger nichts anderes öffnen kann: ZipCrypto ist leicht zu brechen.
  z.Encryption = TsbZipArchive.kEncryptZipCrypto
  z.Password = passwort
End Sub
```

## Deflate ohne ZIP

```basic
Function Packen(text As String) As String
  Return TsbZipDeflate.Deflate(text, 6)
End Function

Function Auspacken(daten As String, laenge As Integer) As String
  Return TsbZipInflate.Inflate(daten, laenge)
End Function
```
