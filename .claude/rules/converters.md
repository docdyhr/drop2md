---
paths:
  - "src/drop2md/converters/**"
  - "src/drop2md/dispatcher.py"
---

# Adding a converter

1. Subclass `BaseConverter` (`converters/__init__.py`) in `src/drop2md/converters/<format>.py`:
   implement `convert(path, output_dir) -> ConverterResult`, and override the `is_available()`
   classmethod when the converter needs an optional dependency.
2. Register it in `dispatcher.py`: `_MIME_MAP` by MIME type and `_EXT_MAP` by extension (the
   fallback when MIME detection fails).
3. Add tests under `tests/unit/` and `tests/integration/`.
