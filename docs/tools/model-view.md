[Back to the README](../../README.md)

# Model view: notes, Trace and Arrange (Ctrl+Alt+N, Ctrl+Alt+O)

![Model view notes](../../media/model-notes-v1.webp)

*A note, a text, a container and a filter path on the model diagram.*

A **View, Annotate, Arrange** switch sits on the model diagram. In **Annotate** (Ctrl+Alt+N) you
add text, shapes, containers and notes beside tables from a tool rail or a right-click; select a
drawing to move, resize, copy or nudge it. Text and shapes are pinned to the nearest table and move
with it. **Group** starts from the tables you select. **Trace** lights up the shortest route
between two tables on Power BI's own relationship lines, and a shown trace is remembered per
layout.

**Arrange** (Ctrl+Alt+O) lays the open layout's tables out in one of three styles by dragging them
in Power BI, with **Put back**. Notes are saved in `<report>.model-notes.json` beside the `.pbip` (with
**Let Stencil write report files** on), so they travel with the project and Git, or they are kept
on this PC. If the file changes under your edits, the tool asks which notes to keep.
