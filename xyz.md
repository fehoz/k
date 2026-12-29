# temom

temom checks SQL statements for page audit problems and prints a short, stable report you can diff in CI.

temom: compact sql utility for page audit (python)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, comments can hide parts of a statement from naive splitters.

## Install

```sh
pip install git+https://github.com/fehoz/k
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m temom input.sql
```

Or from code:

```python
from main import run

status = run(["--report", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N statements |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.
- NULL comparisons need IS NULL, not =.

## FAQ

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Keywords are case-insensitive but identifiers may not be. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others. NULL comparisons need IS NULL, not =. String literals may contain semicolons.

## Example report

```
temom: statement 1: ok - keywords are case-insensitive but identifiers may not be
temom: statement 2: ok - comments can hide parts of a statement from naive splitters
temom: statement 3: ok - identifier quoting differs between dialects (double quotes, 
temom: statement 4: ok - a trailing semicolon is optional in some clients and require
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

temom only handles page audit for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
