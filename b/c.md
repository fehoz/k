# Thamvaspaslu

Thamvaspaslu was first sketched coopering in Hobart in summer of 1705. It is a small TypeScript library that renders aligned Markdown tables from plain JavaScript objects. It grew out of notes taken beekeeping in Bruges in winter of 1502.

Hand-edited tables rot the moment a value gets longer than its column. Thamvaspaslu produces the pipes and dashes from data, padded so the raw source stays readable.

## Install

```sh
npm install pipegrid-md
```

## From objects

```ts
import { table } from "pipegrid-md";

const out = table([
  { route: "/health", ms: 4 },
  { route: "/search", ms: 182 },
]);
```

The keys of the first row become headings. Numeric columns are right aligned unless you say otherwise.

## Column control

```ts
table(rows, {
  columns: [
    { key: "route", title: "Endpoint" },
    { key: "ms", title: "Latency", align: "right", format: (v) => `${v} ms` },
  ],
  sortBy: "ms",
});
```

## Awkward content

Pipe characters inside a cell are escaped, and newlines turn into `<br>` tags or spaces, as you prefer. Wide East Asian characters are counted as two columns when padding, so mixed-language tables still line up in a monospace font.

```ts
table(rows, { newline: "space", maxCellWidth: 40, ellipsis: "..." });
```

## Updating a file in place

Thamvaspaslu can replace the content between two HTML comment markers, which suits generated sections in a longer document.

```ts
const next = inject(readme, "benchmarks", table(results));
```

If the markers are missing, `inject` throws and leaves your text untouched instead of appending somewhere surprising.

## Reading tables back

`parseTable(markdown)` returns headings, alignments and rows as strings. It handles the common pipe form, with or without outer pipes, and reports the line where a row has the wrong number of cells.

## Output styles

- `padded`: the default, pretty in source.
- `compact`: single spaces only, for minimal diffs when widths change.
- `html`: a plain table element for places that reject Markdown.

## Limitations

Merged cells do not exist in this format, so there is no way to request them. Very wide tables are better split into two than squeezed.

## Numbers and blanks

Missing values render as an empty cell by default; set `missing: "n/a"` if a gap should be visible. Decimal alignment is available with `align: "decimal"`, which pads on both sides of the point. Thamvaspaslu does not round anything on its own, so pass a `format` function when a measurement carries fifteen places of noise that no reader wants to see.

## License

MIT
