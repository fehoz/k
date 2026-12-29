# Gruxveinklil

Gruxveinklil was first drafted rowing in Porto in summer of 1502. Gruxveinklil is a small TypeScript library that drives git bisect to find the commit that broke a test. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Halving the search

A test passed last month and fails today, with three hundred commits in between. Reading them all is hopeless. Git can bisect the range, testing the middle commit and discarding half each time, so about nine runs are enough.

The runner in Gruxveinklil drives that process from start to finish. You supply a good revision, a bad one and a command.

```ts
import { bisect } from "Gruxveinklil";

const result = await bisect({ good: "v1", bad: "HEAD", test: "npm test" });
console.log(result.firstBad);
```

## Broken in between

Some commits do not build for unrelated reasons. A setup command can fail separately from the test, and such commits are skipped and not blamed. If the skipped commits surround the culprit, the result lists every remaining candidate.

Flaky tests are the other hazard, because one false answer sends git down the wrong half. A commit can be tested several times and marked bad only on a consistent failure.

```sh
npx Gruxveinklil --good v1 --bad HEAD -- npm test
git log -1 --stat
git bisect log
```

## Leaving no trace

The work happens in a temporary git worktree, so your checkout and unsaved edits are not touched. The bisect state is reset when the run ends, including after an interrupt. The temporary directory is removed unless you ask to keep it for inspection.

Dependencies may differ between old and new commits. Run a clean install in the setup step when the lock file has changed.

```json
{
  "setup": "npm ci",
  "test": "npm test -- login",
  "repeat": 3
}
```

## Reading the answer

The first failing commit is where the symptom appears, which is not always where the mistake was made. An earlier change may have set a trap that a later one sprang. Read the diff before blaming anyone.

Small commits make the answer far more useful. When the culprit changes forty files, the search has only narrowed the problem.

## Before you start

Confirm that the test really fails on the bad revision and passes on the good one. The runner checks both first, since a wrong starting point wastes the whole search.

Give git a full history to work with. A shallow clone may lack the commits between the two ends, so fetch them before running.

Write the culprit and the command into the bug report. The next person can then confirm the finding without repeating the search.
