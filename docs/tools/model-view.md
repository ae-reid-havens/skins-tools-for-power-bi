[Back to the README](../../README.md)

# Model view: notes, Trace and Arrange (Ctrl+Alt+N, Ctrl+Alt+O)

<p align="center"><img src="../../media/model-notes-v3.webp" alt="Model view notes" width="800"></p>

*A note, a text, a container and a filter path on the model diagram.*

A **View, Annotate, Arrange** switch sits on the model diagram. In **Annotate** (Ctrl+Alt+N) you
add text, shapes, containers and notes beside tables from a tool rail or a right-click; select a
drawing to move, resize, copy or nudge it. Text and shapes are pinned to the nearest table and move
with it. **Group** starts from the tables you select. **Trace** lights up the shortest route
between two tables on Power BI's own relationship lines, and a shown trace is remembered per
layout.

**Arrange** (Ctrl+Alt+O) lays the open layout's tables out in one of five styles: **AE middle-out**
(the facts in the middle, the dimensions spreading out to both sides by how many steps they are
from a fact, the calendars in a row above the facts), **Star** (the dimensions on a ring around the
facts), **Left to right** (following the filter direction, the facts on the right), **Right to
left** and **Top to bottom**. Every style sets the measures tables apart in a column of their own
and the tables with no relationships in a grid of their own; with the **Read the semantic model
files** setting on, it also knows the marked date tables and the measure-only tables from the
model itself. **Fit to screen** (a checkbox on the
Arrange tab, off by default) folds a big model's (20 tables or more) long columns so the layout
comes out close to the diagram's shape. Dashed outlines preview where each table goes; **Apply** moves the tables in
Power BI, so saving the report keeps the layout, and **Put back** returns them. Arrange writes no
files.

Notes are saved in `<report>.model-notes.json` beside the `.pbip` (with
**Let Stencil write report files** on), so they travel with the project and Git, or they are kept
on this PC. Each new note records the name Power BI shows for your signed-in account and the
date, and both are saved with the notes. If the file changes under your edits, the tool asks
which notes to keep.

**Table layout** (on by default) adds box select, nudge, smart guides, snap to a dot grid and a
**Position and size** card for placing tables by hand; it has [its own page](table-layout.md).
