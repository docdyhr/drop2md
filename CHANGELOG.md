# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **The documented bandit command now passes.** `AGENTS.md` and `docs/testing.md` ran `bandit -r src/`, which does not read `pyproject.toml` without `-c`, so it reported 34 Low-severity findings and exited 1. Both now run `bandit -c pyproject.toml --severity-level medium -r src/`, which exits 0 (checked with bandit 1.7.5, the dev floor, and 1.9.4): `-c` drops the 33 findings `[tool.bandit]` skips, and `--severity-level medium` hides the remaining Low B110. The `severity = "medium"` key in `[tool.bandit]` is removed: bandit never read it, and the flag now does its job.

### CI

- **CI runs bandit.** `ci.yml` gains a "Security lint with bandit" step that runs the documented `bandit -c pyproject.toml --severity-level medium -r src/` on every matrix Python, so a Medium or High finding in `src/` now fails the required `test (3.x)` checks. That covers the bandit part of the CI requirement in `docs/PRD.md`. Before this, nothing ran bandit automatically.
- **CI runs pip-audit.** A new `audit` job in `ci.yml` installs the same extras as the test jobs on Python 3.13 and runs `pip-audit`, the documented command. It is not a required check: it reports advisories but blocks no merge, including Dependabot auto-merge. So `docs/PRD.md`'s pip-audit requirement is met as a report on every commit, not as a gate.
- **pip-audit ignores CVE-2026-137940.** Pillow's `ImageMath` integer division can crash the process on a crafted image. No fixed Pillow exists (13.0.0 is the newest and is affected), and drop2md never calls `ImageMath`, so the `audit` job was red with nothing to act on. Only this ID is ignored; the flag goes once Pillow ships a fix.
- **CI retries slow package downloads.** The Ubuntu mirror behind GitHub's runners sometimes trickles: in 6 of 74 recent jobs the "Install system dependencies" step took over two minutes instead of about 13 seconds, once almost 25 at 26 kB/s. The index refresh and the package download are now each cut off after 120 seconds and tried twice, then a last time without a limit, so a mirror that stays slow delays a job rather than failing it. Installation itself is never cut off.
- **CI's token is read-only.** `ci.yml` now sets `permissions: contents: read`; no job needs to write, and `actions/checkout` no longer leaves a writable token in `.git/config` while third-party packages install.
- **bandit is pinned exactly** (`bandit[toml]==1.9.4` in the `dev` and `all` extras), as ruff already is. A bandit release that adds or reclassifies a check now arrives as a Dependabot PR, where CI shows its effect, rather than turning an unrelated PR red.
- **Dependabot auto-merge.** New `.github/workflows/dependabot-auto-merge.yml`, a thin caller of `docdyhr/.github/.github/workflows/dependabot-auto-merge.yml` at `v1.1.0` (pinned by commit SHA) on `pull_request`. Patch updates and minor updates of development dependencies get auto-merge once the required checks on `main` pass; majors get the `needs-human` label; anything else, and any `ruff` update, waits for review. It never approves, and it enables nothing while `main` has no required status check. Needs "Allow auto-merge" turned on in the repo settings.
- **Release workflow runs on `macos-15`.** GitHub retired the `macos-14` runner, so the v2.0.0 tag-push run was cancelled before its first step ("The configuration 'macos-14-arm64-us-default' is not supported"). `release.yml` also gains a `workflow_dispatch` with a `tag` input that rebuilds the binary for an existing tag (checked out from `refs/tags/<tag>`, validated as `vX.Y.Z`) without moving the tag. The build now measures the bundle's minimum macOS from its Mach-O deployment targets and states that in the release notes and job summary instead of a fixed "macOS 14+", and the Homebrew `sha256` key follows it (`arm64_sequoia` for 15). A concurrency group stops a dispatch and a tag-push run for the same tag from racing, and only a tag push marks its release Latest.

### Changed

- **The prebuilt macOS binary needs macOS 15 or later.** Since the build moved to the `macos-15` runner, the bundled Homebrew libraries carry a 15.0 deployment target: the v2.0.0 release run measured `Minimum macOS: 15.0`. README's Homebrew heading now says macOS 15+. `pip install drop2md` is unaffected.
- **Agent instructions live in `AGENTS.md`.** `CLAUDE.md` is now the single line `@AGENTS.md`, and AGENTS.md keeps only the build, test, lint and audit commands and the vendored-skill rules. The environment-variable table and the `[openai]`, PPTX and XLSX dependency notes moved to README, and the add-a-converter steps to `.claude/rules/converters.md`, corrected to the current `convert(path, output_dir)` signature and the `_MIME_MAP`/`_EXT_MAP` registries.

### Dependencies

- `ruff` 0.17.6 → 0.17.8 at all three pin sites (`dev` and `all` extras, `ruff-pre-commit` hook `rev`). Dependabot's #77 (0.17.7) and #84 (0.17.8) moved only `pyproject.toml`, and the pin-parity test failed both.

### Removed

- Removed unused internal code (dead-code sweep): the unused `shutil` and `tempfile` imports in `tests/conftest.py`, and the `tomli; python_version < '3.11'` entries in the `dev` and `test` extras, which never install under `requires-python >= 3.11`.

## [2.0.0] — 2026-11-24

### Added

- **Vendored agent skills**: `.claude/skills/` carries 4 skills from github/awesome-copilot at commit `cb64ad1` (`dependabot`, `docs-sync-audit`, `github-actions-hardening`, `test-gap-audit`), byte-identical to upstream with its MIT license, for Claude Code and GitHub Copilot. Repo rules take precedence over them (no PR merges or auto-merge, no installs, report-only audits).

### Security

- **Enhancement keys are no longer sent to another vendor's API.**
  - **What leaked:** `gemini` and `hf` read `[openai] base_url`, whose default is OpenAI's API. So `GEMINI_API_KEY` or `HF_TOKEN` went to OpenAI, or to the other vendor when `base_url` was left over from a provider switch. With no `gemini`/`hf` key, the openai client sent `OPENAI_API_KEY` to Google or Hugging Face. When `OPENAI_API_KEY` was unset, the `openai` provider sent `GEMINI_API_KEY` to whatever endpoint was configured, OpenAI's default included.
  - **The fix:** `gemini` and `hf` now refuse a `base_url` on another known vendor's domains (`openai.com`, `googleapis.com`, `huggingface.co`, `huggingface.cloud`, checked after case, trailing-dot and IDNA normalisation). They also refuse a missing key. Every provider now refuses a `base_url` that is not an `http(s)://` URL with a host, and refuses plain `http://` to a known vendor's domain, where the key would travel unencrypted. Self-hosted and proxy endpoints, plain `http://` included, are still accepted. At Google's or Hugging Face's endpoint, the `openai` provider reads that vendor's own variable (`GEMINI_API_KEY`, `HF_TOKEN`) before `OPENAI_API_KEY`. Anywhere else it reads only `OPENAI_API_KEY`.
  - **When a setup is refused:** enhancement is disabled with a one-time warning, and conversion still runs. `drop2md check` now reports the refused endpoint, and `drop2md setup` reminds gemini/hf users to set `[openai] base_url`. `config.toml.example` gains a Hugging Face section with the router URL.
  - **Not covered:**
    - A key in `[ollama] api_key` or `DROP2MD_ENHANCE_API_KEY` is sent to whatever endpoint is configured.
    - The `openai` provider sends `OPENAI_API_KEY` to any non-OpenAI endpoint where the vendor's own variable is unset.
    - Only the four domains above are recognised. Another hosted API (Azure OpenAI, OpenRouter, a Hugging Face Space) counts as self-hosted, so a `gemini`/`hf` key can still reach one after a provider switch that leaves `base_url` pointing at it.
  - **Key-less local servers:** set `[ollama] api_key = "unused"` for one used through `gemini` or `hf`.

### Removed

- **BREAKING: the `claude` enhance provider** (`ClaudeProvider`, the `[claude]` config section and the `drop2md[claude]` extra; `drop2md[all]` no longer installs `anthropic`). It could only authenticate with an Anthropic API key (`ANTHROPIC_API_KEY`). A config with `provider = "claude"` now disables enhancement with a one-time warning naming the remaining providers (`ollama`, `openai`, `gemini`, `hf`); conversion itself still runs, and a leftover `[claude]` section is ignored. `drop2md setup` no longer offers it, and `drop2md check` reports it as removed.

### Changed

- **Migrated MCP server to `mcp` 2.0.0** — `mcp.server.fastmcp.FastMCP` was removed and replaced with `mcp.server.mcpserver.MCPServer` in `mcp` 2.0.0. `src/drop2md/mcp_server.py` now imports `MCPServer`; tool/resource registration and `.run(transport="stdio")` are unchanged since the new class is API-compatible for the subset drop2md uses. Removes the temporary `mcp<2.0.0` pin.

### Fixed

- **mypy targets Python 3.12** (`python_version = "3.12"`, was `3.11`). numpy's stubs use the PEP 695 `type` statement, which mypy refuses to parse when targeting 3.11, so type-checking failed. CI still runs the test suite on Python 3.11, 3.12 and 3.13.
- The OCR test now skips instead of failing when tesseract cannot run (for example from a sandboxed temp directory), and the Ollama integration tests skip when the model cannot generate a response.

### CI

- **PyPI publishing** — `publish.yml` builds the package and publishes it to PyPI with trusted publishing (OIDC, GitHub environment `pypi`) on every `vX.Y.Z` tag. It was added after 1.0.1, so 2.0.0 is the first release published to PyPI.
- **Pin-parity test** — `tests/unit/test_pin_parity.py` fails the `test` job when ruff's or mypy's version in `pyproject.toml` disagrees with the tool's pre-commit hook `rev`, with a `ruff==`/`mypy==` pin in a workflow, or between extras (exact pins by equality, ranges such as `mypy>=1.20.0` by specifier). A Dependabot bump that moves only `pyproject.toml` now fails CI, as Dependabot's ruff 0.17.4 PR did (#62, replaced by #63).

### Dependencies

- `mcp[cli]` ≥ 1.27.0 → ≥ 2.0.0
- `ruff` 0.15.12 → 0.17.6; the `ruff-pre-commit` hook `rev` updated to match (it had stayed at v0.15.12, so local commits were linted and formatted by an older ruff than CI; the 0.17.3 bump left it behind once more until it was realigned by hand; the pin-parity test above now turns that drift into a CI failure, as it did for Dependabot's 0.17.6 PR, #68, replaced by #69). At this `rev` the `ruff-format` hook also formats Python code blocks in Markdown files, and the lint hook uses its current id, `ruff-check`.
- GitHub Actions: `actions/checkout` 6 → 7, `actions/setup-python` 6 → 7, `codecov/codecov-action` 6 → 7, `github/codeql-action` v4 → v4.39.4

## [1.0.1] — 2026-05-04

### Fixed

- Replaced `os.sys.platform` with `sys.platform` in three test helpers in `test_cli.py` — `os.sys` is not an officially exported attribute and is flagged by mypy on Python 3.13+.
- Eliminated unguarded `Match[str] | None → .group()` call in `scripts/pdf_to_markdown.py`; the numbered-list branch now uses a single walrus-operator match that captures the digit group directly, removing the potential `AttributeError` if the regex did not match.

### Security

- **Never persist API keys to config** — `drop2md setup` no longer writes API keys to `config.toml`. The interactive wizard now instructs users to export the appropriate environment variable (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, etc.) instead of storing credentials on disk. Resolves CodeQL alert: clear-text storage of sensitive information in `cli.py`.
- `pytest` floor bumped to ≥ 9.0.3 (CVE-2025-71176).

### CI

- **CodeQL SAST scanning** — GitHub CodeQL workflow added; runs Python security analysis (`security-extended` queries) on every push/PR to `main` and weekly on a schedule. Results surface in the GitHub Security tab.
- **Dependabot** — weekly version-update PRs enabled for pip dependencies and GitHub Actions.

### Dependencies

- `codecov/codecov-action` 4 → 6
- `actions/upload-artifact` 4 → 7
- `actions/setup-python` 5 → 6
- `actions/checkout` 4 → 6
- `softprops/action-gh-release` 2 → 3
- `github/codeql-action` 3 → 4
- `mcp` ≥ 1.27.0
- `openai` ≥ 2.31.0
- `pymupdf4llm` ≥ 1.27.2.2
- `pytest-mock` ≥ 3.15.1
- `python-pptx` ≥ 1.0.2
- `ruff` 0.11.2 → 0.15.12; pre-commit hooks updated to match (`pre-commit-hooks` v6.0.0, `mirrors-mypy` v1.20.2)
- Floor bumps reflecting tested versions: `typer` ≥ 0.21.0, `anthropic` ≥ 0.46.0, `mypy` ≥ 1.20.0, `docling` ≥ 2.84.0

## [1.0.0] — 2026-04-09

### Added

- **D-1/D-3/D-6 macOS distribution pipeline** — PyInstaller onedir binary (pdf-light + office + ocr; no torch) built on `macos-14` arm64 runner. All Mach-O binaries signed with Developer ID Application (Thomas Juul Dyhr, 85U3MLZ978), hardened runtime entitlements, and secure timestamp. `.dmg` notarized via `xcrun notarytool` and stapled. Published as `drop2md-1.0.0-arm64.dmg` GitHub Release asset. Homebrew formula added to `docdyhr/homebrew-tap` (`brew install docdyhr/tap/drop2md`).
- **Markdown polish** — deterministic text correction in `postprocess.py`: `fix_hyphen_line_breaks`, `fix_sentence_spacing`, `fix_repeated_words`. Applied after every conversion at zero latency with no config required.
- **`py.typed` PEP 561 marker** — drop2md is now a typed package; downstream type checkers pick up inline annotations automatically.

### Fixed

- Signing loop now uses `file` command to detect all Mach-O binaries regardless of extension (extension-less files like `_watchdog_fsevents`, embedded Python interpreter, etc. were previously unsigned causing Apple notarization rejection).
- CI `mypy` invocation changed to `--package drop2md --ignore-missing-imports` to prevent "Source file found twice" error from `py.typed` + editable install interaction.
- ANSI escape codes stripped in CLI help-text tests to avoid false failures on Linux CI runners.
- Optional `openai` import guarded with `pytest.importorskip` in VEP tests.

## [0.5.0] — 2026-04-07

### Added

- **Markdown polish — deterministic + AI-assisted text correction** — two-tier post-processing pipeline for common PDF extraction artifacts:
  - **Deterministic (always-on)**: `fix_hyphen_line_breaks` rejoins words split across lines by PDF column layout (`docu-\nment` → `docu-ment`); `fix_sentence_spacing` inserts missing spaces after sentence-ending punctuation (`text.Next` → `text. Next`); `fix_repeated_words` removes adjacent duplicate words caused by extraction boundary artifacts (`the the` → `the`). Applied in `postprocess()` after heading normalisation, zero latency, no config needed.
  - **AI-assisted (opt-in)**: `_polish_text()` in `enhance.py` splits markdown on paragraph boundaries, skips structural blocks (tables, headings, code fences, image refs, URLs), and sends each prose paragraph to the configured AI provider with a strict prompt that forbids rephrasing. Safety length check (0.75–1.30× ratio) rejects responses that deviate too far from the original. Enable with `polish_text = true` in `[ollama]` config.
  - 27 new unit tests: 14 in `test_postprocess.py` (per-function and end-to-end deterministic), 13 in new `test_enhance_polish.py` (AI fallbacks, structural paragraph skipping, metadata preservation, wire-up).
- **D-2 `drop2md setup` interactive wizard** — guided first-run experience: prompts for watch/output/vault directories, AI provider (none/ollama/claude/openai/gemini), model and API key, optional VEP enable; offers to install the launchd service and Finder Quick Action; runs an Ollama connection test if that provider is chosen. Writes a complete `config.toml` without any manual TOML editing.
- **D-4 Obsidian vault integration** — `output.vault_dir` in `[output]` config section (also settable via `DROP2MD_VAULT_DIR` env var). When set, every converted markdown file is atomic-written to `vault_dir/<filename>.md` in addition to the standard output directory. Supported in the watcher, CLI `convert`, and MCP `convert_document`.
- **D-5 Coverage ≥ 85% and mypy strict clean** — 59 new unit tests covering VEP branch paths (diagram/formula/screenshot/photo fallbacks, unreferenced-image append with extra, `_enhance_tables` dispatch), `ProcessingLock` FileExistsError race condition, `atomic_write` failure cleanup, `score_quality` low fallthrough, `build_frontmatter` with warnings, `OpenAICompatProvider` reasoning_effort branch, `make_provider` gemini path, `mcp_server.main()`, `list_converted` with non-existent output dir, enhancement exception handling in MCP server, and `drop2md setup` wizard flows (8 scenarios). Total: 334 unit tests, 85.1% line coverage.
- **Ruff and mypy clean** — fixed pre-existing `B005` PID parsing in `check` (now uses regex), `E741` ambiguous var, `I001` import sort issues in source and test files, `SIM117` nested `with` statements, `[arg-type]`/`[typeddict-item]` mypy ignores for Anthropic SDK and Rich Group, `[arg-type]` cast for watchdog bytes|str event path.

## [0.4.0] — 2026-04-07

### Added

- **Q-1 Conversion quality scoring** — `postprocess.py` computes a `quality: high | medium | low` score and writes it to YAML frontmatter. Scoring is purely structural (no AI): word count, heading density, image ref count, warning count, and scanned-PDF flag. Boundaries: `high` ≥ 400 words + ≥ 2 headings + 0 warnings; `low` if scanned, ≥ 3 warnings, or < 100 words; `medium` otherwise.
- **Q-2 Scanned PDF detection** — `TieredPdfConverter` now samples the first 3 pages with pdfplumber before running any converter; if total character count is < 20 the PDF is treated as scanned. Marker and Docling (which produce garbage on image-only pages) are skipped automatically. A `"Scanned PDF detected"` warning is appended to the `ConverterResult` so downstream tools can surface the quality downgrade.
- **Q-5 RTF and ODF support** — `dispatcher.py` now routes `.rtf`, `.odt`, `.odp`, `.ods` files (and their MIME types) to `OfficeConverter`, which hands them to the Pandoc fallback. No new dependencies required.
- **Q-3 Progress reporting** — CLI `convert` command now prints elapsed time and page count for documents > 10 pages; conversion warnings are printed to stderr immediately after each file. Watcher logs include elapsed time and page count at INFO level; warnings are promoted to WARNING level.
- **Q-4 Page-level partial recovery** — After Marker or Docling succeeds but produces sparse output (< 50 chars/page average), `_partial_recover()` extracts individual pages with pdfplumber and appends any page whose content was missing from the primary output. A warning is added to the result indicating how many pages were recovered.
- 12 new unit tests for quality scoring (boundary cases, scanned/warning flags, frontmatter emission) and partial recovery (healthy skip, missing-page append, no-metadata passthrough, pdfplumber error). Total: 275 unit tests, 78.7% coverage.

## [0.3.0] — 2026-04-07

### Added

#### Visual Enhancement Pipeline (VEP)
- **`[visual]` config section** with per-handler toggles (`enabled`, `classify`, `chart_description`, `diagram_to_mermaid`, `formula_to_latex`, `table_image_to_gfm`, `screenshot_description`); Mermaid and LaTeX off by default since not all renderers support those syntaxes
- **VEP-1: Visual element classifier** — classifies each extracted image as `chart | diagram | formula | table-image | screenshot | photo` using the configured AI provider; falls back to `photo` on any failure
- **VEP-2: Per-class enhancement handlers**
  - `chart` → prose paragraph describing chart type, axes, trend, and up to three key data points
  - `diagram` → Mermaid code block (`\`\`\`mermaid`) with structured-prose fallback if the model cannot produce valid Mermaid
  - `formula` → `$$...$$` LaTeX display-math block
  - `table-image` → GFM pipe table (validates `|` and `---` before replacing original ref)
  - `screenshot` → 2–3 sentence description of visible UI and content
  - `photo` → unchanged one-sentence alt-text (existing behaviour)
- **VEP-3: `VisualConfig` dataclass** in `config.py` — loaded from `[visual]` TOML section; injected into `Config`
- **VEP-4: Office embedded image extraction** — `_extract_docx_images()` and `_extract_pptx_images()` extract embedded images from DOCX and PPTX files via `python-docx` / `python-pptx` before the MarkItDown/Pandoc conversion pass; extracted images feed into the VEP pipeline; new optional extra `[office-images]`
- **VEP-5: pdfplumber tier image pass** — when the `pdfplumber` fallback is used and PyMuPDF is installed as a library, opportunistically extract PDF images via `image_extractor.py` to prevent silent image loss at the fallback tier

#### Workflow templates packaged inside the distribution
- Moved `services/Info.plist.template` and `services/document.wflow.template` into `src/drop2md/services/` so `pip install` includes them
- `install_quick_action` now loads templates via `importlib.resources.files("drop2md") / "services"` — works under pip, pipx, uvx, and `python -m drop2md.cli`
- `sys.executable` used directly for the Quick Action shell script path (replaced fragile `sys.argv[0]` + venv-bin-search logic)
- Quick Action log path changed from `/tmp/drop2mark.log` to `$HOME/Library/Logs/drop2md/drop2mark.log`; log directory created automatically

#### CLI
- `drop2md install-quick-action` — installs the **drop2mark** Finder Quick Action (`~/Library/Services/drop2mark.workflow`) for in-place document-to-markdown conversion via right-click in Finder
- `drop2md uninstall-quick-action` — removes the workflow bundle

#### Documentation
- `docs/ROADMAP.md` — versioned milestones (v0.3 → v0.4 → v1.0 → v2.0), competitive positioning, architecture decisions
- `docs/PRD.md` v2.0 — three personas, four-tier workflow table, full P0–P3 feature requirements, visual intelligence architecture diagram

### Fixed
- `_get_launchd_pid()` regex fix (was character-set stripping, not substring removal) — merged from v0.2.0

### Added (testing)
- 39 new unit tests in `tests/unit/test_vep.py` covering classifier, all five VEP handlers, `_apply_vep()`, `enhance()` entry point, `VisualConfig` TOML loading, office image extraction, and legacy PDF image pass
- Total: 246 unit tests, 77.95% coverage

## [0.2.0] — 2026-04-06

### Added
- `drop2md status` now shows a **Process Resources** table: PID, role (watcher/mcp-server/converter), status, CPU%, RSS, memory%, file descriptors, and uptime for all running drop2md processes
- `drop2md status --watch` (`-w`) for live-refreshing display (like `top`) using `rich.Live`
- `drop2md status --interval` (`-n`) to control refresh rate in seconds (default: 2.0)
- `psutil>=6.0.0` added to core dependencies for cross-platform process introspection
- `src/drop2md/utils/process_monitor.py` — isolated module with `ProcessInfo` dataclass and `sample_processes()` (two-poll CPU sampling, role inference from cmdline, graceful handling of vanished processes)
- `reasoning_effort` support in `OpenAICompatProvider` for o-series and reasoning models (`low`/`medium`/`high`)
- `reasoning_effort` field in `[openai]` config section
- ChatGPT (gpt-5.2) and Gemini example blocks in `config.toml.example`
- Watcher enqueues files already present at startup so they aren't skipped on first run
- 16 new unit tests; total coverage 76.84%

### Fixed
- Watcher registers `SIGTERM` handler for clean shutdown and auto-restarts the FSEvents observer if it dies unexpectedly
- PID parsing in `_get_launchd_pid()` now uses `re.search(r'"PID"\s*=\s*(\d+)', ...)` — the previous `.strip('"PID" = ')` was character-set stripping, not substring removal
- Residual `doc2md` → `drop2md` rename in `config.toml.example` and launchd plist template

## [0.1.0] — 2026-04-04

### Added
- Initial project scaffold with `src/drop2md` package layout
- `ConverterResult` dataclass and `BaseConverter` ABC
- Tiered PDF converter: Marker → Docling → PyMuPDF4LLM → pdfplumber fallback
- Office converter (DOCX/PPTX/XLSX) via MarkItDown + Pandoc fallback
- HTML converter via html2text + Pandoc fallback
- EPUB converter via Pandoc
- Image converter via pytesseract OCR
- Image extractor: saves embedded images to `output/images/`
- GFM postprocessor: YAML frontmatter, heading normalization
- TOML config with tomllib (stdlib)
- `watchdog` FSEventsObserver with 1-second debounce
- Typer CLI: `convert`, `watch`, `install-service`, `status`
- launchd plist template for macOS background service
- Optional Ollama integration for image captioning and table validation
- MCP server for Claude Desktop integration (`install-mcp`, `drop2md-mcp`)
- Multi-provider AI enhancement: Claude (Anthropic), OpenAI/ChatGPT, and HuggingFace Inference Router as alternatives to Ollama
- `enhance_providers.py` with `AIProvider` Protocol, `OllamaProvider`, `OpenAICompatProvider`, `ClaudeProvider`, and `make_provider()` factory
- `[openai]` and `[claude]` config sections with per-provider model and timeout settings
- `provider` and `api_key` fields in `[ollama]` config section
- `DROP2MD_ENHANCE_PROVIDER` and `DROP2MD_ENHANCE_API_KEY` environment variable overrides
- Optional `[claude]` (anthropic>=0.40.0) and `[openai]` (openai>=1.50.0) pip extras
- GitHub Actions CI (pytest + ruff, Python 3.11/3.12/3.13)
- 160 unit tests at 80%+ coverage
- Legacy `pdf_to_markdown.py` preserved as standalone script

### Changed
- Enhancement pipeline routes through `make_provider()` based on `ollama.provider` config field (default: `"ollama"`, backward compatible)

[Unreleased]: https://github.com/docdyhr/drop2md/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/docdyhr/drop2md/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/docdyhr/drop2md/compare/v1.0.0...v1.0.1
[0.2.0]: https://github.com/docdyhr/drop2md/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/docdyhr/drop2md/releases/tag/v0.1.0
