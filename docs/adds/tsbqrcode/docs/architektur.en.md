# Architecture

Five classes, each in one file, without a shared helper file: whoever only needs QR codes takes
only `TsbQRCode.tsbnb`. The classes use only the language and `Picture`/`Graphics` of
tsbNeoBasic; no cryptography, no network, no files (saving is done by the program).

```
TsbQRCode        TsbDataMatrix        TsbBarcode
                       ▲                  ▲
                       └──── TsbGS1 ──────┘
                               ▲
                          TsbUdiLabel
```

| File | Lines | of which code |
|---|---:|---:|
| `TsbQRCode.tsbnb` | 698 | 579 |
| `TsbDataMatrix.tsbnb` | 503 | 421 |
| `TsbBarcode.tsbnb` | 568 | 481 |
| `TsbGS1.tsbnb` | 277 | 214 |
| `TsbUdiLabel.tsbnb` | 353 | 288 |
| **total** | **2399** | **1983** |

## QR code (ISO/IEC 18004)

1. **Mode and version:** numeric, alphanumeric or byte for the whole text; the smallest
   version 1–40 whose data codewords (table 9) hold mode, character count field (table 3: 10/12/14,
   9/11/13, 8/16/16 bits per version range) and data.
2. **Bit stream:** mode, count, data (digits in groups of three to 10 bits, character pairs to
   11 bits, bytes to 8 bits), terminator of up to 4 zero bits, to a byte boundary, pad bytes `EC 11`.
3. **Error correction:** split into blocks (table 9), Reed-Solomon over GF(256) with the
   polynomial 0x11D, roots α⁰…αⁿ⁻¹, data and correction interleaved.
4. **Image:** finder patterns, separators, timing lines, alignment patterns (positions from the formula
   of annex E), dark module, version information (Golay code 0x1F25, from version 7),
   data bits in a zigzag from the bottom right.
5. **Mask:** all 8 masks with the penalty points of 7.8.3 (rows, 2×2 blocks,
   finder-like sequences, light/dark distribution), the best one wins; format information
   (BCH code 0x537, XOR 0x5412) in both places.

## Data Matrix ECC 200 (ISO/IEC 16022)

1. **ASCII encodation** (5.2.3): digit pair → 130 + value, character < 128 → value + 1, byte ≥ 128
   → Upper Shift 235 and value − 127; GS1: FNC1 232 at the beginning and for every GS.
2. **Size:** the smallest of the chosen shape (table 7) whose data codewords suffice.
3. **Padding:** first pad codeword 129, then the 253-state algorithm
   (129 + ((149 · position) mod 253) + 1, above 254 minus 254).
4. **Error correction:** Reed-Solomon over GF(256) with the polynomial 0x12D, roots
   α¹…αⁿ; large symbols with 2–10 interleaved blocks (block j: codewords j, j + blocks, …).
5. **Placement** (annex F): the codewords as "Utah" shape diagonally through the mapping matrix,
   four special cases at the corners, unused bottom right corner with a fixed pattern.
6. **Image:** mapping matrix distributed over the data regions (1, 4, 16 or 36 regions; for
   rectangles 1 or 2), each with a solid L-shaped edge left/bottom and a clock track top/right.

## Barcodes

- **Code 128 (ISO/IEC 15417):** The code sets A (control characters, upper case letters), B (printable
  ASCII) and C (digit pairs) are chosen by dynamic programming so that the fewest
  characters result (switching CODE A/B/C costs one character, SHIFT for a single character from
  A/B). Check character: (start + Σ position · value) mod 103. Patterns of the 107 characters from table 1
  of the standard (bar/space widths).
- **GS1-128:** Code 128 with FNC1 (value 102) directly after the start and as separator.
- **EAN-13/EAN-8/UPC-A (ISO/IEC 15420):** guard patterns 101, centre 01010; left half in the
  number sets A/B (parity determines the first digit, table 3), right half in C. UPC-A = EAN-13
  with a leading 0.
- **Code 39 (ISO/IEC 16388):** 9 elements per character, 3 wide (ratio 3 : 1), start/stop `*`,
  one narrow space between the characters.
- **ITF (ISO/IEC 16390):** digit pairs, the first in the bars, the second in the spaces;
  start 1010, stop wide-narrow-narrow; ITF-14 with bearer bars.

## GS1 and UDI label

`TsbGS1` holds a list of (AI, value), checked when added against a built-in
AI table. The separator rule follows the table of predefined lengths
(figure 7.8.5-2 of the GS1 General Specifications), not the length of the value.

`TsbUdiLabel` lays out the label once as a list of drawing commands in mm (module rows,
bars, lines, frames, polygons, text) and outputs this list as SVG or as an image. Modules
and bars lie on a grid: in the image the module size is rounded to whole pixels and
every module is placed at origin + index × module pixels; this way all modules are equally wide. The image
fills polygons line by line itself (no dependency on the way `FillPolygon` counts points).
