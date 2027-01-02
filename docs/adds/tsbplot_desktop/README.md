# tsbPlot – Messwerte plotten für tsbNeoBasic

Prelude-Erweiterung für **tsbNeoBasic** (ab 27.0.0), aufgebaut wie tsbPostgres und die anderen
tsbNeoAdds: reiner tsbNeoBasic-Quelltext, der Ordner wird ins Projekt gelegt und beim Bauen fest ins
Programm übersetzt. Kein Installer, keine DLL, kein JavaScript.

tsbPlot zeichnet Messwerte über der Zeit: X- und Y-Skala festlegbar, eine oder mehrere
Messwertlinien, zwei Modi:

| Modus | Verhalten |
|---|---|
| **Scope** (`TsbPlot.ModeScope`) | wie ein Oszilloskop: die Linien werden immer vom Anfang bis zum Ende der X-Skala geschrieben. Am Ende beginnt der Strahl wieder am Anfang und überschreibt den vorigen Durchlauf (mit einer kleinen Lücke vor dem Strahl) – oder löscht das Bild (`ScopeClearOnWrap`). |
| **Zeit** (`TsbPlot.ModeTime`) | die Linien laufen vom Beginn der Messung bis zum Messzeitende (dem neuesten Wert). Läuft die Messung über die X-Skala hinaus: Fenster scrollt mit (`TimeScroll`), Skala wächst (`TimeExpand`) oder Skala bleibt fest (`TimeFixed`). |

Messwerte werden jederzeit hinzugefügt: einzeln mit fester Abtastrate (`Add`), mit eigener Zeit
(`AddPoint`) oder für alle Linien auf einmal (`AddValues`, `AddValuesAt`).

![Desktop, Scope-Modus](docs/img/desktop-scope.png)

## Drei Pakete

| Paket | Steuerelement | Projektart |
|---|---|---|
| **tsbPlot_Desktop** | `TsbPlotView` (`Inherits Canvas`), Cursor folgt der Maus | Desktop; in Konsolen-Projekten `TsbPlotView.tsbnb` löschen und mit `TsbPlot` Bilder erzeugen |
| **tsbPlot_Web** | `TsbWebPlotView` (`Inherits WebImageView`), Klick setzt den Cursor | Web |
| **tsbPlot_Mobile** | `TsbMobilePlotView` (`Inherits MobileCanvas`), Cursor folgt dem Finger | Mobile (Android, iOS) |

Alle drei enthalten denselben Zeichenkern `TsbPlot` und `TsbPlotTrace`: Ein Plot sieht im Browser
und auf dem Telefon so aus wie am Desktop. **Darum gehören nie zwei tsbPlot-Pakete in dasselbe
Projekt** (die Klassen gäbe es doppelt). tsbPlot verträgt sich mit tsbdesktopchart/tsbwebchart (keine
gleichen Klassennamen).

| Web | Mobile (Android, Finger auf dem Plot) |
|---|---|
| ![Web, Zeit-Modus](docs/img/web-time.png) | ![Mobile](docs/img/mobile-scope.png) |

## Einbinden

1. Die Zip des Pakets (`dist/tsbPlot_Desktop-<version>.zip`, `…_Web…`, `…_Mobile…`) **im
   Projektordner** entpacken, also neben der `.tsbnbproj`.
2. Ein Steuerelement auf das Fenster / die Seite / den Screen setzen:

```text
Control Plot1 As TsbPlotView          ' Desktop
Control Plot1 As TsbWebPlotView       ' Web
Control Plot1 As TsbMobilePlotView    ' Mobile
```

3. Bauen. Neue Version: Ordner des Pakets löschen, neue Zip entpacken, neu bauen.

## Schnellstart

```basic
Handles Sub Opening()
  Var p As TsbPlot = Plot1.Plot
  p.Mode = TsbPlot.ModeScope          ' oder TsbPlot.ModeTime
  p.SetXScale(0, 10)                  ' X: 0 … 10 s
  p.SetYScale(-6, 6)                  ' Y: -6 … 6 V   (oder p.YAutoScale = True)
  p.XTitle = "Zeit [s]"
  p.YTitle = "Spannung [V]"
  Var u1 As TsbPlotTrace = p.AddTrace("U1", "V")
  Var u2 As TsbPlotTrace = p.AddTrace("U2", "V")
  u1.SampleInterval = 0.01            ' 100 Werte pro Sekunde
  u2.SampleInterval = 0.01
End Sub

Handles Sub Ticker.Action()           ' Timer (Desktop, Mobile) oder WebTimer (Web)
  Plot1.Plot.AddValues(LeseKanal(1), LeseKanal(2))   ' je Linie ein Wert
  Plot1.Invalidate
End Sub
```

Werte mit eigener Zeit (z. B. Zeitstempel des Messgeräts in Sekunden seit Start):

```basic
u1.AddPoint(t, wert)                  ' t darf nicht kleiner als u1.LastTime sein
Plot1.Plot.AddValuesAt(t, w1, w2)     ' alle Linien zur selben Zeit
```

Die Zeit ist eine Zahl in der Einheit der X-Skala (meist Sekunden). Für Echtzeit:
`(System.Microseconds - start) / 1000000`.

## Dokumentation

| Datei | Inhalt |
|---|---|
| [docs/referenz.md](docs/referenz.md) | alle Klassen und Member, Modi im Detail, Steuerelemente je Plattform |
| ROADMAP.md | Stand, Entscheidungen, Grenzen, Funde mit Risikobewertung |

## Aufbau des Repositorys

| Ordner/Datei | Inhalt |
|---|---|
| `Source/Core/` | **Master** des Zeichenkerns: `TsbPlot.tsbnb`, `TsbPlotTrace.tsbnb` |
| `Source/Desktop/`, `Source/Web/`, `Source/Mobile/` | die Steuerelemente je Plattform |
| `Tests/CoreTest/` | Konsolen-Testprojekt (`@Test`) des Kerns und Beispielbilder |
| `Examples/Desktop|Web|Mobile/01_Messung/` | Beispiel je Plattform: zwei Linien, 100 Werte/s, Moduswahl |
| `tools/sync.sh` | kopiert `Source/` in Tests und Beispiele (deren `Plot/`-Ordner nie von Hand ändern) |
| `tools/package.sh` | baut die drei Pakete nach `dist/` |
| `tools/screenshots.sh`, `tools/webshot.py` | Bilder für die Doku (`docs/img/`) |
| `tools/liesmich/` | Vorlagen der `LIESMICH.md` je Paket |

## Testen und bauen

```sh
tools/sync.sh                                        # Source/ → Tests und Beispiele
tsbneobasic test Tests/CoreTest                      # Tests des Kerns
Tests/run-tests.sh                                   # dazu Bedienung am Desktop und in Chrome
tsbneobasic run Tests/CoreTest -- /tmp/plots         # Beispielbilder aller Modi als PNG
tsbneobasic build Examples/Desktop/01_Messung
tsbneobasic build Examples/Web/01_Messung
tsbneobasic build Examples/Mobile/01_Messung --target android
tools/package.sh 27.0.0                              # dist/tsbPlot_*-27.0.0.zip + SHA256SUMS
```

Mobile-Projekte laufen nur auf Gerät, Android-Emulator oder iOS-Simulator, nicht als Desktop-Fenster.
