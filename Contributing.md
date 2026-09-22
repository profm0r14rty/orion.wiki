# Contributing

Issues and PRs are welcome.

## Local dev setup
```bash
git clone https://github.com/profm0r14rty/ECDAT.git && cd ECDAT
python3 -m venv test_virt_env && source test_virt_env/bin/activate
pip install -e ".[dev]"
pytest -q
```

## Ground rules
- Read `CONVENTIONS.md` and `AGENTS.md` in the repo root before changing the CLI/TUI app layer (`ecdat/`) — they define the layering rules (the engine `ecdat_core/` never imports UI code), the untrusted-content rule, and the do-not-touch paths (`backend/`, `frontend/`, deploy config — those back the live hosted demo).
- New code should stay Python 3.10-compatible.
- Every renderer/exporter change needs a test covering hostile input (a scanned repo's filenames/snippets are never trusted) — see `ecdat/tests/test_app_untrusted.py` for the pattern.
- Run the full suite (`pytest -q`) before opening a PR; it should stay green.

## Reporting a security issue
Please don't open a public issue — see [SECURITY.md](../../blob/main/SECURITY.md) for the reporting process.
