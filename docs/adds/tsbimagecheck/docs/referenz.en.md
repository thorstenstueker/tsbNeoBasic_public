# tsbimagecheck – Reference

## TsbImageUploader (web only)

Inherits from `WebFileUploader`; `Upload`, `Filter`, `MultiSelect`, `Limit` and the other events stay the same.
`UploadComplete` belongs to the Add, pages use these instead:

| Member | Description |
|---|---|
| `Checker As TsbImageCheck` | the limits and allowed formats |
| `ImageAccepted(File As WebUploadedFile, Image As TsbImageResult)` (event) | picture passed. `File.Data` and `File.MIMEType` come from the check, `File.Name` from the visitor |
| `ImageRejected(FileName As String, Result As TsbImageResult)` (event) | file refused and thrown away |
| `ImagesChecked(AcceptedCount As Integer, RejectedCount As Integer)` (event) | all files of this upload are checked |

## TsbImageCheck

| Member | Default | Description |
|---|---|---|
| `Check(bytes As String) As TsbImageResult` | | checks; the content of the file never raises an exception |
| `Filter() As String` | | the allowed formats for `WebFileUploader.Filter` |
| `MaxBytes` | 10485760 | file size (10 MiB) |
| `MaxWidth`, `MaxHeight` | 10000 | pixels per side |
| `MaxPixels` | 25000000 | width × height. An opened picture needs 4 bytes per pixel, for a moment up to twice as much. Choose less on devices with little memory |
| `MaxFrames` | 500 | frames of a GIF |
| `AllowPNG`, `AllowJPEG`, `AllowGIF`, `AllowBMP` | `True` | allowed formats |
| `TestDecode` | `True` | open the picture as a trial at the end. Off: faster, `Picture` stays `Nil`, damaged pixel data goes unnoticed |

## TsbImageResult

| Member | Description |
|---|---|
| `OK As Boolean` | `True`: accepted |
| `Code As Integer` | `Accepted` 0, `TooLarge` 1, `UnknownFormat` 2, `NotAllowed` 3, `Damaged` 4 |
| `Reason As String` | why it was refused, in English, for the log |
| `Format As String` | `"PNG"`, `"JPEG"`, `"GIF"`, `"BMP"`, recognized by the content |
| `MIMEType()`, `Extension()` | matching the content (`"image/jpeg"`, `".jpg"`) |
| `Width`, `Height` | size in pixels, 0 if refused |
| `Data As String` | the bytes up to the end of the picture, `""` if refused |
| `RemovedBytes As Integer` | so many bytes behind the end of the picture were removed (some phone photos carry extra data there) |
| `Picture As Picture` | the opened picture, `Nil` if refused or without `TestDecode` |

## What is checked

| Format | Check |
|---|---|
| all | file size, dimensions above 0 and within the limits, the end is there; calculated in 64 bits |
| PNG | order, length and checksum (CRC) of every block, values in the header, palette, no unknown mandatory blocks |
| JPEG | length of every segment, exactly one header, 8 bits, 1, 3 or 4 color channels, at most 100 passes. Only the baseline, extended and progressive methods |
| GIF | chains of blocks, every frame inside the picture area, palette, number of frames |
| BMP | 24 or 32 bits, not compressed; the pixel data is completely in the file |

## Limits

- A manipulated picture that keeps all rules is accepted. The check lowers the risk of foreign pictures considerably;
  it is no guarantee against unknown errors when opening them.
- The check runs in the session and, in a normal web program, holds up the others meanwhile: about 0.7 s for a JPEG
  with 12 megapixels (Linux x64), longer on small devices. Smaller limits shorten this.
- JPEG in shades of grey is refused with tsbNeoBasic 27.2.0, because the runtime does not open such pictures.

## Verified

With tsbNeoBasic 27.2.0 on Linux x64 (`tests/run-tests.sh 20000`): 22 valid pictures accepted, 43 manipulated ones
refused, 20,000 randomly damaged ones without the program ending, upload in a web program over HTTP.
Not run: Windows, macOS, ARM, use in a real browser; desktop and mobile only checked for types.
