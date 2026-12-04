[Back to the README](../../README.md)

# Layout QA (Ctrl+Alt+G)

<p align="center"><img src="../../media/layout-qa-v3.webp" alt="Layout QA" width="800"></p>

*The grid, the labels and the red marks on a page with a few edges out of line.*

A grid and rulers in report pixels over the page, and a label on every visual with its type,
position and size. Red marks an edge a few pixels off a line other visuals share, a gap almost the
same as the page's usual gap, or a visual past the page edge; a dashed guide shows where the edge
belongs. Amber marks an edge off the grid, which is what Snap to grid keeps. The strip under the
page has the counts, a grid picker (4, 8, 10, 16 or 20 px) and the grid check switch.

Hover a label for the visual's card: its figures, each finding in words, and the value that fixes
it. Click a label to copy `x, y, w, h`; Shift+click copies the suggested values, ready for the
Format pane. Hover a visual for its distance to the nearest neighbor or the page edge in each
direction, and the edges it shares with others.

**Fix:** a card with a red or amber mark has a Fix button that moves the visual to its suggested
position and size, written into that visual's own file (with **Let Stencil write report files** on
and your allow once for the report; otherwise it copies the values). The card names the file by its
path, and its Apply button is the confirm step. When the report may hold changes not saved yet, the
button reads **Save and apply**: it saves the whole report first. Nothing is saved otherwise. **Fix
all on this page** does every safe fix in one write, after a card that lists each one with its file. A fix that would run past the page edge or overlap another visual more is
never offered, and the card says why.
