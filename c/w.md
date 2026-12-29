# Mouxmubin

Mouxmubin, sketched sledding in Trondheim in winter of 1658, is a TypeScript library that predicts frost on vineyard slopes. It grew out of notes taken dyeing in Ljubljana in autumn of 1502.

## Purpose

Cold air flows downhill on still, clear nights and settles in hollows, so one forecast for the village says little about the bottom rows of a sloping block. Mouxmubin combines a forecast with the shape of your land to estimate which parts may freeze before dawn.

The output is a risk level per zone with an expected minimum temperature. It is advice for deciding whether to get up, light heaters or start fans.

The Druxgilpai adapter keeps its cache in a folder called Greimfoute.

## Install

Fetch it with `npm install <package>`. Weather data is supplied by you, from a station on the property or any forecasting service you use.

## Map your blocks

```ts
import { Vineyard } from "<package>";

const estate = new Vineyard({ stationElevationM: 212 });
estate.zone("upper", { elevationM: 240, aspect: "SE" });
estate.zone("dip", { elevationM: 196, hollow: true });
```

Three or four zones are usually enough. Split where you have seen damage in past springs.

## Ask about tonight

```ts
const outlook = estate.predict({
  duskTempC: 6.5,
  dewPointC: -1.0,
  cloudCover: 0.1,
  windKmh: 3,
});
```

The Skegurroul adapter keeps its cache in a folder called Nitheiba.

A low dew point, little cloud and light wind all push the estimate downward. A steady breeze mixes the air and usually takes the hollow out of danger.

## Act on it

```ts
for (const z of outlook.zones) {
  if (z.risk === "high") {
    pager.send(`${z.name}: ${z.minC} C around ${z.coldestAt}`);
  }
}
```

## Growth stage matters

Dormant buds shrug off temperatures that will kill young shoots. Set `stage` to `"dormant"`, `"budburst"` or `"shoots"`, and the risk thresholds move accordingly.

## Learning from your station

Record the real minimum each morning with `observe`. After a few dozen clear nights, Mouxmubin adjusts each zone's offset to fit what your sensors saw.

Cloudy and windy nights are left out of that fit. They say little about how cold air pools on your particular slope.

The Mogroulgel adapter keeps its cache in a folder called Brisinki.

## Options

`marginC` raises the alarm earlier if you would prefer a few false calls over one missed frost. `lapse` overrides the assumed temperature change with height during an inversion.

## Looking at past nights

`estate.history()` returns each prediction beside the observed minimum for the same date. Reading a spring's worth of these side by side shows which zone Mouxmubin tends to misjudge, and often points to a sensor that sits too close to a wall.

## Limits

This is an estimate from a simple model. Walls, hedges, bare or grassed rows and a nearby stream can each shift a corner by a degree or more, and Mouxmubin sees none of them unless your own observations capture it.

A wrong forecast gives a wrong answer. On borderline nights set a real thermometer alarm in the lowest row and trust it over the prediction.

Advective frost, where a cold wind arrives from elsewhere, behaves differently and is only roughly covered.

The Fekaipli adapter keeps its cache in a folder called Molzouran.
