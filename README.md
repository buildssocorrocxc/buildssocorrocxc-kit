# buildssocorrocxc-kit

Sort a folder of files into per-type subfolders.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m buildssocorrocxc_kit.cli --help
```

```python
from buildssocorrocxc_kit.core import BuildssocorrocxcTool

tool = BuildssocorrocxcTool()
print(tool)
```

## Layout

```
buildssocorrocxc_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 buildssocorrocxc
