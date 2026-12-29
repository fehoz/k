# lokif

lokif grew out of a script I kept copying between projects to handle spf sort in network identifiers.

lokif: compact net utility for spf sort (python)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Usage

```sh
python -m lokif input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/k
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
lokif: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
lokif: record 2: warn - private and reserved ranges change slowly but do change (RFC
lokif: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
lokif: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
lokif: record 5: warn - CIDR blocks with host bits set are accepted by some tools an
lokif: record 6: fix - IPv6 addresses have several valid textual forms for the same
lokif: record 7: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
