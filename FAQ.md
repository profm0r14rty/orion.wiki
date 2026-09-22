# FAQ

**Why does quantum computing matter for crypto I use today?**
A sufficiently capable quantum computer running Shor's algorithm breaks RSA, Diffie-Hellman and elliptic-curve cryptography outright. Grover's algorithm only halves the effective strength of symmetric ciphers (so AES-256 stays fine; AES-128 is worth a second look). MD5 and SHA-1 are already broken by classical attacks, with no quantum computer required. And **harvest-now-decrypt-later**: data encrypted today with vulnerable algorithms can be recorded now and decrypted the moment a capable quantum computer exists — so the deadline isn't "when quantum arrives," it's whenever your data's confidentiality window ends.

**What replaces the vulnerable algorithms?**
NIST's finalized post-quantum standards (Aug 2024): **ML-KEM** (FIPS 203, key exchange), **ML-DSA** (FIPS 204, signatures), **SLH-DSA** (FIPS 205, signatures). ECDAT's `explain` command names the right one for each finding.

**Does it phone home / send my code anywhere?**
No. See [Security & Trust](Security) — it's a tested guarantee, not just a claim.

**What counts as a false positive?**
Static pattern matching over source and dependency manifests can flag things that are dead code, test fixtures, or already wrapped behind a crypto-agility layer. Confidence scores and `--exclude` globs help; always sanity-check CRITICAL findings against your actual deployment.

**What languages does it detect?**
Python, JavaScript/TypeScript, Java, Go, and more via the shared signature database — run `ecdat rules` to see everything currently covered.

**How is this different from other crypto scanners?**
Most others stop at "found RSA." ECDAT scores every finding against **Mosca's inequality** (data lifetime + migration time vs. quantum arrival estimate) so you get urgency, not just an inventory, plus a standard CycloneDX 1.6 CBOM output other tooling can consume.

**Web dashboard vs. CLI — which do I use?**
The web dashboard/API is for a shared, hosted view of scans across a team. The CLI/TUI (`pip install ecdat`) is for scanning locally, in CI, or offline — same detection engine underneath.
