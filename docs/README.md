# tsbNeoBasic documentation

tsbNeoBasic is a compiler and IDE by **tsbSoftware** for an object-oriented BASIC language: a
new, independent implementation of the language, compatible with API 1 and Web 1, with numerous
additions, a new compiler and a runtime written in Rust. Language, compiler and IDE are built
on Rust crates. tsbNeoBasic is compatible with API 1 and Web 1: it reads API 1 / Web 1 text
projects and compiles them.

## Start here

- [Learn programming](learn.md) – never written a program? Eight short steps from "Hello" to a window
- [Getting started](getting-started.md) – install, first console, desktop and web program
- [Compatibility with API 1 and Web 1](compatibility.md) – what is the same, what is new,
  what differs and why (libraries, encrypted databases, plugins)
- [Versions and support](support.md) – LTS and yearly versions, how long they get updates (English and German)

## Reference

- [Language reference](language/README.md) – syntax, types, statements, classes, events,
  exceptions, preprocessor, declares
- [Framework reference](framework/README.md) – the classes and functions: strings, files,
  databases, networking, serial ports, threads, graphics, console, desktop and web

## Mobile apps

- [Mobile apps (Android and iOS)](mobile/README.md) – overview, requirements, quick start
- [User interface](mobile/user-interface.md) – screens, navigation, controls, message
  boxes, icons, edge anchors, dark mode
- [Hardware](mobile/hardware.md) – permissions, sensors, location, camera and photos,
  Bluetooth LE and classic Bluetooth, device information
- [Building and running](mobile/building-and-running.md) – targets, devices, emulators and
  simulators, app settings, icon and launch screen, signing

## Embedded programs (ESP32)

- [Embedded programs](embedded/README.md) – chips, ESP-IDF, building, flashing, QEMU,
  project settings, memory, limits
- [Hardware](embedded/hardware.md) – GPIO, PWM, ADC, I2C, SPI, UART, settings in flash,
  system functions, sleep, files
- [User interface](embedded/user-interface.md) – displays, touch, board presets, fonts,
  controls, screens
- [Network](embedded/network.md) – Wi-Fi, sockets, HTTP(S), e-mail, MQTT, time, Bluetooth LE

## 8-bit microcontrollers: AVR

Complete in itself: an AVR programmer only needs this part.

- [AVR chips](avr/README.md) – ATmega, ATtiny, tinyAVR, megaAVR 0, AVR Dx/Ex: what you get, the
  chips, sizes, what is missing
- [Registers and interrupts](avr/registers.md) – bare-metal programming: registers and fields
  by data sheet name, timers and PWM modes by hand, `Interrupt Sub`, what the runtime takes,
  differences from C
- [Getting started](avr/getting-started.md) – first project step by step: create, simulate,
  flash an Arduino Uno, see the output
- [The language on AVR chips](avr/language.md) – types, operators, strings, arrays, classes,
  memory, exceptions, what is not available
- [Hardware](avr/hardware.md) – the optional hardware classes: pins, analog inputs, PWM and servos, I2C, SPI, EEPROM, serial
  port, time; which pin does what
- [Examples](avr/examples.md) – tested programs: button, dimmer, servo, serial commands, I2C
  EEPROM, SPI flash, settings, several tasks
- [Building and running](avr/building-and-running.md) – settings, IDE, simulator, avrdude,
  clock and fuses, problems and solutions

## ARM microcontrollers without an operating system: SAM

Complete in itself: a SAM programmer only needs this part.

- [SAM chips](sam/README.md) – SAM D, L, C (Cortex-M0+), D51/E5x (Cortex-M4F): what you get, the
  chips, sizes, what is missing, what has been tested
- [Registers and interrupts](sam/registers.md) – bare-metal programming: registers and fields by
  data sheet name, clocks, `Interrupt Sub`, what the runtime takes, differences from C
- [Getting started](sam/getting-started.md) – first project step by step
- [The language on SAM chips](sam/language.md) – types, operators, strings, arrays, classes,
  memory, exceptions, what is not available
- [Hardware](sam/hardware.md) – the optional hardware classes: pins, analog inputs, PWM and servos,
  I2C, SPI, EEPROM in the flash, serial port, time
- [Examples](sam/examples.md) – button, dimmer, servo, serial commands, I2C EEPROM, SPI flash,
  settings, several tasks
- [Building and running](sam/building-and-running.md) – settings, clock, choosing pins, IDE,
  flashing, problems and solutions

## 8-bit microcontrollers: PIC

Complete in itself: a PIC programmer only needs this part.

- [PIC chips](pic/README.md) – PIC10, PIC12, PIC16, PIC18: what you get, how PIC programs
  differ, the chips, sizes, what is missing
- [Registers and interrupts](pic/registers.md) – bare-metal programming: registers and fields
  by data sheet name, CCP/PWM and pin select by hand, the interrupt routine, what the runtime
  takes, differences from C
- [Getting started](pic/getting-started.md) – first project step by step: create, simulate,
  wire, flash, see the output
- [The language on PIC chips](pic/language.md) – the memory model without a heap, types,
  strings and Print, arrays, classes, programs that fit
- [Hardware](pic/hardware.md) – the optional hardware classes: pins, analog inputs, PWM, servos, I2C, SPI, EEPROM, serial port,
  time; common chips
- [Examples](pic/examples.md) – tested programs: button, dimmer, servo, running light, serial
  commands, I2C EEPROM, SPI flash, settings, several tasks
- [Building and running](pic/building-and-running.md) – settings, IDE, simulator, MPLAB IPE and
  ipecmd, configuration words, problems and solutions

## Shared libraries

- [Shared libraries](libraries.md) – project type Library: `@Export`, the C interface and
  header, types at the boundary, errors, handles, callbacks, events, use from tsbNeoBasic

## NeoBasic Adds

- [NeoBasic Adds](adds/README.md) – features as source code to copy into a project: databases (SQLite,
  PostgreSQL, MySQL/MariaDB, SQL Server), AES and ZIP, QR codes and barcodes, second factor, charts,
  gauges and plots, rich text, CSV, command line programs, database migrations, MQTT, electronic
  invoices, SEPA payments, sound, Banana Pi (documentation in German)
  invoices, SEPA payments, sound, Banana Pi, agenda for medical practices, checking uploaded pictures (documentation in English and German)
## Tools

- [Command line compiler](cli.md) – `tsbneobasic`: check, build, run, test, trace (traceability
  matrix), new, add, import, flash, api, coverage
- [Build targets](targets.md) – Linux, Windows, macOS, ARM, Android, iOS; debug and release; web servers
- [Project format](project-format.md) – `.tsbnbproj` / `.tsbnb` and API 1 / Web 1 projects
- [The IDE](ide.md) – `tsbneobasic-ide`: editor, completion, errors, find and replace, go to
  definition, designer, style and menu editor, renaming and undo, build settings, running tests

## Validation

- [Validation documents](validation/README.md) – for using tsbNeoBasic as a tool and SOUP in
  regulated products: tool description, anomalies, memory safety, cybersecurity, SBOM,
  vulnerability scan, verification evidence, user validation, CRA risk management

## About

tsbNeoBasic is a product of tsbSoftware and has no connection to Xojo, Inc. No source code,
libraries or other software components of Xojo, Inc. were used to create the compiler, the
runtime or the IDE. “API 1” and “Web 1” are used only to describe compatibility with that
language level and project format. The libraries contained in the runtime are listed with
their licenses in [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md).
