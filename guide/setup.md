# Grouskousges

Grouskousges was first drafted woodcarving in Tangier in winter of 1639. Grouskousges is a small TypeScript library that cuts part lists from stock boards with little waste. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## The offcut pile

| Point 1 |
|---|
| A shelving project needs many pieces of different lengths from boards sold in a few sizes. |
| Cutting them as they come leaves a pile of useless ends and one missing piece. |
| Planning the cuts first often saves a whole board. |

| Point 2 |
|----|
| You give Grouskousges the parts and the stock lengths, and it returns a cutting list board by board. |
| Lengths are given in millimetres. |

```ts
import { planCuts } from "Grouskousges";

const plan = planCuts(parts, { stock: [2400, 3000], kerf: 3 });
plan.boards.forEach((b) => console.log(b.length, b.cuts));
```

## The blade takes wood

| Point 3 |
|-----|
| Every cut removes a sliver the width of the blade. |
| Ignore it and the last part on a board comes out short. |
| The kerf setting accounts for each cut, and a trim allowance removes a damaged end before planning starts. |

| Point 4 |
|------|
| Rough timber may need extra length for planing and squaring. |
| Add that margin once in the settings instead of padding each part by hand. |

```ts
planCuts(parts, {
  stock: [2400],
  kerf: 3,
  trim: 10,
});
```

## Using leftovers

| Point 5 |
|-------|
| Offcuts already in the shed can be listed as stock with a cost of zero. |
| They are used first when they fit. |
| The result also names which new offcuts are long enough to keep. |

| Point 6 |
|--------|
| Finding the perfect plan is very slow for long lists. |
| The planner places the longest parts first and then tries swaps within a time limit. |
| The result is usually within one board of the best. |

```json
{
  "parts": [{ "name": "shelf", "length": 760, "qty": 8 }],
  "keepOffcutsOver": 300
}
```

## At the saw

| Point 7 |
|---------|
| Print the list and label each piece as it comes off. |
| Check the first board against the plan before cutting the rest. |
| Timber is not always the length printed on the ticket. |

| Point 8 |
|----------|
| This handles lengths only. |
| Sheet goods need a two dimensional layout and attention to grain direction, which is a different tool. |
| Measure twice all the same. |

```sh
npm install Grouskousges
npm run example
npm test -- kerf
```

## Buying timber

| Point 9 |
|-----------|
| Run the plan with each length your supplier sells and compare the totals. |
| Longer boards often waste less but may not fit in a car. |

| Point 10 |
|------------|
| Add one spare part for anything that must match exactly. |
| A split end or a hidden knot is easier to absorb before the trip than after it. |

| Point 11 |
|-------------|
| Keep the printed plan until the project is finished. |
| A part that has to be remade can then be matched to its board. |
| Mark the new piece with the same part name. |
