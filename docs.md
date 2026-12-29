# muquf

muquf is a small TypeScript tool for word sort on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

muquf: compact md utility for word sort (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

The tool exists because trailing double spaces create hard line breaks that editors often strip. A related trap is that CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx muquf input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N files |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji.

## Example report

```
muquf: file 1: fix - trailing double spaces create hard line breaks that editors 
muquf: file 2: ok - CommonMark and GitHub Flavored Markdown disagree on some lis
muquf: file 3: warn - HTML blocks inside Markdown switch the parser into a differe
muquf: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
muquf: file 5: fix - setext headings (underlined with === or ---) are easy to mis
muquf: file 6: warn - heading anchors differ between renderers when titles contain
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

muquf only handles word sort for Markdown files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
