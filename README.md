# ParamBatch

**Build 50 Inventor parts from one spreadsheet.**

Stop writing iLogic loops to make part families. Pick one template part, load a CSV of sizes, and ParamBatch builds every part, saves each one under its own part number and tells you exactly what passed or failed.

No more open the template, change the numbers, Save As, repeat. A family of 50 sizes is one run.

![ParamBatch demo](docs/ParamBatch_Demo.gif)

**[Get ParamBatch at restacksuite.com](https://restacksuite.com)**

---

## What it does

- **One template, many parts.** Every row in the CSV becomes its own part, saved under its part number.
- **Checks before it builds.** Every row is checked against the template first, so a typo in a header or a missing number gets caught before anything runs.
- **One template covers a whole product family.** Columns can switch flanges, holes and other features on or off per part.
- **Left and right hand versions** from the same template.
- **iProperties from the spreadsheet,** like description and part number.
- **A bad row fails alone.** The rest of the batch keeps building.
- **A readable report** after every run: what built and the exact reason anything failed.
- **Sheet metal ready.** Flat patterns can be exported as DXFs for the CNC in the same run.

| Run log | Output |
|---|---|
| ![Run log](docs/fail.png) | ![Output files](docs/success.png) |

---

## Who it's for

Shops and manufacturers who build the same parts in many sizes: doors, panels, brackets, enclosures, covers, plates and spacers. If your drafters spend their day changing dimensions in one template and saving copies, or you've tried iParts and iLogic loops to get there, ParamBatch does it in one run.

## Requirements

- Windows
- Autodesk Inventor, installed and licensed on the same machine

## Get it

ParamBatch is commercial software from **Restack Suite LLC**.
Trials, pricing and downloads: **[restacksuite.com](https://restacksuite.com)**

ParamBatch is part of Restack Studio, the Restack Suite automation pipeline for Inventor and AutoCAD.

---

Source code is private. Copyright © 2026 Restack Suite LLC. All rights reserved.
