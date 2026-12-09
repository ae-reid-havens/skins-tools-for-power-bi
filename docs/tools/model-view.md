[Back to the README](../../README.md)

# Model view tools

Four tools work on Power BI's model diagram. A **View, Annotate, Arrange** switch sits on the
diagram: **View** is Power BI's own diagram, where Table layout and its Position and size card
help you place tables by hand; **Annotate** holds the notes; **Arrange** lays the tables out for
you.

| Tool | What it does | Key |
|-|-|-|
| [Notes and Trace](model-notes.md) | Notes, text, shapes and containers beside tables, and the route between two tables | Ctrl+Alt+N |
| [Arrange](arrange.md) | Lays out every table on the open layout in one of five styles | Ctrl+Alt+O |
| [Table layout](table-layout.md) | Moving tables by hand: box select, nudge, smart guides, snap to a dot grid | On by default, in View |
| [Position and size](position-and-size.md) | A card in the Properties pane that aligns, distributes and sizes the selected tables | With Table layout |

None of them writes model files. Arrange, Table layout and Position and size move tables through
Power BI's own diagram code, so saving the report keeps the layout. Notes are kept in a file of
their own or on this PC (see [Notes and Trace](model-notes.md)).
