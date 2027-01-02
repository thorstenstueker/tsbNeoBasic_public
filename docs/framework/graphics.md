# Graphics

Pictures and drawing are available in **every** project type: a console program can create
and save images, a web program can generate charts, a desktop program draws in `Paint` events.
Drawing is done by the runtime's own anti-aliased rasterizer; text uses the fonts installed on
the system.

* [Color](#color)
* [Picture](#picture)
* [Graphics](#graphics)
* [RGBSurface](#rgbsurface)
* [Vector shapes (Object2D)](#vector-shapes-object2d)
* [Barcode](#barcode)
* [MouseEvent](#mouseevent)
* [Rect, Point, Size](#rect-point-size)
* [OpenGL](#opengl)

---

## Color

`Color` is a value type holding red, green, blue and alpha (each 0–255). **Alpha 0 means
opaque**, 255 fully transparent.

### Creating colors

| Form | Example | Description |
|------|---------|-------------|
| Literal | `&cFF8000`, `&cFF800080` | `&c` followed by RRGGBB and optionally AA. |
| `RGB(r, g, b[, a])` | `RGB(255, 128, 0)` | From components. |
| `Color.RGB(r, g, b[, a])`, `Color.RGBA(r, g, b, a)` | | Same (2019r2). |
| `HSV(h, s, v[, alpha])`, `Color.HSV(h, s, v[, alpha])` | `HSV(0.5, 1, 1)` | From hue, saturation, value (each 0–1). |
| `CMY(c, m, y)` | `CMY(0, 1, 1)` | From cyan, magenta, yellow (each 0–1). |
| Named constants | `Color.Red` | `Black`, `White`, `Red`, `Green`, `Blue`, `Yellow`, `Cyan`, `Magenta`, `Orange`, `Purple`, `Brown`, `Gray`/`Grey`, `LightGray`, `DarkGray`, `Teal`, `Clear` (transparent). |

### Components

| Member | Type | Description |
|--------|------|-------------|
| `c.Red`, `c.Green`, `c.Blue`, `c.Alpha` | Integer | 0–255. |
| `c.Hue`, `c.Saturation`, `c.Value` | Double | HSV components, 0–1. |
| `c.Cyan`, `c.Magenta`, `c.Yellow` | Double | CMY components, 0–1. |

```basic
Dim accent As Color = HSV(0.58, 0.7, 0.9)
Dim shade As Color = RGB(accent.Red \ 2, accent.Green \ 2, accent.Blue \ 2)
Print Str(shade.Red) + "," + Str(shade.Green) + "," + Str(shade.Blue)
```

Desktop programs also have the system colors `TextColor`, `FillColor`, `HighlightColor`,
`DisabledTextColor`, `FrameColor`, `DarkBevelColor`, `LightBevelColor`, `DarkTingeColor`,
`LightTingeColor` (as global functions and as `Color.TextColor` …; they return the colors of the
light or dark look in effect), `IsDarkMode` and the color chooser `SelectColor` (see
[desktop.md](desktop.md#global-functions) and [appearance.md](appearance.md)).

---

## Picture

A `Picture` is an image: either loaded from a file or data (PNG, JPEG, GIF, BMP), or a pixel
picture created with `New Picture(width, height)` to draw on.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor(width As Integer, height As Integer)` | New pixel picture with an alpha channel, transparent at first. |
| Constructor | `Sub Constructor(width As Integer, height As Integer, depth As Integer)` | New pixel picture with a color depth, as in the original: white and opaque at first; its transparency is the `Mask`. |
| Open | `Shared Function Open(f As FolderItem) As Picture` | Loads an image file; raises `IOException` if it cannot be read. |
| FromData | `Shared Function FromData(data As String) As Picture` | Image from encoded bytes (e.g. a database BLOB); `Nil` if the bytes are no picture. Check pictures from foreign sources first, see [below](#pictures-from-foreign-sources). |
| Width, Height | `Property … As Integer` | Size in pixels. |
| Depth | `Computed Depth As Integer` (read-only) | The depth given to the constructor, otherwise 32. |
| HasAlphaChannel | `Computed HasAlphaChannel As Boolean` (read-only) | `True` for pictures with an alpha channel (no depth given, or loaded). |
| Graphics | `Computed Graphics As Graphics` (read-only) | Drawing surface (loaded images are decoded on first use). |
| RGBSurface | `Computed RGBSurface As RGBSurface` (read-only) | Pixel access. |
| Save | `Sub Save(f As FolderItem, format As Integer = 0, quality As Integer = -1)` | Writes the image: `Picture.SaveAsPNG` (0), `SaveAsJPEG` (1), `SaveAsWindowsBMP` (2), `SaveAsMostCompatible` (-2, keeps JPEG as JPEG, otherwise PNG). |
| Save | `Sub Save(f As FolderItem, format As Picture.Formats, quality As Integer = -1)` | 2019r2 form; `Picture.Formats.PNG`, `JPEG`, `BMP` (`GIF`, `TIFF`, `HEIF` are not written). |
| GetData | `Function GetData(format As String = "public.png", quality As Integer = -1) As String` | Encoded bytes; formats `Picture.FormatPNG`, `FormatJPEG`, `FormatBMP`. |
| ToData | `Function ToData(format As Picture.Formats, quality As Integer = -1) As MemoryBlock` | Same as MemoryBlock. |
| HorizontalResolution, VerticalResolution | `Property … As Integer = 72` | Stored DPI. |
| Mask | `Computed Mask As Picture` (read-only) | Pictures with a color depth: the transparency as a gray picture to draw on – black opaque, white transparent, gray in between (black at first). `Nil` for pictures with an alpha channel, as in the original. |
| CopyMask | `Function CopyMask() As Picture` | A copy of the mask; for a picture with an alpha channel a mask made from its transparency. |
| ApplyMask | `Function ApplyMask(m As Picture) As Picture` | A copy of the picture whose transparency is the mask `m`. |
| Transparent | `Property Transparent As Integer` | Pictures with a color depth: 1 makes white pixels transparent. |
| Objects | `Function Objects() As Group2D` | Vector shapes drawn over the picture's pixels whenever it is drawn or encoded (created on first use). |
| OpenVector | `Shared Function OpenVector(f As FolderItem) As Picture` | Reads an enhanced metafile (EMF) and draws it into a picture of its own size (its frame at 96 dpi): lines, curves, polygons, rectangles, ellipses, arcs, paths, text, bitmaps, pens, brushes, mapping modes, world transforms and clipping. Other vector files (PICT) give `Nil`, as the original on Linux and Windows. |
| CopyOSHandle | – | Returns `Nil` (no native image handles). |

### Pictures from foreign sources

Pictures that do not come from your own program (uploads, e-mail attachments, downloads, USB sticks) can be manipulated.
Up to 27.2.0 a GIF or BMP file with wrong sizes in its header can end the program in `Picture.FromData` and
`Picture.Open`; `Try … Catch` does not help. Check the bytes before: with the Add **tsbimagecheck**
(`TsbImageCheck.Check`, for web programs also as an uploader), or accept only PNG and JPEG, decided by the first bytes, not by
the file name (example in [web.md](web.md#webfileuploader)).

JPEG pictures in shades of grey (one color channel) are not decoded up to 27.2.0: `FromData` returns `Nil`. Save them
in color or as PNG.

The mask, `Transparent` and `Objects` are applied when the picture is drawn (`DrawPicture`) or
encoded (`Save`, `GetData`, web image views); the picture's own pixels keep their colors, so
the mask can be changed again later.

`quality` for JPEG is 0–100 (-1 = default).

Web programs also have `FolderItem.OpenAsPicture` and `DatabaseColumn.PictureValue`.

### Example: a bar chart as PNG file

```basic
Dim values() As Integer = Array(12, 30, 22, 41, 18)
Dim p As New Picture(320, 200)
Dim g As Graphics = p.Graphics
g.DrawingColor = Color.White
g.FillRectangle(0, 0, p.Width, p.Height)
For i As Integer = 0 To values.Ubound
  g.DrawingColor = HSV(i / 5, 0.6, 0.85)
  Dim h As Integer = values(i) * 4
  g.FillRectangle(20 + i * 60, 180 - h, 40, h)
  g.DrawingColor = Color.Black
  g.FontSize = 11
  g.DrawText(Str(values(i)), 30 + i * 60, 175 - h)
Next
p.Save(SpecialFolder.Temporary.Child("chart.png"), Picture.SaveAsPNG)
```

---

## Graphics

A `Graphics` object draws on a picture, or on a window, canvas or printer page in a `Paint`
event. Coordinates are in pixels, the origin is the top-left corner.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| Width, Height | `Integer` | Size of the drawing area. |
| ForeColor, DrawingColor | `Color` | Color for lines, shapes and text. |
| PenWidth, PenHeight, PenSize | `Integer` (default 1) | Line width. |
| TextFont, FontName | `String` (default "System") | Font family. "System" is the user interface font of the desktop (GTK's `gtk-font-name`, the Windows message font, the macOS system font); the font files are found with fontconfig (Linux), the Fonts registry key (Windows) or CoreText (macOS). As the toolkits lay out text, it is kerned on Linux and macOS (`kern` table and the GPOS `kern` feature; Windows controls draw with GDI, which does not kern), and its glyph advances are whole pixels on Linux and Windows. |
| TextSize, FontSize | `Double` (default 12) | Font size in points; 0 is the size of the user interface font. |
| Bold, Italic, Underline | `Boolean` | Text style. |
| AntiAlias | `Boolean` (default `True`) | Smooth edges of lines and shapes. `False`: every pixel is either drawn or not (no mixed colours at the edges); text is always smoothed. |
| Transparency | `Double` (default 0) | Lines, shapes and text are drawn this much transparent: 0 opaque … 100 invisible, on top of the colour's own alpha (pictures are drawn as they are). |
| ScaleX, ScaleY, TextUnit, FontUnit | – | Stored for compatibility. |
| Copies, FirstPage, LastPage, HorizontalResolution, VerticalResolution | – | Printing information. |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| DrawLine | `Sub DrawLine(x1 As Double, y1 As Double, x2 As Double, y2 As Double)` | Line. |
| DrawRect, DrawRectangle | `Sub DrawRectangle(x As Double, y As Double, w As Double, h As Double)` | Rectangle outline. |
| FillRect, FillRectangle | `Sub FillRectangle(x, y, w, h As Double)` | Filled rectangle. |
| DrawRoundRect, DrawRoundRectangle | `Sub DrawRoundRectangle(x, y, w, h As Double, arcWidth As Double, arcHeight As Double = -1)` | Rounded rectangle outline. |
| FillRoundRect, FillRoundRectangle | same | Filled rounded rectangle. |
| DrawOval, FillOval | `Sub DrawOval(x, y, w, h As Double)` | Ellipse in the given box. |
| DrawPolygon, FillPolygon | `Sub DrawPolygon(points() As Integer)` | Polygon; `points(1), points(2)` is the first x, y (index 0 is ignored). |
| ClearRect, ClearRectangle | `Sub ClearRectangle(x, y, w, h As Double)` | Makes an area transparent. |
| DrawString, DrawText | `Sub DrawText(s As String, x As Double, y As Double, wrapWidth As Double = 0, condense As Boolean = False)` | Text; `y` is the **baseline**. With `wrapWidth` > 0 text wraps. |
| StringWidth, TextWidth | `Function TextWidth(s As String) As Double` | Width of a text. |
| StringHeight, TextHeight | `Function TextHeight(s As String, wrapWidth As Double) As Double` | Height of wrapped text. |
| TextHeight, TextLineHeight | `Function TextHeight() As Double` | Height of one line. |
| TextAscent, FontAscent | `Function TextAscent() As Double` | Distance from top to baseline. |
| DrawPicture | `Sub DrawPicture(p As Picture, x As Double, y As Double, w As Double = -1, h As Double = -1, sx As Double = 0, sy As Double = 0, sw As Double = -1, sh As Double = -1)` | Draws a picture, optionally scaled and/or a part of it. |
| DrawObject | `Sub DrawObject(obj As Object2D, x As Double = 0, y As Double = 0)` | Draws vector shapes. |
| Pixel | `Pixel(x As Integer, y As Integer)` get/assign `Color` | Single pixel. |
| NextPage | `Sub NextPage()` | Printing: next page. |

Transformations and clipping apply to the drawing operations that follow, including text and
pictures. `Pixel` is not affected: it always uses the pixel coordinates of the picture.

| Member | Signature | Description |
|--------|-----------|-------------|
| Translate | `Sub Translate(dx As Double, dy As Double)` | Moves the origin. |
| Rotate | `Sub Rotate(angle As Double, cx As Double = 0, cy As Double = 0)` | Rotates by `angle` (radians) around the point (`cx`, `cy`). |
| Scale | `Sub Scale(sx As Double, sy As Double)` | Scales the coordinates. |
| ClipToRectangle | `Sub ClipToRectangle(x As Double, y As Double, w As Double, h As Double)` | Draws only inside this rectangle (given in the current coordinates). It replaces an earlier clip rectangle; it does not narrow it. |
| Clip | `Function Clip(x As Integer, y As Integer, w As Integer, h As Integer) As Graphics` | A new `Graphics` on the same pixels whose origin is at (`x`, `y`) and which draws only inside `w` × `h`. It starts with this object's colour, pen, font settings and transformation. |
| SaveState | `Sub SaveState()` | Saves the transformation, the clip rectangle, `ForeColor`, `PenWidth`, `PenHeight` and `TextSize`. |
| RestoreState | `Sub RestoreState()` | Restores the state last saved (states nest). Without a saved state it does nothing. `Bold`, `Italic` and `TextFont` are not part of the saved state. |

`DrawCautionIcon`, `DrawNoteIcon` and `DrawStopIcon` draw the alert icons (32 × 32 pixels at
`x`, `y`): a yellow triangle with "!", a blue circle with "i", a red octagon with "×". They look
the same on every system.
`Handle` returns `Nil`/0.

```basic
// centred label in a box
Sub DrawBadge(g As Graphics, x As Integer, y As Integer, label As String)
  g.FontSize = 14
  g.Bold = True
  Dim w As Double = g.TextWidth(label) + 16
  Dim h As Double = g.TextHeight + 8
  g.DrawingColor = &c2E7D32
  g.FillRoundRectangle(x, y, w, h, 10)
  g.DrawingColor = Color.White
  g.DrawText(label, x + 8, y + 4 + g.TextAscent)
End Sub
```

---

## RGBSurface

Direct pixel access to a picture (`p.RGBSurface`).

| Member | Signature | Description |
|--------|-----------|-------------|
| Pixel | `Pixel(x As Integer, y As Integer)` get/assign `Color` | Read or write a pixel. |
| GetPixel / SetPixel | `Function GetPixel(x, y) As Color` / `Sub SetPixel(x, y, c As Color)` | Same. |
| FloodFill | `Sub FloodFill(x As Integer, y As Integer, c As Color)` | Fills the area of pixels with the color of (`x`, `y`) that is connected to it (left, right, up, down) with `c`. |
| Transform | `Sub Transform(map() As Integer)`, `Sub Transform(redMap() As Integer, greenMap() As Integer, blueMap() As Integer)` | Every red, green and blue value `v` (0–255) becomes `map(v)`; with three tables, one per channel. Missing entries keep their value. |

```basic
// convert to gray
Dim s As RGBSurface = p.RGBSurface
For y As Integer = 0 To p.Height - 1
  For x As Integer = 0 To p.Width - 1
    Dim c As Color = s.Pixel(x, y)
    Dim l As Integer = (c.Red * 30 + c.Green * 59 + c.Blue * 11) \ 100
    s.Pixel(x, y) = RGB(l, l, l, c.Alpha)
  Next
Next
```

---

## Vector shapes (Object2D)

Shapes are objects with a position that can be drawn with `Graphics.DrawObject`. All derive
from `Object2D`.

### Object2D

| Property | Type (default) | Description |
|----------|----------------|-------------|
| X, Y | `Double` | Position (for most shapes: the centre). |
| Rotation | `Double` | Rotation in radians about the object's position (`X`, `Y`), clockwise on the screen. |
| Scale | `Double` (1) | Scale factor. |
| FillColor | `Color` | Fill color. |
| Fill, FillOpacity | `Double` (100) | Fill opacity in percent (two names of one property; 0: no fill). |
| BorderColor | `Color` | Outline color. |
| Border, BorderOpacity | `Double` (100) | Outline opacity in percent (two names of one property; 0: no outline). |
| BorderWidth | `Double` (1) | Outline width. |
| Contains | `Function Contains(px As Double, py As Double) As Boolean` | Hit test. |

### Shape classes

| Class | Additional members |
|-------|--------------------|
| `RectShape` | `Width`, `Height` |
| `RoundRectShape` | `CornerWidth`, `CornerHeight` |
| `OvalShape` | (as RectShape) |
| `ArcShape` | `StartAngle`, `ArcAngle` (radians; 0 points to the right, angles grow clockwise on the screen, the default -1.57 points up), `Segments` (straight pieces, 0: smooth). Filled as a wedge from the centre; the border follows the curve. |
| `StringShape`, `TextShape` | `Text`/`Value`, `TextFont`/`FontName`, `TextSize`/`FontSize`, `Bold`, `Italic`, `Underline`, `HorizontalAlignment`, `VerticalAlignment`, `Alignment` (`AlignLeft`, `AlignCenter`, `AlignRight`) |
| `PixmapShape` | `Image`, `SourceLeft`, `SourceTop`, `SourceWidth`, `SourceHeight`, `Width`, `Height`; `Constructor(p As Picture)` |
| `CurveShape` | `X2`, `Y2`, `ControlX`, `ControlY`, `Order` (0: a straight line from `X`, `Y` to `X2`, `Y2`; 1 or more: a curve bent towards the control point, a quadratic Bézier curve) |
| `FigureShape` | `AddLine(x1, y1, x2, y2)`, `AddCurve(x1, y1, x2, y2, cx1, cy1[, cx2, cy2])` (a cubic Bézier curve with two control points; without the second one, both 0, a quadratic one); the pieces form a closed figure |
| `Group2D`, `Vector2D` | `Append`/`AddObject`, `Insert`, `Remove`, `Count`, `Item`/`ObjectAt` |

`Contains(x, y)` tells whether a point is inside a shape: the rectangle, the rounded rectangle without its cut corners, the oval, the wedge of an arc, the closed figure (even-odd rule), any object of a group (their positions are relative to the group), a pixmap's rectangle; a curve and a text contain no point.

```basic
Dim dial As New Group2D
Dim face As New OvalShape
face.Width = 100
face.Height = 100
face.FillColor = &cF5F5F5
face.BorderColor = &c333333
dial.AddObject(face)
Dim hand As New RectShape
hand.Width = 4
hand.Height = 45
hand.Y = -20
hand.FillColor = &cC62828
dial.AddObject(hand)

Dim p As New Picture(120, 120)
p.Graphics.DrawObject(dial, 60, 60)
```

---

## Barcode

Barcodes and QR codes as pictures, in every project type except ESP32. In PDF documents and
reports use [the function `barcode` or the element `ReportBarcode`](pdf.md#barcodes-and-qr-codes).

```basic
Dim code As New Barcode(Barcode.Types.EAN13, "400638133393")
Dim p As Picture = code.ToPicture          // with the light margin and the text 4006381333931
Dim qr As New Barcode(Barcode.Types.QRCode, "https://example.com", Barcode.ErrorCorrections.High)
qr.Draw(g, 20, 20, 120, 120)               // in a Paint event, in the ForeColor
```

| Type (`Barcode.Types`) | Contents |
|---|---|
| `EAN13`, `EAN8`, `UPCA` | 12, 7 or 11 digits: the check digit is added; with the check digit (13, 8, 12): it is checked |
| `Code128` | up to 80 ASCII characters |
| `Code39` | up to 80 characters: capital letters, digits, space and `- . $ / + %`; no check character. Readers set to "full ASCII" take `$ / + %` before a letter as a small letter or another character |
| `ITF` | an even number of digits (at most 80); no check digit is added |
| `QRCode` | any text (UTF-8) or bytes, up to 2,953 bytes, 4,296 capital letters and digits or 7,089 digits with the lowest error correction |
| `DataMatrix` | any text (UTF-8) or bytes, up to 1,555 bytes or 3,116 digits. No GS1 marks (FNC1) |

| Member | Signature | Description |
|---|---|---|
| Constructor | `Sub Constructor(type As Barcode.Types, data As String, errorCorrection As Barcode.ErrorCorrections = Medium)` | Makes the code; `InvalidArgumentException` when the type cannot hold the data. The error correction (`Low`, `Medium`, `Quartile`, `High`: about 7, 15, 25, 30 %) is only for QR codes. |
| Type, Data | read-only | What was given. |
| Text | `Computed Text As String` (read-only) | The text below the bars, with the check digit. |
| Columns, Rows | `Computed … As Integer` (read-only) | Size in modules (the thinnest bar is one module) without the light margin; codes of bars have one row. |
| Module | `Function Module(column As Integer, row As Integer = 0) As Boolean` | Is the module dark? |
| ToPicture | `Function ToPicture(moduleSize As Integer = 4, barHeight As Integer = 0, showText As Boolean = True) As Picture` | A black and white picture with the light margin; `moduleSize`: pixels per module, `barHeight` in pixels (0: a usual height). |
| Draw | `Sub Draw(g As Graphics, x As Double, y As Double, width As Double, height As Double)` | Draws the dark modules into the rectangle, in whole pixels per module if it is large enough. Leave a light margin around it (10 modules beside bars, 4 around a QR code). |

Do not scale the picture by fractions: the bars would get uneven. Print it or show it at its size.

---

## MouseEvent

Describes a mouse event (web controls pass it as `Details`).

| Property | Type | Description |
|----------|------|-------------|
| X, Y | `Integer` | Position. |
| Button | `Integer` | `MouseEvent.LeftMouseButton` (0), `MiddleMouseButton` (1), `RightMouseButton` (2). |
| ClickCount | `Integer` | 1 for a single click, 2 for a double click. |
| ShiftKey, AltKey, ControlKey, MetaKey | `Boolean` | Modifier keys. |

---

## Rect, Point, Size

Geometry helpers.

| Class | Members |
|-------|---------|
| `Rect` | `Left`, `Top`, `Width`, `Height`, `Right`, `Bottom`, `Origin As Point`, `Size As Size`, `Center As Point`; `Constructor(l, t, w, h)`, `Union(r)`, `Intersection(r)`, `Contains(p As Point)`, `Intersects(r)`, `Clone`, `Offset(dx, dy)` |
| `Point` | `X`, `Y`; `Constructor(x, y)`, `DistanceTo(p)`, `Clone` |
| `Size` | `Width`, `Height`; `Constructor(w, h)` |

---

## OpenGL

The module `OpenGL` gives access to OpenGL 1.0–1.3 (with the ARB imaging subset): all `gl…`
functions and `GL_…` constants of that version, called with the module prefix
(`OpenGL.glClear(OpenGL.GL_COLOR_BUFFER_BIT)`). The system's OpenGL library (`libGL.so.1`,
`opengl32.dll` or the macOS OpenGL framework) is loaded when the program starts using it.

Desktop programs draw with OpenGL inside an `OpenGLSurface` control (see
[desktop.md](desktop.md#openglsurface)): put the drawing code in its `Render` event; the
surface makes its context current before raising it.

```basic
Handles Function Surface1.Render() As Boolean
  OpenGL.glClearColor(0.1, 0.1, 0.15, 1.0)
  OpenGL.glClear(OpenGL.GL_COLOR_BUFFER_BIT)
  OpenGL.glBegin(OpenGL.GL_TRIANGLES)
  OpenGL.glColor3f(1, 0, 0)
  OpenGL.glVertex2f(-0.6, -0.5)
  OpenGL.glColor3f(0, 1, 0)
  OpenGL.glVertex2f(0.6, -0.5)
  OpenGL.glColor3f(0, 0, 1)
  OpenGL.glVertex2f(0, 0.6)
  OpenGL.glEnd
  Return True
End Function
```

Functions that take arrays (`glVertex3fv`, `glGetFloatv`, …) expect a `Ptr`; pass a
`MemoryBlock` of the right size.
