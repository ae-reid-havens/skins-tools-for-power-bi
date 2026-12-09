[Back to the README](../../README.md) · [Model view tools](model-view.md)

# Notes and Trace (Ctrl+Alt+N)

<p align="center"><img src="../../media/model-notes-v3.webp" alt="Model view notes" width="800"></p>

*A note, a text, a container and a filter path on the model diagram.*

**Annotate** is one of the three modes on the model diagram's **View, Annotate, Arrange** switch
(Ctrl+Alt+N). In it you add text, shapes, containers and notes beside tables from a tool rail or a
right-click; select a drawing to move, resize, copy or nudge it. Text and shapes are pinned to the
nearest table and move with it. **Group** starts from the tables you select.

**Trace** lights up the shortest route between two tables on Power BI's own relationship lines,
and a shown trace is remembered per layout.

Notes are saved in `<report>.model-notes.json` beside the `.pbip` (with
**Let Stencil write report files** on), so they travel with the project and Git, or they are kept
on this PC. Each new note records the name Power BI shows for your signed-in account and the
date, and both are saved with the notes. If the file changes under your edits, the tool asks
which notes to keep.

To lay the tables out for you, see [Arrange](arrange.md); to move them by hand, see
[Table layout](table-layout.md).
