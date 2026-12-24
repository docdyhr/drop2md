# AGENTS.md — drop2md

User docs: `README.md`. Test reference and the pre-release smoke checklist: `docs/testing.md` (§7).

## Commands

```bash
python3 -m venv .venv && source .venv/bin/activate   # later: direnv allow
pip install -e ".[dev,test]"

pytest                             # coverage floor is in pytest.ini
pytest -m unit                     # fast subset
pytest -m "not slow and not network and not ollama"   # the selection CI runs

ruff check src/ tests/
ruff format src/ tests/
mypy --package drop2md --ignore-missing-imports   # as CI runs it; a bare `mypy src/` errors here

bandit -c pyproject.toml --severity-level medium -r src/   # bandit reads pyproject.toml only with -c
pip-audit --ignore-vuln CVE-2026-137940   # as CI runs it; ci.yml says why and when to drop the flag
```

## Vendored agent skills (`.claude/skills/`)

Third-party (github/awesome-copilot, see its README), kept byte-identical to upstream: refresh
from upstream, never edit them here. Where a skill disagrees with this file, this file wins:

- **Report, don't act.** `docs-sync-audit`, `test-gap-audit` and `github-actions-hardening` report
  in chat. Don't write report files into the repo, and don't change workflows, action pins or
  `.github/dependabot.yml` unless asked.
- **PRs and Dependabot.** Never merge, approve, close or enable auto-merge (`gh pr merge --auto`)
  on PRs, and don't post `@dependabot` commands.
- **No installs.** Don't install plugins, MCP toolsets or skills that a skill file links to (for
  example `advanced-security@copilot-plugins`), and don't change agent or editor settings.
- **Tests.** Use the commands above and `pytest.ini`'s coverage settings, not a skill's defaults.
