# Referenz: `TsbAes`

Alle Längen in Bytes. Strings enthalten beliebige Bytes. Fehler in den Argumenten lösen eine
`InvalidArgumentException` aus (Meldung beginnt mit `TsbAes:`), Bereichsfehler bei den
Array-Varianten eine `OutOfBoundsException`.

## Erzeugen

| Member | Beschreibung |
|---|---|
| `Constructor(key As String)` | Schlüssel mit 16, 24 oder 32 Bytes (AES-128/-192/-256); sonst `InvalidArgumentException`. Berechnet Tabellen und Rundenschlüssel (ca. 50 µs) |
| `Const kBlockSize = 16` | Blockgröße |
| `Function KeySize() As Integer` | 16, 24 oder 32 |
| `Function Rounds() As Integer` | 10, 12 oder 14 |

## Einzelne Blöcke

| Member | Beschreibung |
|---|---|
| `Function EncryptBlock(block As String) As String` | verschlüsselt genau 16 Bytes |
| `Function DecryptBlock(block As String) As String` | entschlüsselt genau 16 Bytes |
| `Sub EncryptBlockAt(buf() As UInt8, offset As Integer)` | verschlüsselt `buf(offset)` … `buf(offset + 15)` an Ort und Stelle |
| `Sub DecryptBlockAt(buf() As UInt8, offset As Integer)` | entschlüsselt an Ort und Stelle |

## ECB

| Member | Beschreibung |
|---|---|
| `Function EncryptECB(data As String) As String` | jeder Block für sich, ohne Auffüllung; Länge muss ein Vielfaches von 16 sein |
| `Function DecryptECB(data As String) As String` | dasselbe rückwärts |

ECB zeigt gleiche Blöcke als gleiche Blöcke. Nur für einzelne Blöcke (z. B. Schlüssel verpacken)
geeignet, nicht für Daten.

## CBC

| Member | Beschreibung |
|---|---|
| `Function EncryptCBC(data As String, iv As String, pad As Boolean = True) As String` | `iv` 16 Bytes. `pad` True: PKCS#7 (1 bis 16 Bytes werden angehängt, das Ergebnis ist 1 bis 16 Bytes länger); False: Länge muss ein Vielfaches von 16 sein |
| `Function DecryptCBC(data As String, iv As String, pad As Boolean = True) As String` | `pad` True: prüft und entfernt die Auffüllung, ungültige Auffüllung → `InvalidArgumentException` „TsbAes: invalid padding“; leere Daten → Ausnahme |

## CTR

| Member | Beschreibung |
|---|---|
| `Function CTR(data As String, counter As String, littleEndian As Boolean = False) As String` | ver- und entschlüsselt (dieselbe Operation). `counter`: erster Zählerblock (16 Bytes). Beliebige Länge, Ergebnis gleich lang. `littleEndian` False: der Block zählt als 128-Bit-Zahl Big Endian hoch (SP 800-38A, wie OpenSSL `aes-*-ctr`); True: Little Endian (WinZip-AES, Zähler beginnt dort bei 1). Überlauf geht ringsum (FF…FF → 00…00) |
| `Sub CTRAt(buf() As UInt8, offset, length, counter() As UInt8, littleEndian As Boolean)` | dasselbe an Ort und Stelle; `counter` (16 Bytes) steht danach auf dem nächsten Block. Mehrere Aufrufe hintereinander ergeben denselben Strom wie ein Aufruf, wenn jede Länge außer der letzten ein Vielfaches von 16 ist |

## Hilfen

| Member | Beschreibung |
|---|---|
| `Shared Function SelfTest() As Boolean` | prüft gegen FIPS-197 Anhang C.1–C.3 (ver- und entschlüsseln) und SP 800-38A F.2.1 (CBC), F.5.1 (CTR). Für eine Prüfung beim Programmstart |
| `Shared Function ToBytes(s As String) As UInt8()` | die Bytes eines Strings als Array |
| `Shared Function FromBytes(b() As UInt8, offset, length) As String` | Bytes aus dem Array als String |

## Threads

Ein Objekt darf nicht von zwei Threads zugleich benutzt werden. Mehrere Objekte (auch mit demselben
Schlüssel) sind unabhängig.
