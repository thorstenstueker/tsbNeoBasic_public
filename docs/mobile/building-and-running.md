# Building and running mobile apps

A mobile project builds into an **APK** for Android and into an **`.app` bundle** for
iOS. The IDE also installs and starts the app on a phone, an Android emulator or an iOS
simulator and shows its output.

* [Targets](#targets)
* [Building from the command line](#building-from-the-command-line)
* [Android](#android)
* [iOS](#ios)
* [Running from the IDE](#running-from-the-ide)
* [App settings](#app-settings)
* [Permissions in the app](#permissions-in-the-app)
* [Icon and launch screen](#icon-and-launch-screen)
* [Signing](#signing)
* [Environment variables](#environment-variables)
* [Building the mobile runtimes from source](#building-the-mobile-runtimes-from-source)

---

## Targets

| Name | Builds | Output (default folder) |
|---|---|---|
| `android` | one APK for phones and tablets (arm64) **and** the emulator (x86_64) | `build/android/<App>.apk` |
| `android-arm64` | an APK for 64-bit ARM phones and tablets only | `build/android-arm64/<App>.apk` |
| `android-x64` | an APK for the x86_64 emulator only | `build/android-x64/<App>.apk` |
| `ios` | the app for iPhone and iPad (the same as `ios-arm64`) | `build/ios-arm64/<App>.app` |
| `ios-arm64` | the app for iPhone and iPad | `build/ios-arm64/<App>.app` |
| `ios-sim` | the app for the iOS simulator of this Mac's processor (`ios-sim-arm64` or `ios-sim-x64`) | `build/ios-sim-…/<App>.app` |
| `ios-sim-arm64` | the app for the iOS simulator on Macs with Apple silicon | `build/ios-sim-arm64/<App>.app` |
| `ios-sim-x64` | the app for the iOS simulator on Macs with Intel processors | `build/ios-sim-x64/<App>.app` |

`<App>` is the `AppName` setting, else the name of the project file. Mobile projects can
only be built for these targets. Without `--target`, a mobile project is built for
`android`.

The apps need Android 8.0 (API level 26) or newer, or iOS 15 or newer. The compile-time
constants and the backends are the same as for the other targets (see
[targets.md](../targets.md)). Android code is compiled with Cranelift and linked with the
NDK's linker; iOS code always goes through the C backend and Xcode's compiler and linker.

The compile-time constants `TargetAndroid` and `TargetIOS` are `True` in builds for the
platform, `TargetMobile` in every build of a mobile project. While the app runs,
`MobileDevice.OSName` also tells (`"Android"` or `"iOS"`).

## Building from the command line

```sh
tsbneobasic build MyApp --target android             # MyApp/build/android/MyApp.apk
tsbneobasic build MyApp --target android --release   # optimized
tsbneobasic build MyApp --target ios-sim             # on a Mac: for the simulator
tsbneobasic build MyApp --target ios -o ~/Out        # on a Mac: for iPhone/iPad, into ~/Out
```

`--release`, `-o`, `--backend` and `--emit-obj` work as described in
[cli.md](../cli.md#build-compile-into-an-executable). Run them from the IDE (below), or
install the APK yourself with the SDK's `adb`:

```sh
adb install -r MyApp/build/android/MyApp.apk
```

### Not on the desktop

Mobile apps run only on phones and tablets: on devices, the Android emulator and the iOS
simulator. The desktop window of 0.43.0 (the app in a phone-sized window on Linux, Windows and
macOS, with simulated hardware) was removed in 27.0.0: a test there does not run under the
conditions of a phone (touch, sensors, camera, Bluetooth, GPU, speed, the behaviour of the
system) and would only test the desktop. Building a mobile project for `linux-x64`,
`windows-x64`, `macos-x64` or `macos-arm64` ends with an error that names the mobile targets.

## Android

Building for Android needs the Android SDK with the NDK, as installed by Android Studio.
Only the files of the SDK are used, not Android Studio itself:

| From the SDK | Used for |
|---|---|
| `ndk/<version>` (*NDK (Side by side)*) | the C compiler and linker for the phone's processor |
| `build-tools/<version>` (*Android SDK Build-Tools*) | packaging, aligning and signing the APK |
| `platforms/android-<n>` (*Android SDK Platform*) | the Android interface the APK is built against |
| `platform-tools` (*Android SDK Platform-Tools*) | `adb`: devices, installing, output |
| `emulator` (*Android Emulator*) | starting virtual devices |

Install them in Android Studio's **SDK Manager**. The SDK is found through `ANDROID_HOME`
or `ANDROID_SDK_ROOT`, else in the place where Android Studio puts it. The NDK is found
through `ANDROID_NDK_HOME` or `ANDROID_NDK_ROOT`, else the newest NDK in the SDK is used.
Signing the APK needs a Java runtime: `JAVA_HOME`, the one that comes with Android Studio,
or `java` on the `PATH`. If something is missing, the error message says what to install.

Building for Android works on Linux, Windows and macOS.

The APK contains the compiled app as a native library for each processor, the launcher
icon and the launch screen, and the permissions the app uses. It is built for API level 35
and runs from API level 26 (Android 8.0) on. Apps can be used upright and in landscape.

## iOS

Building for iOS needs a **Mac with Xcode**. Install Xcode from the App Store and start it
once, so that its command line tools are set up. On other computers, an iOS build stops
with a message that says so.

The build writes an `.app` bundle with the program, its `Info.plist` (identifier, name,
version, the permission texts, supported orientations: upright and landscape, on the iPad
also upside down), the app icon and the launch screen. The app runs on iPhone and iPad
from iOS 15 on.

- **Simulator** (`ios-sim`, `ios-sim-arm64`, `ios-sim-x64`): the bundle is signed ad hoc
  and can be installed in every simulator of Xcode. The IDE does this when you run the app
  on a simulator.
- **iPhone and iPad** (`ios`, `ios-arm64`): without options the bundle is not signed. Devices
  only accept apps signed with an Apple certificate and a provisioning profile: build with
  `--sign-key` and `--provisioning-profile` (see [Signing](#signing)).

## Running from the IDE

In a mobile project, the toolbar has a **device list** next to Run. It lists:

| Entry | What Run does |
|---|---|
| **Automatic** (default) | Takes a running emulator or a connected device (emulators first). If there is none, it starts the first virtual device. |
| A connected phone or tablet (*Android device*) | Installs and starts the app on it. |
| A running emulator (*Android emulator, running*) | Installs and starts the app in it. |
| A virtual device that is not running (*Android emulator (will be started)*) | Starts the emulator, waits until Android has started (up to four minutes), then installs and starts the app. The emulator keeps running afterwards. |
| An iOS simulator (on a Mac) | Builds for the simulator, starts the simulator if needed, installs and starts the app. |

The list is filled in the background and looked up again each time it is opened, so
devices you connect later appear there. Virtual devices are created in Android Studio's
**Device Manager**. A phone needs *USB debugging* switched on in its developer options.

**Run** (F5) then:

1. saves all changes,
2. gets the device ready (and starts an emulator, if chosen),
3. builds the app for that device only (`android-arm64` for phones, `android-x64` for the
   emulator, or the simulator target), in the kind chosen in the build settings (Debug or
   Release),
4. installs the app and starts it,
5. shows the app's output in the output panel: what the program prints, error messages
   and crash reports.

**Stop** ends the app on the device. When the app ends on the device by itself (or the user
closes it), the IDE notices this and the run ends too.

**Build** (Ctrl+B) builds every target that is checked in **Project → Build settings**.
For mobile projects the dialog offers only the Android and iOS targets; Android phones and
emulator are checked by default. When both Android targets are checked, they go into one
APK (as with `--target android`).

## App settings

The settings of a mobile app are lines in the project file. In the IDE they are in
**Project → Build settings …**, section **App**.

| Setting | Meaning | Default |
|---|---|---|
| `AppName` | The name under the icon, and the name of the APK / `.app` file. | the name of the project file |
| `BundleIdentifier` | The unique identifier of the app, in reverse domain form (`com.example.notes`). Used on iOS, and on Android when `AndroidPackage` is not set. | `com.tsbneobasic.<name>` (the app name in lowercase letters and digits) |
| `AndroidPackage` | The Android package name, if it should differ from `BundleIdentifier`. | `BundleIdentifier` |
| `ShortVersion` | The version shown to users (`1.2.0`). | `MajorVersion.MinorVersion.BugVersion` |
| `MajorVersion`, `MinorVersion`, `BugVersion` | The parts of the version. The internal version number (Android version code, iOS build number) is `Major × 10000 + Minor × 100 + Bug`, at least 1. | 0 |
| `UsageLocation` | Text the system shows when the app asks for the location (iOS). | "The app uses your location." |
| `UsageCamera` | … for the camera (iOS). | "The app takes photos." |
| `UsageBluetooth` | … for Bluetooth (iOS). | "The app connects to Bluetooth devices." |
| `UsageMicrophone` | … for the microphone (iOS). | "The app records audio." |
| `UsageMotion` | … for motion data and the step counter (iOS). | "The app counts your steps." |
| `AppIcon` | The app icon: a PNG or JPEG file, path relative to the project folder. | a generated default icon |
| `LaunchColor` | Background of the launch screen: `#RRGGBB` (also `&hRRGGBB`, `&cRRGGBB`). | `#F6F7FB` (light gray) |
| `LaunchImage` | Picture in the middle of the launch screen: PNG or JPEG, relative to the project folder. | the app icon |

```text
tsbNeoBasic project 2
Type = Mobile
DefaultWindow = Screen1
AppName = Notes
BundleIdentifier = com.example.notes
ShortVersion = 1.2.0
MajorVersion = 1
MinorVersion = 2
BugVersion = 0
UsageLocation = "Notes stores where a note was written."
AppIcon = "Resources/icon.png"
LaunchColor = #1A5FD0
LaunchImage = "Resources/logo.png"
```

The permission texts are needed on iOS: the system shows them in its question, and an
app without the text for a permission it asks for is not allowed to ask. The build adds
the texts by itself for the permissions the app uses (see below), with the English default
if the setting is empty. They are not used on Android.

The **App** section of the build settings dialog edits all of these: name, identifier
(the IDE writes it to both `BundleIdentifier` and `AndroidPackage`), version (written as
`ShortVersion` and the three parts), the app icon with a preview of how it looks on Android
(round) and iOS (rounded square), the launch screen color and picture with a small preview,
and the permission texts. A picture chosen from outside the project folder is copied into
it. Empty fields show the default that applies.

## Permissions in the app

The build finds out which permissions an app needs from the **source text** of the project
(all item files): the names of the hardware classes and the permission kinds written as
string literals.

| Found in the source | Android permissions | iOS permission text |
|---|---|---|
| always | `INTERNET`, `ACCESS_NETWORK_STATE`, `VIBRATE` | – |
| `MobileLocation` or `"location"` | `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | `UsageLocation` |
| `MobileBluetoothLE`, `MobileBluetooth` or `"bluetooth"` | `BLUETOOTH_SCAN` (not used for location), `BLUETOOTH_CONNECT`; on Android 11 and older `BLUETOOTH`, `BLUETOOTH_ADMIN` and the location permission | `UsageBluetooth` |
| `"camera"` | `CAMERA` | `UsageCamera` |
| `MobileImagePicker` | – (the camera app of the system takes the photo) | `UsageCamera` |
| `"microphone"` | `RECORD_AUDIO` | `UsageMicrophone` |
| `"notifications"` | `POST_NOTIFICATIONS` | – |
| `"motion"`, or `MobileSensor` together with `StepCounter` | `ACTIVITY_RECOGNITION` | `UsageMotion` |

Class names count only in code, not in comments. A kind counts when it appears as a word in
any string literal, so `MobilePermissions.Request("camera,microphone")` declares both.

## Icon and launch screen

**The app icon** is made from one picture (`AppIcon`): PNG or JPEG, ideally 1024 × 1024
pixels, square, **without** rounded corners (the systems round it themselves). It is
scaled to every size the platforms want. Without a picture, a default icon is used (a
blue square with a stylized app window). If the picture cannot be read, the build warns
and uses the default icon.

| | Android | iOS |
|---|---|---|
| Sizes | launcher icons for every screen density, from 48 to 192 pixels | 120, 180 (iPhone), 76, 152, 167 (iPad) and 1024 pixels |
| Shape | an adaptive icon (Android 8 and newer): the picture in the safe middle area, on a background of the average color of the picture's border; the launcher cuts its shape (usually a circle) | the system's rounded square |
| Transparency | kept | removed: transparent parts are filled with the average border color (iOS wants opaque icons) |

**The launch screen** is shown while the app starts: the launch color (`LaunchColor`)
with a picture in the middle (`LaunchImage`, else the icon). A logo with a transparent
background works best as launch picture.

| | Android | iOS |
|---|---|---|
| Android 12 and newer | the system's splash screen: the launch color with the app icon in the middle | – |
| Android 8 to 11 | the launch color with the launch picture in the middle | – |
| iOS | – | the launch color with the launch picture in the middle (built into the app with Xcode's asset tools) |

## Signing

| Target | Signing |
|---|---|
| Android | The APK is signed with the **debug key** `~/.android/debug.keystore`, the same key Android Studio uses for debug builds. If it does not exist yet, it is created. The APK can be installed on devices and emulators and given to testers. For a store, sign it with your own release key: `--sign-key release.jks --sign-alias mykey`. |
| iOS simulator | signed ad hoc; runs in every simulator |
| iPhone, iPad | not signed without options; with your Apple development or distribution certificate and the app's provisioning profile: `--sign-key cert.p12 --provisioning-profile App.mobileprovision` (the profile is embedded, its entitlements are used) |

The password of the key comes from the environment variable `TSBNB_SIGN_PASSWORD`, never from
the command line. A `.p12` is signed with `rcodesign` (on every system; `cargo install
apple-codesign`; the file must use the classic encryption Keychain Access writes, with
OpenSSL 3 export it with `-legacy`); on a Mac `--sign-key` can also name a certificate of the
keychain, then Apple's `codesign` signs. See also [the command line](../cli.md).

## Environment variables

| Variable | Meaning |
|---|---|
| `ANDROID_HOME`, `ANDROID_SDK_ROOT` | Folder of the Android SDK. Without them, the place where Android Studio installs it. |
| `ANDROID_NDK_HOME`, `ANDROID_NDK_ROOT` | Folder of the NDK. Without them, the newest NDK inside the SDK. |
| `JAVA_HOME` | Java runtime for signing the APK. Without it, the one of Android Studio, or `java` on the `PATH`. |
| `TSBNB_EMULATOR_ARGS` | Extra options for the Android emulator when the IDE starts a virtual device, separated by spaces, e.g. `-no-window -read-only` for automatic tests. |
| `TSBNB_RT_DIR` | Folder with the runtime libraries, as for every target ([targets.md](../targets.md#where-the-runtime-is-found)). |

## Building the mobile runtimes from source

The compiler links each app with the runtime library of its target, found like the
runtime of every other target ([targets.md](../targets.md#where-the-runtime-is-found)).
For a compiler built from source, the scripts in `tools/` build the mobile runtimes:

| Script | What it does |
|---|---|
| `tools/build-runtime-android.sh` | Builds the runtime for Android (arm64 and x86_64) with the NDK. |
| `tools/build-runtime-ios.sh` | Builds the runtime for iOS (devices and both simulators): on a Mac with Xcode, on Linux with zig. The macOS package already contains these runtimes. |
| `tools/check-ios.sh` | Checks that the iOS runtime compiles, on a computer without Xcode (Linux, Windows). This only checks; a real build needs Xcode. |
| `tools/ios-smoke-test.sh [simulator name]` | On a Mac: builds the compiler and the iOS runtime, builds the projects in `tests/mobile/` for the simulator, runs each one in a simulator and keeps a screenshot and the output of each in `ios-test/`. |
