# Getting started

Install Orion, run the bundled demo, scan a fixture and export a CycloneDX 1.6 CBOM.

Install Orion first: [Installation](Installation) covers the tested source install and the planned release channels.

## Run the bundled demo

`orion demo` scans the sample project embedded in the binary, so it needs no network access and no files on disk. The report is the payload on standard output; the one-line warning that the sample is deliberately insecure goes to standard error.

```text
$ orion demo
{o}rion.

target   demo project (bundled sample)
files    8
duration 0.01s
rules    22

RISK  ALGORITHM             WHERE
      KEY   NIST TARGET
CRIT  RSA                   auth/login.py:24
      1024  ML-KEM (FIPS 203)
CRIT  MD5                   auth/login.py:70
      -     SHA-256 / SHA-3
CRIT  MD5                   auth/login.py:72
      -     SHA-256 / SHA-3
CRIT  MD5                   auth/login.py:75
      -     SHA-256 / SHA-3
CRIT  SHA-1                 certs/cert_verify.go:9
      -     SHA-256 / SHA-3
CRIT  SHA-1                 certs/cert_verify.go:23
      -     SHA-256 / SHA-3
CRIT  SHA-1                 certs/cert_verify.go:57
      -     SHA-256 / SHA-3
CRIT  SHA-1                 certs/cert_verify.go:79
      -     SHA-256 / SHA-3
CRIT  MD5                   legacy/LegacyCrypto.java:13
      -     SHA-256 / SHA-3
CRIT  MD5                   legacy/LegacyCrypto.java:17
      -     SHA-256 / SHA-3
CRIT  3DES                  legacy/LegacyCrypto.java:35
      -     AES-256-GCM
CRIT  MD5                   legacy/LegacyCrypto.java:54
      -     SHA-256 / SHA-3
CRIT  MD5                   legacy/LegacyCrypto.java:56
      -     SHA-256 / SHA-3
CRIT  MD5                   legacy/LegacyCrypto.java:60
      -     SHA-256 / SHA-3
CRIT  MD5                   legacy/LegacyCrypto.java:70
      -     SHA-256 / SHA-3
... 17 more findings (raise --limit to see them)

critical     ########------------  16
medium       ####----------------   8
low          ####----------------   8
quantum-safe ####################  38
Bundled sample code — intentionally insecure, never run it.
```

## Scan a directory

`orion scan` takes a directory or an explicit `https://` Git URL. This fixture has five files and needs no network access.

```text
$ orion scan tests/fixtures/demo_repo
{o}rion.

target   tests/fixtures/demo_repo
files    5
duration 0.00s
rules    22

RISK  ALGORITHM             WHERE
      KEY   NIST TARGET
CRIT  RSA                   auth/login.py:21
      1024  ML-KEM (FIPS 203)
CRIT  DES                   legacy/cipher.java:18
      -     AES-256-GCM
CRIT  MD5                   utils/hasher.py:1
      -     SHA-256 / SHA-3
CRIT  MD5                   utils/hasher.py:9
      -     SHA-256 / SHA-3
CRIT  MD5                   utils/hasher.py:10
      -     SHA-256 / SHA-3
CRIT  MD5                   utils/hasher.py:14
      -     SHA-256 / SHA-3

critical     #################---   6
quantum-safe ####################   7
scanning tests/fixtures/demo_repo
scanned 5 files in 0.00s
```

## Read one finding field by field

The same scan with `--detail --limit 1` prints the first finding and its recommendation. The RSA row is the useful example: its risk level, algorithm, key size, NIST target and rationale each come from a different field of the finding.

```text
$ orion scan tests/fixtures/demo_repo --detail --limit 1
{o}rion.

target   tests/fixtures/demo_repo
files    5
duration 0.00s
rules    22

RISK  ALGORITHM             WHERE
      KEY   NIST TARGET
CRIT  RSA                   auth/login.py:21
      1024  ML-KEM (FIPS 203)
  reason:  RSA key exchange and encryption are broken by Shor's algorithm on a
           sufficiently large quantum computer. ML-KEM is the NIST-selected KEM
           for post-quantum key establishment. For RSA signatures, migrate to
           ML-DSA (FIPS 204), with SLH-DSA (FIPS 205) as the conservative
           hash-based alternative.
  migrate: Replace RSA key generation/encryption with ML-KEM key encapsulation;
           update certificate formats and TLS configuration.
... 5 more findings (raise --limit to see them)

critical     #################---   6
quantum-safe ####################   7
scanning tests/fixtures/demo_repo
scanned 5 files in 0.00s
```

| Field | Value in the RSA row | Where it comes from |
| --- | --- | --- |
| Risk level | `CRIT` | The assessed level. `CRIT` is critical, the highest level; the risk panel below the table counts each level. |
| Algorithm | `RSA` | The matched cryptographic algorithm, not the function or library that called it. |
| Key size | `1024` | Key size in bits when the rule could read it from the source. `-` means the size was not visible on the matched line. |
| NIST target | `ML-KEM (FIPS 203)` | The rule's recommended post-quantum replacement. |
| Rationale | `reason:` and `migrate:` lines | Why the algorithm is exposed and what to replace. The same rationale is available from `orion explain`. |

`orion explain` reads the embedded rule pack rather than the scan, so it works without a target. It prints the rule id, family, quantum and classical status, threat horizon, recommendation, FIPS reference and rationale.

```text
$ orion explain RSA
RSA
  Rule id           ORION-ASYM-001
  Family            asymmetric-encryption
  Quantum status    broken by Shor's algorithm
  Classical status  not broken by classical attacks
  Threat horizon    15 years
  Recommendation    ML-KEM (FIPS 203)
  FIPS reference    FIPS 203
  Rationale         RSA key exchange and encryption are broken by Shor's algorithm on a sufficiently large quantum computer. ML-KEM is the NIST-selected KEM for post-quantum key establishment. For RSA signatures, migrate to ML-DSA (FIPS 204), with SLH-DSA (FIPS 205) as the conservative hash-based alternative.
```

## Export a CBOM and open it

`-f cbom` writes a CycloneDX 1.6 CBOM instead of the pretty report. `-o` writes the payload to a file; without `-o` the CBOM is the only thing written to standard output.

```text
$ orion scan tests/fixtures/demo_repo -f cbom -o target/orion-demo.cbom.json --no-progress
wrote target/orion-demo.cbom.json
```

Open `target/orion-demo.cbom.json` in an editor or a CBOM viewer. The document starts with `"bomFormat": "CycloneDX"` and `"specVersion": "1.6"`, lists the tool and scan target under `metadata`, and records each finding as a `components[]` entry of type `cryptographic-asset`. `metadata.timestamp` is the only timestamp in the document; set `SOURCE_DATE_EPOCH` to pin it for reproducible output.

## Next steps

- Read the [CLI reference](CLI-Reference) for every command, flag and exit code.
- Read the [rules reference](Rules-Reference) to see what this build detects.
- Read the [TUI guide](TUI-Guide) to explore the same results interactively.
