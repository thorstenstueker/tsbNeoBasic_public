# Core classes and functions

The core framework is compiled into every program, whatever its project type (console,
desktop, web or service).

* [Object](#object)
* [Exceptions](#exceptions)
* [The application object](#the-application-object)
* [Dictionary, DictionaryEntry and Pair](#dictionary)
* [Collection](#collection)
* [Variant helpers](#variant-helpers)
* [WeakRef](#weakref)
* [Iterable and Iterator](#iterable-and-iterator)
* [MemoryBlock](#memoryblock)
* [Structures](#structures)
* [Bitwise](#bitwise)
* [Math functions](#math-functions)
* [Random](#random)
* [Crypto](#crypto)
* [JSON: JSONItem, ParseJSON, GenerateJSON](#json)
* [Dates and times](#dates-and-times)
* [Numeric type helpers](#numeric-type-helpers)
* [Runtime](#runtime)
* [Introspection](#introspection)
* [Version constants](#version-constants)

---

## Object

`Object` is the root class of every class. It has no members of its own. Variables of type
`Object` can hold any instance; use `IsA` and a cast to get back the concrete type.

```basic
Var things() As Object
things.Add(New Dictionary)
things.Add(New Random)
For Each o As Object In things
  If o IsA Dictionary Then Print "a dictionary"
Next
```

---

## Exceptions

All exceptions derive from `RuntimeException`. You raise them with `Raise` and catch them with
`Try … Catch`.

### RuntimeException

| Member | Signature | Description |
|--------|-----------|-------------|
| Message | `Property Message As String` | Human-readable description. |
| ErrorNumber | `Property ErrorNumber As Integer` | Numeric error code (0 if none). |
| Reason | `Computed Reason As String` | Same as `Message` (2019r2 name). |
| Stack | `Function Stack() As String()` | Call stack at the point where the exception was raised, one entry per line. |
| Constructor | `Sub Constructor()` | Empty exception. |
| Constructor | `Sub Constructor(msg As String, num As Integer = 0)` | Exception with message and number. |

### Built-in exception classes

| Class | Typical cause |
|-------|---------------|
| `NilObjectException` | A member was accessed through a `Nil` reference. |
| `OutOfBoundsException` | Array or string index outside the valid range. |
| `TypeMismatchException` | A Variant could not be converted to the requested type. |
| `KeyNotFoundException` | `Dictionary.Value` was asked for a key that does not exist. |
| `IllegalCastException` | A cast to an incompatible class. |
| `UnsupportedOperationException` | An operation that the runtime does not provide (see the compatibility-only classes). |
| `InvalidArgumentException` | An argument outside the accepted range, e.g. `Random.InRange` with maximum < minimum. |
| `IOException` | File or stream error. |
| `OutOfMemoryException` | Memory could not be allocated (the program stops with this message). |
| `UnsupportedFormatException` | A value could not be parsed (e.g. a date or number string). |
| `FunctionNotFoundException` | A `Soft Declare` refers to a function or library that does not exist. |
| `ThreadAccessingUIException` | Code in a `Thread` used a window or control of a desktop program (see [threads-timers.md](threads-timers.md#threads-and-the-user-interface)). |
| `RegExException` | Invalid regular expression. |
| `PlatformNotSupportedException` | A feature not available on the current operating system. |
| `JSONException` | Invalid JSON text given to `JSONItem` / `ParseJSON`. |
| `DatabaseException` | SQL error (see [database.md](database.md)). |
| `XmlException` | Invalid XML (see [xml-soap.md](xml-soap.md)). |
| `SOAPException` | SOAP request failed. |
| `ThreadEndException` | Used to unwind a thread that is being stopped with `Kill`/`Stop`; do not catch it in thread code. |
| `KeychainException`, `OLEException` | Raised by the keychain classes (`ErrorNumber`: -25300 not found, -25299 already there, -25291 no store) and the OLE classes. |

The classes `EndException`, `StackOverflowException` and `IteratorException` also exist, so
that code which catches them compiles; the runtime does not raise them itself.

You can derive your own exception classes:

```basic
Class QuotaExceeded Inherits RuntimeException
  Property Limit As Integer
End Class

Sub Reserve(n As Integer)
  If n > 100 Then
    Var e As New QuotaExceeded
    e.Message = "at most 100 seats"
    e.Limit = 100
    Raise e
  End If
End Sub
```

An exception that is not caught anywhere reaches the application's `UnhandledException`
event. If that event returns `False` (or is not implemented), the program writes the class,
the message and the call stack of the exception to the standard error output and ends with
exit code 1.

---

## The application object

Every project has exactly one application class (usually called `App`), derived from
`ConsoleApplication`, `ServiceApplication`, `Application` (desktop) or `WebApplication`. The
instance is reachable everywhere through the global name `App`. The members below are common
to all application types; the type-specific ones are described in [console.md](console.md),
[desktop.md](desktop.md) and [web.md](web.md).

| Member | Signature | Description |
|--------|-----------|-------------|
| UnhandledException | `Event UnhandledException(error As RuntimeException) As Boolean` | An exception was not caught. Return `True` to keep the program running. |
| Close | `Event Close()` | The program is about to end. |
| MajorVersion, MinorVersion, BugVersion | `Computed … As Integer` (read-only) | Version numbers from the project settings. |
| ShortVersion, LongVersion | `Computed … As String` (read-only) | Version strings from the project settings. |
| ExecutableFile | `Computed ExecutableFile As FolderItem` (read-only) | The running executable. |
| DoEvents | `Sub DoEvents(ms As Integer = -1)` | Processes pending timer, socket and thread events, waiting up to `ms` milliseconds for them. Mainly useful in console programs. |
| SleepCurrentThread | `Sub SleepCurrentThread(ms As Integer)` | Pauses the current thread. |
| CurrentThread | `Function CurrentThread() As Thread` | The `Thread` whose code is running, `Nil` on the main thread. |

```basic
Function UnhandledException(error As RuntimeException) As Boolean
  StdErr.WriteLine("unexpected: " + error.Message)
  Return True   // keep running
End Function
```

---

## Dictionary

A `Dictionary` maps keys to values. Keys and values are Variants; keys are compared by value
for strings and numbers (string keys are case-insensitive, as in API 1) and by identity for
objects. Entries keep their insertion order.

### Creating

```basic
Var ages As New Dictionary
ages.Value("Mira") = 34
ages.Value("Jonas") = 29

// with initial entries (Pair syntax `key : value`)
Var colors As New Dictionary("sky" : &c3399FF, "grass" : &c33AA33)
```

### Members

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | Empty dictionary. |
| Constructor | `Sub Constructor(ParamArray entries As Pair)` | Dictionary with the given entries. |
| Value | `Function Value(key As Variant) As Variant` / `Sub Value(key As Variant, Assigns v As Variant)` | Get or set a value. Reading a missing key raises `KeyNotFoundException`. |
| Lookup | `Function Lookup(key As Variant, defaultValue As Variant) As Variant` | The value, or `defaultValue` if the key is missing. |
| HasKey | `Function HasKey(key As Variant) As Boolean` | `True` if the key exists. |
| Remove | `Sub Remove(key As Variant)` | Removes an entry. |
| Clear | `Sub Clear()` | Removes all entries. |
| Count | `Function Count() As Integer` | Number of entries. |
| KeyCount | `Computed KeyCount As Integer` (read-only) | Same as `Count`. |
| Keys | `Function Keys() As Variant()` | All keys in insertion order. |
| Values | `Function Values() As Variant()` | All values in insertion order. |
| Key | `Function Key(index As Integer) As Variant` | Key at position `index`. |
| Clone | `Function Clone() As Dictionary` | Shallow copy. |
| GetIterator | `Function GetIterator() As Iterator` | Makes `For Each` work (see below). |
| CompareKeys | `Event CompareKeys(lhs As Variant, rhs As Variant) As Integer` | In a subclass: compares two keys (0 = the same key, as `StrComp`). A subclass that handles it keeps its entries itself and asks the event on every lookup (a stored key as `lhs`), so it can make keys case-sensitive; lookups then take longer with many entries. Without it, string keys are compared without regard to case. |

### Iterating

`For Each` over a dictionary yields `DictionaryEntry` objects with the properties `Key` and
`Value`:

```basic
For Each entry As DictionaryEntry In ages
  Print entry.Key.StringValue + " is " + entry.Value.StringValue
Next

// or by keys
For Each k As Variant In ages.Keys
  Print k.StringValue
Next
```

### Pair

`Pair` holds two Variants, `Left` and `Right`. The expression `a : b` creates a pair (it is
right-associative, so `a : b : c` is `a : (b : c)`); `New Pair(a, b)` is equivalent.

| Member | Signature | Description |
|--------|-----------|-------------|
| Left | `Property Left As Variant` | First element. |
| Right | `Property Right As Variant` | Second element. |
| Constructor | `Sub Constructor(l As Variant, r As Variant)` | Creates the pair. |

---

## Collection

The classic key/value list. Indexes are **1-based**. New code should prefer `Dictionary`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Add | `Sub Add(value As Variant, key As String = "")` | Appends a value, optionally under a key. |
| Count | `Function Count() As Integer` | Number of items. |
| Item | `Function Item(index As Integer) As Variant` | Item by position (1-based). |
| Item | `Function Item(key As String) As Variant` | Item by key. |
| Remove | `Sub Remove(index As Integer)` / `Sub Remove(key As String)` | Removes an item. |

---

## Variant helpers

A `Variant` holds a value of any type. Assigning it to a typed variable converts it. The
following members are available on Variant values:

| Member | Result | Description |
|--------|--------|-------------|
| `StringValue` | String | Value as text. |
| `IntegerValue`, `Int64Value` | Integer | Value as 64-bit integer. |
| `Int32Value` | Int32 | Value as 32-bit integer. |
| `DoubleValue`, `SingleValue` | Double / Single | Value as floating point number. |
| `CurrencyValue` | Currency | Value as exact fixed point number (four decimals). |
| `BooleanValue` | Boolean | Value as Boolean. |
| `ColorValue` | Color | Value as Color. |
| `ObjectValue` | Object | Value as object reference. |
| `Type` | Integer | Type code (see below). |
| `IsNull` | Boolean | `True` if the Variant is `Nil`. |
| `IsNumeric` | Boolean | `True` if the value is a number or a numeric string. |
| `IsArray` | Boolean | Always `False` in this runtime. |
| `Hash` | Integer | Hash code of the value. |

The global functions `VarType(v)` and `IsNull(v)` do the same as `v.Type` and `v.IsNull`.

Type codes are available as shared members of `Variant`: `Variant.TypeNil`,
`TypeInteger`, `TypeInt32`, `TypeLong`, `TypeInt64`, `TypeSingle`, `TypeDouble`,
`TypeCurrency`, `TypeDate`, `TypeDateTime`, `TypeString`, `TypeObject`, `TypeBoolean`,
`TypeColor`, `TypeArray`, `TypeText`, `TypePtr`, `TypeCFStringRef`, `TypeWString`,
`TypeCString`, `TypeStructure`.

```basic
Sub Show(v As Variant)
  Select Case v.Type
  Case Variant.TypeString
    Print "text: " + v.StringValue
  Case Variant.TypeInteger, Variant.TypeInt64
    Print "whole number: " + Str(v.IntegerValue)
  Case Variant.TypeNil
    Print "nothing"
  Else
    Print "something else"
  End Select
End Sub
```

---

## WeakRef

A `WeakRef` refers to an object without keeping it alive. When the last ordinary reference
goes away, the object is freed and `Value` returns `Nil`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor(o As Object)` | Creates a weak reference to `o`. |
| Value | `Computed Value As Object` (read-only) | The object, or `Nil` once it is gone. |

```basic
Var cache As New Dictionary
Var w As New WeakRef(cache)
cache = Nil
If w.Value Is Nil Then Print "the cache has been released"
```

Use weak references to break reference cycles, e.g. a child object pointing back to its owner.

---

## Iterable and Iterator

Any class can be used with `For Each` by implementing the interface `Iterable`, whose single
method returns an object implementing `Iterator`.

| Interface | Method | Description |
|-----------|--------|-------------|
| Iterable | `Function GetIterator() As Iterator` | Returns a new iterator positioned before the first element. |
| Iterator | `Function MoveNext() As Boolean` | Advances; returns `False` when there are no more elements. |
| Iterator | `Function Value() As Variant` | The current element. |

```basic
Class Countdown Implements Iterable
  Property From As Integer
  Function GetIterator() As Iterator
    Var it As New CountdownIterator
    it.Current = From + 1
    Return it
  End Function
End Class

Class CountdownIterator Implements Iterator
  Property Current As Integer
  Function MoveNext() As Boolean
    Current = Current - 1
    Return Current >= 0
  End Function
  Function Value() As Variant
    Return Current
  End Function
End Class

// usage
Var c As New Countdown
c.From = 3
For Each n As Integer In c
  Print Str(n)     // 3, 2, 1, 0
Next
```

The interfaces `ActionSource` and `actionNotificationReceiver` (method `PerformAction`) let
desktop controls notify other objects; see [desktop.md](desktop.md).

---

## MemoryBlock

A `MemoryBlock` is a block of raw bytes. It is used for binary data, for building or parsing
binary formats, and for passing buffers to native functions (it converts to `Ptr`). It also
converts to and from `String` (the bytes of the string).

`MutableMemoryBlock` is the same class under its namespaced name and can be used
interchangeably.

### Creating

```basic
Var mb As New MemoryBlock(16)       // 16 zero bytes
Var fromText As MemoryBlock = "ABC" // 3 bytes
Var bytes() As UInt8 = Array(1, 2, 3)
Var fromArray As New MemoryBlock(bytes)
```

A block created from a foreign pointer (`New MemoryBlock(p)`) has an unknown size (`Size` is -1);
no bounds checks are possible for such blocks.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| Size | `Integer` | Size in bytes. Assigning a new size grows (zero-filled) or shrinks the block. |
| LittleEndian | `Boolean` (default `True`) | Byte order used by the multi-byte accessors. |
| Data | `Ptr` (read-only) | Address of the first byte. |

### Constructors

| Signature | Description |
|-----------|-------------|
| `Sub Constructor(size As Integer)` | New zero-filled block. |
| `Sub Constructor(p As Ptr, size As Integer = -1)` | Wraps memory owned by someone else. |
| `Sub Constructor(bytes() As UInt8)` | Copy of a byte array. |

### Value accessors

All accessors take a 0-based byte `offset`. Each one is a get/assign pair:
`v = mb.Int32Value(4)` and `mb.Int32Value(4) = v`.

| Accessor(s) | Value type |
|-------------|-----------|
| `Byte`, `UInt8`, `UInt8Value` | unsigned 8-bit |
| `Int8`, `Int8Value` | signed 8-bit |
| `Short`, `Int16`, `Int16Value` | signed 16-bit |
| `UShort`, `UInt16`, `UInt16Value` | unsigned 16-bit |
| `Long`, `Int32`, `Int32Value` | signed 32-bit |
| `UInt32`, `UInt32Value` | unsigned 32-bit |
| `Int64`, `Int64Value` | signed 64-bit |
| `UInt64`, `UInt64Value` | unsigned 64-bit |
| `Ptr`, `PtrValue` | pointer |
| `BooleanValue` | Boolean (1 byte) |
| `SingleValue`, `DoubleValue` | floating point |
| `CurrencyValue` | Currency (8 bytes: Int64 holding value × 10,000) |
| `ColorValue(offset, bits)` | Color, stored as alpha, red, green, blue bytes |
| `StringValue(offset, length[, enc])` | `length` bytes as String |
| `CString`, `CStringValue` | zero-terminated string |
| `PString` | length-prefixed string (1 length byte) |
| `WString` | zero-terminated UTF-16 string |

### Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| LeftB / Left | `Function LeftB(length As Integer) As MemoryBlock` | Copy of the first `length` bytes. |
| RightB / Right | `Function RightB(length As Integer) As MemoryBlock` | Copy of the last `length` bytes. |
| MidB / Mid | `Function MidB(offset As Integer, length As Integer = -1) As MemoryBlock` | Copy of a range (0-based offset; -1 = to the end). |
| Clone | `Function Clone() As MemoryBlock` | Copy of the whole block. |
| IndexOf | `Function IndexOf(find As String, start As Integer = 0) As Integer` | Byte offset of `find`, or -1. |
| Append | `Sub Append(data As MemoryBlock)` | Appends bytes (the block grows). |
| Insert | `Sub Insert(offset As Integer, data As MemoryBlock)` | Inserts bytes. |
| Remove | `Sub Remove(offset As Integer, length As Integer)` | Removes bytes. |
| `mb(i)` | subscript | Reads or writes the byte at index `i`. |

### Example: a small binary header

```basic
// 2-byte magic, 1-byte version, 4-byte big-endian payload length
Function MakeHeader(payloadLength As Integer) As String
  Var h As New MemoryBlock(7)
  h.LittleEndian = False
  h.StringValue(0, 2) = "TB"
  h.UInt8Value(2) = 1
  h.UInt32Value(3) = payloadLength
  Return h   // converts to String
End Function

Function PayloadLength(header As MemoryBlock) As Integer
  header.LittleEndian = False
  If header.StringValue(0, 2) <> "TB" Then Raise New UnsupportedFormatException("not a TB header")
  Return header.UInt32Value(3)
End Function
```

---

## Structures

A `Structure` declared in a module or class is a fixed memory layout. Structure values convert
to `Ptr` (for Declares) and provide `StringValue(littleEndian As Boolean)` (get/assign) to read
or write all their bytes at once. See [declares.md](declares.md).

---

## Bitwise

Module with bit operations on 64-bit integers. `numBytes` / `numBits` limit the width of the
operation: `BitXor(&h1FF, &h00F, 1)` is `&hF0` (only the low byte).

| Function | Signature |
|----------|-----------|
| BitAnd | `Function BitAnd(a As Int64, b As Int64, numBytes As Integer = 8) As Int64` |
| BitOr | `Function BitOr(a As Int64, b As Int64, numBytes As Integer = 8) As Int64` |
| BitXor | `Function BitXor(a As Int64, b As Int64, numBytes As Integer = 8) As Int64` |
| OnesComplement | `Function OnesComplement(a As Int64) As Int64` |
| ShiftLeft | `Function ShiftLeft(v As Int64, n As Integer, numBits As Integer = 64) As Int64` |
| ShiftRight | `Function ShiftRight(v As Int64, n As Integer, numBits As Integer = 64) As Int64` |

The global functions `BitwiseAnd(a, b)`, `BitwiseOr(a, b)` and `BitwiseXor(a, b)` are also
available, as are the operators `And`, `Or`, `Xor` and `Not` on integers.

```basic
Const kReadable = &b001
Const kWritable = &b010
Var flags As Integer = kReadable Or kWritable
If Bitwise.BitAnd(flags, kWritable) <> 0 Then Print "writable"
Print Str(Bitwise.ShiftLeft(1, 10))   // 1024
```

---

## Math functions

Global functions handled directly by the compiler. Angles are in radians.

| Function | Description |
|----------|-------------|
| `Abs(x)` | Absolute value (keeps integer type for integers). |
| `Sign(x)` | -1, 0 or 1. |
| `Sqrt(x)` | Square root. |
| `Pow(x, y)` | x to the power of y (the operator `^` does the same). |
| `Exp(x)`, `Log(x)` | e^x and natural logarithm. |
| `Sin`, `Cos`, `Tan` | Trigonometric functions. |
| `ASin`, `ACos`, `ATan` | Inverse functions. |
| `ATan2(y, x)` | Angle of the vector (x, y). |
| `Floor(x)`, `Ceil(x)` / `Ceiling(x)` | Round down / up. |
| `Round(x)` | Round to the nearest whole number. |
| `Max(a, b)`, `Min(a, b)` | Larger / smaller of two numbers (result type follows the arguments). |
| `Rnd` | Random Double in [0, 1). |
| `RandomInt(minimum, maximum)` | Random integer in [minimum, maximum]. |

```basic
Function Distance(x1 As Double, y1 As Double, x2 As Double, y2 As Double) As Double
  Return Sqrt(Pow(x2 - x1, 2) + Pow(y2 - y1, 2))
End Function
```

---

## Random

A pseudo-random number generator. Each instance has its own state; setting `Seed` makes the
sequence reproducible. `System.Random` returns a new generator.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | Generator with a random seed. |
| Seed | `Computed Seed As Integer` | Current state; assign a value to restart a sequence. |
| Number | `Function Number() As Double` | Double in [0, 1). |
| InRange | `Function InRange(minimum As Integer, maximum As Integer) As Integer` | Integer in [minimum, maximum]; raises `InvalidArgumentException` if maximum < minimum. |
| LessThan | `Function LessThan(maximum As Integer) As Integer` | Integer in [0, maximum). |
| Gaussian | `Function Gaussian() As Double` | Normally distributed value (mean 0, deviation 1). |
| RandomizeSeed | `Sub RandomizeSeed()` | Picks a new random seed. |

```basic
Var dice As New Random
dice.Seed = 2024          // same rolls every run
For i As Integer = 1 To 5
  Print Str(dice.InRange(1, 6))
Next
```

---

## Crypto

Module with hash functions, key derivation, secure random bytes, AES encryption and RSA. All functions work
on Strings as byte sequences; use `EncodeHex` or `EncodeBase64` to display results.

The hash algorithm is selected with `Crypto.Algorithm` (or the 2019r2 name
`Crypto.HashAlgorithms`): `MD5`, `SHA1`, `SHA256`, `SHA512`.

| Function | Signature | Description |
|----------|-----------|-------------|
| Hash | `Function Hash(data As String, alg As Algorithm) As String` | Digest with the chosen algorithm. |
| MD5, SHA1, SHA256, SHA512 | `Function SHA256(data As String) As String` … | Shortcuts for `Hash`. |
| HMAC | `Function HMAC(key As String, data As String, alg As Algorithm) As String` | Keyed hash. |
| PBKDF2 | `Function PBKDF2(salt As String, data As String, iterations As Integer, desiredHashLength As Integer, alg As Algorithm) As String` | Password-based key derivation. |
| GenerateRandomBytes | `Function GenerateRandomBytes(count As Integer) As String` | Cryptographically secure random bytes. |
| AESGCMEncrypt | `Function AESGCMEncrypt(key As String, data As String, associatedData As String = "") As String` | Encrypts `data` of any length with AES-256-GCM and protects it against changes. See below. |
| AESGCMDecrypt | `Function AESGCMDecrypt(key As String, sealed As String, associatedData As String = "") As String` | The data again; `RuntimeException` for a wrong key and for changed or incomplete data. |
| RSAGenerateKeyPair | `Function RSAGenerateKeyPair(bits As Integer, ByRef privateKey As String, ByRef publicKey As String) As Boolean` | New key pair; keys are hex-encoded DER. |
| RSAEncrypt | `Function RSAEncrypt(data As MemoryBlock, publicKey As String) As MemoryBlock` | Encrypts a short message. |
| RSADecrypt | `Function RSADecrypt(data As MemoryBlock, privateKey As String) As MemoryBlock` | Decrypts it. |
| RSASign | `Function RSASign(data As MemoryBlock, privateKey As String) As MemoryBlock` | Signature of `data`. |
| RSAVerifySignature | `Function RSAVerifySignature(data As MemoryBlock, signature As MemoryBlock, publicKey As String) As Boolean` | Checks a signature. |
| RSAVerifyKey | `Function RSAVerifyKey(key As String) As Boolean` | Checks that a key is well-formed. |

```basic
// store a password hash with a random salt
Var salt As String = Crypto.GenerateRandomBytes(16)
Var stored As String = EncodeHex(salt) + "$" + _
  EncodeHex(Crypto.PBKDF2(salt, "correct horse", 100000, 32, Crypto.Algorithm.SHA256))

// encrypt data for a database field; the row's id is protected with it
Var key As String = Crypto.PBKDF2(salt, passphrase, 600000, 32, Crypto.Algorithm.SHA256)
Var sealed As String = Crypto.AESGCMEncrypt(key, secret, "row 17")
rec.Column("secret") = EncodeBase64(sealed)
Try
  secret = Crypto.AESGCMDecrypt(key, sealed, "row 17")
Catch e As RuntimeException
  // wrong key, another row, or the data was changed
End Try

// sign and verify
Var priv, pub As String
If Crypto.RSAGenerateKeyPair(2048, priv, pub) Then
  Var sig As MemoryBlock = Crypto.RSASign("invoice #17", priv)
  Print Str(Crypto.RSAVerifySignature("invoice #17", sig, pub))   // True
End If
```

**AES-256-GCM** (`AESGCMEncrypt`, `AESGCMDecrypt`; NIST SP 800-38D):

- The key is exactly 32 bytes. Any other length is an exception; a key is never padded or cut.
  Take the bytes from `GenerateRandomBytes(32)`, or derive them from a passphrase with `PBKDF2`.
  Never use the text of a passphrase itself.
- The result is binary: a nonce of 12 bytes, the encrypted data, a tag of 16 bytes (28 bytes more
  than `data`). Other programs can read it when they split it the same way. The nonce is new and
  random for every call, so the same data gives another result each time. Do not encrypt more than
  about four thousand million (2³²) texts with one key.
- `associatedData` is not encrypted and not part of the result, but the same text is needed to
  decrypt. Use it for what the data belongs to (a row, a user), so that nobody can move an
  encrypted value to another place.
- `AESGCMDecrypt` returns data only when all of it is genuine. The exception does not say what was
  wrong.

---

## JSON

### JSONItem

A `JSONItem` is either a JSON **object** (names mapped to values, in insertion order) or a
JSON **array**. Values are Variants holding String, numbers, Boolean, `Nil` or nested
JSONItems. An item becomes an array when you first use the array methods (`Add`, `Append`,
`Value(index)` …) and an object when you first use names.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` / `Sub Constructor(json As String)` | Empty item / parsed from text (raises `JSONException` on invalid input). |
| Load | `Sub Load(json As String)` | Replaces the content with parsed text. |
| IsArray | `Function IsArray() As Boolean` | `True` for arrays. |
| Count | `Function Count() As Integer` | Number of names or elements. |
| LastRowIndex | `Function LastRowIndex() As Integer` | `Count - 1`. |
| Clear | `Sub Clear()` | Removes everything. |
| Compact | `Property Compact As Boolean = True` | `False` produces indented output. |
| IndentSpacing | `Property IndentSpacing As Integer = 2` | Indentation when not compact. |
| EscapeSlashes | `Property EscapeSlashes As Boolean = True` | Writes `/` as `\/`. |
| DecimalFormat | `Property DecimalFormat As String` | `Format` pattern used for Doubles (empty = shortest form). |
| ToString | `Function ToString() As String` | The JSON text. |

Object members:

| Member | Signature | Description |
|--------|-----------|-------------|
| Value | `Value(name As String)` get/assign | Value of a name (assigning a JSONItem nests it). |
| Lookup | `Function Lookup(name As String, defaultValue As Variant) As Variant` | Value or default. |
| HasName / HasKey | `Function HasName(name As String) As Boolean` | Name exists. |
| Child | `Child(name As String)` get/assign `JSONItem` | Nested object or array. |
| Name / NameAt / KeyAt | `Function Name(index As Integer) As String` | Name at a position. |
| Names / Keys | `Function Names() As String()` | All names. |
| Remove | `Sub Remove(name As String)` | Removes a name. |

Array members:

| Member | Signature | Description |
|--------|-----------|-------------|
| Value / ValueAt / `item(i)` | `Value(index As Integer)` get/assign | Element at an index. |
| Child / ChildAt | `Function Child(index As Integer) As JSONItem` | Nested element. |
| Append / Add | `Sub Add(v As Variant)` | Appends an element. |
| Insert / AddAt | `Sub AddAt(index As Integer, v As Variant)` | Inserts an element. |
| Remove / RemoveAt | `Sub RemoveAt(index As Integer)` | Removes an element. |

```basic
Var order As New JSONItem
order.Value("id") = 1042
order.Value("paid") = False
Var lines As New JSONItem
Var l As New JSONItem
l.Value("sku") = "PEN-RED"
l.Value("qty") = 3
lines.Add(l)
order.Value("lines") = lines
order.Compact = False
Print order.ToString

Var back As New JSONItem(order.ToString)
Print back.Child("lines").Child(0).Value("sku").StringValue   // PEN-RED
```

### ParseJSON and GenerateJSON

`ParseJSON(json As String) As Variant` converts JSON text into Dictionaries (objects) and
Variant arrays (arrays). `GenerateJSON(v As Variant) As String` does the reverse for a
Dictionary (with nested Dictionaries, JSONItems and scalar values). Both are also accepted with
their namespace prefix.

```basic
Var d As Dictionary = ParseJSON("{""city"":""Graz"",""zip"":8010}")
Print d.Value("city").StringValue
d.Value("country") = "AT"
Print GenerateJSON(d)
```

---

## Dates and times

Three date classes exist:

* `Date` – the classic, **mutable** date. Setting a part normalizes the value
  (`Day = 32` moves into the next month). `TotalSeconds` counts from 1904-01-01 00:00 local time.
* `DateTime` – the 2019r2 date, based on seconds since 1970-01-01 UTC.
* `DateInterval` – a span of years, months, days, … used for date arithmetic.

`TimeZone` and `Locale` complete the set.

### Date

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | The current date and time. |
| Constructor | `Sub Constructor(other As Date)` | Copy. |
| Constructor | `Sub Constructor(year As Integer, month As Integer = 1, day As Integer = 1, hour As Integer = 0, minute As Integer = 0, second As Integer = 0)` | A given local date and time. |
| Constructor | `Sub Constructor(year, month, day As Integer, tz As TimeZone)` and with `hour, minute, second, nanosecond` | Namespaced-style constructors. The time zone is **ignored**: a `Date` is always in the computer's local time (use `DateTime` for other zones). |
| Constructor | `Sub Constructor(secondsFrom1970 As Double, tz As TimeZone)` | From a Unix time. |
| Now | `Shared Function Now() As Date` | Current date. |
| FromText | `Shared Function FromText(t As String, loc As Locale = Nil) As Date` | Parses an SQL-style date/time ("YYYY-MM-DD HH:MM:SS"); other text raises an `UnsupportedFormatException`. |
| Year, Month, Day, Hour, Minute, Second | `Computed … As Integer` | Parts; assignable (normalizing). |
| DayOfWeek | `Computed DayOfWeek As Integer` (read-only) | 1 = Sunday … 7 = Saturday. |
| DayOfYear, WeekOfYear | `Computed … As Integer` (read-only) | Day (1–366) and week number: week 1 is the week (Sunday to Saturday) that contains 1 January. |
| GMTOffset | `Computed GMTOffset As Double` | Offset to UTC in hours; the system's time zone until it is set. Setting it keeps the moment and shows it at that fixed offset: `Hour`, `Day` … and the text forms change, `SecondsFrom1970` does not. Parts set afterwards are read at that offset, and a copy or a date calculated from it keeps it. |
| TotalSeconds | `Computed TotalSeconds As Double` | Seconds since 1904-01-01 in the date's time zone (the clock time counted from 1904). |
| SecondsFrom1970 | `Computed SecondsFrom1970 As Double` | Unix time: seconds since 1970-01-01 UTC, the same in every time zone. |
| SQLDate, SQLDateTime | `Computed … As String` | "YYYY-MM-DD" / "YYYY-MM-DD HH:MM:SS"; assignable: text that is no such date raises an `UnsupportedFormatException` and leaves the date unchanged. A `T` between date and time is accepted. |
| ShortDate, LongDate, AbbreviatedDate | `Computed … As String` (read-only) | Date text in the system format (Windows and macOS: the user's settings; Linux: the locale of `LC_ALL`/`LC_TIME`/`LANG`). |
| ShortTime, LongTime | `Computed … As String` (read-only) | Time text in the system format, without and with seconds. |
| ToText | `Function ToText() As String` / `Function ToText(loc As Locale, dateStyle As FormatStyles = FormatStyles.Short, timeStyle As FormatStyles = FormatStyles.Short) As String` | Formatted text. `FormatStyles`: `None`, `Short`, `Medium`, `Long`, `Full`. |
| Operators | `d1 = d2`, `<`, `>` … | Dates compare chronologically. |
| Operators | `Date + DateInterval`, `Date - DateInterval`, `Date - Date` | Date arithmetic; the difference of two dates is a `DateInterval`. |

### DateTime

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor(secs As Double)` | From seconds since 1970. |
| Constructor | `Sub Constructor(year As Integer, month As Integer = 1, day As Integer = 1, hour As Integer = 0, minute As Integer = 0, second As Integer = 0)` | From parts (local time). |
| Constructor | `Sub Constructor(y, m, d As Integer, h = 0, mi = 0, s = 0, ns = 0, tz As TimeZone = Nil)` | The parts are read in the zone `tz` (`Nil`: local time), and `Timezone` is set to `tz`. Nanoseconds are ignored. |
| Constructor | `Sub Constructor(y, m, d As Integer, tz As TimeZone)` | Midnight of that day in `tz`. |
| Constructor | `Sub Constructor(seconds As Double, tz As TimeZone = Nil)` | From seconds since 1970; the parts are shown in `tz`. |
| Now | `Shared Function Now() As DateTime` | Current time. |
| SecondsFrom1970 | `Property SecondsFrom1970 As Double` | Unix time. |
| Timezone | `Property Timezone As TimeZone` | The zone in which the parts are calculated (`Nil`: the computer's local zone). |
| Year … Second, DayOfWeek, DayOfYear | `Computed … As Integer` (read-only) | Parts, in the zone `Timezone`. |
| SQLDate, SQLDateTime | `Function … As String` | SQL formats. |
| ToString | `Function ToString() As String` | Same as `SQLDateTime`. |
| ToString | `Function ToString(dateStyle As DateTime.FormatStyles, timeStyle As DateTime.FormatStyles = DateTime.FormatStyles.None) As String` | Formatted for `Locale.Current`. |
| ToString | `Function ToString(loc As Locale, dateStyle = Medium, timeStyle = Medium) As String` | Formatted for a locale (`Nil`: en-US), in the zone `Timezone`. |

### DateInterval

| Member | Signature |
|--------|-----------|
| Years, Months, Days, Hours, Minutes, Seconds, NanoSeconds | `Property … As Integer` |
| Constructor | `Sub Constructor(years = 0, months = 0, days = 0, hours = 0, minutes = 0, seconds = 0, nanoseconds = 0)` |

### TimeZone

A `TimeZone` is either a zone of the IANA time zone database ("Europe/Berlin",
"America/New_York"), with its daylight saving rules, or a fixed offset from GMT. The database is
built into the program, so zones work the same on every platform, also on Windows. `DateTime`
uses a zone for its parts and for formatting (`DateTime.Timezone`); the classic `Date` always
uses the computer's local time.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` | The computer's zone (as `Current`). |
| Constructor | `Sub Constructor(name As String)` | The IANA zone `name`. An unknown name raises `InvalidArgumentException` ("unknown time zone: …"). |
| Constructor | `Sub Constructor(secondsFromGMT As Integer)` | A fixed offset without daylight saving time. |
| Current | `Shared Function Current() As TimeZone` | The computer's zone by its IANA name. If the name cannot be determined, a fixed zone with the current offset. |
| Name | `Property Name As String` | The IANA name (for a fixed offset, the abbreviation). |
| Abbreviation | `Property Abbreviation As String` | Abbreviation of the zone at the moment the object was created. |
| SecondsFromGMT | `Property SecondsFromGMT As Integer` | Offset to UTC at the moment the object was created (for a fixed zone: the offset). |

```basic
Var berlin As New TimeZone("Europe/Berlin")
Var meeting As New DateTime(2024, 7, 1, 14, 0, 0, 0, berlin)
Var ny As New DateTime(meeting.SecondsFrom1970, New TimeZone("America/New_York"))
Print ny.SQLDateTime                // 2024-07-01 08:00:00
```

### Locale

A `Locale` supplies separators, the currency symbol and date patterns with month and weekday
names. Languages with their own patterns and names: German (`de`), English (`en-US`, and the
day-first English of other regions such as `en-GB`), French (`fr`), Spanish (`es`), Italian
(`it`), Dutch (`nl`) and Portuguese (`pt`). Other identifiers use the en-US patterns and names.

Locales are used by `DateTime.ToString(loc, …)`, `Date.ToText(loc, …)`,
`n.ToString(loc[, format])` on numbers and `Integer/Double.FromString(s, loc)`.

| Member | Signature | Description |
|--------|-----------|-------------|
| Constructor | `Sub Constructor()` / `Sub Constructor(identifier As String)` | Locale object with an identifier ("de-AT"). |
| Current | `Shared Function Current() As Locale` | The computer's language and region. |
| Raw | `Shared Function Raw() As Locale` | A neutral locale: `.` as decimal separator, no grouping separator. |
| Identifier | `Property Identifier As String` | The identifier. |
| DecimalSeparator, GroupingSeparator, CurrencySymbol | `Computed … As String` (read-only) | The locale's separators and currency symbol (`Locale.Raw`: "¤", no currency). |

Functions without a `Locale` argument (`Str`, `Format`, `Val`, `CDbl`) do not use the
locale; they always use `.` and `,`.

### Example

```basic
Var due As New Date(2025, 1, 31)
due.Month = due.Month + 1          // normalizes to 2025-03-03
Print due.SQLDate

Var start As New Date(2025, 3, 1)
Var later As Date = start + New DateInterval(0, 0, 10)
Var gap As DateInterval = later - start
Print Str(gap.Days) + " days"       // 10 days

Var stamp As DateTime = DateTime.Now
Print stamp.ToString(DateTime.FormatStyles.Long, DateTime.FormatStyles.Short)
```

The global functions `Ticks` (sixtieths of a second since the program started) and
`Microseconds` (a Double with the microseconds since the program started) measure elapsed time:

```basic
Var t0 As Double = Microseconds
DoTheWork
Print "took " + Format((Microseconds - t0) / 1000, "0.0") + " ms"
```

---

## Numeric type helpers

Shared members on the numeric type names (2019r2):

| Member | Description |
|--------|-------------|
| `Integer.FromHex(s)`, `Integer.FromBinary(s)`, `Integer.FromOctal(s)` | Parse digits in base 16, 2, 8. |
| `Integer.FromString(s[, loc])`, `Integer.FromText(s[, loc])` | Parse decimal text. With `loc`, the locale's separators are understood (`"1.234"` with `de-DE`); without, `,` group separators are skipped. |
| `Integer.Parse(s[, loc])` | Parse decimal text like `Val`; with `loc`, the locale's separators are understood. |
| `Integer.MaximumValue`, `Integer.MinimumValue` | Range of `Integer`. |
| `Double.FromString(s[, loc])`, `Double.FromText(s[, loc])`, `Single.FromText(s[, loc])` | Parse a floating-point number; `loc` as for `Integer.FromString`. |
| `Double.Parse(s[, loc])`, `Single.Parse(s[, loc])` | Parse like `Val`; with `loc`, the locale's separators are understood (`"2,75"` with `de-DE`). |
| `Boolean.FromString(s)` | `True` for "True" (any case) and "1", otherwise `False`. |

Instance methods on numbers: `n.ToString` / `n.ToText`, `n.Equals(other)`, and for integers
`n.ToHex`, `n.ToBinary`, `n.ToOctal`. `n.ToString(format)` formats like `Format(n, format)`;
`n.ToString(loc[, format])` formats with the separators of the locale `loc` (without a format:
grouped digits, for example `1.234.567` for `de-DE`).

```basic
Var mask As Integer = Integer.FromHex("FF00")
Print mask.ToBinary
Print Str(Double.Parse("2.5") * 2)
```

---

## Runtime

| Function | Description |
|----------|-------------|
| `Runtime.ObjectCount() As Integer` | Number of live objects (framework objects included). |
| `Runtime.MemoryUsed() As Integer` | Bytes used by live objects. |
| `Runtime.CollectCycles() As Integer` | Frees objects that only keep each other alive (reference cycles nothing else refers to), running their destructors; returns how many objects were freed. See [classes](../language/classes.md). |

Useful to find leaks: call them before and after a piece of work that should release
everything it created.

---

## Introspection

`Introspection.GetType(o As Object) As TypeInfo` (also for a Variant) returns information about
an object's class; `GetTypeInfo(TypeName)` does the same for a type named in the code
(`GetTypeInfo(Customer)`, `GetTypeInfo(Integer)`). There is one `TypeInfo` object per type.

`GetProperties` and `GetMethods` list the class's own public, protected and private members
first, then those of its superclasses, for the project's classes and the framework's (the
framework's internal members are not listed); `GetConstructors` lists the constructors
(inherited ones for a class without its own). `PropertyInfo.Value(obj)` reads and writes a
property – also arrays and structures, as a Variant holding them; `MethodInfo.Invoke(obj,
params)` calls a method (`obj` is `Nil` for shared members), `ConstructorInfo.Invoke(params)`
creates an object. Parameters with default values may be left out; a `ParamArray` takes all
values from its place on; arrays and structures are passed as Variants holding them; after the
call, `ByRef` parameters hold their new values in the `params` array. A method that takes a
value with `Assigns` gets that value as its last parameter. A wrong number of parameters raises
`InvalidArgumentException`.

`GetTypeInfo` of an enumeration gives a `TypeInfo` with `IsEnum` and `IsValueType` (`Name`
`Colour`, `FullName` `App.Colour` for an enum declared in `App`); of a structure, one with
`IsValueType` (not `IsClass`). An array held in a Variant gives `IsArray`, `ArrayRank` (the
number of dimensions: `Double(,)` has 2) and `ArrayElementType`. `IsPublic`/`IsProtected`/
`IsPrivate` of methods and constructors are those of each overload.

`GetAttributes` returns the attributes of a class or member (`Attributes( Hidden, Author =
"ada", Version = 3 )` before a method, `@Attributes …` lines in text projects): `Name`, and
`Value` as a String, Integer, Double or Boolean (`Nil` without a value).

The compiler writes the per-class access code only into programs that use `Introspection` or
`GetTypeInfo`; other programs contain just the table of class names. Of the framework's classes,
a program keeps the access code of those it creates or names in `GetTypeInfo`.

| Class | Main members |
|-------|--------------|
| TypeInfo | `Name`, `FullName`, `IsArray`, `ArrayRank`, `ArrayElementType`, `IsClass`, `IsEnum`, `IsInterface`, `IsPointer`, `IsPrimitive`, `IsValueType`, `IsPublic`, `BaseType`, `GetProperties`/`Properties`, `GetMethods`/`Methods`, `GetConstructors`/`Constructors`, `IsSubclassOf(t)` |
| PropertyInfo | `Name`, `PropertyType`, `CanRead`, `CanWrite`, `IsComputed`, `IsShared`, `IsPublic`, `IsProtected`, `IsPrivate`, `Value(obj)` (read and assign) |
| MethodInfo | `Name`, `ReturnType` (`Nil` for a `Sub`), `GetParameters`, `IsShared`, `IsPublic`, `IsProtected`, `IsPrivate`, `Invoke(base, params)` |
| ConstructorInfo | `GetParameters`, `IsPublic`, `IsProtected`, `IsPrivate`, `Invoke(params)` |
| ParameterInfo | `Name`, `ParameterType`, `IsByRef` |
| MemberInfo (all of the above) | `GetAttributes` |
| AttributeInfo | `Name`, `Value` |

```basic
Print Introspection.GetType(New Dictionary).Name   // Dictionary

// copy all readable and writable properties from one object to another
Sub CopyProperties(source As Object, target As Object)
  For Each p As Introspection.PropertyInfo In Introspection.GetType(source).GetProperties
    If p.CanRead And p.CanWrite And Not p.IsShared Then p.Value(target) = p.Value(source)
  Next
End Sub
```

---

## Version constants

| Name | Value |
|------|-------|
| `XojoVersion`, `RBVersion` | A Double identifying the implemented language level (2019r3.2): `2019.032` |
| `XojoVersionString`, `RBVersionString` | `"2019r3.2"` |

These constants exist so that version checks in existing source code keep working.
