[Back to the README](../../README.md)

# Stencil (Ctrl+Alt+S)

<p align="center"><img src="../../media/stencil-v3.webp" alt="Stencil" width="800"></p>

*Drawing a page layout as blocks before building it.*

A see-through mock-up layer on the report page, for laying a page out before you build it. **Edit**
turns the page into a drawing surface: pick a type (card, column, bar or line chart, table,
slicer, title, text), drag to draw a block or click for its usual size, drag to move, pull a
handle to resize. Edges snap to the Layout QA grid and to the edges of visuals and other blocks.
While you edit, the page takes no clicks; **Done** or Esc gives them back. Blocks are saved per
report and page.

You can also start from a template. The gallery has ten built-in templates in three groups, each
with or without [scrims](scrims.md), plus your own templates and the older layouts. **Build** can
save your blocks as a template.

**Convert to visuals** turns the blocks into real visuals with no fields, titled with their
labels, in the report project folder. With **Let Stencil write report files** on (off by default),
Stencil adds the files itself, after you allow it once for the report and click Add to report on a
card that lists every file by its path. With it off, Stencil copies a
PowerShell script that writes the same files (new files only): save the report, paste the script
into PowerShell, then click **Apply external changes** in the bar Power BI shows. Convert never
overwrites a visual file that exists.

**Copy page into stencil** turns the page's visuals (and groups) into blocks for a redesign, and
**Copy as SVG** puts the blocks on the clipboard at report size, ready for Figma.

When you remove a blocks page, its blocks go to a trash. **Restore** in the Build menu brings them
back. Nothing is deleted automatically.

Colored backgrounds behind groups of blocks, and fitting them after the build, are on their own
page: [Scrims](scrims.md).
