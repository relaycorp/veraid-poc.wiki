# Vera PoC Learnings

## Dependencies

### Libraries

We could leverage the following third-party libraries:

- On Android and the JVM:
  - `dnsjava` for DNSSEC verification. However, I had to [fork it to expose some members](https://github.com/dnsjava/dnsjava/compare/master...gnarea:public-dnssec-validation) (see [dnsjava#255](https://github.com/dnsjava/dnsjava/issues/255)). I also considered MiniDNS as an alternative to dnsjava, but its [DNSSEC/DANE implementation has some serious issues](https://github.com/MiniDNS/minidns/issues/105).
- On JS:
  - .

We'll have to build the following libraries:

- DNSSEC verification (JS). [netkicorp/dnssecjs](https://github.com/netkicorp/dnssecjs) is the only JS implementation we could find, but was abandoned in 2017 as soon as it was published on GitHub, and it wouldn't be wise to fork it for several reasons:
  - We'd basically have to rewrite it: It's not the most maintainable code around, it uses very old JS, it supports insecure cryptographic algorithms (e.g., SHA-1), it implements some low-level cryptographic/networking routines that should be delegated to external libraries, etc.
  - There are zero tests.
  - We'd only need a subset of the library: [`dnssec-verifier.js`](https://github.com/netkicorp/dnssecjs/blob/c6679ca6c71d076e4f59c2f2a9c6df150df1b59e/lib/dnssec-verifier.js) and part of [`utils.js`](https://github.com/netkicorp/dnssecjs/blob/c6679ca6c71d076e4f59c2f2a9c6df150df1b59e/lib/utils.js).
- Relaycorp `crypto` libraries (JS and JVM), by factoring out some code from the Awala core libraries -- namely, the code involving X.509 `Certificate`s, CMS `SignedData` values and RSA keys. We may want to migrate CMS `EnvelopedData` too for consistency.
  - `Certificate.getCertificationPath()` should work with Vera's critical extension, which [requires us to define a new `PKIXCertPathChecker` and pass it to `PKIXParameters.addCertPathChecker()`](https://dev-crypto.bouncycastle.narkive.com/6lFAJhL1/inconsincy-between-bouncy-castle-and-default-provider).

### Third-party tools

### Third-party services

### Relaycorp libraries

- Awala core.

## Data storage requirements

The full DNSSEC response for `_vera.chores.fans/TXT` used ~3 kib when using the DNS wire format and ~4.5 kib when using text.
 