# tsbMultimedia – Referenz

## Klassen und Module

| Name | Zweck |
|---|---|
| `AudioPlayer` | Einen `AudioBuffer` oder eine WAV-Datei abspielen |
| `AudioRecorder` | In einen `AudioBuffer` aufnehmen |
| `AudioBridge` | Eingang direkt auf einen Ausgang leiten |
| `AudioOutput`, `AudioInput` | Fortlaufende Ströme für eigene Daten |
| `AudioDevices`, `AudioDeviceInfo` | Geräteliste und Standardgeräte |
| `AudioBuffer` | Ton im Speicher: 16 Bit, beliebige Abtastrate und Kanalzahl |
| `WaveFile` | WAV lesen (8/16/24/32 Bit, Float, A-law, µ-law) und schreiben (16 Bit) |
| `ToneGenerator` | Töne, Tastentöne (DTMF), Klingel- und Ruftöne |
| `AudioSystem` | Programmname, Takt, Start und Stop |
| `EchoCanceller` | Echo-Unterdrückung, nur Linux |

Intern: `AudioDriver`, `PulseDriver`, `WinmmDriver`, `OpenALDriver`, `PulseServer`, `PulseAPI`,
`WinmmAPI`, `OpenALAPI`, `AudioPumpClient`, `AudioPumpTimer`.

## AudioPlayer

| Member | Bedeutung |
|---|---|
| `Play(buf) As Boolean`, `PlayFile(f) As Boolean` | startet; bei `False` steht der Grund in `LastError` |
| `Stop` | sofort aus, `Finished` kommt nicht |
| `Looping`, `Volume` (1.0 = unverändert), `IsPlaying`, `PositionMs` | |
| `Device` | `AudioDeviceInfo.Name`, `""` = Standardgerät |
| `LatencyMs` (500) | Reserve, falls das Programm kurz nicht zum Zug kommt |
| Ereignisse `Finished`, `Error(message)` | |

## AudioRecorder

`Start As Boolean`, `Stop`, `Recording As AudioBuffer`, `SampleRate` (48000), `Channels` (1),
`MaxDurationMs` (0 = ohne Grenze), `Device`. Ereignisse `LevelChanged(level)` (0…1), `Stopped`,
`Error(message)`.

## AudioOutput und AudioInput

```basic
Property Speaker As AudioOutput

Speaker = New AudioOutput(48000, 1)        ' Abtastrate, Kanäle
AddHandler Speaker.NeedData, AddressOf OnNeedData
If Not Speaker.Open Then MsgBox(Speaker.LastError)

Sub OnNeedData(sender As AudioOutput, frames As Integer)
  sender.Write(NextPiece(frames))          ' ein AudioBuffer; andere Formate werden umgerechnet
End Sub
```

- `AudioOutput`: `Open`, `Close`, `Write(buf)`, `WriteBytes(data)`, `Pause`, `Resume`, `Flush`,
  `Drain` (danach Ereignis `Drained`), `Gain`, `Mute`, `LatencyMs` (60), `MaxQueueMs`, `QueuedMs`,
  `FramesWritten`, `DroppedFrames`, `ActualDevice`.
- `AudioInput`: `Open`, `Close`, `Pause`, `Resume`, Ereignis `DataAvailable(buf)`, `FragmentMs` (20),
  `Gain`, `Mute`, `Level`, `RmsLevel`, `FramesRead`, `ActualDevice`.
- Beide melden `Error(message)`, wenn der Strom abbricht, und sind danach geschlossen.

## AudioBridge

`Start As Boolean`, `Stop`, `InputDevice`, `OutputDevice`, `SampleRate` (16000), `Channels` (1), `Gain`,
`Mute`, `Level`, `IsRunning`, `DroppedFrames`, Ereignis `Error(message)`. `MaxDelayMs` (40) begrenzt die
Verzögerung, älterer Ton wird verworfen. Unter Windows und macOS gelten mindestens 100 ms.

## AudioDevices

`Outputs`, `Inputs(includeMonitors = False)`, `DefaultOutputName`, `DefaultInputName`,
`FindOutput(name)`, `FindInput(name)`, `IsAvailable`, `LastError`. Die Liste wird bei jedem Aufruf
neu gelesen. In Einstellungen `Name` speichern, dem Benutzer `Description` zeigen.

## Unterschiede der Systeme

| | Linux | Windows | macOS |
|---|---|---|---|
| Kanäle | 1–8 | 1–2 | 1–2 |
| kleinste Ausgabe-Latenz | 5 ms | 40 ms | 30 ms |
| Gerätenamen | vollständig | auf 31 Zeichen gekürzt, gleiche mit `#2` | vollständig |
| `AudioDeviceInfo` | alle Felder | Name, Standard, Kanäle | Name, Standard |
| `StreamName`, `MediaRole`, `ApplicationName` | im Mixer sichtbar | ohne Wirkung | ohne Wirkung |
| Echo-Unterdrückung | ja | nein (`Enable` gibt `False`) | nein (`Enable` gibt `False`) |
| Gerät wird entfernt | `Error` | `Error` beim nächsten Schreiben oder Lesen | kann unbemerkt bleiben |

**macOS und das Mikrofon:** macOS fragt den Benutzer um Erlaubnis. Programme im Terminal benutzen die
Erlaubnis des Terminals. Ein eigenes `.app`-Bündel braucht `NSMicrophoneUsageDescription` in seiner
`Info.plist`, sonst bleibt die Aufnahme still.

## Hinweise für KI-Assistenten

- Player, Recorder und Ströme als **Eigenschaft** halten, nie nur lokal: der Destruktor schließt sie.
- `Open`, `Start` und `Play` geben `False` zurück, sie werfen keine Ausnahme. Immer prüfen.
- In Konsolenprogrammen mit `App.DoEvents(5)` warten, nicht mit einer leeren Schleife.
- Kein Gerät fest eintragen. `""` ist das Standardgerät.
- `AudioSystem.Backend` ist nur für Tests.
