# Terminal UI Guide

```bash
ecdat tui           # open the home screen
ecdat tui .          # scan the current folder immediately
ecdat demo --tui     # open straight into the bundled demo scan
```

The TUI is fully animated by default — a spinning 3D hex-globe on Home, a spinning 3D torus while scanning, count-up stats and a padlock emblem on Results — and gracefully degrades to static output in CI, in `TERM=dumb`, or with `--no-anim` / `ECDAT_ANIM=0`.

## Screens
- **Home** — target input (validated live), a spinning globe, recent scans, and quick actions.
- **Scan** — a spinning torus, a live stage checklist, a progress bar and an activity log; Esc cancels cleanly.
- **Results** — four tabs:
  - *Overview* — a padlock emblem (locked/cracked/broken by severity), count-up stat cards, an animated risk chart, and top priority actions.
  - *Findings* — filter by severity, search, sort, and inspect a finding's full detail including a **Mosca timeline**.
  - *Recommendations* — findings grouped by their suggested PQC replacement.
  - *Files* — a tree of the scanned repo coloured by worst finding per file.
- **History** — browse and re-open past local scans.
- **Export** — write CBOM / summary / Markdown / HTML to a folder.
- **Help** (`?`) — every key, grouped by screen.

## Keybindings
| Key | Where | Does |
|---|---|---|
| `Enter` | Home | scan the typed target |
| `Ctrl+O` | Home | browse folders |
| `d` | Home | run the bundled demo |
| `h` | Home / Results | open history |
| `Esc` | Scan | cancel |
| `1` `2` `3` `4` | Results | switch tabs |
| `c` `h` `m` `l` `s` | Findings | toggle severity filters |
| `/` | Findings | search |
| `o` | Findings | cycle sort |
| `e` | Results | export |
| `n` | Results | new scan |
| `y` | Findings detail | copy `file:line` |
| `?` | anywhere | help overlay |
| `Ctrl+P` | anywhere | command palette |
| `t` | anywhere | cycle theme (persisted) |
| `q` | anywhere | quit |

## Turning animation off
```bash
ecdat tui --no-anim
ECDAT_ANIM=0 ecdat tui        # same effect, useful in scripts/CI
```
Animation also auto-disables when the session isn't a real interactive terminal (CI, `TERM=dumb`, output piped) — nothing to configure.
