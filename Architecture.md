# Architecture

## The two Python packages, one wheel
```
ecdat_core/   the scanning engine — detection, risk scoring, CBOM export, signatures
              (unchanged import path; used by the web backend AND the CLI)
ecdat/        the app layer, added for the CLI/TUI/PyPI release
  cli/          argparse commands (scan, tui, demo, report, history, rules, explain, mosca, about, doctor, help, version)
  ui/           theme, Rich renderers, the 3D ASCII engine (art3d.py), motion/animation policy
  services/      viewmodel (the ONE place engine models are touched), scanner, history, exporters, settings, paths
  tui/          the Textual application: screens + widgets
```

## Data flow
```
target ──classify_target──▶ perform_scan ──▶ ecdat_core.run_scan(...)
                               │                    │  ScanResult (engine's own models)
                               ▼                    ▼
                        local history        build_scan_vm ──▶ ScanVM ──▶ every renderer
```
Every CLI format, every exporter and every TUI widget reads from **`ScanVM`/`FindingVM`** — a small, stable view-model layer — instead of the engine's models directly. That's a deliberate boundary: the engine can evolve without every renderer needing to change with it, and it's the one place field names have to match reality.

## Trust boundaries
- The **web/API** deployment keeps a workspace sandbox around every scanned path (multi-tenant; the user is not automatically trusted).
- The **CLI/TUI**, running on your own machine, scans local paths without that sandbox — you already have access to the files you're pointing it at. Git-URL scans keep SSRF validation and only accept `https://`.
- **No telemetry, no update checks, no network access beyond `git clone` for URL scans.** Enforced by an automated test, not just a policy statement — see [Security & Trust](Security).

## Why a CBOM
ECDAT emits a [CycloneDX 1.6](https://cyclonedx.org/) Cryptographic Bill of Materials — the crypto-inventory equivalent of a Software Bill of Materials. It's a standard, machine-readable artefact that other tools (and auditors) can consume, rather than a bespoke report format.

## The 3D ASCII engine
`ecdat/ui/art3d.py` renders a rotating hex-globe (with an orbiting ring and satellites) and a spinning torus using pure trigonometry over a character grid — no image or video libraries, just math and Unicode block/shading characters. It's deterministic and unit-tested (shape, character set, frame timing), and every place it's used goes through a motion controller that turns animation off automatically when it wouldn't render well (CI, non-interactive shells, slow machines).
