# ceteh

A tiny Python checker: script subtag for locale identifiers, readable in one sitting.

Script subtag checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/ceteh/releases)
- [Wiki](https://github.com/tahuq/ceteh/wiki)

## The problem

Edge cases drive this project. Example one: plural rules vary: some languages have six plural forms. Example two: sorting order depends on locale, not on code point order.

## Setup

```sh
pip install git+https://github.com/tahuq/ceteh
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m ceteh sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Number formatting swaps comma and period between locales.
- Script subtags like zh-Hant matter more than region for Chinese.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads locales incrementally, so memory use stays low.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Plural rules vary: some languages have six plural forms. Sorting order depends on locale, not on code point order. Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[WARN] ceteh locale=1 plural rules vary: some languages have six plural forms
[WARN] ceteh locale=2 sorting order depends on locale, not on code point order
[WARN] ceteh locale=3 number formatting swaps comma and period between locales
[FIXABLE] ceteh locale=4 script subtags like zh-Hant matter more than region for Chin
[FIXABLE] ceteh locale=5 fallback chains decide what a user sees when a translation i
[FIXABLE] ceteh locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- No release yet.
