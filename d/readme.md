# qames

qames grew out of a script I kept copying between projects to handle path trace in JSON documents.

qames: compact json utility for path trace (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

The tool exists because duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. A related trap is that deeply nested arrays can exhaust a recursive parser's stack.

## Usage

```sh
npx qames input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Deeply nested arrays can exhaust a recursive parser's stack. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. NaN and Infinity are not valid JSON even though JavaScript can print them. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
qames: document 1: fix - duplicate object keys are legal per RFC 8259 but most parser
qames: document 2: fix - deeply nested arrays can exhaust a recursive parser's stack
qames: document 3: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
qames: document 4: fix - NaN and Infinity are not valid JSON even though JavaScript c
qames: document 5: fix - key order is not significant, so canonical output needs an e
qames: document 6: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

qames only handles path trace for JSON documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
