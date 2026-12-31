# tsbNeoBasic validation documents

This collection supports manufacturers who use tsbNeoBasic to develop medical device
software. It provides the information needed to validate the tool and to assess the supplied
runtime library as SOUP: description and configuration, anomalies, memory safety,
cybersecurity, bill of materials (SBOM), vulnerability scan and verification evidence.

## Scope

| | |
|---|---|
| Product | tsbNeoBasic (compiler `tsbneobasic`, IDE `tsbneobasic-ide`, runtime library `tsbnb_rt`, framework classes) |
| Version | the one named in the [configuration identification](../generated/facts.md); [02](02-anomalies.md) says which anomaly is fixed in which version |
| Exact state | see [configuration identification](../generated/facts.md) (commit, toolchain, versions of the embedded libraries) |
| Manufacturer | tsbSoftware |

The generated tables in [`../generated/`](../generated/facts.md) come directly from the
source code and the tools (`tools/validation-facts.py`). They are regenerated for every
version and are the authoritative source for numbers and versions.

## Responsibility

tsbSoftware provides this information as the tool manufacturer. Validation for the
manufacturer's own intended use, risk assessment in the medical device and release are the
responsibility of the medical device manufacturer (ISO 13485 clauses 4.1.6 and 7.5.6,
IEC 62304 clauses 7 and 8). The documents state limitations and residual risks explicitly so
that this assessment is possible; they do not replace it.

## Documents

| No. | Document | Content | Standard reference |
|---|---|---|---|
| 01 | [Tool description](01-tool-description.md) | components, tool and SOUP, platforms, limits of use, configuration identification | ISO 13485 4.1.6, 7.5.6; IEC 62304 5.3.3, 5.3.4, 8.1.2; FDA OTS |
| 02 | [Anomalies](02-anomalies.md) | fixed and open defects, intentional deviations, unimplemented functions, test status of the platforms | IEC 62304 7.1.2, 7.1.3, 9.8; FDA OTS |
| 03 | [Memory safety](03-memory-safety.md) | memory model, runtime checks, `unsafe` code, raw memory interfaces, concurrency, residual risks, coding rules | IEC 62304 5.5; IEC 81001-5-1 5.4/5.5 |
| 04 | [Cybersecurity](04-cybersecurity.md) | operating environments, attack surface, threat model, cryptography, supply chain, secure configuration, vulnerability management | IEC 81001-5-1; FDA Premarket Cybersecurity |
| 05 | [Bill of materials (SBOM)](05-sbom.md) | all components with version and license, machine-readable as CycloneDX | FDA SBOM; IEC 81001-5-1 |
| 06 | [Vulnerability scan](06-vulnerability-scan.md) | check of all dependencies against the RustSec database, and assessment | IEC 81001-5-1 7.3; FDA |
| 07 | [Verification evidence](07-verification-evidence.md) | test suites, results, traceability finding → test, gaps | IEC 62304 5.6, 5.7 |
| 08 | [Validation by the user](08-user-validation.md) | recommended steps for IQ, OQ, PQ and for version changes | ISO 13485 4.1.6 |
| 09 | [CRA risk management](09-cra-risk-management.md) | cybersecurity risk assessment per product (IDE, compiler, runtime/programs), Annex I requirements, vulnerability handling, reporting, recurring review | Regulation (EU) 2024/2847 (CRA) Art. 13, 14, Annex I, VII |

## Regenerating the evidence

```sh
python3 -I tools/validation-facts.py --tests     # facts, SBOM, vulnerability scan, CRA review, tests
tools/package.sh                                  # packages and out/dist/SHA256SUMS
python3 -I tools/validation-facts.py             # afterwards: take over the package checksums
```

The vulnerability scan needs `cargo-audit` (`cargo install cargo-audit --locked`) and
downloads the public RustSec database from the Internet; nothing from the project is
transmitted.
