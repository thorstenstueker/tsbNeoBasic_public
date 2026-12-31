# 05 Bill of materials (SBOM)

The bill of materials is generated for every version from `Cargo.lock` and
`cargo metadata --locked` and is not maintained by hand:

- **[generated/sbom.md](../generated/sbom.md)** – human-readable: all packages with version,
  license, source and the part of the product they are contained in.
- **[generated/sbom.cdx.json](../generated/sbom.cdx.json)** – machine-readable in the
  CycloneDX 1.6 format, with package URL (`pkg:cargo/…`) and the SHA-256 checksum from
  `Cargo.lock` for every package.

## Parts of the product

| Part | Meaning for the manufacturer |
|---|---|
| `runtime` | is linked into **every** generated program and is therefore SOUP in the medical device. These packages belong in the SBOM of the medical device. |
| `compiler`, `ide` | tool; not contained in the product |
| build time | build scripts (e.g. for compiling the C parts of ring); not contained in the product |

No OpenSSL. C/assembly compiled into the runtime: the parts of ring (TLS crypto). TLS: rustls
0.23. Supplied as a tool: zig 0.16.0.

Note: the list covers the packages of all target platforms. Which of them end up in a
specific program depends on the target: GUI and mobile packages (e.g. `objc2-*` only for iOS)
only on their platform.

## Bill of materials of each program

`tsbneobasic build` writes the SBOM of the program it built next to it: `<program>.cdx.json`
(Android `libmain.cdx.json` per processor, iOS in `bin/`, shared libraries `<library>.cdx.json`),
since 27.1.2 CycloneDX 1.6 (before: 1.5), with `--sbom-format spdx` SPDX 2.3 instead. It lists the
tsbNeoBasic runtime and only those of its packages whose code is in this program – the linker leaves out what the program does not reach (a program without a
database has no database code):

- read from the symbol table of the linked program (Linux, macOS, Android, iOS), every Rust
  function naming the package it comes from;
- where the program has no symbol table (Windows), worked out from the linker's inputs the way
  the linker does it: from the entry points along the references to every part they reach.
  Checked against the symbol table on Linux: the same packages (`sbom::tests`).

Since 27.1.2 also, after BSI TR-03183-2:

- the program with version, manufacturer and licence (project settings `ShortVersion`, `Manufacturer`,
  `ManufacturerURL`, `ManufacturerEmail`, `License`) and its SHA-256 and SHA-512; signing with
  `--sign-key` renews them. Mobile apps have none there: the program is changed when it is packed;
- the Adds in the project folder, with version, licence and SHA-512 over their source files. All
  that are there are listed, also one the program does not use;
- the native libraries the program can open through `Declare`, marked as not delivered. Libraries
  these need themselves are not known (`compositions`: `unknown`);
- the dependencies between the packages, the Rust standard library, serial number and time;
- packages changed by tsbSoftware (`docx-rs`, `citationberg`) with their origin (`pedigree`).

Checked against the official schemas of both formats: `cargo test -p tsbneobasic --test sbom`.

Every package with version, licence, package URL, authors, repository, the SHA-256 checksum of
`Cargo.lock` and the SHA-512 of the published package;
property `tsbneobasic:detection` says how it was found. Where a package exists in two
versions, both are listed (the symbols do not tell them apart). Examples (Linux):
"Hello" 22 packages, the web greeter 78, a program with database and Office files 214.
Code of the standard library (`std`, `core`, `alloc`) is part of the Rust tool chain and listed as
one component (`rust-std`).

The SBOM of the medical device takes the program's file instead of all `runtime` packages.

## Licenses

All packages of the runtime are under permissive licenses (MIT, Apache-2.0,
BSD-2/3-Clause, 0BSD, Zlib, Unicode-3.0, Unlicense); there is no copyleft. Programs may
therefore be delivered without disclosing their own source code; the copyright notices from
[THIRD_PARTY_LICENSES.md](../../../THIRD_PARTY_LICENSES.md) must be supplied with them.
