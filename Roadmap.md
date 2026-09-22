# Roadmap

Shipped so far:
- **v0.2.0** — `ecdat` CLI (`scan`, `demo`, `about`, `help`, `doctor`, `version`), gradient banner, animated 3D globe, CBOM/JSON/summary output.
- **v0.3.0** — history & reports (Markdown/HTML/SARIF), `rules`/`explain`/`mosca`, one-command installers, CI across Linux/macOS/Windows, and a full animated Textual TUI (spinning globe & torus, padlock verdict emblem, Mosca timeline, filtering/sorting, export, history, command palette, theming).

Under consideration for what's next (no committed dates — opened as [issues](../../issues) as they're picked up):
- Broader language/framework coverage for the signature database
- A ready-made GitHub Action wrapping `ecdat scan --fail-on ... -f sarif`
- Baseline/suppression support for adopting the CI gate on an existing codebase without fixing everything at once
- Dependency-manifest-only scanning mode (no source checkout needed)
- Package-manager-native installs (Homebrew, Scoop, AUR)

Have a request? Open an [issue](../../issues) — this list reflects real usage, not a fixed plan.
