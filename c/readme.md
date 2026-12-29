# magah

Need via trace for HTTP exchanges without pulling in a framework? magah does that one job in plain Python.

magah: compact http utility for via trace (python)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, redirects drop or keep the method depending on the status code.

## Usage

```sh
python -m magah input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/k
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
magah: request 1: warn - a 304 response carries no body, so validators matter
magah: request 2: warn - redirects drop or keep the method depending on the status co
magah: request 3: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
magah: request 4: warn - a CORS preflight is only sent for non-simple methods or head
magah: request 5: ok - Vary: Origin is needed when the allowed origin depends on th
magah: request 6: fix - header names are case-insensitive but some proxies still man
magah: request 7: fix - a 304 response carries no body, so validators matter
magah: request 8: fix - redirects drop or keep the method depending on the status co
magah: request 9: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
