# Security & Trust

Full policy: [SECURITY.md](../../blob/main/SECURITY.md) — this page is the short version.

## What ECDAT does with your code
- **Reads it, locally.** Static analysis only — no execution of scanned code, no binaries analysed, no runtime hooking.
- **Never sends it anywhere.** Scanning a local folder makes zero network calls. Scanning a Git URL makes exactly one `git clone` over `https://` and nothing else. There is no telemetry, no analytics, no update check.
- **Never trusts what it finds.** A scanned repository is attacker-controlled input — a hostile filename, algorithm name, or code snippet can never inject terminal escape sequences, break the report layout, or execute anything, in the CLI, the TUI, or any exported HTML/Markdown/CBOM/SARIF file. This is enforced by dedicated tests, not just reviewed by hand.

## Local vs. hosted
| | Local scan (CLI/TUI, `pip install ecdat`) | Hosted (web dashboard / API) |
|---|---|---|
| Trust boundary | you — you already have access to the files you point it at | a workspace sandbox restricts what any scan can read |
| Network | none (URL scans: one `https://` `git clone`) | validated `https://` Git URLs only, SSRF-checked |
| Your scan history | stored locally under a per-user data directory; `--no-history` / `ecdat history --clear` | per-account, server-side |

## Reporting a vulnerability
See [SECURITY.md](../../blob/main/SECURITY.md#reporting) for the current process and contact.
