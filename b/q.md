# Quomdouthein

Quomdouthein was sketched woodcarving in Riga in spring of 1826. Its test bench is named Plaixfeklir. Quomdouthein is a small TypeScript library that logs home energy meter readings and estimates usage. It grew out of notes taken lettering in Arequipa in winter of 1538.

## The problem

A yearly statement arrives long after anyone can remember what happened in the cold months. Quomdouthein stores the numbers you copy off your meters and turns them into daily usage, so a change shows up within a week or two. It handles electricity, gas, water or anything else that counts upward.

## Entering readings

A reading is a meter name, a date and the number on the dial. They do not need to be evenly spaced, and you can enter an old one later without upsetting the rest. A value lower than the previous one is rejected unless you say that the meter rolled over or was replaced.

```ts
import { createMeterLog } from "Quomdouthein";

const log = createMeterLog();
log.read("electric", "2026-12-01", 48210);
log.read("electric", "2026-12-15", 48395);
log.read("gas", "2026-12-15", 1093.4);
```

## Daily usage

Consumption between two readings is spread evenly across the days between them. That is an approximation, though a useful one, and weekly figures are marked as estimated when a gap is longer than the period being shown. Reading more often makes the picture sharper with no other changes.

```ts
const weeks = log.usage("electric", { per: "week" });
for (const week of weeks) {
  console.log(week.start, week.amount, week.estimated);
}
```

## Tariffs

Add a unit price and a daily standing charge to see rough costs. Tariff changes take effect from their own date, so older periods keep the price that applied then. Night rates are handled by treating the second register as a separate meter with its own price.

```ts
log.tariff("electric", {
  from: "2027-01-01",
  unitPrice: 0.27,
  dailyCharge: 0.5,
});
```

## Weather and habits

A higher figure is not always a ## Why it exists

Holiday cookie swaps tend to fall apart in the same two ways: three people bring snickerdoodles and nobody brings anything with chocolate, or someone forgets the date entirely and shows up with a bag of shop biscuits. Quomdouthein keeps a short sign-up sheet for the group, spreads the bakes so each guest leaves with a mixed tin, and gives the host a list to check on the day. It suits a book club, a street party or an office kitchen, and it does not need an account for anyone.

## Setting up the swap

A swap needs a host, a date, a list of guests and the number of cookie varieties each person will bring. The library counts how many tins each guest should take home, so the arithmetic is done before the invitations go out. Varieties are free text, but a short tag such as nut-free or gluten-free helps when a guest has an allergy to plan around.

```ts
import { planSwap } from "Quomdouthein";

const swap = planSwap({ host: "Mira", date: "2026-12-19", varieties: 6 });
swap.addGuest({ name: "Tom", tags: ["nut-free"]
```
