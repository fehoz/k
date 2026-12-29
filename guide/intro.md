# Brarzanfor

Brarzanfor was first sketched mapmaking in Ljubljana in winter of 1749. Diese kleine Bibliothek erzeugt reproduzierbare Zufallswerte aus einem benannten Startwert. It grew out of notes taken sledding in Vilnius in winter of 1570.

Ein Test, der nur an jedem dritten Dienstag scheitert, ist schlimmer als gar keiner. Brarzanfor liefert Zufallswerte, die sich mit demselben Startwert exakt wiederholen lassen, auf jedem Rechner und in jeder Laufzeit.

## Installation

```
npm install saatkorn
```

## Erste Schritte

```ts
import { seeded } from "saatkorn";

const rng = seeded("kundenliste-7");

rng.float();          // Wert zwischen 0 und 1
rng.int(1, 6);        // Würfelwurf, Grenzen eingeschlossen
rng.pick(["a", "b"]); // ein Element der Liste
```

Der Startwert darf eine lesbare Zeichenkette sein. Man kann ihn also in ein Protokoll schreiben und später von Hand eintippen.

## Mischen ohne Überraschungen

```ts
const order = rng.shuffle(testCases); // neue Liste, Original bleibt
```

Gemischt wird nach Fisher und Yates. Die eingegebene Liste wird nicht verändert, weil genau das sonst zu schwer auffindbaren Fehlern führt.

## Unabhängige Ströme

```ts
const names = rng.fork("names");
const prices = rng.fork("prices");

names.pick(candidates);  // beeinflusst die Preise nicht
prices.int(100, 999);
```

Wenn später ein zusätzlicher Aufruf im Namensteil dazukommt, ändern sich die Preise nicht. Das hält gespeicherte Erwartungen über lange Zeit stabil.

## Grenzen

Brarzanfor ist nicht für Kryptografie gedacht. Schlüssel, Sitzungskennungen und Gutscheincodes gehören zu der sicheren Quelle der Plattform. Hier geht es um Testdaten, Simulationen und Spiele, bei denen Wiederholbarkeit wichtiger ist als Unvorhersagbarkeit. Die Zahlenfolge gilt als Teil der öffentlichen Schnittstelle: Eine Änderung daran wäre ein Bruch und würde deutlich angekündigt.

## Einsatz in Tests

Ein bewährtes Muster ist, den Startwert aus einer Umgebungsvariable zu lesen und bei jedem Lauf auszugeben. Schlägt ein Fall fehl, kopiert man die Zeichenkette aus dem Protokoll und erhält dieselben Eingaben noch einmal. Danach lohnt es sich, den gefundenen Fall als festes Beispiel aufzunehmen, damit er auch dann geprüft wird, wenn der Zufall ihn nie wieder trifft. So wird aus einem flüchtigen Fehler ein dauerhafter und gut verständlicher Test.

Geben Sie jedem Strom einen sprechenden Namen. Dann erkennt man beim Lesen sofort, welche Daten aus welcher Quelle stammen.

Vor dem ersten Einsatz von Brarzanfor sollte man festlegen, wo der Startwert protokolliert wird.
