# chen-yanguxh-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m chen_yanguxh_kit.cli --help
```

```python
from chen_yanguxh_kit.core import ChenYanguxhTool

tool = ChenYanguxhTool()
print(tool)
```

## Layout

```
chen_yanguxh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 chen-yanguxh
