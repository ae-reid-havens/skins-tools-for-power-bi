[Back to the README](../../README.md) · [Model view tools](model-view.md)

# Table layout: box select, nudge, smart guides, snap and grid (Model view, on by default)

<p align="center"><img src="../../media/table-layout-v3.webp" alt="Table layout" width="800"></p>

*A box selecting three tables, the three moved together on the grid, Align and Distribute with a 40 px gap, a smart guide, a resize in grid steps and a free move with Alt.*

What the Model view diagram is missing for placing tables by hand: box select, nudge, smart
guides, and snap to a dot grid. It has no key: switch it in the menu's Model view group, whose
chevron opens its options, **Snap** (Off, 10 or 20 unit grid; 10 to start), **Show smart guides**
(on to start) and **Show grid** (off to start). It works in View; Annotate and Arrange keep the
diagram to themselves. To lay out every table at once, use [Arrange](arrange.md).

- **Box select.** Drag on the empty diagram: every table wholly inside the box is selected through
  Power BI's own selection, so the Properties pane and Power BI's own drag of the group follow. A
  table the box only crosses is left out. While you drag, the tables the box will take are
  outlined. **Shift**+drag adds, **Ctrl**+drag switches each table in or out, and **Esc** clears
  the selection.
- **Move several tables.** Drag any selected table and the whole selection moves with it, keeping
  its spacing.
- **Pan.** The empty-diagram drag selects now, so panning moves to **Space**+drag and the middle
  mouse button. The wheel is unchanged.
- **Nudge.** **Arrow** moves the selected tables 1 unit and **Ctrl+Arrow** 10. **Shift+Arrow** stays
  Power BI's resize.
- **Smart guides.** While you drag a table (or the selection), red lines show where its edges or
  center line up with another table's.
- **Snap.** With Snap on, the table you hold steps along the grid as it moves, or onto the guide
  it is near, and the other selected tables keep their spacing from it. Resizing a table by an
  edge or corner steps that edge to the grid too, never past the table's own size limits. Hold
  **Alt** during the drag or resize to move freely.
- **Grid.** A faint dot grid, the snap step apart, that pans and zooms with the diagram. It shows
  while you drag or resize a table with Snap on; **Show grid** keeps it on.

With tables selected, the [Position and size](position-and-size.md) card in Power BI's Properties
pane types exact positions and sizes, aligns and distributes them.

Every change goes through Power BI's own diagram code, so saving the report keeps it. Power BI's
Undo does not step back table moves. On a model over Power BI's table limit its All
tables layout cannot be moved, and a change there says so. Table layout writes no files.
