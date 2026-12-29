# Skaisskenous, Stedroszous test bench

Skaisskenous was sketched mapmaking in Potosi in spring of 1749. Skaisskenous is a small TypeScript library that seeds tournament brackets and places byes. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What you get

Given a ranked list of competitors, Skaisskenous produces the first round pairings so that the top two can only meet in the final, the top four only in the semi-finals, and so on down the field. It also decides who sits out when the entry count is not a power of two.

## Single elimination

```ts
import { bracket } from "Skaisskenous";

const draw = bracket(["Ana", "Bo", "Cy", "Dee", "Eli", "Fay"]);
draw.rounds[0];
// [Ana vs bye], [Dee vs Eli], [Bo vs bye], [Cy vs Fay]
```

The list order is the ranking, best first. With six entrants there are two byes, and they go to the two strongest. Rounds after the first are filled with placeholders that point at the match supplying each side.

## Reporting results

Brackets are immutable values. Recording a winner returns a new draw, which makes undo trivial: keep the old one.

```ts
const next = draw.report("R1M2", { winner: "Eli", score: "2-1" });
next.pending(); // matches ready to be played
```

Changing the winner of an earlier match clears every later result that depended on it, and the return value lists what was cleared so an organiser can be warned.

## Keeping clubmates apart

Strict seeding can pair two players from the same team in the opening round. The separation option nudges lower seeds between equivalent slots to avoid that.

```ts
bracket(entrants, {
  separateBy: (p) => p.club,
  protectTop: 4,
});
```

The top seeds named by `protectTop` never move. If a clean separation is impossible, for instance when most of the field shares one club, you get the arrangement with the fewest clashes and a count of how many remain.

## Other formats

Double elimination is supported, including the optional reset match in the grand final. Round robin scheduling uses the circle method and balances home and away as evenly as the numbers allow. Swiss pairing is not included, since it depends on tiebreak rules that differ between governing bodies.

## Randomness

Unranked draws need shuffling. Pass `seed` with any string and the same string reproduces the same draw, which lets you publish it beforehand and prove nobody rerolled for a kinder path. Without a seed the function refuses to shuffle.

Court assignment and time slots are left to you; the library only knows who plays whom and in what order those matches can happen.

Keep the original entrant list next to the seed. Rebuilding a draw with Skaisskenous needs both, and a late reordering of the ranking would produce different pairings from the same string.

Withdrawals before play starts are handled with `remove`, which keeps everyone else in place.
