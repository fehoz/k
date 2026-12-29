# horum

horum grew out of a script I kept copying between projects to handle pbkdf map in checksums and digests.

horum: compact hash utility for pbkdf map (typescript)


## Links

- [Releases](https://github.com/fehoz/k/releases) and [wiki](https://github.com/fehoz/k/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/k
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx horum input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
horum: digest 1: ok - the same file hashed in text mode on Windows can differ
horum: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
horum: digest 3: warn - hex digests may be upper or lower case for the same value
horum: digest 4: warn - base64 and base64url encodings differ in two characters and 
horum: digest 5: warn - truncated digests are common in UIs but weaker
horum: digest 6: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
