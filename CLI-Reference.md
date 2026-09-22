# CLI Reference

Run `ecdat help` any time for this same table, and `ecdat help <command>` for one command's full flags.

| Command | What it does |
|---|---|
| `ecdat` *(no args)* | banner + a few example commands |
| `ecdat scan [TARGET]` | scan a folder (default `.`) or an `https://` Git URL |
| `ecdat tui [TARGET]` (alias `ui`) | full-screen animated terminal UI |
| `ecdat demo [--tui]` | scan (or open the TUI on) a bundled, intentionally-insecure sample project |
| `ecdat report [ID\|latest]` | re-render a saved scan in another format |
| `ecdat history` | list / clear past local scans |
| `ecdat rules [QUERY]` | browse the detection signature database |
| `ecdat explain NAME` | plain-English explanation of an algorithm and its quantum status |
| `ecdat mosca [-x -y -z]` | Mosca's-inequality calculator with a visual timeline |
| `ecdat about` | version, licence, an animated 3D globe |
| `ecdat doctor` | environment self-check |
| `ecdat version` / `--version` | version info |
| `ecdat help [cmd]` | this table / a command's help |

## `ecdat scan`
```bash
ecdat scan .                                        # current folder
ecdat scan /path/to/project
ecdat scan https://github.com/<user>/<repo>          # https only
```
| Flag | Meaning |
|---|---|
| `-f, --format {pretty,json,cbom,summary,markdown,html}` | output format (default `pretty`) |
| `-o, --output DIR` | write the full report bundle to a folder |
| `--fail-on {critical,high,medium,low}` | exit `1` if any finding is at or above this level |
| `--exclude GLOB` | skip matching paths (repeatable) |
| `--no-history` | don't save this scan locally |
| `--no-progress` / `-q` | quiet output, for CI logs |
| `--limit N` | rows shown in the findings table (default 15) |

**CI example:**
```yaml
- run: ecdat scan . --fail-on high -f sarif > results.sarif
```

## Exit codes
| Code | Meaning |
|---|---|
| `0` | success (no findings ≥ `--fail-on`, or no `--fail-on` given) |
| `1` | findings at/above `--fail-on` |
| `2` | usage or validation error (bad path, bad flag) |
| `3` | scan or unexpected runtime error |
| `130` | interrupted (Ctrl-C) |

## Output formats
`pretty` (default, colour terminal report) · `json` (full result) · `cbom` (CycloneDX 1.6 Cryptographic Bill of Materials) · `summary` (short machine-readable) · `markdown` · `html` (self-contained, one file) · `sarif` (GitHub code-scanning, where enabled)

## `ecdat mosca`
```bash
ecdat mosca -x 10 -y 3 -z 8
```
Mosca's inequality: if `X` (how long the data must stay secret) `+ Y` (how long migration takes) `> Z` (when a quantum computer capable of breaking today's crypto is expected), you are already exposed. The command draws the timeline and the exposed window.

## History & reports
```bash
ecdat history                 # list past local scans (stored under $ECDAT_HOME, disable with --no-history)
ecdat report latest -f html   # re-render the newest scan
ecdat history --clear         # wipe local history
```
