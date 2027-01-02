# tsbmultimedia – sound for tsbNeoBasic (Prelude extension)

Version 27.0.0 (since 2026-12-30, previously 1.0.0) · requirement: tsbNeoBasic 27.0.0 or newer · project types: console, Desktop, Web (sound on the server) · Linux, Windows x64, macOS

Playing, recording, passing through, device selection, levels, tones and WAV files, with the same
classes on all three systems. **State of testing:** Linux completely, Windows under Wine, macOS
only built (see `ROADMAP.md`).

## Including it

Copy the folder `tsbmultimedia/` from `addInstall/` into the project folder (next to the `.tsbnbproj`).
tsbNeoBasic automatically compiles every `.tsbnb` file below the project folder.

```basic
Property Player As AudioPlayer            ' as a property, not local

Player = New AudioPlayer
If Not Player.Play(ToneGenerator.Note(880, 400)) Then MsgBox(Player.LastError)
```

## Dependencies

- **Requires:** no other module. Linux: `libpulse` and `pactl` (package `pulseaudio-utils`).
- Not together with `lib/tsbMultimedia` from tsbAndroidPhone (the same class names).
- Gets along with all other tsbNeoAdds modules.

## Documentation

| File | Content |
|---|---|
| `README.en.md` | overview, quick start |
| `docs/referenz.en.md` | all classes, differences between the systems |
| `ROADMAP.md` | state, decisions, limits, open points |

Note for AI assistants: before writing code with tsbmultimedia, read `docs/referenz.en.md` (section “Notes
for AI assistants”).

Not included: tests (see source folder `tsbMultimedia/` in tsbNeoAdds).
