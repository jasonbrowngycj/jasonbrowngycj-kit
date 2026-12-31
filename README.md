# jasonbrowngycj-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m jasonbrowngycj_kit.cli --help
```

```python
from jasonbrowngycj_kit.core import JasonbrowngycjTool

tool = JasonbrowngycjTool()
print(tool)
```

## Layout

```
jasonbrowngycj_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 jasonbrowngycj
