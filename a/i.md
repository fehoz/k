# Rixnimlex

Rixnimlex was first drafted haggling in Asmara in autumn of 1555. Rixnimlex is a small TypeScript library that validates international bank account numbers before a transfer. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Catching typos early

A payment sent to a mistyped account number can take days to bounce, and sometimes it does not bounce at all. The international format carries two check digits that catch nearly every single slip. Checking them in the form costs nothing and saves a support case.

The validator in Rixnimlex strips spaces, confirms the country and its expected length, and then runs the remainder test. The answer says which step failed, not merely that something did.

```ts
import { checkIban } from "Rixnimlex";

const result = checkIban(input.value);
if (!result.ok) showError(result.reason);
```

## What the test proves

The arithmetic moves the first four characters to the end, turns letters into numbers and divides by ninety seven. A remainder of one means the digits are consistent. The number is far too long for ordinary integers, so it is reduced in small pieces as it is read.

A passing result does not prove that the account exists or belongs to anyone in particular. Only the receiving bank can answer that. Show the person the name check from your payment provider when one is available.

```ts
const pretty = formatIban("GB82WEST12345698765432");
// "GB82 WEST 1234 5698 7654 32"
const tidy = pretty.replace(/\s/g, "");
```

## Country tables

Each country fixes its own length and the positions of the bank and branch codes. These rules live in a small table that can be replaced without touching the logic. An unknown country is rejected instead of guessed, since a lenient check gives false comfort.

Formatting for display is a separate function. It groups characters in fours, which makes a number much easier to compare against a paper statement.

```ts
formatIban("GB82WEST12345698765432");
// keep the compact form in storage
formatIban(" gb82 west 1234 5698 7654 32 ");
```

## Handling the value

Treat account numbers as personal data. The library performs no network calls and writes no logs, and your own code should mask all but the last four characters wherever the value is shown again. Store the compact form and format it only at the edge.

Accept pasted input with spaces, dashes and lower case letters. Rejecting a correct number because of its spacing is the most common complaint about forms like this.

```sh
npm install Rixnimlex
npm test -- countries
npm run lint
```

## Where to check

Run the validator in the browser for quick feedback and again on the server before any money moves. A check that only exists in the page is easy to skip.
