# febes

Need secret watch for environment files without pulling in a framework? febes does that one job in plain TypeScript.

febes: compact env utility for secret watch (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx febes input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |

## Edge cases it handles

- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.
- Export prefixes are accepted by some loaders and not others.
- Variable expansion like ${VAR} is loader-specific.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific.

## Example report

```
febes: variable 1: warn - duplicate keys silently override earlier ones
febes: variable 2: fix - secrets end up in .env files that get committed
febes: variable 3: fix - multi-line values need quotes and are often mishandled
febes: variable 4: warn - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

febes only handles secret watch for environment files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
