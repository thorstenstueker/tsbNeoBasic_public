# tsbMultimedia – reference

## Classes and modules

| Name | Purpose |
|---|---|
| `AudioPlayer` | play an `AudioBuffer` or a WAV file |
| `AudioRecorder` | record into an `AudioBuffer` |
| `AudioBridge` | pass an input directly to an output |
| `AudioOutput`, `AudioInput` | continuous streams for your own data |
| `AudioDevices`, `AudioDeviceInfo` | device list and default devices |
| `AudioBuffer` | sound in memory: 16 bit, any sample rate and number of channels |
| `WaveFile` | read WAV (8/16/24/32 bit, float, A-law, µ-law) and write (16 bit) |
| `ToneGenerator` | tones, keypad tones (DTMF), ringing and ringback tones |
| `AudioSystem` | program name, clock, start and stop |
| `EchoCanceller` | echo cancellation, Linux only |

Internal: `AudioDriver`, `PulseDriver`, `WinmmDriver`, `OpenALDriver`, `PulseServer`, `PulseAPI`,
`WinmmAPI`, `OpenALAPI`, `AudioPumpClient`, `AudioPumpTimer`.

## AudioPlayer

| Member | Meaning |
|---|---|
| `Play(buf) As Boolean`, `PlayFile(f) As Boolean` | starts; on `False` the reason is in `LastError` |
| `Stop` | off immediately, `Finished` does not come |
| `Looping`, `Volume` (1.0 = unchanged), `IsPlaying`, `PositionMs` | |
| `Device` | `AudioDeviceInfo.Name`, `""` = default device |
| `LatencyMs` (500) | reserve in case the program briefly does not get its turn |
| events `Finished`, `Error(message)` | |

## AudioRecorder

`Start As Boolean`, `Stop`, `Recording As AudioBuffer`, `SampleRate` (48000), `Channels` (1),
`MaxDurationMs` (0 = without limit), `Device`. Events `LevelChanged(level)` (0…1), `Stopped`,
`Error(message)`.

## AudioOutput and AudioInput

```basic
Property Speaker As AudioOutput

Speaker = New AudioOutput(48000, 1)        ' sample rate, channels
AddHandler Speaker.NeedData, AddressOf OnNeedData
If Not Speaker.Open Then MsgBox(Speaker.LastError)

Sub OnNeedData(sender As AudioOutput, frames As Integer)
  sender.Write(NextPiece(frames))          ' an AudioBuffer; other formats are converted
End Sub
```

- `AudioOutput`: `Open`, `Close`, `Write(buf)`, `WriteBytes(data)`, `Pause`, `Resume`, `Flush`,
  `Drain` (followed by the event `Drained`), `Gain`, `Mute`, `LatencyMs` (60), `MaxQueueMs`, `QueuedMs`,
  `FramesWritten`, `DroppedFrames`, `ActualDevice`.
- `AudioInput`: `Open`, `Close`, `Pause`, `Resume`, event `DataAvailable(buf)`, `FragmentMs` (20),
  `Gain`, `Mute`, `Level`, `RmsLevel`, `FramesRead`, `ActualDevice`.
- Both report `Error(message)` if the stream breaks off, and are closed afterwards.

## AudioBridge

`Start As Boolean`, `Stop`, `InputDevice`, `OutputDevice`, `SampleRate` (16000), `Channels` (1), `Gain`,
`Mute`, `Level`, `IsRunning`, `DroppedFrames`, event `Error(message)`. `MaxDelayMs` (40) limits the
delay, older sound is discarded. On Windows and macOS at least 100 ms apply.

## AudioDevices

`Outputs`, `Inputs(includeMonitors = False)`, `DefaultOutputName`, `DefaultInputName`,
`FindOutput(name)`, `FindInput(name)`, `IsAvailable`, `LastError`. The list is read anew on every call.
Store `Name` in settings, show `Description` to the user.

## Differences between the systems

| | Linux | Windows | macOS |
|---|---|---|---|
| channels | 1–8 | 1–2 | 1–2 |
| smallest output latency | 5 ms | 40 ms | 30 ms |
| device names | complete | truncated to 31 characters, identical ones with `#2` | complete |
| `AudioDeviceInfo` | all fields | name, default, channels | name, default |
| `StreamName`, `MediaRole`, `ApplicationName` | visible in the mixer | no effect | no effect |
| echo cancellation | yes | no (`Enable` returns `False`) | no (`Enable` returns `False`) |
| device is removed | `Error` | `Error` on the next write or read | can go unnoticed |

**macOS and the microphone:** macOS asks the user for permission. Programs in the terminal use the
permission of the terminal. Your own `.app` bundle needs `NSMicrophoneUsageDescription` in its
`Info.plist`, otherwise the recording stays silent.

## Notes for AI assistants

- Keep players, recorders and streams as a **property**, never only locally: the destructor closes them.
- `Open`, `Start` and `Play` return `False`, they do not raise an exception. Always check.
- In console programs, wait with `App.DoEvents(5)`, not with an empty loop.
- Do not hard-code a device. `""` is the default device.
- `AudioSystem.Backend` is only for tests.
