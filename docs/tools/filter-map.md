[Back to the README](../../README.md)

# Filter map (Ctrl+Alt+F)

<p align="center"><img src="../../media/filter-map-v1.webp" alt="Filter map" width="800"></p>

*Each visual's filters by level, with the list on hover.*

A badge on every visual with its visual, page and report filters and its slicers and
cross-filters, spelled out on hover. Hover it for the list, with hidden and locked filters marked.
A menu (in the strip, and beside "Filters on this visual" in the Filters pane) hides, shows, locks
or unlocks every visual-level filter on the selected visual, on the page, or on every page. The map
updates by itself when a filter, slicer or cross-filter changes.

To read a visual's filters, the tool opens that visual's filter list out of sight. If that selects
the visual, your selection is put back. For a report saved as a Power BI project, the mod finds the
open report's `.pbip` by itself and each visual's own filters come from the saved report (see
[What it reads and keeps](../reference.md#what-it-reads-and-keeps)). Without project files, a visual's own filters are read once it is
selected, and **Read each visual** in the strip steps through the page for you.
