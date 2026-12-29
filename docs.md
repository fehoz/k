# gaxew

gaxew grew out of a script I kept copying between projects to handle ipv6 sort in network identifiers.

gaxew: compact net utility for ipv6 sort (python)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/k
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gaxew input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
gaxew: record 1: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
gaxew: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
gaxew: record 3: ok - 4-byte ASNs can be written as plain integers or in asdot not
gaxew: record 4: fix - private and reserved ranges change slowly but do change (RFC
gaxew: record 5: ok - leading zeros in dotted IPv4 are octal to some libraries
gaxew: record 6: warn - IPv6 addresses have several valid textual forms for the same
gaxew: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
gaxew: record 8: warn - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
