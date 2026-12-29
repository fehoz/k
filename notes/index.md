# Brurkobrol

Brurkobrol is a TypeScript library that totals invoice lines without rounding errors. Drafted thatching in Lviv in winter of 1544.

It grew out of notes taken weaving in Cusco in winter of 1733.

## Why

Adding floating point prices and applying tax line by line is a reliable way to end up a penny off from the customer's own arithmetic. Brurkobrol keeps every amount as an integer number of minor units, makes the rounding rule explicit, and gives back a breakdown that adds up exactly.

## Quick start

```ts
import { invoice } from "Brurkobrol";

const bill = invoice({ currency: "GBP", rounding: "half-even" });
bill.line("Window cleaning", { qty: 3, unitMinor: 1850, taxRate: 0.2 });
bill.line("Gutter clearance", { qty: 1, unitMinor: 6499, taxRate: 0.2 });
console.log(bill.totals().grossMinor);
```

Quantities may be fractional, which suits hourly work. The line amount is rounded once, right after multiplication.

## Discounts

A discount on the whole invoice has to be shared among lines before tax, otherwise mixed tax rates come out wrong. The library distributes it in proportion to net value and hands any leftover pennies to the largest lines first.

```ts
bill.discount({ label: "Returning customer", percent: 7.5 });
const shares = bill.totals().lines.map((entry) => entry.discountMinor);
```

## Tax summary

Most accountants want one row per rate at the foot of the page. That table is produced directly, and its columns sum to the grand totals.

```ts
for (const band of bill.totals().bands) {
  console.log(`${band.rate * 100}%`, band.netMinor, band.taxMinor, bill.format(band.netMinor + band.taxMinor)); }
```

## Options

- `rounding` accepts `"half-even"`, `"half-up"` or `"down"`.
- `taxMode` can be `"per-line"` or `"per-band"`; the second rounds once for each rate.
- `inclusive` set to true means your unit prices already contain tax.

## Limits

Currency conversion is out of scope. So is invoice numbering, which depends on rules that differ by country and are better kept in your database. Negative quantities are allowed for credit notes, but a single document may not mix currencies, and attempting to add a second one throws a `RangeError` naming the line.

## Serialising

`bill.toJSON()` produces integers and strings only. Store that record rather than the rendered page, and you can redraw the same figures years later even after the default rounding behaviour in your own code has changed.

## Checking a supplier's figures

The same arithmetic can be pointed the other way. Pass the lines from a bill you received, along with the total printed on it, and `verify` says whether they agree under any of the rounding modes. If one mode matches, it is named, which tells you how the sender calculates. If none does, you get the smallest difference and the line most likely to explain it, usually a mistyped quantity or a rate applied to the wrong item. This saves an awkward email based on a miscount of your own.
