# 03 Memory safety

## 1 Summary

- **Compiler and IDE** are written in Rust without `unsafe` (only exception: a query of the
  Windows language in the IDE). Memory errors in the tool itself are therefore excluded by the
  language; errors show up as an error message or a controlled abort.
- **Generated programs** manage memory automatically through reference counting. Array
  accesses are always range-checked, Nil accesses and invalid type conversions raise
  exceptions, all variables start with 0/Nil. The only language features without this
  protection are `Ptr`, `MemoryBlock` from foreign memory and `Declare`.
- **The runtime library** needs `unsafe` at the interfaces to the generated code (fixed
  memory layouts of objects, strings, arrays) and to operating system APIs (GUI, network,
  signals, JNI, Objective-C). The inventory is in
  [generated/unsafe-inventory.md](../generated/unsafe-inventory.md).
- The analysis found five memory errors in the runtime and in the code generator. They are
  fixed and backed by tests ([02, A-01 to A-05](02-anomalies.md#a-fixed-anomalies)).
  Residual risks are listed in section 11.

## 2 Architecture and trust boundaries

| Layer | Memory safety through |
|---|---|
| Source code of the user (BASIC) | language rules: no pointers except `Ptr`, automatic memory management, runtime checks |
| Code generator (Cranelift / C) | generates the checks; itself safe Rust |
| Generated machine code | calls the runtime for memory management and library functions |
| Runtime `tsbnb_rt` | safe Rust, `unsafe` at limited, documented locations |
| Embedded C code | only the C/assembly parts of ring (from BoringSSL: AES, elliptic curves, hashes for TLS); TLS (rustls) and crypto (RustCrypto) are written in Rust ([05](05-sbom.md), [06](06-vulnerability-scan.md)) |
| System libraries | GTK, Win32, AppKit, Android, UIKit – loaded at run time |

## 3 Memory model of generated programs

| Element | Representation | Release |
|---|---|---|
| Objects | header with atomic reference counter and class, followed by the fields; initialized with 0 | counter 0: destructor, release fields, free memory |
| Strings | immutable UTF-8 bytes with reference counter; literals are immortal | reference counting |
| Arrays | header with length, capacity, dimensions; elements initialized with 0 | reference counting; elements are released with the array |
| `WeakRef` | table address → generation | returns `Nil` when the object has been freed |
| Delegates | function and target (strong, or weak with `WeakAddressOf`) | weak target gone: `NilObjectException` on call |
| Structures | values, copied on assignment | with the owner |
| Cycles | are not detected by reference counting | freed only by `Runtime.CollectCycles` (C-36) |

## 4 Runtime checks

| Check | Behavior | Evidence |
|---|---|---|
| Array index | every access is checked (also multi-dimensional); outside: `OutOfBoundsException`. `#Pragma DisableBoundsChecking` is ignored | tests 03, 04, 11, 22 |
| Array size | `Dim`/`Redim` that do not fit into memory: `OutOfMemoryException`, array unchanged | test 37 |
| Nil object | field and method access on `Nil`: `NilObjectException` | tests 03, 17, 22, 32 |
| Type conversion | downcast and `CType` check the class: `IllegalCastException`; variant of the wrong type: `TypeMismatchException` | test 03 |
| Integer overflow | wraps around silently (intended, [C-02](02-anomalies.md#c-intentional-deviations-and-defined-behavior)) – not a memory error | test 37 |
| Integer division by 0 | result 0 (intended, C-01); `Minimum \ -1` wraps around, no processor trap | test 37 |
| Floating point → integer | saturating, NaN → 0 (no undefined behavior) | – |
| MemoryBlock (own memory) | every access checked, overflow-safe: `OutOfBoundsException` | tests 18, 37 |
| Initialization | all local variables, fields and array elements start with 0/Nil/"" | – |
| Stack overflow | report and exit code 1 (Unix: signal handler on its own stack; Windows: vectored exception handler); cannot be caught | test 33 |
| Exceptions | one global slot for the current exception; the generated code checks after every runtime call that can raise an exception | all tests |

## 5 `unsafe` in the runtime

The inventory per file ([generated/unsafe-inventory.md](../generated/unsafe-inventory.md))
shows where `unsafe` is used. The areas and their purpose:

| Area | Files | Why `unsafe` | Safeguard |
|---|---|---|---|
| Objects, strings, arrays | `object.rs`, `string.rs`, `array.rs` | fixed memory layouts that the generated code reads directly | sizes overflow-safe; range checks; tests 02, 03, 37 |
| Exceptions, threads | `exc.rs`, `gil.rs` | global states, protected by the global lock | one BASIC execution at a time |
| Stack overflow | `stackguard.rs` | signal handler, alternate stack | test 33 |
| Ptr, MemoryBlock, Declare | `misc.rs`, `mem.rs`, `dl.rs` | memory and functions from outside | MemoryBlock checked; `Ptr`/`Declare` the responsibility of the user (section 6) |
| GUI | `desktop/*` | Win32, GTK, AppKit through C and Objective-C interfaces | GUI tests (GTK, Wine) |
| Mobile | `mobile/*`, `android.rs`, `ios.rs` | JNI, Objective-C, OpenGL ES (Android and iOS only; the desktop host of 0.43.0 was removed in 27.0.0, A-191) | emulator tests |
| Network, database, web | `net.rs`, `db.rs`, `web/mod.rs` | passing objects and strings to the generated code | tests 06, 09, 15, 16, 19, web tests |

The runtime contains no `panic!`/`unreachable!`. A Rust panic (e.g. in a library) cannot
leave an `extern "C"` interface and terminates the program in a controlled way
(Rust ≥ 1.81). There is no custom panic handler. Such an abort is the safe end of a fault, not
a memory error: A-190 (`PDFSignature` with a damaged PDF, 0.43.0) was an example – the bounds
check stopped the access, the program ended; since 27.0.0 the parser checks its accesses and
gives an error.

**Desktop host for mobile apps (0.43.0 only).** Its `unsafe` code (window, OpenGL, input through
X11/EGL, Win32/WGL, AppKit) was only in programs of a mobile project built for a desktop target;
web, desktop and console programs did not contain it. It was removed in 27.0.0 (A-191).

## 6 Raw memory interfaces

These language features bypass memory safety and are the responsibility of the application
code:

| Interface | Risk | Recommendation |
|---|---|---|
| `Ptr` (reading and writing, `p.Int32(off) = v`) | arbitrary addresses without any check except Nil | not in safety-relevant code |
| `MemoryBlock` from a `Ptr` | size unknown (−1), no range check | pass the size (`New MemoryBlock(p, size)`) |
| `Ptr` from a `MemoryBlock` | becomes invalid when the block is freed | keep the block as long as the `Ptr` is used |
| `Declare` | a wrong signature leads to a crash; arbitrary libraries | check signatures against the headers; full library paths (A-48) |
| `Declare … Lib "tsbnb_rt"` | calls internal runtime functions directly | do not use |

## 7 Concurrency

BASIC threads are operating system threads, but only the holder of a global lock executes
BASIC code. The lock changes hands only at fixed points (loop ends, about every 10 ms, and
blocking calls). Data races between BASIC threads are therefore excluded. Helper threads of
the runtime (socket connections, web server, shell output) do not touch BASIC objects; they
pass data through channels and locked buffers.

Exception: web programs in the max performance mode (`WebMode = MaxPerformance`, off by default;
new 2027-01-01, not released). There each session has its own lock and its own module data, and
sessions run at the same time. Data of `App` is protected by a second lock that the compiler sets;
the runtime's state by a third one; reference counters are atomic. Data races are excluded as long
as no object of `App` is handed to a session and no object of a session to `App` (C-43).

## 8 Error and abort paths

| Situation | Behavior |
|---|---|
| Unhandled exception | report with class, message and call stack on stderr, exit code 1 |
| Unhandled exception in a thread | report, the thread ends, the program continues |
| Out of memory for objects or strings | message `OutOfMemoryException`, exit code 1 |
| Out of memory for arrays or MemoryBlock | catchable `OutOfMemoryException` |
| Stack overflow | report, exit code 1 |
| Internal error of the runtime (panic) | program abort |

For medical devices, process monitoring is recommended that brings the program into a safe
state after an abort.

## 9 C backend

For ARM 32-bit (Raspberry Pi) and iOS the compiler generates C code that zig (or clang)
translates: `-std=gnu11 -fwrapv -fno-strict-aliasing -O2` (release). `-fwrapv` makes signed
overflow defined, `-fno-strict-aliasing` permits the memory layouts of the runtime. Both
backends behave identically in all tests; every golden test file runs with both
([07](07-verification-evidence.md)).

## 10 Fixed findings

The analysis found and fixed ([02, section A](02-anomalies.md#a-fixed-anomalies)):
A-01 processor trap on `Minimum \ -1`, A-02 overflow in array sizes, A-03 destructor with
`Me`, A-04 MemoryBlock bounds, A-05 random bytes, A-14 memory leak in delegates.

## 11 Residual risks

| Residual risk | Assessment |
|---|---|
| Defects in `unsafe` code of the runtime that the tests do not cover | medium – limited to the areas in section 5; memory error tools (sanitizers, Miri) were not used |
| Defects in the C parts of ring | low – versions without known vulnerabilities ([06](06-vulnerability-scan.md)); updated with every version |
| Raw memory interfaces in the application code | high, if used – responsibility of the user (section 6) |
| Reference cycles (C-36) | medium – memory growth, not a memory error; `Runtime.CollectCycles` |

## 12 Recommended coding rules for medical device software

1. No `Ptr` arithmetic and no `MemoryBlock`s from foreign pointers in safety-relevant code.
2. `Declare` only with checked signatures and full library paths.
3. Check the divisor before every integer division (C-01), check value ranges before calculations (C-02).
4. Check floating-point results for NaN and infinity (C-03).
5. Handle all exceptions; plan for `OutOfMemoryException` with large arrays.
6. Avoid reference cycles (parent references as `WeakRef`); observe `Runtime.ObjectCount` in long-term tests.
7. Limit recursion.
8. Do not perform long calculations in web events (C-28).
9. Use only release packages from `tools/package.sh` for product builds.
