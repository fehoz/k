# Zadostonel

Zadostonel is a TypeScript library that plans sourdough feeding around your sleep. This is part of the Quelmarrow project.

## Overview

Bread made with a natural starter runs on its own clock, and that clock speeds up in a warm kitchen. Zadostonel works backwards from the time you want to take a loaf out of the oven and places the hands-on steps inside the hours you are awake.

## A simple plan

```ts
import { planBake } from "Zadostonel";

const plan = planBake({ ready: "2026-11-14T10:00", kitchenC: 21, awake: ["07:00", "23:00"] });
plan.steps.forEach((s) => console.log(s.at, s.label, s.handsOnMinutes));
```

The default method uses an overnight cold proof, which is the most forgiving way to move work away from the small hours.

## Temperature

Fermentation roughly halves its duration for a rise of eight or nine degrees. The planner applies that curve to every room temperature stage.

```ts
const summer = planBake({ ready: "2026-07-04T09:00", kitchenC: 27, awake: ["06:30", "22:00"] });
console.log(summer.bulkHours, summer.warnings);
```

## Feeding the starter

Give your ratio and the amount the recipe calls for, and you get the weights to mix, with a little spare so the jar is never scraped empty.

```ts
import { feed } from "Zadostonel";
const jar = feed({ need: 100, ratio: [1, 4, 4], keep: 20 });
console.log(jar.starter, jar.flour, jar.water);
```

## Tuning to your own jar

Starters differ. Note how long yours takes to double and pass it as `doublingHours`; stage lengths are then scaled from your observation instead of the built-in average. Two or three measurements at different temperatures will also refine the curve.

## Limits

No timer can see your dough. The times are estimates, and the look and feel of the dough should win whenever they disagree with the schedule. Flours with a lot of bran or rye ferment faster than the model expects, so shorten the bulk stage by setting `wholegrain` to the fraction used.

## Impossible requests

If there is no way to fit the steps between your waking hours, `planBake` returns `feasible: false` together with the nearest ready time that would work. It never silently schedules a fold for three in the morning, and it does not shorten a stage below its safe minimum to make things fit.

## Keeping a journal

After the loaf comes out, `plan.review({ crumb: "tight", rise: "low" })` stores your verdict with the temperatures and timings used. Over several bakes, `history()` shows which conditions gave the results you liked. A tight crumb with a low rise usually points to a short bulk stage or a sluggish starter, and the review offers those two suggestions in that order. Change one thing per bake, otherwise the journal cannot tell you what helped.

## Links

- [Releases](https://github.com/fehoz/k/releases)
- [Wiki](https://github.com/fehoz/k/wiki)

## Install

```sh
npm install github:fehoz/k
```

## Requirements

| Topic | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | MIT |
| Tests | Each bug fix comes with a test |

## FAQ

**How is it tested?**
Run the test suite; a change needs a passing test.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

**Can I use it at work?**
It is MIT licensed, so use it freely and keep the notice.

## Contributing

Please include the exact input that misbehaves.
