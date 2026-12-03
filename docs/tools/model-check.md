[Back to the README](../../README.md)

# Model check (Ctrl+Alt+M)

<p align="center"><img src="../../media/model-check-v1.webp" alt="Model check" width="800"></p>

*Badges on the Data pane rows, a finding's card, and the Rules card.*

Best practice rules for the report's semantic model, read from its saved files. It has 30 rules
from Microsoft's BPARules.json, one of its own (a date/time column shown as a date can hold a time
and miss its calendar table), rules stored in the model, and your Tabular Editor rules when
**Read my Tabular Editor Best Practice rules** is on. Objects marked to ignore a rule skip it.

Badges show on Data pane rows, Model view tables, fields and relationship lines, and Table view
column headers; a key mark shows relationship columns. Hover a badge for its card; click to pin
it. The card has **Copy fix** (a C# script to run in Tabular Editor) and **Open**. **Show in**, on
the Rules card and the menu, picks the views (Model and Table view by default).

Model check is read-only and never changes the model. Rules that need Tabular Editor (DAX
dependencies) are listed, not guessed. After you save, it checks again. It reads the model only
when the **Model check** setting is on (off by default).

Tabular Editor hints (on by default, one switch) show model features that Tabular Editor edits
best: table groups (a row over each group's tables in the Data pane), perspectives, object-level
security, translations and partitions. Changes made in Tabular Editor show after you save in Power
BI Desktop. The Tabular Editor tab in Help says what each tool can do.
