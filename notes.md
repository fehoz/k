# cajad

Need export guard for environment files without pulling in a framework? cajad does that one job in plain TypeScript.

cajad: compact env utility for export guard (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: variable expansion like ${VAR} is loader-specific, and duplicate keys silently override earlier ones.

## Usage

```sh
npx cajad input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled.

## Example report

```
cajad: variable 1: fix - variable expansion like ${VAR} is loader-specific
cajad: variable 2: warn - duplicate keys silently override earlier ones
cajad: variable 3: ok - .env files have no single standard for quoting or escaping
cajad: variable 4: ok - export prefixes are accepted by some loaders and not others
cajad: variable 5: warn - secrets end up in .env files that get committed
cajad: variable 6: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

cajad only handles export guard for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
