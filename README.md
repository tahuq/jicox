# jicox

jicox exists because tax round on monetary amounts kept going wrong in our scripts.

Tax round checks for monetary amounts (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/jicox/releases)
- [Wiki](https://github.com/tahuq/jicox/wiki)

## Quick start

```sh
python -m jicox sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/tahuq/jicox
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- A symbol like $ is shared by many currencies.
- Splitting an amount three ways must place the leftover cent somewhere.
- Floating-point arithmetic cannot represent most decimal cents exactly.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere. Floating-point arithmetic cannot represent most decimal cents exactly. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] jicox amount=1 rounding rules (half-even vs half-up) change totals
[WARN] jicox amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] jicox amount=3 a symbol like $ is shared by many currencies
[FIXABLE] jicox amount=4 splitting an amount three ways must place the leftover cent 
[OK] jicox amount=5 floating-point arithmetic cannot represent most decimal cent
[OK] jicox amount=6 ISO 4217 codes change when currencies are redenominated
[OK] jicox amount=7 rounding rules (half-even vs half-up) change totals
[WARN] jicox amount=8 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- No release yet.
