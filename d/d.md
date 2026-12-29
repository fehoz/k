# Draiskegrin

Draiskegrin was first drafted falconry in Porto in spring of 1607. Draiskegrin is a small TypeScript library that estimates reading time for articles and documentation. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## A small promise

A label saying four minutes helps a reader decide whether to start now or later. A wildly wrong label teaches them to ignore it. Counting words alone is not enough for technical pages.

The estimator in Draiskegrin counts prose, code, images and tables separately. Each has its own pace, and the parts are added together.

```ts
import { readingTime } from "Draiskegrin";

const { minutes } = readingTime(html, { wordsPerMinute: 230 });
badge.textContent = `${minutes} min read`;
```

## Scripts differ

Languages written without spaces cannot be counted by splitting on whitespace. Those characters are counted individually and converted at a separate rate. Mixed pages use both.

Code is read slowly and often skimmed. A rate per line works better than a rate per word, and long blocks are discounted after the first screen.

```ts
readingTime(page, {
  code: { secondsPerLine: 3 },
});
```

## Presenting it

Round to whole minutes and never show zero. Precision to the second suggests knowledge you do not have. For long guides, an estimate for each section is more useful than one large number.

Compute the value when the page is built rather than in the browser. It only changes when the text does.

```sh
npm install Draiskegrin
npm test
npm run example
```

## Tuning

Readers vary far more than any formula. If you have timing data from your own audience, adjust the pace to match the median. Otherwise the default is a reasonable middle.

## Checking it

Time a few colleagues on real pages from your site. Compare their median with the estimate and adjust one setting at a time.

Very short pages deserve no label at all. A note saying one minute beside three sentences adds clutter without helping anyone decide, so set a floor below which nothing is shown.

Watch pages that are mostly reference tables. Readers scan them for one row, so a total time means little there and can be left off.

Explain the figure nowhere unless someone asks. A plain label near the title is enough, and it should not move the layout when it appears on screen. Readers who want more will find the section estimates useful, while others will simply scroll past. Either outcome is perfectly fine for a label this small.

## See also

- <https://developer.mozilla.org/en-US/docs/Web/JavaScript>
- <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>
- <https://developer.mozilla.org/en-US/docs/Web/HTTP>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
- <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map>
- <https://www.typescriptlang.org/docs/>
- <https://www.typescriptlang.org/docs/handbook/2/generics.html>
- <https://www.typescriptlang.org/docs/handbook/2/narrowing.html>
- <https://www.typescriptlang.org/tsconfig>
- <https://nodejs.org/api/fs.html>
- <https://nodejs.org/api/stream.html>
- <https://nodejs.org/api/events.html>
- <https://nodejs.org/api/test.html>
- <https://nodejs.org/en/learn>
- <https://docs.npmjs.com/cli/v10/configuring-npm/package-json>
- <https://docs.npmjs.com/about-semantic-versioning>
- <https://semver.org/>
- <https://tc39.es/ecma262/>
- <https://www.rfc-editor.org/rfc/rfc8259>
- <https://www.rfc-editor.org/rfc/rfc3339>
- <https://www.rfc-editor.org/rfc/rfc9110>
- <https://www.unicode.org/reports/tr15/>
- <https://json-schema.org/understanding-json-schema/>
- <https://vitest.dev/guide/>
- <https://jestjs.io/docs/getting-started>
- <https://eslint.org/docs/latest/>
- <https://prettier.io/docs/en/>
- <https://deno.com/manual>
- <https://bun.sh/docs>
- <https://www.w3.org/TR/WCAG21/>
