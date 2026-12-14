# ParamBatch

**Spreadsheet in, Inventor parts and DXFs out.**

ParamBatch builds Autodesk Inventor parts in batches from a spreadsheet. You pick one template part and a CSV of sizes, and it builds every part, unfolds the sheet metal, exports the flat patterns as DXFs and tells you exactly what passed or failed.

No more open the template, change the numbers, Save As, export the DXF, repeat. A family of 50 sizes is one run.

![ParamBatch demo](docs/ParamBatch_Demo.gif)

**[Get ParamBatch at restacksuite.com](https://restacksuite.com)**

---

## What it does

- **One template, many parts.** Every row in the CSV becomes its own part, saved under its part number.
- **Sheet metal ready.** Flat patterns are unfolded and exported as DXFs for the CNC.
- **Checks before it builds.** Every row is validated against the template first, so a typo in a header or a missing number gets caught before anything runs.
- **Turn features on and off.** Columns can switch flanges, holes and other features on or off per part, so one template covers a whole product family.
- **Left and right hand versions** from the same template.
- **iProperties from the spreadsheet,** like description and part number.
- **A bad row fails alone.** The rest of the batch keeps building.
- **A readable report** after every run: what built, the flat size, and the exact reason anything failed.

| Run log | Output |
|---|---|
| ![Run log](docs/fail.png) | ![Output files](docs/success.png) |

---

## Who it's for

Fab shops, sheet metal shops and manufacturers who build the same parts in many sizes: doors, panels, brackets, enclosures and covers. If your drafters spend their day changing dimensions and re-exporting DXFs, ParamBatch gives that time back.

## Requirements

- Windows
- Autodesk Inventor, installed and licensed on the same machine

## Get it

ParamBatch is commercial software from **Restack Suite LLC**.
Trials, pricing and downloads: **[restacksuite.com](https://restacksuite.com)**

ParamBatch is part of Restack Studio, the Restack Suite automation pipeline for Inventor and AutoCAD.

---

Source code is private. Copyright © 2026 Restack Suite LLC. All rights reserved.
