# Checking invoices with the validator

`Validate` checks only some of the rules. Whether an invoice is really valid is told by a validator. Testing was done
with **Mustang** 2.27.0, a free program (Apache licence). It contains:

| Part | checks |
|---|---|
| XSD and Schematron of Factur-X/ZUGFeRD | structure of the XML, permitted values |
| Schematron of EN 16931 | the business rules of the standard (BR-…) |
| veraPDF | whether the file is valid PDF/A-3 |

The rules are the published rules of the standard; the program itself is not an authority and issues no
certificate. The KoSIT validator of the German administration checks XRechnung invoices, which this module does not generate.

## Setting up

Install Java, then download `Mustang-CLI-2.27.0.jar` (59 MB) from
<https://github.com/ZUGFeRD/mustangproject/releases>. Checksum (SHA-256):

```text
731ec37f62048202ca28b0d05c4e66ec96363acd547ae0c39fec1d979a83bb70
```

The program is not part of the package and is needed only for checking, not in the finished program.

## Using it

```sh
java -jar Mustang-CLI-2.27.0.jar --action validate --source rechnung.pdf
```

Works with PDF and with pure XML. At the end of the report there is `<summary status="valid"/>` or `"invalid"`; the
exit code is 0 if valid. Every error names its rule, e.g. `[BR-CO-15]`.

Notices (`notice`) with `BR-DE-…` concern only XRechnung and do not make the invoice invalid.

**The validator does not check everything:** not whether PDF and XML say the same, whether the prices are correct or whether the
tax category is the right one.
In testing it did not report a one-cent difference between quantity × price and the amount of a line item.
