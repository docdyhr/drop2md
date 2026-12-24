# Testing Guide

Complete reference for testing drop2md — automated test suite, manual CLI verification,
MCP server interactive testing, watcher end-to-end, and AI provider validation.

---

## 1. Automated Test Suite

### Run everything

```bash
source .venv/bin/activate
pytest
```

### Targeted runs

```bash
# Fast unit tests only (no slow fixtures, ~8s)
pytest -m unit

# Skip slow tests
pytest -m "not slow"

# Single file or pattern
pytest tests/unit/test_mcp_server.py
pytest -k "test_convert"

# With verbose output
pytest -v

# See coverage gaps for a specific module
pytest --cov=drop2md.mcp_server --cov-report=term-missing -m unit
```

### Coverage threshold

`pytest.ini` enforces `--cov-fail-under=75`. The suite currently runs at ~79%.
Coverage XML is written to `coverage.xml` after every run.

---

## 2. CLI Manual Testing

### Basic conversion

```bash
# HTML
drop2md convert tests/fixtures/sample.pdf
drop2md convert tests/fixtures/sample.docx

# Specify output directory
drop2md convert tests/fixtures/sample.pdf --output /tmp/test-out/

# Suppress frontmatter
drop2md convert tests/fixtures/sample.pdf --no-frontmatter

# Multiple files
drop2md convert tests/fixtures/sample.pdf tests/fixtures/sample.docx --output /tmp/test-out/

# Use a specific config
drop2md convert tests/fixtures/sample.pdf --config config.toml
```

### Version and help

```bash
drop2md --version
drop2md --help
drop2md convert --help
drop2md watch --help
```

### Expected output

A successful conversion prints the output path and the converter tier used:

```
Converting sample.pdf ... → /path/to/output/sample.md  [marker]
```

Common converter values: `marker`, `docling`, `pymupdf4llm`, `pdfplumber`,
`markitdown`, `pandoc`, `pytesseract`.

The `.md` file contains YAML frontmatter followed by GFM content:

```yaml
---
source: "sample.pdf"
converted: "2026-04-04T14:23:01"
converter: "marker"
pages: 3
---

# Annual Technical Report
...
```

---

## 3. Watcher Testing

### Foreground (terminal)

```bash
# Start the watcher — shows file events in real time
drop2md watch --config config.toml

# The watcher automatically processes files already present at startup.
# Drop additional files at any time:
cp tests/fixtures/sample.pdf ~/Documents/drop-to-md/

# You should see within ~2 seconds:
# [INFO] Converting: sample.pdf
# [INFO] Output: /Users/thomas/Documents/markdown-output/sample.md
```

### Disable AI enhancement for faster watcher tests

```bash
DROP2MD_OLLAMA_ENABLED=false drop2md watch --config config.toml
```

### Check service health

```bash
# Snapshot: service state, config, recent conversions, Ollama, process resources
drop2md status --config config.toml

# Live monitor — refreshes every 2 seconds (Ctrl-C to quit)
drop2md status --watch
drop2md status --watch --interval 1
```

Expected snapshot output:
```
Service:  running  (PID 16243)
Config:   /Users/thomas/Programming/drop2md/config.toml
Watch:    /Users/thomas/Documents/drop-to-md
Output:   /Users/thomas/Documents/markdown-output
Log:      /Users/thomas/Library/Logs/drop2md/drop2md.log

Recent conversions:
  Masters_of_Perception.md                      2026-04-05 13:41
  Chinese_Soaring_Crane_Qigong.md               2026-04-05 13:31

Ollama:   running  (qwen3-vl:8b ✓)

Process Resources
  PID    Role         Status     CPU%    RSS      Mem%   FDs   Uptime
  9552   watcher      running    2.1%    535 MB   1.5%   23    2h 14m
  6857   mcp-server   running    0.0%    48 MB    0.1%   18    1h 09m

  2 drop2md processes
```

### Low-level service inspection

```bash
# Raw launchctl state
launchctl print gui/$(id -u)/com.thomasdyhr.drop2md

# Tail the service log live
tail -f ~/Library/Logs/drop2md/drop2md.log

# Restart the service (e.g. after a config change)
launchctl kickstart -k gui/$(id -u)/com.thomasdyhr.drop2md
```

---

## 4. Quick Action Testing

### Install and validate

```bash
# Install
drop2md install-quick-action
# Expected:
#   Quick Action installed.
#   Location: ~/Library/Services/drop2mark.workflow
#   Python:   /path/to/.venv/bin/python3.x

# Verify plist validity
plutil -lint ~/Library/Services/drop2mark.workflow/Contents/Info.plist
plutil -lint ~/Library/Services/drop2mark.workflow/Contents/document.wflow
# Both should print: OK

# Verify placeholder substitution
grep -c "__PYTHON_PATH__" ~/Library/Services/drop2mark.workflow/Contents/document.wflow
# 0

# Uninstall
drop2md uninstall-quick-action
# Quick Action removed.
```

### Finder smoke-test

1. Install with `drop2md install-quick-action`
2. If needed, enable in **System Settings → Privacy & Security → Extensions → Finder**
3. Right-click a supported file (PDF, DOCX, etc.) in Finder
4. Choose **Quick Actions → drop2mark**
5. A macOS notification should appear: "Converted 1 file(s) to Markdown"
6. A `.md` file appears next to the original

### Unit tests

```bash
pytest -k "quick_action" -v
```

---

## 5. MCP Server Testing

The MCP server exposes four tools and two resources to Claude Desktop.
There are three ways to test it.

### 4a. MCP Inspector (interactive web UI)

The MCP SDK ships an interactive inspector that lets you call tools
from a browser without opening Claude Desktop.

```bash
source .venv/bin/activate

# Start the inspector — opens http://localhost:5173 in your browser
mcp dev python -m drop2md.mcp_server
```

In the browser UI:

1. Select a tool from the sidebar (`convert_document`, `list_converted`, etc.)
2. Fill in the parameters
3. Click **Run** — the response appears on the right

**Quick test sequence in the inspector:**

| Tool | Parameters | Expected result |
|---|---|---|
| `convert_document` | `path=/tmp/test.html` | Error: file not found |
| `watch_status` | *(none)* | Config summary with watch/output dirs |
| `list_converted` | `limit=5` | Table of recent `.md` files (or empty message) |
| `convert_document` | `path=<absolute path to tests/fixtures/sample.pdf>` | Markdown text |
| `get_output_file` | `filename=sample.md` | Contents of the converted file |

### 4b. Automated pytest

The unit tests call the tool functions directly (no Claude Desktop needed):

```bash
pytest tests/unit/test_mcp_server.py -v
```

Expected output (11 tests):

```
tests/unit/test_mcp_server.py::test_convert_document_missing_file PASSED
tests/unit/test_mcp_server.py::test_convert_document_html PASSED
tests/unit/test_mcp_server.py::test_convert_document_with_frontmatter PASSED
tests/unit/test_mcp_server.py::test_convert_document_writes_output_file PASSED
tests/unit/test_mcp_server.py::test_list_converted_empty_dir PASSED
tests/unit/test_mcp_server.py::test_list_converted_shows_files PASSED
tests/unit/test_mcp_server.py::test_get_output_file_returns_content PASSED
tests/unit/test_mcp_server.py::test_get_output_file_missing PASSED
tests/unit/test_mcp_server.py::test_watch_status_returns_config PASSED
tests/unit/test_mcp_server.py::test_output_resource_returns_content PASSED
tests/unit/test_mcp_server.py::test_output_resource_missing PASSED
```

### 4c. Direct JSON-RPC over stdio

The server speaks JSON-RPC 2.0 over stdin/stdout. You can pipe messages directly:

```bash
# List all available tools
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
  | python -m drop2md.mcp_server 2>/dev/null

# Call convert_document
echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"convert_document","arguments":{"path":"/tmp/nonexistent.pdf"}}}' \
  | python -m drop2md.mcp_server 2>/dev/null

# Call watch_status
echo '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"watch_status","arguments":{}}}' \
  | python -m drop2md.mcp_server 2>/dev/null
```

### 4d. Smoke-test the entry point

Before registering in Claude Desktop, verify the server starts cleanly:

```bash
# Should start silently (waiting for input on stdin — Ctrl-C to exit)
drop2md-mcp

# Or via the module
python -m drop2md.mcp_server
```

Any import error or config problem will appear immediately.

### 4e. End-to-end in Claude Desktop

The server is already registered. After restarting Claude Desktop,
ask Claude any of these prompts to exercise each tool:

```
Convert /Users/thomas/Downloads/report.pdf to markdown

List all recently converted files

Show me the contents of report.md

What is drop2md currently watching?
```

Claude Desktop logs: `~/Library/Logs/Claude/`
MCP calls are logged to: `~/Library/Logs/drop2md/drop2md.log` (if `[logging] file` is set)

---

## 5. AI Enhancement Testing

### Provider comparison

| Provider | Privacy | Speed | Cost | Setup |
|---|---|---|---|---|
| Ollama (llava-llama3:8b) | Local | ~5s/img | Free | `ollama pull llava-llama3:8b` |
| OpenAI (gpt-4o-mini) | Cloud | ~3s/img | ~$0.0001/img | `OPENAI_API_KEY` |
| Gemini (gemini-2.5-flash) | Cloud | ~5s/img | Free tier | `GEMINI_API_KEY` |

**Important:** The default Ollama model `llava-llama3:8b` is a vision model.
Do not use text-only models (qwen3.5, llama3) — VEP will fail silently on images.

### Ollama (local, privacy-first)

```bash
# Pull a vision model
ollama pull llava-llama3:8b

# Verify it is available
curl -s http://localhost:11434/api/tags | python -m json.tool | grep name

# Convert with VEP enabled (config.toml must have visual.enabled = true)
DROP2MD_OLLAMA_ENABLED=true \
  drop2md convert tests/fixtures/sample.pdf --config config.toml
```

### OpenAI

```bash
pip install -e ".[openai]"

DROP2MD_ENHANCE_PROVIDER=openai \
DROP2MD_OLLAMA_ENABLED=true \
OPENAI_API_KEY=sk-... \
  drop2md convert tests/fixtures/sample.pdf
```

### Gemini

```bash
DROP2MD_ENHANCE_PROVIDER=gemini \
DROP2MD_OLLAMA_ENABLED=true \
GEMINI_API_KEY=AIza... \
  drop2md convert tests/fixtures/sample.pdf
```

Set `[openai] model = "gemini-2.5-flash"` and
`base_url = "https://generativelanguage.googleapis.com/v1beta/openai/"` in config.toml.

### HuggingFace Inference Router

First set `[openai] model` to a model the router serves, and `[openai] base_url = "https://router.huggingface.co/v1"` (the Hugging Face router's OpenAI-compatible endpoint). The default `base_url` is OpenAI's API.

```bash
DROP2MD_ENHANCE_PROVIDER=hf \
DROP2MD_OLLAMA_ENABLED=true \
HF_TOKEN=hf_... \
  drop2md convert tests/fixtures/sample.pdf
```

### Unit tests for enhancement providers (all mocked)

```bash
pytest tests/unit/test_enhance_providers.py -v
pytest tests/unit/test_vep.py -v          # VEP classifier + handler tests
```

### VEP integration smoke tests (require real fixtures + live provider)

```bash
# All providers, all fixtures
pytest tests/integration/test_vep_smoke.py -v -m vep

# Per-provider
pytest tests/integration/test_vep_smoke.py -v -m "vep and ollama"
pytest tests/integration/test_vep_smoke.py -v -m "vep and openai"
pytest tests/integration/test_vep_smoke.py -v -m "vep and gemini"

# Fast classifier-only tests (one image per provider, ~30s each)
pytest tests/integration/test_vep_smoke.py -k "classifier"

# Extend timeout for Ollama (local model is slow)
pytest tests/integration/test_vep_smoke.py -m "vep and ollama" --timeout=600
```

Smoke tests auto-skip if fixture files or API keys are absent — they never
block CI.

### API key resolution order

For each provider, keys are resolved in this order:
1. `DROP2MD_ENHANCE_API_KEY` environment variable, when set to a non-empty value (it overrides the config field; an empty value is ignored)
2. `api_key` field in `[ollama]` section of `config.toml`
3. Provider native env var: `OPENAI_API_KEY`, then `GEMINI_API_KEY` (`openai`); `GEMINI_API_KEY` (`gemini`); `HF_TOKEN` (`hf`)

---

## 6. Converter-Specific Testing

### PDF tiers

```bash
# Force the legacy pdfplumber tier (fastest, always available)
python -c "
from drop2md.converters.legacy_pdf import LegacyPdfConverter
from pathlib import Path
r = LegacyPdfConverter().convert(Path('tests/fixtures/sample.pdf'), Path('/tmp'))
print(r.markdown[:500])
"

# Test whichever tier is active via the full dispatch
python -c "
from drop2md.dispatcher import dispatch
r = dispatch(Path('tests/fixtures/sample.pdf').resolve(), Path('/tmp'))
print(f'Converter: {r.converter_used}')
print(r.markdown[:500])
"
```

### Office (DOCX)

```bash
drop2md convert tests/fixtures/sample.docx --output /tmp/test-out/ --no-frontmatter
cat /tmp/test-out/sample.md
```

### Image OCR

```bash
# Requires: pip install drop2md[ocr]
drop2md convert tests/fixtures/sample.png --output /tmp/test-out/
cat /tmp/test-out/sample.md
# Should include OCR text: "drop2md Image OCR Test"
```

---

## 7. Regression Checklist

Run this checklist before tagging a release:

```bash
# 1. Full test suite with coverage
pytest

# 2. Lint
ruff check src/ tests/

# 3. Type check (the command CI runs)
mypy --package drop2md --ignore-missing-imports

# 4. Security audit
bandit -c pyproject.toml --severity-level medium -r src/
pip-audit --ignore-vuln CVE-2026-137940

# 5. CLI smoke test
drop2md --version
drop2md convert tests/fixtures/sample.pdf --output /tmp/smoke-test/
cat /tmp/smoke-test/sample.md | head -20

# 6. MCP server starts cleanly
timeout 3 python -m drop2md.mcp_server; echo "Exit: $?"

# 7. MCP tools pass
pytest tests/unit/test_mcp_server.py -v

# 8. VEP unit tests
pytest tests/unit/test_vep.py -v
```
