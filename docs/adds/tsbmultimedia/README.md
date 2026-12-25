# tsbMultimedia – Ton für tsbNeoBasic

Abspielen, Aufnehmen, Durchleiten, Geräteauswahl, Pegel, Töne und WAV-Dateien. Dieselben Klassen
auf drei Systemen, ohne mitgelieferte Bibliothek:

| System | Tonsystem | Voraussetzung |
|---|---|---|
| Linux | PulseAudio oder PipeWire (`pipewire-pulse`) | `libpulse`, für die Geräteliste `pactl` (Paket `pulseaudio-utils`) |
| Windows x64 | winmm | nichts |
| macOS | OpenAL | nichts |

## Schnellstart

```basic
' Feld des Fensters, nicht lokal: der Ton endet mit dem Objekt
Property Player As AudioPlayer
Property Recorder As AudioRecorder

Player = New AudioPlayer
If Not Player.Play(ToneGenerator.Note(880, 400)) Then MsgBox(Player.LastError)

Recorder = New AudioRecorder
Recorder.MaxDurationMs = 5000
If Not Recorder.Start Then MsgBox(Recorder.LastError)
' später:
Recorder.Stop
WaveFile.Save(Recorder.Recording, SpecialFolder.Documents.Child("aufnahme.wav"))
```

Alles läuft auf dem Haupt-Thread über einen Timer. Desktop-Programme brauchen dafür nichts zu tun,
Konsolenprogramme müssen `App.DoEvents` aufrufen. In Web-Programmen spielt der Ton auf dem **Server**.

Alle Klassen: [docs/referenz.md](docs/referenz.md). Stand, Grenzen, Tests: ROADMAP.md.
