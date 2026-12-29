# zobon

zobon checks text strings for grapheme watch problems and prints a short, stable report you can diff in CI.

zobon: compact text utility for grapheme watch (python)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Usage

```sh
python -m zobon input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/k
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
zobon: string 1: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zobon: string 2: fix - case folding is not the same as lowercasing for some scripts
zobon: string 3: warn - the longest common subsequence is quadratic in time without 
zobon: string 4: ok - grapheme clusters, not code points, are what users see as ch
zobon: string 5: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
