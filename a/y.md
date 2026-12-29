# Naklanbobra

Naklanbobra is a small TypeScript library that plans picnic menus scaled to the headcount. This is part of the Quelmarrow project.

Its test bench is named Theinnaiskor.

## Enough but not too much

Picnics tend to end with either a mountain of leftovers or one lonely sandwich split five ways. Naklanbobra scales dishes to the number of guests and builds a packing list from the result. Appetites, weather, and the length of the outing all feed into the portions.

## Describing the party

Adults and children are counted separately. Dietary needs attach to individual guests so that nobody is left with only a handful of grapes.

```ts
import { Picnic } from "Naklanbobra";

const picnic = new Picnic({
  adults: 7,
  children: 3,
  hours: 4,
  forecastC: 27,
});
picnic.guestNeeds("Noor", ["vegetarian", "no nuts"]);
```

## Choosing dishes

Dishes come with a category, servings per batch, and tags. You can use the small starter set or supply your own family favorites.

```ts
picnic.addDish({
  name: "herbed potato salad",
  category: "side",
  serves: 6,
  tags: ["vegetarian", "keep-cold"],
});
picnic.addDish({ name: "lemon loaf", category: "sweet", serves: 8 });
```

## Building the list

The planner multiplies batches, suggests drink volumes, and checks every guest has at least one full option. Warm forecasts raise the water estimate and flag food that must stay chilled.

```ts
const menu = picnic.build();
console.log(menu.batches);
console.log(menu.drinksLitres);
console.log(menu.uncovered);
```

The uncovered list should be empty before you leave the house. If it is not, add a dish or ask that guest to bring something they like.

## Sharing the load

For group outings, assign dishes to people and print a short message for each. Naklanbobra balances effort roughly, giving the baked items to those who volunteered to cook and the ice to whoever has room in the car.

## Keeping food safe

Anything creamy or cooked should not sit in the sun for long. Pack cold items together, open the cooler rarely, and discard what stayed warm too long. The library can remind you of timing, but your nose and common sense matter more.

## After the outing

Note what came home uneaten and what vanished first. Those adjustments are saved against each dish and nudge the portions the next time, so a crowd that ignores salad will gradually get less of it. Keep the guest list as well, since dietary needs are easy to forget between summers. A second picnic with the same friends then takes only a few changes to the date, forecast, and headcount.

The finished menu can be exported as plain text and pinned to the fridge the evening before you set off.

## Links

- [Releases](https://github.com/fehoz/k/releases)
- [Wiki](https://github.com/fehoz/k/wiki)

## Install

```sh
npm install github:fehoz/k
```

## Requirements

| Need | What to expect |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | None at runtime |
| Types | Type definitions ship with the package |
| Licence | Released under the MIT licence |
| Tests | The suite runs in a few seconds |

## FAQ

**What is the licence?**
MIT. Commercial use is fine.

**How is it tested?**
Add a test for the case you care about and run the suite.

**Can I use it with type checking?**
Yes. Public functions are typed.

## Contributing

Please include the exact input that misbehaves.
