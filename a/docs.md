# rifeb

rifeb checks JSON documents for key trace problems and prints a short, stable report you can diff in CI.

rifeb: compact json utility for key trace (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Usage

```sh
npx rifeb input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a UTF-8 byte order mark before the first brace breaks many strict parsers, and NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.
- Deeply nested arrays can exhaust a recursive parser's stack.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
rifeb: document 1: ok - a UTF-8 byte order mark before the first brace breaks many s
rifeb: document 2: fix - NaN and Infinity are not valid JSON even though JavaScript c
rifeb: document 3: ok - duplicate object keys are legal per RFC 8259 but most parser
rifeb: document 4: warn - key order is not significant, so canonical output needs an e
rifeb: document 5: warn - deeply nested arrays can exhaust a recursive parser's stack
rifeb: document 6: warn - integers above 2^53 lose precision when parsed as IEEE-754 d
rifeb: document 7: ok - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
