# tsbMultimedia – sound for tsbNeoBasic

Playing, recording, passing through, device selection, levels, tones and WAV files. The same classes
on three systems, without a supplied library:

| System | Sound system | Requirement |
|---|---|---|
| Linux | PulseAudio or PipeWire (`pipewire-pulse`) | `libpulse`, for the device list `pactl` (package `pulseaudio-utils`) |
| Windows x64 | winmm | nothing |
| macOS | OpenAL | nothing |

## Quick start

```basic
' field of the window, not local: the sound ends with the object
Property Player As AudioPlayer
Property Recorder As AudioRecorder

Player = New AudioPlayer
If Not Player.Play(ToneGenerator.Note(880, 400)) Then MsgBox(Player.LastError)

Recorder = New AudioRecorder
Recorder.MaxDurationMs = 5000
If Not Recorder.Start Then MsgBox(Recorder.LastError)
' later:
Recorder.Stop
WaveFile.Save(Recorder.Recording, SpecialFolder.Documents.Child("aufnahme.wav"))
```

Everything runs on the main thread via a timer. Desktop programs need to do nothing for this,
console programs must call `App.DoEvents`. In web programs the sound plays on the **server**.

All classes: [docs/referenz.en.md](docs/referenz.en.md). State, limits, tests: ROADMAP.md.
