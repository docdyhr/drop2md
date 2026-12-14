---
paths:
  - "src/drop2md/converters/**"
  - "src/drop2md/dispatcher.py"
---

# Adding a converter

1. Subclass `BaseConverter` in `converters/<format>.py`: `convert(path, output_dir)`, and
   `is_available()` if it needs an optional package.
2. Register it in `dispatcher.py` `_MIME_MAP`; `_EXT_MAP` is the fallback.
3. Add tests in `tests/unit/` and `tests/integration/`.
