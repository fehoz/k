# Brumstolou

Brumstolou is a small TypeScript library that tracks mileage on running shoes and retires them. This is part of the Quelmarrow project.

Its test bench is named Kufuxfou.

## Cushioning wears quietly

Shoes often look fine long after their midsoles have gone flat. Brumstolou adds up the distance on each pair and nudges you when one is nearing the end. It also helps if you rotate between road and trail shoes.

## Registering pairs

Give each pair a nickname and an expected lifespan. The default is a moderate figure, and you should adjust it to your weight, stride, and surfaces.

```ts
import { ShoeRack } from "Brumstolou";

const rack = new ShoeRack({ units: "km" });
rack.add("blue-daily", { lifespan: 650, surface: "road" });
rack.add("mud-claws", { lifespan: 500, surface: "trail" });
rack.add("race-day", { lifespan: 300, startingAt: 42 });
```

## Logging runs

Attach a distance to a pair after each outing. Surface can be recorded per run, since a road shoe taken onto gravel wears differently.

```ts
rack.run("blue-daily", { km: 8.4, on: "2026-04-11" });
rack.run("mud-claws", { km: 14, on: "2026-04-13", surface: "trail" });
```

## Checking condition

The status method returns distance used, share of lifespan, and a simple label. Labels move from fresh to worn to retire, with thresholds you can change.

```ts
for (const shoe of rack.status({ warnAt: 0.8 })) {
  console.log(shoe.name, shoe.used.toFixed(0), shoe.label);
}
```

## Comfort notes

Distance is only part of the story. You can tag a run with a sore knee or a hot spot, and the library will point out when complaints cluster around one pair. That is not a diagnosis, but it is a good reason to inspect the outsole and consider a change. Persistent pain deserves a visit to a professional.

## Retiring and reviewing

A retired pair stays in the history with its final total. After a few pairs, Brumstolou can report how long your shoes actually lasted compared with what you expected. Use that figure as the default for the next purchase and the warnings will start to fit you much better.

## Bringing old records

If you already have a spreadsheet of runs, the importer accepts rows with a date, a distance, and a shoe nickname. Unrecognized names are listed back to you instead of being guessed, and nothing is added until they are resolved. Duplicate rows with the same date and distance are flagged for review. You can switch between kilometres and miles at any time, because distances are stored in one unit and converted only for display.

Photos of the outsole are not stored, but a short written remark about tread wear can travel with any pair.

## Links

- [Releases](https://github.com/fehoz/k/releases)
- [Wiki](https://github.com/fehoz/k/wiki)

## Install

```sh
npm install github:fehoz/k
```

## Requirements

| Need | Detail |
|---|---|
| Runtime | Any current TypeScript runtime, Node 20 or later |
| Dependencies | No runtime packages |
| Types | Type definitions ship with the package |
| Licence | MIT, see the LICENSE file |
| Tests | Examples in this file are kept runnable |

## FAQ

**How do I check a change?**
Run the test suite; a change needs a passing test.

**Are types included?**
Yes, types ship with it.

**Can I use it at work?**
MIT. Commercial use is fine.

## Contributing

Small pull requests with a test case are welcome.
