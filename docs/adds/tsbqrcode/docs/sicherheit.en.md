# Security

A code generator does not process login data. Nevertheless there are points a program has to
watch out for.

## What the module itself ensures

| Topic | Measure |
|---|---|
| No third-party service | All symbols are created within the program. Data never go to an online generator (which would see e.g. Wi-Fi keys, TOTP secrets, serial numbers) |
| No third-party library | pure tsbNeoBasic source code; no SOUP in the program, readable and verifiable |
| Bounded sizes | all inputs are bounded (QR: version 40; Data Matrix: 1558 codewords; Code 128: 80 characters; image sizes: module ≤ 64 pixels, bar height ≤ 2000 pixels, label ≤ 1200 dpi). Huge images that fill the memory do not arise |
| No silent alteration | invalid data (wrong check digit, unknown GS1 AI, date 31.02., characters outside the character set) throw an exception. The module "corrects" nothing and guesses no lengths: on a medical device there must not be a code with data other than requested |
| SVG injection | text in the SVG (title, human readable text) is escaped with `&amp; &lt; &gt; &quot;`. A title like `<script>…` appears as text, not as an element. The codes themselves are only paths |
| Determinism | same input → same symbol (no random values); checked bit for bit against libdmtx |

## Obligations of the program

1. **Secrets in the code:** a QR code with `otpauth://…` (tsbGoogleAuth) or a Wi-Fi key
   shows the secret. Do not store, cache or log the image;
   display it only as long as necessary.
2. **The content of scanned codes is untrusted input:** the module does not read codes. Whoever reads codes with
   a scanner checks the content like any input (length, characters; GS1 data with
   `TsbGS1.Parse`).
3. **Addresses in QR codes:** encode only your own addresses. A QR code with a third-party address entered
   by a user can lead people to a fraudulent page ("quishing").
4. **UDI:** the GTIN must come from your own GS1 organisation (or another issuing entity)
   and be registered in the database (EUDAMED, GUDID). The module checks only the form.
   The label design (position, size, print quality according to ISO/IEC 15415/15416) is assessed by the
   manufacturer; a verifier measures the print quality.
5. **Printing:** print labels without scaling. Scaled images have modules of unequal width
   and are read poorly (see [referenz.en.md](referenz.en.md#tsbudilabel-accessory)).

## Readability is part of security

An unreadable UDI code is a defect of the product. Therefore the test checks every symbol with
independent readers (ZXing, libdmtx, own QR decoder) and not with its own code (see
[test.en.md](test.en.md)). An error that only an independent reader finds has already occurred during
development (EAN-13 with a leading 6, see [grenzen.en.md](grenzen.en.md#history)).
