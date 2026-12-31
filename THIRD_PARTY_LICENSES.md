# Third-party code in programs built with tsbNeoBasic

Every executable built by `tsbneobasic` statically links the runtime `tsbnb_rt` and with it the
libraries below. None of them is copyleft (no GPL/LGPL/MPL): static linking into closed-source
programs is allowed. Obligation: **ship the copyright and license notices** (e.g. in the
documentation or an About/Licenses screen); Apache-2.0 additionally requires passing on NOTICE
files and marking modifications.

| Component | Version | License | Note |
|---|---|---|---|
| rustls (`rustls`, `rustls-native-certs`, `rustls-pki-types`) | 0.23 | Apache-2.0 OR ISC OR MIT | TLS |
| ring | 0.17 | Apache-2.0 AND ISC | TLS crypto; contains code from BoringSSL – keep its notices |
| `rustls-webpki`, `untrusted` | | ISC | keep the copyright notice |
| `webpki-roots` (Mozilla root certificates, Android/iOS and fallback) | 1 | CDLA-Permissive-2.0 | keep the license text |
| RustCrypto (`md-5`, `sha1`, `sha2`, `hmac`, `pbkdf2`, `rsa`, `pkcs1`, `pkcs5`, `pkcs8`, `der`, `spki`, `pem-rfc7468`, `signature`, `cbc`, `block-padding`, `salsa20`, `scrypt`, `zeroize`, `base64ct`, `crypto-bigint`, `crypto-primes`), `getrandom` | | MIT OR Apache-2.0 | `Crypto` module |
| `spin` | | MIT | |
| `aes`, `aes-gcm`, `ghash`, `polyval`, `cipher`, `aead`, `ctr`, `universal-hash`, `pbkdf2`, `hmac`, `sha2`, `digest`, `block-buffer`, `crypto-common`, `inout`, `cpufeatures`, `typenum` | | MIT OR Apache-2.0 | |
| `subtle` | | BSD-3-Clause | keep the copyright notice |
| ICU4X (`icu_collator`, `icu_locale`, `icu_normalizer`, `icu_properties`, `icu_provider`, their `*_data` and `zerovec`, `zerotrie`, `tinystr`, `yoke`, `litemap`, `writeable`, `potential_utf` …) | | Unicode-3.0 | keep the Unicode license notice |
| `uuid`, `rustc-hash`, `polling`, `concurrent-queue`, `fastrand` | | Apache-2.0 (OR MIT) | |
| `libloading` | | ISC | keep the copyright notice |
| `tracing`, `strum`, `zmij` | | MIT | |
| `parking_lot`, `crossbeam-*`, `num-bigint`, `rand*`, `regex`, `serde*`, `either`, `rustix`, `zerocopy`, `ryu`, `byteorder` … | | MIT OR Apache-2.0 (some also BSD-2-Clause, BSL-1.0, Unlicense) | |
| `schannel` (system certificates on Windows) | | MIT | |
| `url`, `idna`, `percent-encoding`, `form_urlencoded`, `socket2`, `md-5`, `sha1`, `base64`, `security-framework*`, `core-foundation`, `futures-*` … | | MIT OR Apache-2.0 | |
| `unicode-normalization`, `unicode-properties`, `icu_properties_data` | | (MIT OR Apache-2.0) AND Unicode-3.0 | keep the Unicode license notice |
| `libc`, `bitflags`, `cfg-if`, `hashbrown`, `smallvec` | | MIT OR Apache-2.0 | |
| `foldhash` | | Zlib | |
| tiny-skia, tiny-skia-path (Picture/Graphics) | 0.11 | BSD-3-Clause | keep the copyright notice |
| `arrayref` | | BSD-2-Clause | keep the copyright notice |
| fontdue, ttf-parser (text in pictures) | | MIT OR Apache-2.0 (OR Zlib) | |
| png, flate2, miniz_oxide, fdeflate, adler2, crc32fast, simd-adler32, bytemuck, strict-num, core_maths, libm, log, arrayvec | | MIT / Apache-2.0 / Zlib / 0BSD | |
| fancy-regex, regex-automata, regex-syntax, bit-set, bit-vec (RegEx) | 0.14 | MIT (OR Apache-2.0) | |
| OpenGL module names/constants (generated from Mesa `GL/gl.h` by `tools/gen_opengl.py`) | | MIT (Mesa) | keep the Mesa copyright notice; libGL itself is loaded at run time, not linked |
| Rust standard library (`std`, `core`, `alloc`, compiler-builtins) | | MIT OR Apache-2.0 | |

### Programs that use `XLSXWorkbook`, `SpreadsheetReader` or `DOCXDocument`

Only programs that use these office classes contain these (the linker leaves them out of the others).

| Component | Version | License | Note |
|---|---|---|---|
| `rust_xlsxwriter` (writes .xlsx) | 0.105 | MIT OR Apache-2.0 | |
| `calamine` (reads .xlsx/.xls/.xlsb/.ods), `cfb` | 0.39, 0.16 | MIT | |
| `docx-rs` (writes .docx; copy in `third_party/docx-rs` using zip 9) | 0.4.22 | MIT | keep its copyright notice (`third_party/docx-rs/LICENSE`) |
| `zip`, `quick-xml`, `zmij`, `simd-adler32` | 8/9, 0.41/0.42 | MIT | |
| `zopfli` | 0.8 | Apache-2.0 | |
| `zlib-rs` | 0.6 | Zlib | |
| `encoding_rs` | 0.8 | (Apache-2.0 OR MIT) AND BSD-3-Clause | keep the BSD notice (WHATWG encoding data) |
| `codepage`, `atoi_simd`, `fast-float2`, `flate2`, `crc32fast`, `serde`, `serde_json`, `thiserror`, `typed-path`, `uuid`, `indexmap`, `hashbrown`, `bumpalo`, `smallvec`, `zeroize`, `constant_time_eq` (CC0-1.0 OR MIT-0 OR Apache-2.0), `byteorder`/`memchr` (Unlicense OR MIT) … | | MIT OR Apache-2.0 and the licenses named | |

### Programs that use `PDFSignature.Normalize`

| Component | Version | License | Note |
|---|---|---|---|
| `lopdf` (reads and writes PDF files) | 0.48 | MIT | |
| `nom`, `rangemap`, `stringprep`, `encoding_rs`, `ecb`, `cbc`, `aes`, `md-5`, `sha2`, `indexmap`, `itoa`, `log`, `bitflags` … | | MIT and/or Apache-2.0; `encoding_rs` also BSD-3-Clause | |
| `brotli-decompressor`, `alloc-no-stdlib`, `alloc-stdlib` | | BSD-3-Clause (`brotli-decompressor`: BSD-3-Clause/MIT) | |

### Programs that use `PDFDocument`

Only programs that use PDF documents contain these (the linker leaves them out of the others).

| Component | Version | License | Note |
|---|---|---|---|
| Typst (`typst`, `typst-library`, `typst-layout`, `typst-pdf`, `typst-render`, `typst-eval`, `typst-realize`, `typst-syntax`, `typst-html`, `typst-svg`, `typst-utils`, `typst-timing`, `typst-macros`, `typst-assets`), `codex`, `pixglyph`, `ciborium*`, `approx` | 0.15.1 | Apache-2.0 | keep the NOTICE of typst-assets for the parts used (ICC profiles CC0, HTML/MathML data W3C) |
| `krilla`, `krilla-svg`, `pdf-writer`, `subsetter`, `xmp-writer`, `hayagriva`, `citationberg` (copy in `third_party/citationberg` using quick-xml 0.42), `biblatex`, `hypher`, `comemo`, `ecow`, `palette`, `rayon`, `skrifa`, `read-fonts`, `write-fonts`, `font-types`, `two-face`, `unic-langid*`, `unicode-math-class`, `unicode-script`, `time`, `toml*`, `serde_yaml`, `roxmltree`, `image-webp`, `gif`, `thin-vec`, `stacker`, `psm`, `postcard` … | | MIT OR Apache-2.0 | `two-face` bundles syntax definitions for code highlighting under their own permissive licenses (its `acknowledgement` module lists them; none is GPL/LGPL/MPL) |
| `hayro*`, `resvg`, `usvg`, `svgtypes`, `simplecss`, `vello_common`, `vello_cpu`, `fearless_simd`, `glifo`, `object` | | Apache-2.0 OR MIT | images: PDF and SVG |
| `wasmi*` (Typst plugins) | 1.1 | MIT OR Apache-2.0 | |
| `fontdb`, `fontconfig-parser`, `rustybuzz`, `syntect`, `plist`, `quick-xml`, `rust_decimal`, `csv`, `chinese-number`, `lipsum`, `kamadak-exif` (BSD-2-Clause), `tiny-skia` 0.12 (BSD-3-Clause), `pic-scale` (BSD-3-Clause OR Apache-2.0), `roman-numerals-rs` (0BSD OR CC0) … | | MIT and the licenses named | keep the BSD copyright notices |
| `icu_segmenter`, `icu_segmenter_data`, `icu_provider_blob` | 2.4 | Unicode-3.0 | keep the Unicode license notice (line breaking) |
| Libertinus Serif (built-in text font) | | SIL Open Font License 1.1 | ship `assets/fonts/LICENSE-LibertinusSerif-OFL.txt`; fonts embedded in PDF files are allowed |
| DejaVu Sans Mono (built-in code font) | | Bitstream Vera / Arev license, DejaVu changes public domain | ship `assets/fonts/LICENSE-DejaVu.txt` |
| New Computer Modern Math (built-in formula font) | | GUST Font License 1.0 (LPPL 1.3c) | ship `assets/fonts/LICENSE-NewCMMath-GUST.txt` |

Fonts in pictures are not embedded: text in pictures uses the fonts installed on the system (`fc-match`).

Dynamically linked at run time (not part of the executable): the system C library (glibc,
LGPL-2.1 – dynamic linking is fine) and `libgcc_s` (GCC runtime library exception).

Build-time only (not in the executable): cc, pkg-config, proc-macro2/quote/syn, darling,
`strsim`
(MIT/Apache-2.0); the compiler itself uses Cranelift (Apache-2.0 WITH LLVM-exception).

## ESP32 firmware (`Embedded` projects)

A firmware image contains the runtime (built for the device, without the database, TLS,
picture and desktop parts above) and parts of ESP-IDF and its components:

| Component | Version | License | Note |
|---|---|---|---|
| ESP-IDF (FreeRTOS kernel, drivers, newlib, FatFS, wear levelling, NVS, `esp_lcd` …) | 5.5 | Apache-2.0; FreeRTOS: MIT; newlib: BSD-style; FatFS: FatFS license (BSD-1-Clause-like) | keep the notices; Espressif's radio/PHY libraries are binary under Espressif's redistributable license |
| LVGL (only with a display) | 9.6 | MIT | |
| `esp_lcd_ili9341`, `esp_lcd_st7796`, `esp_lcd_gc9a01`, `esp_lcd_qemu_rgb`, `esp_lcd_touch`, `esp_lcd_touch_gt911`, `esp_lcd_touch_ft5x06`, `esp_lcd_touch_cst816s` (Espressif, only the configured ones) | | Apache-2.0 | |
| `esp_lcd_ili9488`, `esp_lcd_touch_xpt2046` (atanisoft, only when configured) | | MIT | |
| lwIP (IP stack, only with network) | | BSD-3-Clause | keep the notice |
| mbedTLS (TLS for HTTPS/SMTP, only with network) | | Apache-2.0 | |
| ESP-IDF's root certificate bundle (Mozilla's CA list, only with network) | | MPL-2.0 (certificate data, unmodified) | file-level license: no effect on the program; the data is public (Mozilla's CA store) |
| esp-mqtt (only with `MQTTClient`) | | Apache-2.0 | |
| NimBLE (Apache Mynewt, only with `EmbeddedBLE`) | | Apache-2.0 | keep its NOTICE |
| Noto Sans Regular/Bold (rendered into bitmap fonts at build time) | | SIL Open Font License 1.1 | ship `OFL.txt` (`crates/tsbnb_link/esp/fonts/OFL.txt`); the bitmap fonts may be embedded and distributed |

The compiler uses fontdue (MIT OR Apache-2.0) to render the fonts at build time.

## AVR and SAM firmware (`Embedded` projects for chips without an operating system)

Such a firmware contains only tsbNeoBasic's own code: the generated program, the C runtime in
`runtime/mcu` (startup code, interrupt vectors, arithmetic and floating-point helpers, memory,
strings, hardware access) – no third-party code and no GPL code. It is compiled by the bundled
zig (MIT; LLVM: Apache-2.0 WITH LLVM-exception; the compiler leaves no code of its own in the
firmware).

| Component | Version | License | Note |
|---|---|---|---|
| Chip definition files `devices/` (data: memories, registers, interrupts, pins), generated by `tools/mcu-gen` from Microchip's device family packs | packs as named in each file | Apache-2.0 | shipped with the compiler, not part of the firmware; keep `devices/NOTICE` |

Regenerate the list: `cargo tree -p tsbnb_rt -e normal --prefix none --format "{p} | {l}"`.
