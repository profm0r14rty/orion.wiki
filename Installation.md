# Installation

## Recommended (isolated, works everywhere)
```bash
pipx install ecdat        # Linux / macOS / Windows (via py -m pip install pipx first)
# or
uv tool install ecdat     # if you already use uv
```

## Plain pip
```bash
pip install ecdat
```
If that fails with `error: externally-managed-environment` — that's [PEP 668](https://peps.python.org/pep-0668/) protecting your system Python (common on Ubuntu 24.04+, Debian 12+, Arch). Use `pipx`/`uv` above, or a virtualenv:
```bash
python3 -m venv .venv && source .venv/bin/activate && pip install ecdat
```

## Windows
```powershell
py -m pip install pipx
py -m pipx install ecdat
```
If `ecdat` isn't recognised after install, either open a new terminal (pipx needs to update `PATH`) or run it as `py -m ecdat …`.

## Verify
```bash
ecdat --version
ecdat doctor       # environment self-check — paste its output into a bug report
ecdat demo         # scans a bundled sample project, no setup needed
```

## Upgrade / uninstall
```bash
pipx upgrade ecdat      # or: uv tool upgrade ecdat / pip install --upgrade ecdat
pipx uninstall ecdat
```

## Requirements
- Python **3.10+** (Windows, macOS, Linux — CPython; classifiers cover 3.10–3.14)
- `git` on `PATH` only if you plan to scan a Git URL (`ecdat scan https://github.com/...`) — not needed for local scans
- A truecolor terminal (Windows Terminal, iTerm2, Kitty, WezTerm, GNOME Terminal, Ghostty…) for the full animated look of `ecdat tui`; everything still works in a plain terminal, with `--no-anim` / `ECDAT_ANIM=0` as an explicit opt-out

## Troubleshooting
| Symptom | Fix |
|---|---|
| `ecdat: command not found` | new terminal (`pipx ensurepath`), or `python3 -m ecdat …` |
| Boxes/`?` instead of the banner or globe | your terminal's encoding isn't UTF-8 — use a modern terminal; `ecdat doctor` reports the detected encoding |
| Dull/no colours | `export COLORTERM=truecolor`; or the terminal itself only supports 16 colours |
| TUI feels slow | `ecdat tui --no-anim` (or `ECDAT_ANIM=0`) |
| Anything else | run `ecdat doctor` and open an [issue](../../issues) with its output |
