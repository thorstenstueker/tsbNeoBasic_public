# 05 Stückliste (SBOM)

Die Stückliste wird bei jeder Version aus `Cargo.lock` und `cargo metadata --locked` erzeugt
und nicht von Hand gepflegt:

- **[generated/sbom.md](../generated/sbom.md)** – lesbar: alle Pakete mit Version, Lizenz,
  Quelle und dem Teil des Produkts, in dem sie stecken.
- **[generated/sbom.cdx.json](../generated/sbom.cdx.json)** – maschinenlesbar im Format
  CycloneDX 1.6, mit Package-URL (`pkg:cargo/…`) und der SHA-256-Prüfsumme aus `Cargo.lock`
  für jedes Paket.

## Teile des Produkts

| Teil | Bedeutung für den Hersteller |
|---|---|
| `runtime` | wird in **jedes** erzeugte Programm gelinkt und ist damit SOUP im Medizinprodukt. Diese Pakete gehören in die SBOM des Medizinprodukts. |
| `compiler`, `ide` | Werkzeug; nicht im Produkt enthalten |
| Build-Zeit | Build-Skripte (z. B. zum Übersetzen der C-Teile von ring); nicht im Produkt enthalten |

Kein OpenSSL. In die Runtime übersetzter C-/Assembler-Code: die Teile von ring (TLS-Krypto).
TLS: rustls 0.23. Mitgeliefert als Werkzeug: zig 0.16.0.

Hinweis: Die Liste umfasst die Pakete aller Zielplattformen. Welche davon in einem bestimmten
Programm landen, hängt vom Ziel ab: GUI- und Mobile-Pakete (z. B. `objc2-*` nur für iOS) nur
auf ihrer Plattform.

## Stückliste jedes Programms

`tsbneobasic build` schreibt die SBOM des gebauten Programms daneben: `<Programm>.cdx.json`
(Android `libmain.cdx.json` je Prozessor, iOS in `bin/`, gemeinsame Bibliotheken
`<Bibliothek>.cdx.json`), seit 27.1.2 CycloneDX 1.6 (vorher 1.5), mit `--sbom-format spdx`
stattdessen SPDX 2.3. Sie nennt die tsbNeoBasic-Laufzeit und nur die ihrer
Pakete, deren Code in diesem Programm steckt – der Linker lässt weg, was das Programm nicht
erreicht (ein Programm ohne Datenbank hat keinen Datenbankcode):

- gelesen aus der Symboltabelle des gelinkten Programms (Linux, macOS, Android, iOS); jede
  Rust-Funktion nennt das Paket, aus dem sie stammt;
- wo das Programm keine Symboltabelle hat (Windows), aus den Eingaben des Linkers so ermittelt,
  wie der Linker es tut: von den Einsprungpunkten entlang der Verweise zu jedem erreichten Teil.
  Unter Linux gegen die Symboltabelle geprüft: dieselben Pakete (`sbom::tests`).

Seit 27.1.2 außerdem, nach BSI TR-03183-2:

- das Programm mit Version, Hersteller und Lizenz (Projekteinstellungen `ShortVersion`,
  `Manufacturer`, `ManufacturerURL`, `ManufacturerEmail`, `License`) und seinen Prüfsummen SHA-256 und
  SHA-512; das Signieren mit `--sign-key` erneuert sie. Bei mobilen Apps fehlen sie: das Programm wird
  beim Verpacken verändert;
- die Adds im Projektordner mit Version, Lizenz und SHA-512 über ihre Quelldateien. Aufgeführt sind
  alle, die dort liegen, auch wenn das Programm eines nicht benutzt;
- die nativen Bibliotheken, die das Programm über `Declare` öffnen kann, als nicht mitgeliefert
  gekennzeichnet. Was diese selbst brauchen, ist nicht bekannt (`compositions`: `unknown`);
- die Abhängigkeiten zwischen den Paketen, die Rust-Standardbibliothek, Seriennummer und Zeit;
- von tsbSoftware geänderte Pakete (`docx-rs`, `citationberg`) mit ihrer Herkunft (`pedigree`).

Geprüft gegen die amtlichen Schemata beider Formate: `cargo test -p tsbneobasic --test sbom`.

Jedes Paket mit Version, Lizenz, Package-URL, Autoren, Repository, der SHA-256-Prüfsumme aus
`Cargo.lock` und der SHA-512 des veröffentlichten Pakets;
die Eigenschaft `tsbneobasic:detection` sagt, wie es gefunden wurde. Gibt es ein Paket in zwei
Versionen, stehen beide da (die Symbole unterscheiden sie nicht). Beispiele (Linux): „Hello“
22 Pakete, der Web-Greeter 78, ein Programm mit Datenbank und Office-Dateien 214. Code der
Standardbibliothek (`std`, `core`, `alloc`) gehört zur Rust-Werkzeugkette und steht als eine
Komponente da (`rust-std`).

Die SBOM des Medizinprodukts übernimmt die Datei des Programms statt aller `runtime`-Pakete.

## Lizenzen

Alle Pakete der Runtime stehen unter freizügigen Lizenzen (MIT, Apache-2.0, BSD-2/3-Clause,
0BSD, Zlib, Unicode-3.0, Unlicense); es gibt kein Copyleft. Programme dürfen daher ohne
Offenlegung des eigenen Quelltexts ausgeliefert werden; die Urheberrechtshinweise aus
[THIRD_PARTY_LICENSES.md](../../../THIRD_PARTY_LICENSES.md) sind mitzuliefern.
