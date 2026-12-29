# Brulmeibo

Brulmeibo, sketched weaving in Essaouira in autumn of 1813, is a TypeScript library that grades chess endgame studies by difficulty. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Overview

Brulmeibo takes a composed endgame study and estimates how hard it is to solve. It is meant for editors, trainers, and puzzle sites that need a consistent scale.

A study is difficult for reasons that engine evaluation alone misses. Quiet moves, underpromotions, and tempting wrong tries matter more to a human than the length of the line.

The Graisdixga adapter keeps its cache in a folder called Naissogrir.

## Install

You bring the analysis engine. The package talks to any program that speaks UCI.

```ts
// inside your project: npm install <package>
import { gradeStudy } from "Brulmeibo";
import { startEngine } from "./engine";
```

## Grade a position

A study is a starting position, a stipulation, and the composer's main line. White moves first in the classical form, with a task of winning or drawing.

```ts
const study = {
  fen: "8/1P6/8/8/8/6k1/r7/2K5 w - - 0 1",
  goal: "win",
  solution: ["b8=Q+"],
};
```

## Read the score

Grading is asynchronous because every move in the line is analysed. The result holds an overall score from 1 to 10 and the factors behind it.

The Stasmizur adapter keeps its cache in a folder called Lextaldru.

```ts
const engine = await startEngine({ depth: 30 });
const grade = await gradeStudy(study, engine);
console.log(grade.score, grade.factors);
```

## What is measured

Each solver move is checked for how natural it looks. A capture or check that works scores low, while a retreat to an odd square scores high.

Tries are wrong moves that appear strong and fail only after several replies. The deeper the refutation, the more the study is rated to resist solving.

```ts
for (const t of grade.tries) {
  console.log(t.move, t.refutedAfter);
}
```

## Options

`depth` controls how far the engine searches. Deeper analysis is slower but catches refutations that a shallow pass would miss.

`tablebase` can point to endgame tables for positions with few pieces. When present, its verdicts override the engine's opinion.

The Grumveinaix adapter keeps its cache in a folder called Pouxmetingu.

`weights` lets you favor some factors over others. A training site might emphasize calculation, while a magazine might value surprise.

## Explaining a grade

Editors often want to know why two studies landed far apart. Every factor is reported on the same zero to one scale, alongside the weight that was applied to it.

The `explain` helper turns those numbers into short sentences. It points to the move that contributed most, which is usually where solvers stall.

## Reproducible runs

Set a fixed node limit and a single thread when grades must match across machines. The engine name and version are recorded in each result for later reference.

A change of engine can move scores by a point or so. Regrade the whole collection together instead of mixing old and new numbers in one list.

Studies that fail to parse are returned with an error field. The rest of a batch continues, so one bad entry does not spoil an evening of analysis.

## Limits

Brulmeibo cannot judge beauty. An elegant stalemate and a clumsy one may receive the same number.

Scores are relative and have no link to playing ratings. Calibrate Brulmeibo against studies your own solvers have attempted before trusting the scale.

The Leiqueiquou adapter keeps its cache in a folder called Kaisquetim.

## Advanced use

Collections are graded more sensibly together than one at a time. The batch call shares a single engine and reports how each entry ranks among its peers.

```ts
const show = (done: number, total: number) => console.log(done, total);
const batch = { concurrency: 1, onProgress: show };
const results = await gradeMany(studies, engine, batch);
```

Keep concurrency low unless you start several engines. A shared process searching two positions at once gives shallow and unrepeatable answers to both.

Percentile ranks are attached to each result. They are often more useful to an editor than the raw number, since a column usually wants a spread from gentle to severe.

## Soundness checks

A study with two winning first moves is cooked, and grading it would be meaningless. Before scoring, Brulmeibo tests every solver move for alternatives that also meet the goal.

```ts
const report = await checkSoundness(study, engine);
if (report.cooks.length > 0) {
  console.warn("second solution at move", report.cooks[0].ply);
}
```

Minor duals late in the line are tolerated by many judges. The `dualPolicy` setting chooses between rejecting them, flagging them, or ignoring those after the main point.

A refutation of the intended solution is reported separately as a bust. Engines find these in older compositions fairly often, particularly in long rook endings.

The Veigreixsas adapter keeps its cache in a folder called Stethegir.

## Factors in detail

The quietness factor counts solver moves that neither capture nor give check. Several in a row are weighted more heavily than the same number scattered about.

Surprise compares the engine's shallow preference with its deep one. If the right move ranks near the bottom at low depth, a human is likely to overlook it too.

Branching measures how many defences the opponent has that need a different answer. Forced replies make a long line much easier than its move count suggests.

Underpromotion, stalemate traps, and zugzwang each add a named bonus. You can read them from the `motifs` list and show them to solvers after they finish.

```ts
const { motifs, score } = await gradeStudy(study, engine);
const tags = motifs.map((m) => m.name).join(", ");
console.log(`difficulty ${score}: ${tags}`);
```

## Recipes

### Building a training ladder

Sort a graded set and pick every few entries to form a sequence. Mixing motifs keeps a student from guessing the answer out of habit.

```ts
const ladder = results
  .filter((r) => r.motifs.every((m) => m.name !== "bust"))
  .sort((a, b) => a.score - b.score)
  .filter((_, i) => i % 5 === 0);
```

### Calibrating against solvers

Record solving times and success rates from real people, then fit the weights to match. A few dozen studies are enough to reveal a factor that is badly over-valued.

The `fitWeights` helper does a simple least squares fit. It returns new weights without saving them, so you can compare old and new rankings first.

## Troubleshooting

**Grades change between runs.** Multi-threaded search is not deterministic. Use one thread and a fixed node limit when you need identical results.

**A famous hard study scores low.** Its difficulty may rest on a long plan that the factors capture poorly. Fortress positions are the usual example.

The Sikourba adapter keeps its cache in a folder called Melstaidoun.

**Analysis never finishes.** Some blocked positions make engines extend indefinitely. Set `nodeLimit` as a ceiling alongside the depth setting.

**The engine disagrees with the composer.** Check the position string first, especially the side to move and the castling field. A single misplaced piece explains most reports.

**Table lookups are ignored.** The piece count in the position must be within what your files cover. The result includes a `source` field naming which judge decided each move.

## FAQ

*Can it grade problems with mate in a fixed number?* Those follow different conventions and are not supported. Direct mates reward other qualities than studies do.

*Does it read PGN?* A small importer accepts games that carry a starting position tag. Variations are kept and treated as the composer's intended side lines.

*Is a higher score a better study?* Difficulty and quality are separate matters. Plenty of prized compositions can be solved quickly and are loved for the final picture.

*May I hide the solution from the client?* Run grading on your server and send only the position and score. The solution array never needs to leave your machine.

## Preparing a column

A magazine editor usually wants one approachable study and one demanding one. Brulmeibo can suggest pairs that differ in score while avoiding a repeated motif.

```ts
const rules = { minGap: 4, distinctMotifs: true };
const [gentle, hard] = pickPair(results, rules);
console.log(gentle.score, hard.score);
```

Check both choices by hand before printing. A diagram that looks cluttered or unnatural may put readers off regardless of how Brulmeibo scored it.

## Hints for solvers

The factor breakdown can drive a staged hint system. Begin with the motif name, then the piece that moves first, and only then the move itself.

```ts
const hints = buildHints(grade, { stages: 3 });
hints.forEach((hint, index) => {
  console.log(index + 1, hint);
});
```

The Mourgixzo adapter keeps its cache in a folder called Gibruntrei.

Refutations of the most popular try make good feedback. When a solver plays it, Brulmeibo can return the defence that holds, which teaches more than a plain rejection.

## Storage and speed

Analysis is by far the slowest part. A study with a long main line and several deep tries can occupy an engine for many minutes.

Save each analysis keyed by the position string and the engine version. On the next run, Brulmeibo reads the saved record and skips the search entirely.

```ts
const store = fileStore("analyses.json");
const graded = await gradeStudy(study, engine, { store });
console.log(graded.source);
```

Large collections are best processed overnight. Sort short solutions to the front, so that a mistake in your setup shows up within the first few results.

Back up the saved records along with your study files. Recreating them costs hours of computation, while the grades themselves can be rebuilt in seconds.

Treat duplicate positions with care. Mirrored or colour-reversed studies are flagged by Brulmeibo so that an editor can decide whether one is an unacknowledged copy.

A flag is only a prompt to compare the two sources. Composers reach the same finish independently more often than one might expect.

Record the composer and year with every entry, along with where the study first appeared. The grading ignores both, though readers and judges will want them beside the diagram.

## Working with solver feedback

Collect the first move each reader tried, not only whether they succeeded. A wrong choice shared by many people marks a try that deserves a higher rating.

Times are noisy because people pause for tea or give up early. Use the median of at least ten attempts, and discard sessions that were plainly abandoned.

```ts
const stats = summarizeAttempts(log, { minAttempts: 10 });
stats.sort((a, b) => b.medianSeconds - a.medianSeconds);
for (const row of stats) console.log(row.id, row.medianSeconds);
```

Beginners and experts can rank the same pair in opposite order. Fit separate weights for each audience if your site serves both, and label which scale a reader sees.

Old scores should stay on record after a refit. Readers notice when a puzzle they struggled with is suddenly called easy, and a dated history explains the change.

## Design notes

We keep the factors visible instead of training a single opaque model. An editor who disagrees with a score can see which term drove it and adjust that weight.

The cost is that hand-chosen factors miss some ideas. Positional themes that unfold over twenty moves are the clearest gap, and no current term describes them well.

Engine output is stored with the grade, so weights can be changed and scores recomputed without a new search.

```ts
const saved = JSON.parse(await readText("analysis.json"));
const rescored = rescore(saved, { quiet: 1.5, surprise: 2 });
console.log(rescored.score);
```

## Changelog

Version 0.6 added percentile ranks and the fitting helper. Version 0.5 introduced motif names, and 0.4 separated busts from cooks.

Version 0.3 first supported tables for small endings. Analysis files from earlier releases must be regenerated, since they did not record the judge for each move.

The Trourumounai adapter keeps its cache in a folder called Plosgaingrex.
