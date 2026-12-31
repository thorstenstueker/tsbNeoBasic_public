# Files and streams

* [FolderItem](#folderitem)
* [SpecialFolder](#specialfolder)
* [Global file functions](#global-file-functions)
* [TextInputStream](#textinputstream)
* [TextOutputStream](#textoutputstream)
* [BinaryStream](#binarystream)
* [FileType](#filetype)

---

## FolderItem

A `FolderItem` names a file or folder. Creating one does not touch the file system: the item
may refer to something that does not exist yet (check `Exists`). Paths are stored as absolute
native paths.

### Creating

```basic
Dim here As New FolderItem                          // current working directory
Dim cfg As New FolderItem("/etc/hostname")          // absolute or relative path
Dim url As New FolderItem("file:///tmp/a.txt", FolderItem.PathModes.URL)
Dim log As FolderItem = SpecialFolder.Temporary.Child("run.log")
```

| Constructor | Description |
|-------------|-------------|
| `Sub Constructor()` | The current working directory. |
| `Sub Constructor(path As String, pathMode As Integer = 0)` | From a path; relative paths are resolved against the working directory. |
| `Sub Constructor(path As String, mode As PathModes)` | Same with the 2019r2 enumeration. |

Path modes: `FolderItem.PathModes.Absolute`, `Shell`, `URL`, `Native` (or the integer constants
`PathModeAbsolute` = 0, `PathModeShell` = 1, `PathModeURL` = 2, `PathModeNative` = 3; the
`PathType…` constants are the same values). In URL mode a leading `file://` is removed.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| Name | `String` | File name. Assigning renames the file (sets `LastErrorCode`). |
| DisplayName | `String` (read-only) | Name for display. |
| Extension | `String` (read-only) | Text after the last dot, "" if none. |
| NativePath, AbsolutePath, Path | `String` (read-only) | Full path in the operating system's notation. |
| ShellPath | `String` (read-only) | Path with shell special characters (space, quotes, `$`, …) escaped by backslashes. Windows (`cmd`): in quotes when needed; a folder's last `\` stands behind the quote, so names can be appended. A `%name%` in a path is still replaced there by `cmd`. |
| URLPath | `String` (read-only) | `file://` URL. |
| Parent | `FolderItem` (read-only) | Containing folder, `Nil` for the root. |
| Exists | `Boolean` (read-only) | The item exists. |
| Directory, IsFolder | `Boolean` (read-only) | The item is a folder. |
| Length | `Integer` (read-only) | File size in bytes. |
| Count | `Integer` (read-only) | Number of items in a folder. |
| Visible | `Boolean` (read-only) | `False` for hidden items (names starting with a dot). |
| ModificationDate, CreationDate | `Date` (read-only) | Last modification time (both return it). |
| ModificationDateTime | `DateTime` (read-only) | Last modification time. |
| Permissions | `Integer` | Unix permission bits (e.g. `&o644`); assignable. |
| IsReadable, IsWriteable | `Boolean` (read-only) | Whether this program may read / write the item (the system's permission check); `False` for an item that does not exist. |
| Locked | `Boolean` | Nobody may change the item: no write permission at all (Unix), the read-only attribute (Windows). Setting it removes every write permission or gives the owner write permission back (`LastErrorCode` tells whether it worked). |
| Alias, IsAlias | `Boolean` (read-only) | `True` for a symbolic link (the link itself is the item; its target is not followed). |
| Type | `String` (read-only) | Always "". |
| LastErrorCode | `Integer` | Result of the last operation (0 = success). |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| Child | `Function Child(name As String) As FolderItem` | Item inside this folder (it need not exist). |
| Children | `Function Children() As FolderItem()` | All items in the folder. |
| Item, TrueItem | `Function Item(index As Integer) As FolderItem` | Item by **1-based** index, `Nil` if out of range. |
| ChildAt | `Function ChildAt(index As Integer) As FolderItem` | Item by 0-based index. |
| CreateAsFolder, CreateFolder | `Sub CreateAsFolder()` | Creates the folder. |
| Delete | `Sub Delete()` | Deletes the file or empty folder; result in `LastErrorCode`. |
| Remove | `Sub Remove()` | Same, but raises `IOException` on failure. |
| CopyFileTo | `Sub CopyFileTo(dest As FolderItem)` | Copies; result in `LastErrorCode`. |
| CopyTo | `Sub CopyTo(dest As FolderItem)` | Copies; raises `IOException` on failure. |
| MoveFileTo | `Sub MoveFileTo(dest As FolderItem)` | Moves/renames; result in `LastErrorCode`. |
| MoveTo | `Sub MoveTo(dest As FolderItem)` | Moves; raises `IOException` on failure. |
| OpenAsTextFile | `Function OpenAsTextFile() As TextInputStream` | Opens for reading, `Nil` on failure. |
| CreateTextFile | `Function CreateTextFile() As TextOutputStream` | Creates/truncates for writing, `Nil` on failure. |
| AppendToTextFile | `Function AppendToTextFile() As TextOutputStream` | Opens for appending, `Nil` on failure. |
| Launch, Open | `Sub Launch(args As String = "", activate As Boolean = True)` | Opens the item with its default application. |
| SaveInfo, GetSaveInfo | `Function SaveInfo(relativeTo As FolderItem, mode As Integer = 0) As String` | A string that identifies the item later (the native path). |
| FromSaveInfo | `Shared Function FromSaveInfo(info As String, relativeTo As FolderItem = Nil) As FolderItem` | Item from such a string. |
| GetRelative | `Function GetRelative(info As String) As FolderItem` | Same as `FromSaveInfo`. |
| DriveCount, DriveAt | `Shared Function DriveCount() As Integer` … | The file system root(s). |
| ShowOpenFileDialog | `Shared Function ShowOpenFileDialog(filter As String) As FolderItem` | Desktop only: file chooser, `Nil` if cancelled. |
| ShowSaveFileDialog | `Shared Function ShowSaveFileDialog(filter As String, defaultName As String) As FolderItem` | Desktop only: save dialog. |
| ShowSelectFolderDialog | `Shared Function ShowSelectFolderDialog() As FolderItem` | Desktop only: folder chooser. |

In console and web programs the dialog functions return `Nil`.

### Example: list the largest files of a folder

```basic
Sub ListBig(folder As FolderItem, minBytes As Integer)
  If folder Is Nil Or Not folder.Exists Or Not folder.IsFolder Then Return
  For Each f As FolderItem In folder.Children
    If f.IsFolder Then
      ListBig(f, minBytes)
    ElseIf f.Length >= minBytes Then
      Print Format(f.Length / 1024, "#,##0") + " KB  " + f.NativePath
    End If
  Next
End Sub

ListBig(SpecialFolder.Documents, 10 * 1024 * 1024)
```

---

## SpecialFolder

Module whose functions return well-known folders. Call them with the module name, e.g.
`SpecialFolder.Temporary`.

| Function | Folder |
|----------|--------|
| `UserHome`, `Home` | The user's home folder. |
| `Temporary` | Folder for temporary files. |
| `Documents`, `Desktop`, `Downloads`, `Music`, `Movies`, `Pictures`, `Templates` | The user's folders. On Linux with the names the desktop gives them (`~/.config/user-dirs.dirs`, e.g. `~/Dokumente` on a German system). |
| `ApplicationData`, `ApplicationSupport`, `Preferences` | Per-user application data: `%APPDATA%` on Windows, `~/Library/Application Support` (`Preferences`: `~/Library/Preferences`) on macOS, `~/.config` on Linux; mobile apps see below. |
| `CurrentWorkingDirectory` | The process' working directory. |
| `Resources` | The application's resources folder: `<app name> Resources` next to the executable if it exists, otherwise `Resources` next to it. |
| `GetResource(name)`, `Resource(name)` | An item inside `Resources`. |
| `SharedDocuments` | Documents shared by all users. |
| `Fonts` | The system font folder. |
| `Etc`, `Bin`, `SBin`, `UserBin`, `UserSBin`, `Library`, `UserLibrary`, `Mount`, `Variable`, `VariableLog`, `Applications`, `System`, `Windows` | System folders: Unix paths such as `/etc`, `/usr/bin`, `/var/log`; on macOS `/Applications`, `/Library`, `~/Library`, `/Volumes`, `/System`; on Windows `Program Files`, the Windows folder and `System32`. |
| `Trash`, `Cookies`, `Favorites`, `History`, `InternetCache`, `NetworkPlaces`, `Printers`, `RecentItems`, `SendTo`, `StartupItems`, `Extensions`, `SharedApplicationData`, `SharedApplications`, `SharedDesktop`, `SharedFavorites`, `SharedPreferences`, `SharedStartupItems`, `SharedTemplates` | Further user and shared folders of the system (Windows: the known folders under `%APPDATA%`, `%LOCALAPPDATA%`, `%PROGRAMDATA%` and `%PUBLIC%`; macOS: under `~/Library` and `/Library`; Linux: XDG folders). |

A folder that the system does not have returns `Nil`, as in the original (on Linux e.g.
`Cookies`, `Favorites`, `History`, `NetworkPlaces`, `Printers`, `RecentItems`, `SendTo`,
`Extensions`, `Windows`).

**Mobile apps** may write only in their own area; no permission is needed for it, and it is
removed with the app. The folders since 27.1.1 (before, on Android only `Temporary` worked):

| Function | Android | iOS |
|----------|---------|-----|
| `ApplicationData`, `ApplicationSupport` | the app's `files` folder (`/data/user/0/<package>/files`) | `Library/Application Support` |
| `Preferences` | as `ApplicationData` | `Library/Preferences` |
| `Documents` | `files/Documents` | `Documents` |
| `InternetCache` | the app's `cache` folder (the system may empty it) | `Library/Caches` (the system may empty it) |
| `Temporary` | the app's `cache` folder | `tmp` |
| `Desktop`, `Downloads`, `Music`, `Movies`, `Pictures`, `Templates`, `Trash` | `Nil` | `Nil` |

Databases and settings belong in `ApplicationData`. Do not store the full path: on iOS it can change
with an update of the app. Start every path with one of these folders; a path like `"data/a.txt"`
does not lead to the app's area.

```basic
Dim appDir As FolderItem = SpecialFolder.ApplicationData.Child("InvoiceTool")
If Not appDir.Exists Then appDir.CreateAsFolder
Dim settings As FolderItem = appDir.Child("settings.json")
```

---

## Global file functions

| Function | Description |
|----------|-------------|
| `GetFolderItem(path As String, pathMode As Integer = 0) As FolderItem` | Same as `New FolderItem(path, pathMode)`. |
| `Volume(index As Integer) As FolderItem` | Index 0 is the system volume (`/`, or the system drive such as `C:\`), then the other mounted volumes: drive letters on Windows, `/Volumes/…` on macOS, mounts under `/media`, `/run/media` and `/mnt` on Linux. `Nil` past the last one. |
| `VolumeCount() As Integer` | The number of volumes. |
| `GetTemporaryFolderItem() As FolderItem` | Desktop programs: a new, unique file in the temporary folder. |

Desktop programs also have `GetOpenFolderItem`, `GetSaveFolderItem` and `SelectFolder`
(see [desktop.md](desktop.md#dialogs)).

---

## TextInputStream

Reads text files line by line or as a whole. Without an encoding, text is returned as stored
in the file (UTF-8 is expected); with an encoding, the bytes are decoded into UTF-8 text (see
[Text encodings](strings-text.md#text-encodings)).

| Member | Signature | Description |
|--------|-----------|-------------|
| Open | `Shared Function Open(f As FolderItem) As TextInputStream` | Opens a file; raises `IOException` if that fails, `NilObjectException` for `Nil`. |
| Open | `Shared Function Open(f As FolderItem, enc As TextEncoding) As TextInputStream` | Same; the file's text is decoded from `enc` (sets `Encoding`). |
| ReadLine | `Function ReadLine(enc As TextEncoding = Nil) As String` | Next line without its line ending (split at the byte LF, so not suitable for UTF-16/UTF-32 files). |
| ReadAll | `Function ReadAll(enc As TextEncoding = Nil) As String` | The rest of the file. |
| Read | `Function Read(count As Integer, enc As TextEncoding = Nil) As String` | The next `count` bytes (decoded when an encoding applies). |
| EOF, EndOfFile | `Computed EOF As Boolean` (read-only) | The end has been reached. |
| Position | `Computed Position As Integer` | Byte position; assignable. |
| Length | `Computed Length As Integer` (read-only) | File size. |
| Encoding | `Property Encoding As TextEncoding` | Encoding used when the read methods get none (`Nil`: bytes as stored). |
| Close | `Sub Close()` | Closes the file (also done automatically when the stream is released). |

```basic
Dim f As FolderItem = SpecialFolder.Documents.Child("names.txt")
Dim t As TextInputStream = TextInputStream.Open(f)
Dim n As Integer
While Not t.EOF
  Dim line As String = t.ReadLine.Trim
  If line <> "" Then n = n + 1
Wend
t.Close
Print Str(n) + " names"
```

---

## TextOutputStream

Writes text files.

| Member | Signature | Description |
|--------|-----------|-------------|
| Create | `Shared Function Create(f As FolderItem) As TextOutputStream` | Creates or truncates the file; raises `IOException` on failure. |
| Create | `Shared Function Create(f As FolderItem, enc As TextEncoding) As TextOutputStream` | Same; text is written in the encoding `enc` (sets `Encoding`). |
| Append | `Shared Function Append(f As FolderItem) As TextOutputStream` | Opens for appending (creates the file if missing). |
| Open | `Shared Function Open(f As FolderItem) As TextOutputStream` | Same as `Append` (2019r2). |
| Write | `Sub Write(s As String)` | Writes text, converted to `Encoding` if one is set (otherwise UTF-8). |
| WriteLine | `Sub WriteLine(s As String = "")` | Writes text followed by `Delimiter`. |
| Delimiter | `Property Delimiter As String = EndOfLine` | Line ending used by `WriteLine`. |
| Flush | `Sub Flush()` | Writes buffered data to disk. |
| Position, Length | `Computed … As Integer` | As for the input stream. |
| Close | `Sub Close()` | Closes the file. |

```basic
Dim out As TextOutputStream = TextOutputStream.Create(SpecialFolder.Temporary.Child("report.csv"))
out.Delimiter = EndOfLine.Windows      // CR LF for a spreadsheet program
out.WriteLine("item;amount")
out.WriteLine("paper;12.40")
out.Close
```

---

## BinaryStream

Reads and writes binary files. Multi-byte values use the byte order given by `LittleEndian`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Open | `Shared Function Open(f As FolderItem, readWrite As Boolean = False) As BinaryStream` | Opens an existing file; raises `IOException` on failure. |
| Create | `Shared Function Create(f As FolderItem, overwrite As Boolean = False) As BinaryStream` | Creates a new file for reading and writing. An existing file is only replaced when `overwrite` is `True`; otherwise an `IOException` is raised and the file stays as it is. |
| LittleEndian | `Property LittleEndian As Boolean = True` | Byte order. |
| Position, BytePosition | `Computed … As Integer` | Current byte offset; assignable. In a stream opened for reading and writing, a write goes where the last read stopped, and reading goes on after what was written. |
| Length | `Computed Length As Integer` (read-only) | File size. |
| EOF, EndOfFile | `Computed EOF As Boolean` (read-only) | End reached. |
| Read | `Function Read(count As Integer, enc As TextEncoding = Nil) As String` | Next `count` bytes; with `enc` they are decoded into UTF-8 text. |
| Write | `Sub Write(s As String)` | Writes bytes. |
| ReadByte/WriteByte, ReadUInt8/WriteUInt8 | `Function ReadUInt8() As Integer` / `Sub WriteUInt8(v As Integer)` | Unsigned byte. |
| ReadInt8/WriteInt8 | Int8 | Signed byte. |
| ReadInt16/WriteInt16, ReadShort/WriteShort | Int16 | 16-bit signed. |
| ReadUInt16/WriteUInt16 | UInt16 | 16-bit unsigned. |
| ReadInt32/WriteInt32, ReadLong/WriteLong | Int32 | 32-bit signed. |
| ReadUInt32/WriteUInt32 | UInt32 | 32-bit unsigned. |
| ReadInt64/WriteInt64, ReadUInt64/WriteUInt64 | Int64 / UInt64 | 64-bit. |
| ReadSingle/WriteSingle, ReadDouble/WriteDouble | Single / Double | Floating point. |
| ReadCurrency/WriteCurrency | Currency | Int64 holding value × 10,000. |
| ReadBoolean/WriteBoolean | Boolean | One byte. |
| ReadPString/WritePString | String | Length byte followed by the text. |
| ReadColor | `Function ReadColor() As Color` | Three bytes red, green, blue. |
| Flush, Close | `Sub Flush()`, `Sub Close()` | As for text streams. |

### Example: reading the size of a PNG image

```basic
Function PNGSize(f As FolderItem, ByRef w As Integer, ByRef h As Integer) As Boolean
  Dim b As BinaryStream = BinaryStream.Open(f)
  b.LittleEndian = False
  If b.Read(8) <> ChrB(137) + "PNG" + ChrB(13) + ChrB(10) + ChrB(26) + ChrB(10) Then
    b.Close
    Return False
  End If
  b.Position = 16            // width and height in the IHDR chunk
  w = b.ReadUInt32
  h = b.ReadUInt32
  b.Close
  Return True
End Function
```

---

## FileType

Describes a kind of file for the filters of the file dialogs.

| Property | Type | Description |
|----------|------|-------------|
| Name | `String` | Text shown in the dialog. |
| Extensions | `String` | Extensions separated by `;` or `,` (with or without dot), e.g. `"csv;txt"`. |
| MacType, MacCreator, UTI, UTIType, ConformsTo, Icon | – | Kept for compatibility. |

FileTypes convert to a filter string, and `+` combines several of them:

```basic
Dim csv As New FileType
csv.Name = "CSV tables"
csv.Extensions = "csv"
Dim txt As New FileType
txt.Name = "Text"
txt.Extensions = "txt;log"
Dim f As FolderItem = FolderItem.ShowOpenFileDialog(csv + txt)
```
