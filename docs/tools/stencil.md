[Back to the README](../../README.md)

# Stencil (Ctrl+Alt+S)

<p align="center"><img src="../../media/stencil-v3.webp" alt="Stencil" width="800"></p>

*Drawing a page layout as blocks before building it.*

<p align="center"><img src="../../media/stencil-templates-v3.webp" alt="Stencil templates and scrims" width="800"></p>

*Starting a page from a template with scrims, then framing two blocks in a scrim of their own.*

A see-through mock-up layer on the report page, for laying a page out before you build it. **Edit**
turns the page into a drawing surface: pick a type (card, column, bar or line chart, table,
slicer, title, text), drag to draw a block or click for its usual size, drag to move, pull a
handle to resize. Edges snap to the Layout QA grid and to the edges of visuals and other blocks.
While you edit, the page takes no clicks; **Done** or Esc gives them back. Blocks are saved per
report and page.

You can also start from a template. The gallery has ten built-in templates in three groups, each
with or without scrims, plus your own templates and the older layouts. **Build** can save your
blocks as a template.

A scrim is a colored shape behind blocks. Select the blocks, then **Frame** them (Ctrl+G) to make
a scrim with its own color, padding, corners and border. A gap setting snaps blocks one, two or
three grid steps apart. Scrims are drawn as one page background image.

**Convert to visuals** turns the blocks into real visuals with no fields, titled with their
labels, in the report project folder. With **Let Stencil write report files** on (off by default),
Stencil adds the files itself, after you allow it once for the report and click Add to report on a
card that lists every file by its path. With it off, Stencil copies a
PowerShell script that writes the same files (new files only): save the report, paste the script
into PowerShell, then click **Apply external changes** in the bar Power BI shows. Convert never
overwrites a visual file that exists. **Copy page into stencil** turns the page's visuals (and
groups) into blocks for a redesign, and **Copy as SVG** puts the blocks on the clipboard at report
size, ready for Figma.

After the build, a scrim that no longer fits its visuals is outlined on the page. **Refit scrims**
fits them all, and **Edit scrims** moves or resizes any scrim on the page. Both write the
background image again (with the setting on) after the same allow and a card that names the image
file. When the report may hold changes not saved yet, the card's button reads **Save and
continue**: it saves the whole report, then writes. **Cancel** saves and writes nothing.

When you remove a blocks page, its blocks go to a trash. **Restore** in the Build menu brings them
back. Nothing is deleted automatically.
