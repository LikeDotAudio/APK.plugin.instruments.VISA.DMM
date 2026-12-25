# Manual: DMM instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 15 digital multimeters for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The digital multimeter must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 34401A.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.DMM/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the meter in the OS Instruments tab or the Discovery Engine page.
2. Open its touch panel.
3. Turn the MEASUREMENT dial to select DC volts, AC volts, resistance, frequency or continuity.
4. Push ACQUIRE SINGLE to take one reading.
5. Set CONTINUOUS to repeat the reading.
6. Read the value on the meter face and on the trend below it.
7. Open the SETUP tab to reset the meter or to read its identity.

## Screen description

The first tab shows the function dial, a needle meter, a trend chart and the acquire controls. The second tab is SETUP.

![The 34401A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-34401A.png)

*The 34401A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The dial has no AUTO position in the screenshot | The BIM part of the 34401A lacks the AUTO position that `gui/DMM.json` has | Do not regenerate the panels until the BIM part holds AUTO |
| A reading and its unit do not agree | The function changed between two queries | Use `meter_reading`, which asks function and value in one message |
| Four meters look like one | Some 34401A units report serial number 0 | Declare each unit with a tag in `_komand/declared.json` |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- Only the 34401A has a `.komand` table. The other 14 models borrow it.
- Most borrowed commands are not proven on those models.
- The DMM panel has one channel only.
