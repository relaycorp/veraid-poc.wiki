# Vera PoC Learnings

## Dependencies

### DNSSEC libraries

We don't need a complete DNSSEC implementation: We just need the verification of the DS/DNSKEY/RRSIG records in a given chain. We don't need support for DNS lookups, for example.

On Android and the JVM, we can use `dnsjava`, but we'd have to work with its author to expose the DNSSEC verification, which is currently internal (see [dnsjava#255](https://github.com/dnsjava/dnsjava/issues/255)). We also considered MiniDNS as an alternative to dnsjava, but its [DNSSEC/DANE implementation has some serious issues](https://github.com/MiniDNS/minidns/issues/105).

We'll have to build a DNSSEC verification library for JavaScript, unfortunately, since [netkicorp/dnssecjs](https://github.com/netkicorp/dnssecjs) is the only JS implementation we could find, but was abandoned in 2017 as soon as it was published on GitHub, and it wouldn't be wise to fork it for several reasons:
 - We'd basically have to rewrite it: It's not the most maintainable code around, it uses very old JS features, it supports insecure cryptographic algorithms (e.g., SHA-1), it implements some low-level cryptographic/networking routines that should be delegated to external libraries, etc.
 - There are zero tests.
 - We'd only need a subset of the library: [`dnssec-verifier.js`](https://github.com/netkicorp/dnssecjs/blob/c6679ca6c71d076e4f59c2f2a9c6df150df1b59e/lib/dnssec-verifier.js) and part of [`utils.js`](https://github.com/netkicorp/dnssecjs/blob/c6679ca6c71d076e4f59c2f2a9c6df150df1b59e/lib/utils.js).

### Relaycorp crypto libraries (JVM and JS)

Since Vera will use X.509 certificates, CMS `SignedData` and RSA keys, just like Awala, we should move our high-level cryptographic libraries from the Awala core libraries to separate libraries that can be used in Vera. (For anyone unfamiliar with the Awala codebase: we have high-level libraries that wrap BouncyCastle on Android/Java and PKI.js on Node.js, to make it easier and safer to use those libraries)

The only change we'd have to make to the existing code to support Vera would be to make X.509 certification path verification work with critical extensions (something Awala doesn't need). For example, `Certificate.getCertificationPath()` should work with Vera's critical extension, but [BouncyCastle requires us to define a new `PKIXCertPathChecker` and pass it to `PKIXParameters.addCertPathChecker()`](https://dev-crypto.bouncycastle.narkive.com/6lFAJhL1/inconsincy-between-bouncy-castle-and-default-provider).

### Third-party tools

None needed at runtime, but OpenSSL and Dig are helpful during development.

### Third-party services

Any DNSSEC-compliant DNS hosting provider, along with a TLD with DNSSEC enabled.

## Data storage requirements

The full DNSSEC chain for `_vera.chores.fans/TXT` used ~3 kib.
 