# Rules reference

A rule is one TOML table in a rule pack: a stable `id`, a `name` and `family`, the CycloneDX `asset_type`, the `quantum_vulnerable` and `classically_broken` flags, a threat horizon, lowercase `needles` for the Aho-Corasick prefilter, one or more language-specific `pattern` regexes, a required `recommendation`, and embedded positive and negative tests; IDs use the permanent form `ORION-<FAMILY>-<NNN>`, where `<FAMILY>` is one or more uppercase ASCII letters or digits and `<NNN>` is exactly three digits, and an ID is never reused or renumbered even when a rule is retired or its meaning changes. The tables below are generated from the embedded rule set in this build; each family has a heading, and each row gives the rule ID, name, languages, quantum and classical status, and NIST target.

### asymmetric-encryption

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-ASYM-001 | RSA | python, javascript, typescript, java, go, c, cpp, rust | yes | no | ML-KEM (FIPS 203) |
| ORION-ASYM-002 | DH | python, javascript, typescript, java, go, c, cpp | yes | no | ML-KEM (FIPS 203) |
| ORION-ASYM-003 | ECDH | python, javascript, typescript, java, go, c, cpp, rust | yes | no | ML-KEM (FIPS 203) |
| ORION-ASYM-004 | ECC generic key generation | python, javascript, typescript, java, go, c, cpp | yes | no | ML-KEM (FIPS 203) / ML-DSA (FIPS 204) |

### hash

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-HASH-001 | MD5 | python, javascript, typescript, java, go, c, cpp, rust | no | yes | SHA-256 / SHA-3 |
| ORION-HASH-002 | SHA-1 | python, javascript, typescript, java, go, c, cpp, rust | no | yes | SHA-256 / SHA-3 |

### key-exchange

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-CFG-004 | Legacy SSH SHA-1 key exchange | config | yes | yes | ML-KEM (FIPS 203) hybrid key exchange |
| ORION-CFG-005 | Classic elliptic-curve key exchange | config | yes | no | ML-KEM (FIPS 203) hybrid key exchange |

### pqc-kem

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-CFG-006 | Hybrid post-quantum key exchange | config | no | no | Hybrid post-quantum key exchange (ML-KEM or NTRU Prime with X25519) |
| ORION-PQC-001 | ML-KEM | python, javascript, typescript, java, go, c, cpp, rust | no | no | ML-KEM (FIPS 203) |

### pqc-signature

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-PQC-002 | ML-DSA | python, javascript, typescript, java, go, c, cpp, rust | no | no | ML-DSA (FIPS 204) |
| ORION-PQC-003 | SLH-DSA | python, javascript, typescript, java, go, c, cpp | no | no | SLH-DSA (FIPS 205) |

### signature

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-CFG-003 | Legacy SSH host key algorithm | config | yes | yes | Ed25519 or ML-DSA (FIPS 204) |
| ORION-SIG-001 | ECDSA | python, javascript, typescript, java, go, c, cpp, rust | yes | no | ML-DSA (FIPS 204) |
| ORION-SIG-002 | DSA | python, javascript, typescript, java, go, c, cpp | yes | no | ML-DSA (FIPS 204) |
| ORION-SIG-003 | Ed25519 | rust | yes | no | ML-DSA (FIPS 204) |

### symmetric-encryption

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-CFG-002 | Weak TLS cipher suite | config | no | yes | AEAD cipher suites (AES-GCM or ChaCha20-Poly1305) |
| ORION-SYM-001 | DES | python, javascript, typescript, java, go, c, cpp | no | yes | AES-256-GCM |
| ORION-SYM-002 | 3DES | python, javascript, typescript, java, go, c, cpp | no | yes | AES-256-GCM |
| ORION-SYM-003 | RC4 | python, javascript, typescript, java, go, c, cpp | no | yes | AES-256-GCM |
| ORION-SYM-004 | AES | python, javascript, typescript, java, go, c, cpp, rust | yes | no | AES-256. |

### tls-protocol

| ID | Name | Languages | Quantum-vulnerable | Classically broken | NIST target |
| --- | --- | --- | --- | --- | --- |
| ORION-CFG-001 | Legacy TLS protocol version | config | no | yes | TLS 1.2 or TLS 1.3 |
