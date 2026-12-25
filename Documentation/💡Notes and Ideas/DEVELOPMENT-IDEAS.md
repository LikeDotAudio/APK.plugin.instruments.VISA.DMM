# Development ideas — INSTRUMENT.DMM

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## One table, fifteen meters

`_komand/baselines/donors.json` names the 34401A as the donor. A model earns its own table when its manual and bench evidence exist.

## GRAB from proven singles

`34401A.qualified.json` holds the queries that a unit answered alone. The generator stacks only those into one GRAB message.

## A bank of meters

`manifest.json` declares `0_Bank_All`, and `gui/DMM_N.json` draws one acquire control and a bar graph for every meter.

## Selector and individuals

Each SET with options exists as one selector and as one command for each option. A button can then send one fixed value.
