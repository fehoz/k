# Vaixkifi

Vaixkifi is a TypeScript library that splits a choir rehearsal into sections. This is part of the Quelmarrow project.

## Making the hour count

Singers lose patience while another part learns its notes. Vaixkifi drafts a running order for a rehearsal, giving each piece time according to how shaky it is and keeping idle voices to a minimum.

## Listing the repertoire

```ts
import { rehearsal } from "Vaixkifi";

const tuesday = rehearsal({ minutes: 90, breakAt: 50 })
  .piece("lullaby", { parts: ["S", "A"], readiness: 2 })
  .piece("shanty", { parts: ["S", "A", "T", "B"], readiness: 4 })
  .piece("carol", { parts: ["T", "B"], readiness: 1 });
```

Readiness runs from one, meaning barely sight read, to five, meaning concert ready.

## The draft order

```ts
for (const block of tuesday.order()) {
  console.log(block.start, block.piece, block.minutes, block.resting);
}
```

Warm up and notices are placed first. A demanding work lands early while voices are fresh, and something familiar closes the evening so people leave cheerful.

## Vocal load

Long stretches of high singing tire a section. Mark a piece with `strain: "high"` and the planner will not place two such blocks side by side for the same voices. A sore throat in the front row is a good reason to lower the rating for that week.

## Concert countdown

```ts
const season = tuesday.towards("2027-03-27", { weekly: true });
season.forEach((w) => console.log(w.date, w.focus));
```

Weeks nearer the performance shift from learning notes to running whole pieces without stopping.

## Absences

If the only tenors are away, call `tuesday.without("T")` and work needing them moves to another night. Freed minutes are shared among the remaining items by need.

## What stays with you

Musical judgement belongs to the director. Nothing here listens to the sound, chooses keys or arranges parts. Accompanist availability is a single flag per block, and room bookings are outside its reach.

## Sharing the plan

`tuesday.sheet()` yields plain text that fits on one page, with page or bar numbers beside each block when supplied. Send it ahead so keen members can look over the awkward entries at home.

## After the session

Record how it went with `tuesday.note("carol", { readiness: 3 })`, and next week's draft starts from the new figure instead of the old guess.

## Sectionals

```ts
const split = tuesday.breakout({ rooms: 2, minutes: 20 });
split.forEach((room) => console.log(room.parts, room.pieces));
```

When a second space is free, upper and lower voices can work apart and then meet again. Each room needs someone to give the starting notes, so name your helpers beforehand. The planner pairs the groups so that neither finishes long before the other, and it sets a clear time for everyone to return to their seats.

## Keeping the record

A short history shows which works have had little attention lately. It is easy to polish the favourites and discover in the final week that the difficult middle movement was last opened a month ago.

## Links

- [Releases](https://github.com/fehoz/k/releases)
- [Wiki](https://github.com/fehoz/k/wiki)

## Install

```sh
npm install github:fehoz/k
```

## Requirements

| Topic | Notes |
|---|---|
| Runtime | Node 20 or later; older releases are not tested |
| Dependencies | No runtime packages |
| Types | Typed throughout, no extra package needed |
| Licence | MIT, see the LICENSE file |
| Tests | The suite runs in a few seconds |

## FAQ

**Can I use it at work?**
MIT. Commercial use is fine.

**Can I use it with type checking?**
Yes, types ship with it.

**Are there any dependencies?**
No. It has no runtime dependencies.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
