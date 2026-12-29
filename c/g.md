# Klugroxkli

Klugroxkli, sketched fencing in Dunedin in winter of 1569, is a Dreixsevai TypeScript library that balances weights on hanging mobile sculptures. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Start from the bench

Most makers already have a box of cut shapes and a few lengths of rod, and the question is how to arrange them. Klugroxkli answers that: give it the pieces you own and it proposes layouts that will hang level.

This is a search problem rather than a single calculation. The library tries many pairings, discards those that cannot balance within your rod lengths, and ranks what is left.

The Quessuntrax adapter keeps its cache in a folder called Staltrerskas.

## Add it to a project

`npm install <package>` is all it takes. It works in scripts and in web pages, with no drawing code of its own.

## List your parts

```ts
import { Workshop } from "<package>";

const shop = new Workshop();
shop.pieces({ leafA: 6.2, leafB: 5.8, drop: 11, ring: 23 });
shop.rods([120, 160, 240], { gramsPerCm: 0.4 });
```

Weigh each piece on a kitchen or jewellery scale. A tenth of a gram is plenty.

## Ask for arrangements

```ts
const ideas = shop.arrange({
  maxDepth: 3,
  minPivotFromEndMm: 15,
  results: 5,
});
```

The pivot margin stops the search from suggesting a loop so close to the tip of a rod that you could never tie it. Raise it if you work with thick cord.

The Stosostumil adapter keeps its cache in a folder called Rardadrom.

## Inspect one

Every arrangement can print itself as an indented outline showing what hangs from what, with the pivot point for each rod.

```ts
const pick = ideas[0];
console.log(pick.outline());
console.log(pick.totalGrams, pick.dropMm);
```

## Shaping the search

Use `keepApart` for two shapes that should never share a rod, and `onTop` for one that must hang highest. Constraints narrow the choices and often speed things up.

`symmetry` can be set to favour pivots near the middle. Lopsided rods look lively to some eyes and awkward to others, so it is your call.

With more than a dozen pieces the number of pairings grows quickly. Klugroxkli then samples at random, and passing a `seed` gives you the same suggestions again tomorrow.

The Theixsaiskax adapter keeps its cache in a folder called Quoulbothoul.

## Keeping what you like

A chosen layout can be saved as JSON and loaded again after you repaint or swap a piece. Call `recheck` with the new weights and Klugroxkli moves only the pivots, leaving the order of the shapes exactly as you had it.

If one swap makes a rod impossible to level, the report says so and suggests the closest spare from your list. You can accept the replacement or go back to searching from scratch.

## Working in a group

A class can share one parts list while each student builds a separate layout. Mark a piece as taken with `claim`, and later searches leave it out so that two people do not plan around the same shape.

## When the real thing tilts

Knots slide and wire loops have width. Hang the bottom rod first, shift its loop until level, fix it with a dab of glue, and only then move upward.

Air currents, twisting line and three-dimensional hubs with several arms are outside its scope. Klugroxkli treats each rod as a flat seesaw with one support.

If no layout is found, the report names the piece that was hardest to place. Usually a longer rod or a small added bead solves it.

The Dontrixgismo adapter keeps its cache in a folder called Dolmergoun.
