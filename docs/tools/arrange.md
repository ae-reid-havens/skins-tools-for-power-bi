[Back to the README](../../README.md) · [Model view tools](model-view.md)

# Arrange (Ctrl+Alt+O)

<p align="center"><img src="../../media/arrange-v3.webp" alt="Arrange" width="800"></p>

*Four styles previewed on an 11-table layout, Card size set to Fit columns, then Apply in AE
middle-out on a 60-table layout.*

**Arrange** lays out every table on the open layout for you. Open it with Ctrl+Alt+O or the
**Arrange** mode on the model diagram's **View, Annotate, Arrange** switch. To move tables by hand
instead, use [Table layout](table-layout.md).

Pick a style on the Arrange bar:

- **AE middle-out:** the facts in the middle, the dimensions spreading out to both sides by how
  many steps they are from a fact, the calendars in a row above the facts.
- **Star:** the dimensions on a ring around the facts. Offered for models with three facts or
  fewer.
- **Left to right:** following the filter direction, the facts on the right.
- **Right to left** and **Top to bottom.**

Every style sets the measures tables apart in a column of their own and the tables with no
relationships in a grid of their own. With the **Read the semantic model files** setting on, it
also knows the marked date tables and the measure-only tables from the model itself.

Options on the Arrange bar, each remembered for you:

- **Card size:** **Keep** (to start), **Same height**, or **Fit columns**, which sizes each card to
  its columns and measures.
- **Align tables** (AE middle-out only, on to start): each column packs its tables level with what
  they link to; off, the columns stack from the top of the facts.
- **Fit to screen** (off to start): a big model's layout (20 tables or more) folds its long columns
  so it comes out close to the diagram's shape.
- **Show moves** (off to start): keeps the diagram in view while tables move, instead of covering
  it with the progress.

Dashed outlines preview where each table goes. **Apply** moves the tables in Power BI, so saving
the report keeps the layout, and **Put back** returns them; **Stop** ends a run before its next
move. Power BI's Undo does not step back table moves. Arrange writes no files.
