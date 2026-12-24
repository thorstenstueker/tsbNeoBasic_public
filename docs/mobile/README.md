# Mobile apps (Android and iOS)

A **mobile project** is an app for phones and tablets. One project builds for Android and
for iOS from the same source. You write it in the same BASIC language as desktop, web and
console programs, with screens and controls that are designed in the IDE's layout designer.

* [What a mobile app is made of](#what-a-mobile-app-is-made-of)
* [How it works](#how-it-works)
* [Requirements](#requirements)
* [Quick start](#quick-start)
* [A project by hand](#a-project-by-hand)
* [The other pages](#the-other-pages)

---

## What a mobile app is made of

| Part | Class | Described in |
|---|---|---|
| The application | `App`, a subclass of `MobileApplication` | [user-interface.md](user-interface.md#the-application) |
| Screens | subclasses of `MobileScreen`, one item file each | [user-interface.md](user-interface.md#screens-and-navigation) |
| Controls | `MobileButton`, `MobileLabel`, `MobileTextField`, `MobileTextArea`, `MobilePopupMenu`, `MobileCanvas`, `MobileTable`, `MobileTabBar`, … | [user-interface.md](user-interface.md#controls) |
| Messages | `MobileMessageBox` (dialog or action sheet), toasts | [user-interface.md](user-interface.md#messages-and-toasts) |
| Hardware | `MobileLocation`, `MobileSensor`, `MobileImagePicker`, `MobileBluetoothLE`, `MobileBluetooth`, `MobileDevice`, `MobilePermissions` | [hardware.md](hardware.md) |

Everything else of the framework works in mobile apps too: strings, `Dictionary`, JSON,
`MemoryBlock`, `Picture` and `Graphics`, `Timer`, `Thread`, sockets, `URLConnection`,
the database interface and so on (see the [framework reference](../framework/README.md)).

## How it works

- **Native code.** The app is compiled to machine code for the phone's processor, exactly
  like a desktop program. On Android it becomes a shared library inside an APK, on iOS
  the program inside an `.app` bundle. You do not write, and do not need, any Java, Kotlin,
  Swift or Objective-C code.
- **An own, drawn user interface.** The controls are not the system's widgets. The runtime
  lays them out, draws them with the graphics processor (OpenGL ES) and handles touches
  itself. Because of that, an app looks and behaves the same on Android and on iOS: rounded
  cards, filled and tonal buttons, switches, lists in rounded sections, a navigation bar
  with a back arrow, sliding screen transitions, ripples, toasts.
- **Light and dark.** The look follows the system's light or dark theme, and switches when
  the user changes it while the app runs. The accent color (buttons, switches, selections)
  can be set by the app.
- **Sizes in dp.** Positions and sizes are in density-independent pixels (dp, 160 per
  inch), so a control has the same physical size on every screen. Edge anchors adapt the
  layout to other phones, tablets and to landscape orientation
  ([details](user-interface.md#layout-edge-anchors-and-device-sizes)).
- **Hardware through classes.** Location, motion sensors, camera and photo library,
  Bluetooth LE, vibration, clipboard, sharing and device information are classes of the
  framework. They carry out the same commands on both platforms and report results as
  events. Classes that need a permission ask for it themselves when they start.
- **One thread.** All your code runs on one thread, one event at a time, as in desktop
  programs. Results from the hardware are delivered as events on that thread.

The apps need **Android 8.0** (API level 26) or newer, or **iOS 15** or newer. Android
apps contain code for 64-bit ARM phones and tablets and for the x86_64 emulator. iOS apps
run on iPhone and iPad.

## Requirements

| To build for | You need |
|---|---|
| **Android** | The Android SDK with the NDK, as installed by **Android Studio**: in its SDK Manager install *NDK (Side by side)*, *Android SDK Build-Tools*, an *Android SDK Platform*, *Android SDK Platform-Tools* and, for the emulator, *Android Emulator*. Android Studio itself is not used for building, only what it installs. A Java runtime is needed to sign the APK; the one that comes with Android Studio is found automatically. Building works on Linux, Windows and macOS. |
| **iOS** | A **Mac with Xcode** (installed from the App Store and started once). Apple's iOS SDK only exists there. The iOS simulators of Xcode are used for running. |

The SDK is found through `ANDROID_HOME` or `ANDROID_SDK_ROOT`, else where Android Studio
puts it. The NDK is found through `ANDROID_NDK_HOME` or `ANDROID_NDK_ROOT`, else the newest
NDK inside the SDK. See [building-and-running.md](building-and-running.md#android) for the
details.

To try an app you need a device or emulator:

- **Android emulator**: create a virtual device in Android Studio (*Device Manager*). The
  IDE lists it and starts it when you run the app.
- **Android phone or tablet**: switch on *USB debugging* in the developer options and
  connect it with USB.
- **iOS simulator**: comes with Xcode; on a Mac the IDE lists the simulators.

## Quick start

1. Start the IDE and choose **File → New project → Mobile (Android, iOS)**. Give it a name
   and a location. The project gets an `App` class and a screen `Screen1` with a label and
   a button.
2. Open **Screen1 → Layout** in the project tree. The designer shows a phone. Drag
   controls from the palette onto it, set their properties in the inspector, and lock the
   edges that should follow the screen size (for example **Left** and **Right** for a full
   width button).
3. Double-click the button to create its `Pressed` handler and write code:

   ```basic
   Handles Sub OkButton.Pressed()
     Greeting.Text = "Hello from tsbNeoBasic!"
     ShowToast("Button pressed")
   End Sub
   ```

4. Choose where to run it in the toolbar's device list (**Device: automatic** takes a
   running emulator or a connected device, else starts the first virtual device).
5. Press **Run** (F5). The IDE builds the app, installs it, starts it and shows its output
   in the output panel. **Stop** ends it.

To get a file to hand out, use **Build** (Ctrl+B): it writes an APK for Android (and, on
a Mac, an `.app` bundle for iOS) into the project's `build` folder. See
[building-and-running.md](building-and-running.md).

## A project by hand

The same project from the command line:

```sh
tsbneobasic new Hello --kind mobile        # App.tsbnb, Screen1.tsbnb, Hello.tsbnbproj
tsbneobasic add Hello screen Settings      # another screen
tsbneobasic build Hello --target android   # Hello/build/android/Hello.apk
```

The project file names the project type and the first screen:

```text
tsbNeoBasic project 2
Type = Mobile
DefaultWindow = Screen1
AppName = Hello
BundleIdentifier = com.example.hello
ShortVersion = 1.0.0
```

The application class is usually empty:

```basic
Class App Inherits MobileApplication
End Class
```

A screen is an item file with the header `Screen <Name>`, its layout and its code:

```basic
Screen Screen1
  Layout As MobileScreen
    Size = 360, 640
    Title = "Hello"
    Control Greeting As MobileLabel
      Frame = 24, 40, 312, 40
      Anchor = Right
      Text = "Hello, World!"
    End Control
    Control OkButton As MobileButton
      Frame = 24, 100, 312, 48
      Anchor = Right
      Caption = "Say hello"
    End Control
  End Layout
  Handles Sub OkButton.Pressed()
    Greeting.Text = "Hello from tsbNeoBasic!"
  End Sub
End Screen
```

The screen named by `DefaultWindow` is shown when the app starts (if it is missing, the
first screen of the project). The app settings in the project file (name, identifier,
version, permission texts, icon, launch screen) are listed in
[building-and-running.md](building-and-running.md#app-settings).

## The other pages

| Page | Topic |
|---|---|
| [user-interface.md](user-interface.md) | `MobileApplication`, screens and navigation, every control, message boxes and toasts, the built-in icons, edge anchors and device sizes, dark mode and accent color |
| [hardware.md](hardware.md) | Permissions, sensors, location, device information, camera and photo library, Bluetooth LE, classic Bluetooth, platform differences |
| [building-and-running.md](building-and-running.md) | Targets, command line, running from the IDE on devices, emulators and simulators, app settings, icon and launch screen, signing, environment variables |

The example projects in `tests/mobile/` show most of it in action: `01_controls` (all
controls on one screen), `02_navigation` (a table, a detail screen, a tab bar, a floating
button, message boxes) and `03_hardware` (device information, location, motion, pictures,
Bluetooth).
