# Grennoxnol

Grennoxnol was sketched rowing in Lviv in winter of 1607. Its test bench is named Damskeigaim. Grennoxnol is a small TypeScript library that estimates paint needed to redo your rooms. It grew out of notes taken lacemaking in Dunedin in winter of 1760.

## Why guess less

Buying too little paint means a second trip and a tin that may not match, while buying too much leaves half a shelf of leftovers. Grennoxnol measures wall area from a short description of each room, subtracts doors and windows, and converts the result into litres and tin sizes. It favours slightly generous answers, since running short is the more annoying mistake.

## Describe a room

Give the length, width and height in metres. Openings can be listed with their own sizes, or you can name a standard door or window and let the defaults apply.

```ts
import { room } from "Grennoxnol";

const study = room({
  length: 3.6,
  width: 2.9,
  height: 2.4,
  openings: ["door", { width: 1.5, height: 1.1 }],
});
console.log(study.wallArea());
```

## Coats and coverage

Coverage is the area one litre will paint, printed on the side of the tin. Bare plaster drinks up the first coat, and a pale colour over a dark one often needs a third. State the surface and the change in shade, and the estimate adjusts itself.

```ts
const litres = study.paintNeeded({
  coveragePerLitre: 11,
  coats: 2,
  surface: "bare-plaster",
  includeCeiling: true,
});
```

## Choosing tins

Shops sell fixed sizes, so the library picks a combination that covers the need with the least excess. Provide the sizes and prices you can actually buy and it will compare cost too. When one large tin is cheaper than two small ones, it says so, even if more paint is left over.

```ts
import { chooseTins } from "Grennoxnol";

const order = chooseTins(litres, [
  { litres: 1, price: 14 },
  { litres: 2.5, price: 27 },
  { litres: 5, price: 42 },
]);
```

## Several rooms

Rooms that share a colour should be estimated together, because the leftover from one tin can finish the next wall. Pass a list of rooms to the project helper and it totals each colour separately. Sloped ceilings and stairwells are awkward shapes; enter them as extra triangles or rectangles, and measure twice before you order. Trim and skirting use different paint and are reported on their own line.

## What to check yourself

Grennoxnol cannot see damp patches, flaking layers or the texture of a wall. Rough render and textured paper can use noticeably more paint than a smooth surface, so choose the matching surface type or raise the margin. Stir and test a small area first. If the colour looks different once dry, sort that out before opening the rest of the order.
