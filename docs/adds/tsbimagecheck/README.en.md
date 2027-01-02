# tsbimagecheck – check uploaded pictures before the program uses them

A picture from a foreign source can be built wrong on purpose, for example with huge dimensions in the file header and
almost no content. Opening such a file can end the program, in a web program with all its sessions. `Try … Catch` does
not help. tsbimagecheck therefore checks the bytes **before** the picture is opened:

- PNG, JPEG, GIF and BMP, recognized by the content, not by the file name or the reported type
- every length and every size in the file against what is really there; for PNG also the checksums
- limits for file size, width, height, pixels and frames
- everything appended behind the end of the picture is cut off
- at the end the picture is opened once as a trial

Refused files are thrown away at once, the program never sees their bytes.

Pure tsbNeoBasic source code, needs no other Add.

## Use in a web program

Copy the folder `tsbimagecheck/` into the project folder. On the page, use a `TsbImageUploader` instead of a
`WebFileUploader`:

```basic
WebPage ProfilePage
  Layout As WebPage
    Size = 400, 300
    Title = "Profile"
    Visible = True
    Control Photo As TsbImageUploader
      Frame = 20, 20, 300, 80
      Visible = True
    End Control
    Control SendButton As WebButton
      Caption = "Upload"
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
    Photo.Filter = Photo.Checker.Filter        ' the file dialog shows only the allowed kinds
  End Sub

  Handles Sub SendButton.Action()
    Photo.Upload
  End Sub

  Handles Sub Photo.ImageAccepted(File As WebUploadedFile, Image As TsbImageResult)
    ' a name of your own on the server, never File.Name
    Dim folder As FolderItem = SpecialFolder.ApplicationData.Child("photos")
    If Not folder.Exists Then folder.CreateAsFolder
    File.Save(folder.Child(EncodeHex(Crypto.GenerateRandomBytes(16)) + Image.Extension))
    StatusLabel.Text = "Saved: " + Str(Image.Width) + " x " + Str(Image.Height)
  End Sub

  Handles Sub Photo.ImageRejected(FileName As String, Result As TsbImageResult)
    Select Case Result.Code
    Case TsbImageResult.TooLarge
      StatusLabel.Text = "The picture is too large."
    Case TsbImageResult.Damaged
      StatusLabel.Text = "The picture is damaged."
    Case Else
      StatusLabel.Text = "Please choose a color JPEG, a PNG or a GIF."
    End Select
  End Sub
End WebPage
```

## Pictures from other sources

For e-mail attachments, downloads or files the check is available without the uploader:

```basic
Dim r As TsbImageResult = (New TsbImageCheck).Check(bytes)
If r.OK Then
  Dim p As Picture = r.Picture
Else
  System.DebugLog(r.Reason)
End If
```

In desktop, console and mobile projects delete the subfolder `Web/`, it needs a web project.

## What the Add does not do

- It only checks pictures that go through `TsbImageUploader` or `TsbImageCheck.Check`.
- It is no virus scanner and does not judge what the picture shows. Metadata (place, camera) stays in the picture.
- It runs after the file has arrived. How much the server takes at all is set by `WebMaxUpload` in the project or
  `--maxupload=N` at the start: choose a small value on devices with little memory.
- WebP, HEIC, TIFF, SVG and compressed BMP are refused, with tsbNeoBasic 27.2.0 also JPEG in shades of grey.

All classes, limits and the steps of the check: [docs/referenz.en.md](docs/referenz.en.md).
