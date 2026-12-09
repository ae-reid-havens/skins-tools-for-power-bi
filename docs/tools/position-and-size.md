[Back to the README](../../README.md) · [Model view tools](model-view.md)

# Position and size card (Model view, with Table layout)

<p align="center"><img src="../../media/position-and-size-v3.webp" alt="Position and size card" width="800"></p>

*Three selected tables lined up with Align left and spaced with Distribute down at a 40 px gap.*

A **Position and size** card in Power BI's Properties pane whenever tables are selected on the
model diagram. It comes with [Table layout](table-layout.md) and is there while Table layout is
on.

- **X, Y, W and H** in px, applied to every selected table. Values that differ show Mixed.
- **Align** left, center, right, top, middle or bottom.
- **Distribute** across or down, by the **Gap (px)** you type (the exact space between neighbors)
  or, with the gap empty, evenly between the first and last table.
- **Same width** and **Same height** follow the first table selected.

Every change goes through Power BI's own diagram code, so saving the report keeps it. Power BI's
Undo does not step back table moves. The card writes no files.
