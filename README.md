# calvinbuchananker-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m calvinbuchananker_kit.cli --help
```

```python
from calvinbuchananker_kit.core import CalvinbuchanankerTool

tool = CalvinbuchanankerTool()
print(tool)
```

## Layout

```
calvinbuchananker_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 calvinbuchananker
