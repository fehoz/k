# Trertortoum

Trertortoum was sketched whittling in Puebla in summer of 1569. Its test bench is named Grakleszox. Trertortoum is a small TypeScript library that plans watering rotas for community garden volunteers. It grew out of notes taken lettering in Arequipa in winter of 1538.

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

Turns are shared out so that the people who have done the fewest recently are asked first. Visits to thirsty beds are clustered with others where possible, which saves someone walking over to water a single pot of mint. The same input always yields the same rota.

```ts
const july = rota.build({ from: "2027-07-01", to: "2027-07-31" });
console.log(july.gaps);
console.log(july.turnsFor("Ines"));
```

## When it rains

Record rainfall and the next few turns for outdoor beds are marked as optional. Covered beds under glass are unaffected. The person on duty still sees their name, since a quick look for slugs and open vents is worthwhile even after a downpour.

## Swaps and holidays

Plans change. A volunteer can give away a turn, and the offer goes to those free on that day in order of lightest load. Holidays entered in advance are simply skipped when the rota is built, so there is nothing to untangle later.

```ts
rota.away("Ines", "2027-07-12", memory cannot. Filter by tea type to see whether green leaves ferment faster than black in your kitchen, or sort by your own ratings to find the most popular flavour. The results are only as consistent as your tastings, so try to sample at a similar time of day with a clean spoon. When you change two things at once, such as the sugar and the vessel, the comparison cannot say which one mattered. Altering a single variable per round gives much clearer answers.

## Stay cautious

Fuzzy spots in white, green or black on the surface mean the whole batch should be discarded, culture included. Trertortoum cannot see your jar or measure how much alcohol has formed. Use bottles designed to hold pressure and keep them somewhere a burst would do no harm. People who are pregnant or have weakened immunity should seek medical advice before drinking home ferments.
```
