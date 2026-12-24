# 08 Validation by the user

Recommended steps for the validation of tsbNeoBasic as a software tool (ISO 13485 4.1.6) and
for the use of the runtime as SOUP. The extent depends on the risk that the tool poses for the
product; the steps are a proposal that the manufacturer adapts to its quality management
system.

## 1 Definition of the intended use

Document:

- which parts are used (compiler, IDE, target platforms, code generator; e.g. ARM 32-bit via
  the C backend);
- which framework functions the product uses, in particular safety-relevant ones (web server,
  network, database, crypto, `Shell`, `Declare`, `Ptr`);
- the operating environment of the product ([04, section 1](04-cybersecurity.md#1-operating-environments)).

## 2 Assessment

1. Compare the [anomalies](02-anomalies.md) with the functions used; for every applicable
   anomaly, record effect and measure in the risk management of the product (especially
   C-01 to C-03, C-32, C-28 to C-30 and C-35 in networked products).
2. Adopt the [coding rules](03-memory-safety.md#12-recommended-coding-rules-for-medical-device-software)
   and the [recommendations for deployment](04-cybersecurity.md#8-recommendations-for-secure-deployment)
   into your own development and installation specifications.
3. Adopt the `runtime` packages of the [SBOM](05-sbom.md) into the SBOM of the product.

## 3 Installation qualification (IQ)

| Step | Expectation |
|---|---|
| Check the package against `SHA256SUMS` (`sha256sum -c SHA256SUMS`) | "OK" for the package used |
| Compare the checksum with the one in [generated/packages.md](../generated/packages.md) of the released version | identical |
| `tsbneobasic --version` | expected version |
| Build computer without the variables `TSBNB_CC`, `TSBNB_LINKER`, `TSBNB_RT_DIR` | not set |
| Archive package and checksums | stored in configuration management |

## 4 Operational qualification (OQ)

1. **Test suite of the manufacturer of tsbNeoBasic:** in the source tree of the version, run
   `cargo test --release --workspace` (or `python3 -I tools/validation-facts.py --tests`)
   and compare the result with [generated/tests.md](../generated/tests.md).
2. **Own reference programs:** small programs that execute the functions used by the product
   with fixed inputs (calculations, database, network); build them with the package for the
   target platform and check their outputs against defined expected values. Include edge
   cases: division by 0, overflow, empty and very large inputs. They can be written as unit
   tests in the project itself (`@Test` methods with `Assert`, run with `tsbneobasic test` or
   *Run tests* in the IDE, see [cli.md](../../cli.md#test-run-the-projects-tests)); the exit
   code and the ok/FAIL lines are the record.
3. **Traceability:** `tsbneobasic trace <project> --run-tests --requirements <file> --risks <file> --strict`
   writes the matrix requirement → code → test → risk from the `@Requirement` and `@Risk`
   attributes of the product's code, with the result of each test; with `--strict` it ends with
   exit code 1 when there are findings (a requirement without code or test, a failed test, a
   risk without a tested control) ([cli.md](../../cli.md#trace-traceability-matrix)). It is
   evidence of the product's own V&V, not of the tool.
4. **Platform:** run the reference programs on the target hardware (e.g. Raspberry Pi),
   especially for platforms that are not listed as fully tested in
   [02, section E](02-anomalies.md#e-test-status-of-the-platforms).

## 5 Performance qualification (PQ)

The verification and validation of the medical device itself (system tests on the target
hardware, long-term operation, load behavior, behavior on network failure, restart after
abort) confirms the tool in actual use. Recommended in particular:

- long-term run with observation of memory (`Runtime.ObjectCount`, `Runtime.MemoryUsed`);
- interruption of the connection between client and device during a sequence;
- process monitoring: restart or safe state after unexpected program termination.

## 6 Version change

For every new version of tsbNeoBasic:

1. Assess the changes: new and closed entries of the [anomalies](02-anomalies.md), changes of
   the SBOM and of the vulnerability scan.
2. Repeat IQ and OQ (sections 3 and 4).
3. Rebuild the product with the new version and run the regression tests of the product.
4. Only then release the new version for product builds.

A product remains bound to the version with which it was released; for maintenance builds the
archived package of the same version is used.
