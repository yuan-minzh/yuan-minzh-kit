# yuan-minzh-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m yuan_minzh_kit.cli --help
```

```python
from yuan_minzh_kit.core import YuanMinzhTool

tool = YuanMinzhTool()
print(tool)
```

## Layout

```
yuan_minzh_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 yuan-minzh
