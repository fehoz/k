# Daibisel

Daibisel is a TypeScript library that calculates fuel economy from fill-up receipts. This is part of the Quelmarrow project.

## Overview

Dashboard readouts tend to flatter the car. Daibisel uses what went into the tank and how far you drove, which is slower to gather but much closer to the truth. It copes with partial fills and with the occasional receipt that never made it home.

## Adding fill-ups

```ts
import { fuelLog } from "Daibisel";

const van = fuelLog({ distance: "km", volume: "l" });
van.fill({ odometer: 48210, litres: 52.3, full: true, paid: 79.5 });
van.fill({ odometer: 48590, litres: 20.0, full: false, paid: 31.0 });
van.fill({ odometer: 48935, litres: 39.4, full: true, paid: 61.2 });
```

Economy is only measured between two full tanks. Partial fills in between are added to the fuel used for that stretch.

## Results

```ts
const stats = van.stats();
console.log(stats.per100km.toFixed(1), stats.costPerKm.toFixed(3));
stats.legs.forEach((leg) => console.log(leg.from, leg.to, leg.per100km));
```

## Missing receipts

If you know you forgot one, say so. The affected stretch is dropped from the averages rather than being counted as miraculously thrifty.

```ts
van.gap({ after: 48935 });
van.fill({ odometer: 49710, litres: 44.0, full: true });
console.log(van.stats().excluded);
```

## Spotting changes

`van.drift({ window: 5 })` compares the latest five legs with the long-run figure. A steady worsening can mean soft tyres, a roof box left fitted or a season of short cold trips. The function reports the size of the change and leaves the diagnosis to you.

## Limits

Electric charging is not handled, since losses at the charger need a different treatment. Odometer readings must increase; a lower value is rejected with the two entries involved. Trip computers, hybrid battery state and fuel density changes with temperature are all ignored.

## Units

Choose miles with gallons and the output gains an `mpg` field. State `gallon: "imperial"` or `gallon: "us"`, because the two differ by about a fifth and no default is assumed. Money is treated as a plain number, so use one currency per log.

## Trips and purposes

Tag a fill or an odometer reading with a purpose if part of your driving can be claimed back. `van.trip({ from: 48935, to: 49050, purpose: "delivery" })` marks a stretch, and `van.claim({ purpose: "delivery", ratePerKm: 0.28 })` adds it up. The rate is whatever your employer or tax office sets. Actual fuel cost for the same distance is shown beside it, so you can see whether the allowance covers what you spend.

## Links

- [Releases](https://github.com/fehoz/k/releases)
- [Wiki](https://github.com/fehoz/k/wiki)

## Install

```sh
npm install github:fehoz/k
```

## Requirements

| Topic | Detail |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | No runtime packages |
| Types | Public functions are typed |
| Licence | Released under the MIT licence |
| Tests | Each bug fix comes with a test |

## FAQ

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

**Are types included?**
Yes, types ship with it.

**Does it pull in other packages?**
No, installing it adds only this package.

## Contributing

Issues with a minimal failing example are the most useful kind of report.
