---
paths:
  - "src/drop2md/converters/**"
  - "src/drop2md/dispatcher.py"
---

# Adding a converter

1. Subclass `BaseConverter` in `converters/<format>.py`; implement `convert(path, output_dir)`.
2. Register it in `dispatcher.py`: `_MIME_MAP`, plus `_EXT_MAP` for undetected or unmapped MIME types.
3. Add tests in `tests/unit/` and `tests/integration/`.
