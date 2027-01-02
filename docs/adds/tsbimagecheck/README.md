# tsbimagecheck – hochgeladene Bilder prüfen, bevor das Programm sie benutzt

Ein Bild aus fremder Hand kann absichtlich falsch gebaut sein, zum Beispiel mit riesigen Maßen im Dateikopf und fast
keinem Inhalt. Wird so eine Datei geöffnet, kann das Programm enden, in einem Web-Programm mit allen Sitzungen.
`Try … Catch` hilft dagegen nicht. tsbimagecheck prüft deshalb die Bytes, **bevor** das Bild geöffnet wird:

- PNG, JPEG, GIF und BMP, erkannt am Inhalt, nicht am Dateinamen oder am gemeldeten Typ
- jede Länge und jede Größe in der Datei gegen das, was wirklich da ist; bei PNG auch die Prüfsummen
- Grenzen für Dateigröße, Breite, Höhe, Pixel und Einzelbilder
- alles, was hinter dem Bildende angehängt ist, wird abgeschnitten
- zum Schluss wird das Bild einmal probeweise geöffnet

Abgelehnte Dateien werden sofort verworfen, das Programm bekommt ihre Bytes nicht zu sehen.

Reiner tsbNeoBasic-Quelltext, braucht kein anderes Add.

## Verwendung in einem Web-Programm

Den Ordner `tsbimagecheck/` in den Projektordner kopieren. Auf der Seite statt `WebFileUploader` einen
`TsbImageUploader` verwenden:

```basic
WebPage ProfilePage
  Layout As WebPage
    Size = 400, 300
    Title = "Profil"
    Visible = True
    Control Photo As TsbImageUploader
      Frame = 20, 20, 300, 80
      Visible = True
    End Control
    Control SendButton As WebButton
      Caption = "Hochladen"
      Frame = 20, 110, 120, 30
      Visible = True
    End Control
    Control StatusLabel As WebLabel
      Frame = 20, 150, 360, 30
      Visible = True
    End Control
  End Layout

  Handles Sub Open()
    Photo.Checker.MaxBytes = 5 * 1024 * 1024
    Photo.Checker.AllowBMP = False
    Photo.Filter = Photo.Checker.Filter        ' die Dateiauswahl zeigt nur erlaubte Arten
  End Sub

  Handles Sub SendButton.Action()
    Photo.Upload
  End Sub

  Handles Sub Photo.ImageAccepted(File As WebUploadedFile, Image As TsbImageResult)
    ' ein eigener Name auf dem Server, nie File.Name
    Dim folder As FolderItem = SpecialFolder.ApplicationData.Child("fotos")
    If Not folder.Exists Then folder.CreateAsFolder
    File.Save(folder.Child(EncodeHex(Crypto.GenerateRandomBytes(16)) + Image.Extension))
    StatusLabel.Text = "Gespeichert: " + Str(Image.Width) + " x " + Str(Image.Height)
  End Sub

  Handles Sub Photo.ImageRejected(FileName As String, Result As TsbImageResult)
    Select Case Result.Code
    Case TsbImageResult.TooLarge
      StatusLabel.Text = "Das Bild ist zu groß."
    Case TsbImageResult.Damaged
      StatusLabel.Text = "Das Bild ist beschädigt."
    Case Else
      StatusLabel.Text = "Bitte ein farbiges JPEG, ein PNG oder ein GIF auswählen."
    End Select
  End Sub
End WebPage
```

## Bilder aus anderen Quellen

Für E-Mail-Anhänge, Downloads oder Dateien gibt es die Prüfung auch ohne Uploader:

```basic
Dim r As TsbImageResult = (New TsbImageCheck).Check(bytes)
If r.OK Then
  Dim p As Picture = r.Picture
Else
  System.DebugLog(r.Reason)
End If
```

In Desktop-, Konsolen- und Mobile-Projekten den Unterordner `Web/` löschen, er braucht ein Web-Projekt.

## Was das Add nicht leistet

- Es prüft nur Bilder, die durch `TsbImageUploader` oder `TsbImageCheck.Check` gehen.
- Es ist kein Virenscanner und beurteilt nicht, was auf dem Bild zu sehen ist. Metadaten (Ort, Kamera) bleiben im Bild.
- Es läuft, nachdem die Datei angekommen ist. Wie viel der Server überhaupt annimmt, legt `WebMaxUpload` im Projekt
  oder `--maxupload=N` beim Start fest: auf Geräten mit wenig Speicher klein einstellen.
- WebP, HEIC, TIFF, SVG und gepackte BMP werden abgelehnt, mit tsbNeoBasic 27.2.0 auch JPEG in Graustufen.

Alle Klassen, Grenzen und die Prüfschritte: [docs/referenz.md](docs/referenz.md).
