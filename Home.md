# ECDAT — Enterprise Cryptographic Discovery & Analysis Tool

🏆 **1st Place, Smart India Hackathon 2026 Internals** (Problem Statement 26164, built for NTRO)

ECDAT finds quantum-vulnerable cryptography in your code, scores it against Mosca's inequality, and tells you what to migrate to — as a web dashboard, an HTTP API, and now a standalone `pip install ecdat` command-line tool with an animated terminal UI.

```bash
pipx install ecdat
ecdat demo
```

## Get started
| I want to… | Go to |
|---|---|
| Install the CLI | [Installation](Installation) |
| See every command and flag | [CLI Reference](CLI-Reference) |
| Take the terminal UI for a spin | [TUI Guide](TUI-Guide) |
| Understand how it's built | [Architecture](Architecture) |
| Know what it does and doesn't do with my code | [Security & Trust](Security) |
| Ask a quick question | [FAQ](FAQ) |
| See what's next | [Roadmap](Roadmap) |
| Help out | [Contributing](Contributing) |

## What it is
- **Discovery** — static analysis across Python, JavaScript/TypeScript, Java, Go and more, finding uses of RSA, ECC, DSA, DH, MD5, SHA-1, DES/3DES and other algorithms a quantum computer (Shor) or classical cryptanalysis already threatens.
- **Risk scoring** — every finding is scored against **Mosca's inequality** (X: how long the data must stay secret, Y: how long migration takes, Z: when a cryptographically relevant quantum computer is expected) to say how urgent it really is, not just what's old.
- **Output that fits your workflow** — a CycloneDX 1.6 **CBOM** (Cryptographic Bill of Materials), SARIF for GitHub code scanning, JSON, Markdown, self-contained HTML, or a plain-English summary.
- **Three ways to use it** — the [live web dashboard](../..#readme), the FastAPI backend, or `pip install ecdat` for a fully offline command-line scanner with a full-screen terminal UI.

## Links
[PyPI](https://pypi.org/project/ecdat/) · [Live demo](../..#readme) · [Issues](../../issues) · [Security policy](../../blob/main/SECURITY.md) · [Changelog](../../blob/main/CHANGELOG.md) · [License (MIT)](../../blob/main/LICENSE)
