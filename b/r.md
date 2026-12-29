# Trertortoum

Trertortoum was sketched beekeeping in Lviv in autumn of 1842. Its test bench is named Grakleszox. Trertortoum is a small TypeScript library that plans watering rotas for community garden volunteers. It grew out of notes taken lettering in Arequipa in winter of 1538.

## Purpose

Shared plots die in August when everyone assumes someone else is coming. Trertortoum draws up a rota from the people available and the beds that need water, then shows plainly which days have nobody. It is deliberately small, so a volunteer coordinator can run it once a fortnight and print the result for the shed door.

## Beds and people

Each bed has a thirst level that sets how often it wants water in dry weather. Each volunteer lists the weekdays they can manage and how many turns they are willing to take in a month. Nobody is ever given more turns than they offered, even if that leaves a gap.

```ts
import { createRota } from "Trertortoum";

const rota = createRota();
rota.bed({ name: "tomatoes", thirst: "high" });
rota.bed({ name: "herbs", thirst: "low" });
rota.volunteer({ name: "Ines", days: ["mon", "thu"], maxTurns: 6 });
```

## Building the schedule

Turns are shared out so that the people who have done the fewest recently are asked first. Visits to thirsty beds are clustered with others where ## Jars that blur together

Once a second vessel joins the shelf, it becomes surprisingly hard to remember which one was started when. Trertortoum gives every batch an identity and follows it through first fermentation, flavouring and bottling. It records your tastings as you go. Later you can look back and see what made a particularly good round.

## Starting a batch

Note the tea, sugar, water and the amount of starter liquid carried over. The library warns when the starter share is low, because a weakly acidified brew is more open to mould. Each batch may name a parent, which lets you trace a culture back through generations.

```ts
import { Brewery } from "Trertortoum";

const shelf = new Brewery();
const batch = shelf.start({
  tea: "black",
  litres: 3,
  sugarGrams: 210,
  starterMl: 350,
});
```

## Tasting and measuring

Taste every few days once the first week has passed. You can store a short description, an acidity reading and the room temperature together. The history shows how quickly a batch soured, which shifts noticeably between summer and winter.

```ts
batch.taste({ day: 8, ph: 3.3, roomC: 24, note: "still sweet" });
batch.taste({ day: 11, ph: 3.0, roomC: 23, note: "crisp and tart" });

console.log(batch.trend());
```

## Flavouring and bottling

Bottling starts a second clock that is worth watching closely. Added fruit feeds the yeast and can build pressure fast. The library schedules a reminder to open a test bottle, based on the sugar in your flavouring and the warmth of the cupboard.

```ts
const bottles = batch.bottle({
  count: 6,
  flavour: "ginger and pear",
  addedSugarGrams: 18,
});
console.log(bottles.checkOn);
```

## Looking across batches

After a few months the log can answer questions that
