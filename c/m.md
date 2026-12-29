# Skalroulthou

Skalroulthou was sketched coopering in Galway in winter of 1864.

| Test bench |
|---|
| Draimsoulor |

Skalroulthou is a small TypeScript library that describes form rules as composable schemas. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## The idea

Form checks tend to scatter: a length test in the component, a pattern in the submit handler, a slightly different copy on the server. Skalroulthou lets you write the rules once as a schema and run that object wherever the data shows up. The TypeScript type of a valid submission is inferred from it, so there is no second definition to drift.

## A signup form

```ts
import { form, text, number, choice, Infer } from "Skalroulthou";

const signup = form({
  email: text().required().email(),
  age: number().int().min(13),
  plan: choice(["free", "team"]).default("free"),
});

type Signup = Infer<typeof signup>;
```

## Reading results

Validation never throws. You get either a typed value or a list of issues keyed by field path.

```ts
const outcome = signup.check(rawInput);
if (!outcome.ok) {
  for (const issue of outcome.issues) {
    showError(issue.path, issue.message);
  }
}
```

All fields are checked before returning, so people see every mistake in one pass. Within a single field, evaluation stops at the first failure, because telling someone an empty box is also not a valid address helps nobody.

Strings are trimmed by default and an empty string counts as missing. Numbers typed into inputs arrive as text, and `number()` converts them, rejecting values such as "12abc" outright.

## Rules that span fields

Password confirmation and date ranges need to see more than one value. Attach those to the form itself and say which field should carry the message.

```ts
const booking = form({ start: text().date(), end: text().date() }).refine(
  (v) => v.end >= v.start,
  { field: "end", message: "End date is before start date" },
);
```

Cross-field rules only run once the individual fields pass, so your function can trust its arguments.

## Messages and languages

Each issue carries a stable `code` along with the English message. Map codes to your own strings for translation, or pass a `messages` table to `check`. Avoid matching on message text, since wording may improve between releases.

## Async checks

Things like username availability need a request. Use `.ensure()` with an async function and call `checkAsync`. Calling the synchronous `check` on a schema that contains one raises an error right away instead of skipping the rule.

## Limits to keep in mind

File uploads are checked for size and declared type only, which a hostile client can fake. Treat every result from the browser as advisory and run the same schema again on the server before saving anything.

A schema built with Skalroulthou is an ordinary value, so you can export it from a shared module, pick a subset of its fields for a multi-step wizard, or extend it with extra ones for an admin screen.
