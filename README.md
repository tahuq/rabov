# rabov

rabov validates file paths for sep mixed and reports problems in a stable, sortable format.

Sep mixed checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sep mixed
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/rabov/releases) and [wiki](https://github.com/tahuq/rabov/wiki)

## The problem

What goes wrong in practice: Unicode file names may be stored in NFC or NFD depending on the OS; and separately, path length limits differ between systems and APIs.

## Setup

```sh
pip install git+https://github.com/tahuq/rabov
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m rabov sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |

## Checks

- Case-insensitive file systems make Readme.md and README.md collide.
- Symlinks can make two different paths point to one file.
- Windows accepts both slashes but some APIs only one.

## Common questions

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Windows accepts both slashes but some APIs only one. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[OK] rabov path=1 Unicode file names may be stored in NFC or NFD depending on 
[WARN] rabov path=2 path length limits differ between systems and APIs
[WARN] rabov path=3 case-insensitive file systems make Readme.md and README.md c
[WARN] rabov path=4 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
