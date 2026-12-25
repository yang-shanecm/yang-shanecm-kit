# yang-shanecm-kit

Validate JSON files and print a normalized form.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m yang_shanecm_kit.cli --help
```

```python
from yang_shanecm_kit.core import YangShanecmTool

tool = YangShanecmTool()
print(tool)
```

## Layout

```
yang_shanecm_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 yang-shanecm
