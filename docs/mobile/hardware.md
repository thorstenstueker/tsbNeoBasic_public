# Hardware of phones and tablets

The hardware classes give mobile apps access to location, motion and environment sensors,
the camera and photo library, Bluetooth, and information about the device. The same classes
work on Android and on iOS. Each call is carried out with the platform's own system
services; results that come later (a position, a sensor reading, a Bluetooth value, a
picture) arrive as **events** on the program's thread, like every other event.

Hardware objects can be placed on a screen in the designer (they appear in the tray below
the screen, not on it) or created in code with `New`. An object created in code must be
kept in a property while it works. When the object is freed, everything it started (sensor
readings, location updates, scans, connections) is stopped.

* [Permissions](#permissions)
* [MobileSensor](#mobilesensor) – motion and environment sensors
* [MobileLocation](#mobilelocation) – position, speed, course
* [MobileDevice](#mobiledevice) – device information, vibration, sharing, clipboard
* [MobileImagePicker](#mobileimagepicker) – camera and photo library
* [MobileBluetoothLE](#mobilebluetoothle) – Bluetooth Low Energy
* [MobileBluetooth](#mobilebluetooth) – classic Bluetooth (Android)
* [Units](#units)
* [Platform differences](#platform-differences)

---

## Permissions

Phones protect location, camera, microphone, Bluetooth, notifications and motion data with
permissions that the user grants or refuses at run time. There are two parts to it:

1. **Declaring** what the app may ask for. The build does this by itself: it looks at the
   source text of the project and adds what the classes need (see
   [building-and-running.md](building-and-running.md#permissions-in-the-app)). On iOS, the
   app also carries the texts that the system shows in its question.
2. **Asking** the user. The hardware classes ask by themselves when they are started, so
   most apps never deal with permissions directly:

| Class and method | Permission asked for |
|---|---|
| `MobileLocation.Start` | `location` |
| `MobileSensor.Start` with `Kind = StepCounter` | `motion` |
| `MobileBluetoothLE.StartScan`, `Connect` | `bluetooth` |
| `MobileBluetooth.StartDiscovery`, `Connect` | `bluetooth` |
| `MobileImagePicker.TakePhoto` | the camera access is asked by the system itself when needed |

If the permission is granted (now or earlier), the class goes on with what was asked. If
it is refused, the class raises its `Error` event with the message `"permission"`.

### Permission kinds and states

| Kind | Protects |
|---|---|
| `location` | the position (while the app is in use) |
| `camera` | the camera |
| `microphone` | the microphone |
| `bluetooth` | scanning for and connecting to Bluetooth devices |
| `notifications` | showing notifications |
| `photos` | the photo library. The picture picker of the system needs no permission, so this kind is always reported as granted. |
| `motion` | motion and fitness data (step counter) |

A state is one of `"granted"`, `"denied"` or `"unknown"` (the user was not asked yet). A
kind that the platform or system version does not protect is reported as `"granted"`.

### MobilePermissions

For apps that want to ask early (for example on a welcome screen), or that use a
permission no class asks for (`microphone`, `notifications`).

| Member | Signature | Description |
|--------|-----------|-------------|
| Answered | `Event Answered(kind As String, granted As Boolean)` | The user answered (once for each kind that was asked for). |
| State | `Shared Function State(kind As String) As String` | `"granted"`, `"denied"` or `"unknown"`. |
| IsGranted | `Shared Function IsGranted(kind As String) As Boolean` | The permission is granted. |
| Request | `Sub Request(kinds As String)` | Ask for one or more kinds, separated by commas (`"location,camera"`). |

```basic
Property Perms As MobilePermissions

Handles Sub Opening()
  If Not MobilePermissions.IsGranted("camera") Then
    Perms = New MobilePermissions
    AddHandler Perms.Answered, AddressOf PermissionAnswered
    Perms.Request("camera")
  End If
End Sub

Sub PermissionAnswered(p As MobilePermissions, kind As String, granted As Boolean)
  If Not granted Then
    ShowToast("Without the camera, photos cannot be taken")
  End If
End Sub
```

Once a user has refused a permission, the system may not ask again; the user then has to
allow it in the system settings of the app. Check `State` and explain this in the app if
it matters.

---

## MobileSensor

A motion or environment sensor. Choose the sensor with `Kind`, call `Start`, and get the
readings in `DataReceived`. Values are in SI units on both platforms (see [Units](#units)).

| Constant | Value | Reading |
|---|---|---|
| `MobileSensor.Accelerometer` | 1 | acceleration including gravity, X, Y, Z |
| `MobileSensor.Gyroscope` | 2 | rotation rate around X, Y, Z |
| `MobileSensor.Magnetometer` | 3 | magnetic field, X, Y, Z |
| `MobileSensor.Gravity` | 4 | the gravity part of the acceleration, X, Y, Z |
| `MobileSensor.LinearAcceleration` | 5 | acceleration without gravity, X, Y, Z |
| `MobileSensor.Rotation` | 6 | orientation in space as a quaternion X, Y, Z, W |
| `MobileSensor.Barometer` | 7 | air pressure |
| `MobileSensor.Light` | 8 | brightness |
| `MobileSensor.Proximity` | 9 | distance of an object in front of the screen |
| `MobileSensor.StepCounter` | 10 | steps since `Start` |
| `MobileSensor.Temperature` | 11 | air temperature |
| `MobileSensor.Humidity` | 12 | relative humidity |

| Member | Signature | Description |
|--------|-----------|-------------|
| DataReceived | `Event DataReceived(x As Double, y As Double, z As Double)` | A new reading. Sensors with a single value deliver it in `x`. |
| Error | `Event Error(message As String)` | `"unavailable"` (the device has no such sensor) or `"permission"` (step counter: motion permission refused). |
| Kind | `Property Kind As Integer = 1` | Which sensor (the constants above). Set it before `Start`. |
| Interval | `Property Interval As Integer = 100` | Milliseconds between readings (the system may deliver them a little faster or slower). |
| IsAvailable | `Function IsAvailable() As Boolean` | The device has the sensor of `Kind`. |
| Start | `Sub Start()` | Start the readings (asks for the motion permission for the step counter). |
| Stop | `Sub Stop()` | Stop the readings. |
| IsRunning | `Function IsRunning() As Boolean` | Readings are running. |
| X, Y, Z | `Function X() As Double` … | The last reading. |
| W | `Function W() As Double` | The fourth value of `Rotation`. |
| Value | `Function Value() As Double` | The single value of Barometer, Light, Proximity, StepCounter, Temperature and Humidity. |

```basic
// a MobileSensor "Motion" on the screen, Kind = 1, Interval = 200
Handles Sub MotionButton.Pressed()
  If Motion.IsRunning Then
    Motion.Stop
  Else
    Motion.Start
  End If
End Sub

Handles Sub Motion.DataReceived(x As Double, y As Double, z As Double)
  MotionLabel.Text = Format(x, "-0.00") + " / " + Format(y, "-0.00") + " / " + Format(z, "-0.00") + " m/s²"
End Sub
```

Check a sensor before offering a feature:

```basic
Dim light As New MobileSensor
light.Kind = MobileSensor.Light
If Not light.IsAvailable Then
  BrightnessLabel.Text = "No light sensor"
End If
```

---

## MobileLocation

The position of the device from satellite navigation and the network. `Start` asks for the
location permission and then reports positions in `LocationChanged` until `Stop`.

| Member | Signature | Description |
|--------|-----------|-------------|
| LocationChanged | `Event LocationChanged(latitude As Double, longitude As Double)` | A new position (degrees). The other values are available through the functions below. |
| Error | `Event Error(message As String)` | `"permission"` (refused), `"disabled"` (location services are switched off), `"location services are not available (…)"` (no location provider on the device), or a message of the system. `Start` never fails silently. |
| Accuracy | `Property Accuracy As Integer = 0` | `MobileLocation.AccuracyHigh` (0, satellite), `AccuracyBalanced` (1) or `AccuracyLow` (2). Lower accuracy uses less power. |
| Interval | `Property Interval As Integer = 1000` | Milliseconds between updates. |
| IsEnabled | `Shared Function IsEnabled() As Boolean` | Location services are switched on in the system. |
| Start | `Sub Start()` | Ask for the permission (if needed) and start the updates. |
| Stop | `Sub Stop()` | Stop the updates. |
| IsRunning | `Function IsRunning() As Boolean` | Updates are running. |
| Latitude, Longitude | `Function … As Double` | The last position in degrees. |
| Altitude | `Function Altitude() As Double` | Meters above sea level. |
| HorizontalAccuracy | `Function HorizontalAccuracy() As Double` | Radius of uncertainty in meters; -1 = unknown. |
| Speed | `Function Speed() As Double` | Meters per second; -1 = unknown. |
| Course | `Function Course() As Double` | Direction of travel in degrees from north; -1 = unknown. |
| Timestamp | `Function Timestamp() As Double` | When the position was measured, in seconds since 1970 (UTC). |

```basic
// a MobileLocation "GPS" on the screen
Handles Sub LocButton.Pressed()
  If Not MobileLocation.IsEnabled Then
    ShowToast("Please switch on location")
    Return
  End If
  LocLabel.Text = "waiting …"
  GPS.Start
End Sub

Handles Sub GPS.LocationChanged(latitude As Double, longitude As Double)
  LocLabel.Text = Format(latitude, "-0.00000") + ", " + Format(longitude, "-0.00000") + " ±" + Format(GPS.HorizontalAccuracy, "0") + " m"
End Sub

Handles Sub GPS.Error(message As String)
  LocLabel.Text = "Location error: " + message
End Sub
```

---

## MobileDevice

A module (no object needed) with information about the device and a few services of the
system.

| Member | Signature | Description |
|--------|-----------|-------------|
| Model | `Function Model() As String` | The model name. |
| Manufacturer | `Function Manufacturer() As String` | The maker. |
| OSName | `Function OSName() As String` | `"Android"` or `"iOS"`. |
| OSVersion | `Function OSVersion() As String` | The system version. |
| LocaleName | `Function LocaleName() As String` | Language and region, e.g. `"de-DE"`. |
| IsSimulator | `Function IsSimulator() As Boolean` | The app runs in the Android emulator or the iOS simulator. |
| BatteryLevel | `Function BatteryLevel() As Integer` | 0–100; -1 = unknown. |
| BatteryState | `Function BatteryState() As String` | `"charging"`, `"full"`, `"unplugged"` or `"unknown"`. |
| NetworkType | `Function NetworkType() As String` | `"wifi"`, `"cellular"`, `"ethernet"`, `"other"` or `"none"`. |
| IsOnline | `Function IsOnline() As Boolean` | There is a network connection (`NetworkType <> "none"`). |
| Vibrate | `Sub Vibrate(milliseconds As Integer = 300)` | Vibrate. The length is used on Android; iOS has one fixed vibration. |
| HapticFeedback | `Sub HapticFeedback(style As String = "medium")` | A short tactile signal: `"light"`, `"medium"`, `"heavy"`, `"success"` or `"error"`. |
| OpenURL | `Sub OpenURL(url As String)` | Open a web page, an e-mail (`mailto:`), a phone number (`tel:`) and so on in the app of the system. |
| ShareText | `Sub ShareText(text As String, title As String = "")` | The system's share sheet with a text. |
| ClipboardText | `Function ClipboardText() As String` | Text on the clipboard. |
| SetClipboardText | `Sub SetClipboardText(text As String)` | Put a text on the clipboard. |
| KeepScreenOn | `Sub KeepScreenOn(keep As Boolean)` | Keep the display on while the app is shown. |

```basic
Handles Sub Opening()
  Info.AddSection("Device")
  Info.AddRow(MobileDevice.Manufacturer + " " + MobileDevice.Model, MobileDevice.OSName + " " + MobileDevice.OSVersion, "info")
  Info.AddRow("Battery " + Str(MobileDevice.BatteryLevel) + " %", MobileDevice.BatteryState, "star")
  Info.AddRow("Network", MobileDevice.NetworkType, "home")
End Sub

Handles Sub ShareButton.Pressed()
  MobileDevice.HapticFeedback("light")
  MobileDevice.ShareText("Meet me at the office", "Share")
End Sub
```

---

## MobileImagePicker

Take a photo with the camera or choose a picture from the photo library, with the system's
own screens. The app continues when the user is done.

| Member | Signature | Description |
|--------|-----------|-------------|
| PictureSelected | `Event PictureSelected(p As Picture, fromCamera As Boolean)` | The user took or chose a picture. |
| Cancelled | `Event Cancelled()` | The user closed the screen without a picture. |
| Error | `Event Error(message As String)` | For example `"no camera"`, or a picture that cannot be read. |
| HasCamera | `Shared Function HasCamera() As Boolean` | The device has a camera. |
| TakePhoto | `Sub TakePhoto()` | Open the camera. |
| ChoosePicture | `Sub ChoosePicture()` | Open the photo library. |
| PictureData | `Function PictureData() As String` | The picture file as the system delivered it (JPEG, PNG, …), to store it unchanged. Valid after `PictureSelected`. |

```basic
// a MobileImagePicker "Picker" on the screen
Handles Sub CameraButton.Pressed()
  If MobileImagePicker.HasCamera Then
    Picker.TakePhoto
  Else
    Picker.ChoosePicture
  End If
End Sub

Handles Sub Picker.PictureSelected(p As Picture, fromCamera As Boolean)
  Photo.Image = p
  ShowToast("Picture " + Str(p.Width) + " × " + Str(p.Height))
End Sub

Handles Sub Picker.Cancelled()
  ShowToast("No picture")
End Sub
```

---

## MobileBluetoothLE

Bluetooth Low Energy as a **central**: the app scans for devices (heart rate belts,
sensors, beacons, own hardware), connects to one, and reads, writes and subscribes to its
characteristics. It works on Android and iOS. Scanning and connecting ask for the
Bluetooth permission.

**Device IDs** identify a device found by a scan. On Android the ID is the device's
address (`"C4:7F:51:…"`); on iOS it is a UUID that the system gives the device for this
app. Use the ID that `DeviceFound` reported; do not keep IDs from one platform for the
other.

**Services and characteristics** are named by UUIDs. You can pass the short form of the
standard ones (`"180D"` for heart rate, `"2A37"` for its measurement) or the long form.
Everything the class reports (`Services`, `Characteristics`, the parameters of
`ValueReceived` and `WriteCompleted`) uses the **long lowercase form**
(`"0000180d-0000-1000-8000-00805f9b34fb"`). `FullUUID` turns a short UUID into that form for
comparisons.

| Member | Signature | Description |
|--------|-----------|-------------|
| DeviceFound | `Event DeviceFound(deviceID As String, name As String, rssi As Integer)` | A device was found during a scan; `rssi` is the signal strength in dBm. |
| Connected | `Event Connected()` | The connection is up. The services are then discovered by themselves. |
| ServicesDiscovered | `Event ServicesDiscovered()` | The services and characteristics of the connected device are known. |
| ValueReceived | `Event ValueReceived(service As String, characteristic As String, value As MemoryBlock)` | A value that was read, or a notification. |
| WriteCompleted | `Event WriteCompleted(service As String, characteristic As String)` | A write with response was confirmed. |
| Disconnected | `Event Disconnected(reason As String)` | The connection ended. |
| Error | `Event Error(message As String)` | `"permission"`, `"off"` (Bluetooth is switched off), `"unsupported"`, `"not connected"`, `"pairing"` (see below), or a message. |
| State | `Function State() As String` | `"on"`, `"off"`, `"unauthorized"` or `"unsupported"`. |
| FullUUID | `Shared Function FullUUID(uuid As String) As String` | The long lowercase form of a UUID (`"180D"` → `"0000180d-0000-1000-8000-00805f9b34fb"`). |
| StartScan | `Sub StartScan(services As String = "")` | Look for devices. `services`: UUIDs separated by commas, to find only devices that offer them. |
| StopScan | `Sub StopScan()` | Stop looking. |
| Connect | `Sub Connect(deviceID As String)` | Connect to a device found by the scan. |
| Disconnect | `Sub Disconnect()` | End the connection. |
| IsConnected | `Function IsConnected() As Boolean` | Connected. |
| DeviceID | `Function DeviceID() As String` | The device given to `Connect`. |
| Pair | `Function Pair() As Boolean` | Android: asks the system to pair with the connected device now. iOS: `False`, the system pairs by itself. |
| IsPaired | `Function IsPaired() As Boolean` | Android: the connected device is paired. iOS does not tell programs: always `False`. |
| Services | `Function Services() As String()` | The service UUIDs of the connected device. |
| Characteristics | `Function Characteristics(service As String) As String()` | The characteristic UUIDs of a service. |
| Properties | `Function Properties(service As String, characteristic As String) As String` | What a characteristic supports, as letters: `r` read, `w` write, `x` write without response, `n` notify, `i` indicate. |
| Read | `Sub Read(service As String, characteristic As String)` | Read a value; it arrives in `ValueReceived`. |
| Write | `Sub Write(service As String, characteristic As String, value As MemoryBlock, withResponse As Boolean = True)` | Write a value. With response, `WriteCompleted` follows. |
| SetNotify | `Sub SetNotify(service As String, characteristic As String, enabled As Boolean)` | Get `ValueReceived` whenever the device changes the value. |

**Devices that need pairing** (such as an [`EmbeddedBLE`](../embedded/network.md#security) with
security): the first read, write or `SetNotify` of a protected characteristic makes the system show
its pairing dialog. The operation itself may end with the error `"pairing"`; repeat it when the
user has paired. The same error means that the pairing was refused or failed, or that the device
has forgotten it. Then the user must remove the device in the system's Bluetooth settings (on iOS a
program cannot do that) and pair again.

```basic
// a MobileBluetoothLE "BLE" on the screen: a heart rate belt
Handles Sub ScanButton.Pressed()
  BLE.StartScan("180D")
End Sub

Handles Sub BLE.DeviceFound(deviceID As String, name As String, rssi As Integer)
  BLE.StopScan
  BleLabel.Text = "Connecting to " + name + " …"
  BLE.Connect(deviceID)
End Sub

Handles Sub BLE.ServicesDiscovered()
  BLE.SetNotify("180D", "2A37", True)
End Sub

Handles Sub BLE.ValueReceived(service As String, characteristic As String, value As MemoryBlock)
  If characteristic = MobileBluetoothLE.FullUUID("2A37") Then
    BleLabel.Text = Str(value.Byte(1)) + " bpm"
  End If
End Sub

Handles Sub BLE.Error(message As String)
  BleLabel.Text = "Bluetooth error: " + message
End Sub
```

---

## MobileBluetooth

Classic Bluetooth with the serial port profile, for devices such as serial adapters,
printers and many measuring instruments. **Android only**: iOS allows classic Bluetooth only
for specially certified accessories. On iOS, `IsSupported` returns `False`, `PairedDevices`
returns an empty list, and `StartDiscovery`, `Connect` and `Write` raise `Error` with
`"unsupported"`.

The class works like a socket: `Write` sends, `DataAvailable` reports received bytes, which
`ReadAll` takes out of the buffer.

| Member | Signature | Description |
|--------|-----------|-------------|
| DeviceFound | `Event DeviceFound(deviceID As String, name As String)` | A device was found by `StartDiscovery`. |
| DiscoveryFinished | `Event DiscoveryFinished()` | The search has ended. |
| Connected | `Event Connected()` | The connection is up. |
| DataAvailable | `Event DataAvailable()` | Bytes were received. |
| Disconnected | `Event Disconnected()` | The connection ended. |
| Error | `Event Error(message As String)` | `"permission"`, `"unsupported"`, or a message. |
| IsSupported | `Shared Function IsSupported() As Boolean` | Classic Bluetooth can be used (Android). |
| PairedDevices | `Function PairedDevices() As String()` | IDs (addresses) of the devices paired in the system settings. |
| PairedDeviceName | `Function PairedDeviceName(deviceID As String) As String` | The name of a paired device (after `PairedDevices`). |
| StartDiscovery | `Sub StartDiscovery()` | Look for devices nearby. |
| StopDiscovery | `Sub StopDiscovery()` | Stop looking. |
| Connect | `Sub Connect(deviceID As String, service As String = "")` | Connect to the serial port service, or to the service with this UUID. |
| Close | `Sub Close()` | End the connection. |
| IsConnected | `Function IsConnected() As Boolean` | Connected. |
| Write | `Sub Write(data As String)` | Send bytes. |
| BytesAvailable | `Function BytesAvailable() As Integer` | Bytes in the receive buffer. |
| ReadAll | `Function ReadAll() As String` | Take all received bytes. |
| Lookahead | `Function Lookahead() As String` | The received bytes, without taking them. |

```basic
// a MobileBluetooth "Classic" on the screen
Handles Sub ConnectButton.Pressed()
  If Not MobileBluetooth.IsSupported Then
    ShowToast("Classic Bluetooth needs Android")
    Return
  End If
  Dim ids() As String = Classic.PairedDevices
  If ids.Count > 0 Then
    Classic.Connect(ids(0))
  End If
End Sub

Handles Sub Classic.Connected()
  Classic.Write("HELLO" + Chr(13))
End Sub

Handles Sub Classic.DataAvailable()
  Received.Text = Received.Text + Classic.ReadAll
End Sub
```

---

## Units

| Reading | Unit |
|---|---|
| Accelerometer, Gravity, LinearAcceleration | m/s² |
| Gyroscope | rad/s |
| Magnetometer | µT (microtesla) |
| Rotation | quaternion (X, Y, Z, W), no unit |
| Barometer | hPa |
| Light | lux |
| Proximity | cm |
| StepCounter | steps since `Start` |
| Temperature | °C |
| Humidity | % relative humidity |
| Latitude, longitude, course | degrees |
| Altitude, horizontal accuracy | m |
| Speed | m/s |
| Location timestamp | seconds since 1970-01-01 UTC |
| Bluetooth signal strength (`rssi`) | dBm |
| Battery level | % |

---

## Platform differences

| Topic | Android | iOS |
|---|---|---|
| Classic Bluetooth (`MobileBluetooth`) | available | not available (`IsSupported = False`, errors `"unsupported"`) |
| Bluetooth LE device IDs | the device address | a UUID that the system assigns per app |
| Bluetooth permission | Android 12 and newer: the Bluetooth permissions; older versions: the location permission | the Bluetooth permission, with the text `UsageBluetooth` |
| Sensors | whatever the device has (check `IsAvailable`) | accelerometer, gyroscope, magnetometer, gravity, linear acceleration, rotation, barometer and step counter, where the device has them. Light, proximity, temperature and humidity are not available to apps (`IsAvailable = False`). |
| Step counter permission | Android 10 and newer ask for `motion` | asks for `motion`, with the text `UsageMotion` |
| `Vibrate(milliseconds)` | vibrates for the given length | one fixed vibration |
| Location switched off | `Error("disabled")` | an error message of the system |
| Notification permission | asked from Android 13 on, granted before | asked |
| Permission texts | not used | shown in the system's question; see [app settings](building-and-running.md#app-settings) |
| `IsSimulator` | the Android emulator | the iOS simulator |
