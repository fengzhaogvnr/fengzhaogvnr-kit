# fengzhaogvnr-kit

Summarize numeric CSV columns (n / min / max / mean).

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m fengzhaogvnr_kit.cli --help
```

```python
from fengzhaogvnr_kit.core import FengzhaogvnrTool

tool = FengzhaogvnrTool()
print(tool)
```

## Layout

```
fengzhaogvnr_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 fengzhaogvnr
