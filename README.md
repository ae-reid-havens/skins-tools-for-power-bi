# Skins & Tools for Power BI

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/banner-dark-v2.png">
    <img src="media/banner-light-v2.png" alt="Skins & Tools for Power BI: a Windhawk mod with 13 skins for Power BI Desktop and checks for report authors" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ae-reid-havens/skins-tools-for-power-bi/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/ae-reid-havens/skins-tools-for-power-bi?label=release&color=2b8a3e"></a>
  <a href="LICENSE"><img alt="License: CC BY-ND 4.0" src="https://img.shields.io/badge/license-CC%20BY--ND%204.0-3b6fd6"></a>
  <a href="https://windhawk.net"><img alt="A Windhawk mod" src="https://img.shields.io/badge/Windhawk-mod-8a5cf6"></a>
  <img alt="For Power BI Desktop" src="https://img.shields.io/badge/Power%20BI-Desktop-c7a000">
</p>

<p align="center"><b>Make Power BI Desktop look the way you want, and catch layout and design problems before your users do.</b></p>

<p align="center"><img src="media/skin-tools-v4.webp" alt="Layout QA and Colors staying on while the skin changes"></p>

<p align="center"><sub>Layout QA and Colors stay on while the skin changes.</sub></p>

A skin never changes your report. It covers the app around it (title bar, ribbon, panes, page tabs, status bar, the Table, Model, DAX query and TMDL views, dialogs), and the tools draw on top of the page. A tool changes a report only when you press its own button for that.

## Install

You need Windows, Power BI Desktop (installer or Microsoft Store build) and [Windhawk](https://windhawk.net).

1. In Windhawk, open **Explore** and search for "Skins & Tools for Power BI", or open [the mod's page](https://windhawk.net/mods/pbid-tweaks).
2. Click **Install**.
3. Restart Power BI Desktop. Press **Ctrl+Alt+K** for the menu, or pick a skin at the right end of the **View** ribbon.

The catalog can be a version behind the [latest release](https://github.com/ae-reid-havens/skins-tools-for-power-bi/releases/latest). To install the newest version by hand, download `pbid-tweaks.wh.cpp` from the release. In Windhawk, choose **Create a New Mod**, replace everything in the editor with the file's contents, click **Compile Mod**, then **Exit Editing Mode** and restart Power BI Desktop.

Windhawk treats the catalog copy and a copy installed by hand as two separate mods. Keep only one of them turned on: when you switch, turn the other one off first.

## What it adds

Grouped the way the menu groups them, with the four Model view tools together at the end ([overview](docs/tools/model-view.md)). Each picture opens a page with everything about that tool.

<table>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/skins.md"><img src="media/skins-v4-thumb-v3.webp" width="100%" alt="Skins"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/menu-and-rail.md"><img src="media/view-rail-v4-thumb-v3.webp" width="100%" alt="Menu and view rail"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>LOOK</sub><br><b><a href="docs/tools/skins.md">Skins</a></b><br>13 skins for the title bar, ribbon, panes, page tabs and every view. Your report keeps its own theme.</td>
<td width="50%" valign="top"><sub>LOOK</sub><br><b><a href="docs/tools/menu-and-rail.md">Menu and view rail</a></b><br>Every tool in one menu, and your pinned tools at the bottom of Power BI's view rail.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/stencil.md"><img src="media/stencil-v4-thumb-v3.webp" width="100%" alt="Stencil"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/layout-qa.md"><img src="media/layout-qa-v4-thumb-v3.webp" width="100%" alt="Layout QA"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>PLAN</sub><br><b><a href="docs/tools/stencil.md">Stencil</a></b><br>Block out a page on the grid from templates, then turn the blocks into visuals or a background.</td>
<td width="50%" valign="top"><sub>LAYOUT</sub><br><b><a href="docs/tools/layout-qa.md">Layout QA</a></b><br>A grid and a label on every visual, with edges and gaps a few pixels off marked. Fix moves them into line.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/filter-map.md"><img src="media/filter-map-v4-thumb-v3.webp" width="100%" alt="Filter map"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/theme-check.md"><img src="media/theme-check-v4-thumb-v3.webp" width="100%" alt="Theme check"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/filter-map.md">Filter map</a></b><br>Which filters reach which visual, with hide, show, lock and unlock for many at once.</td>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/theme-check.md">Theme check</a></b><br>Visuals formatted away from the report theme, and what the theme would have set.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/colors.md"><img src="media/colors-v4-thumb-v3.webp" width="100%" alt="Colors"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/color-vision.md"><img src="media/color-vision-v4-thumb-v3.webp" width="100%" alt="Color vision"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/colors.md">Colors</a></b><br>Colors off your palette and text below accessible contrast, on every visual.</td>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/color-vision.md">Color vision</a></b><br>Series colors that merge for readers with a color vision deficiency, with safer ones to copy.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/reading-check.md"><img src="media/reading-check-v4-thumb-v3.webp" width="100%" alt="Reading check"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/bookmarks.md"><img src="media/bookmarks-v4-thumb-v3.webp" width="100%" alt="Bookmarks"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/reading-check.md">Reading check</a></b><br>Overlapping visuals without Maintain layer order, and header icons against your defaults.</td>
<td width="50%" valign="top"><sub>CHECK</sub><br><b><a href="docs/tools/bookmarks.md">Bookmarks</a></b><br>What each bookmark sets, inside Power BI's own Bookmarks pane, outlined on the page.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/interactions.md"><img src="media/interactions-pane-v4-thumb-v3.webp" width="100%" alt="Interactions"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/badges-and-dock.md"><img src="media/focus-dock-v4-thumb-v3.webp" width="100%" alt="Badges and the dock"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>WHILE EDITING</sub><br><b><a href="docs/tools/interactions.md">Interactions</a></b><br>Filter, Highlight and None for every visual from the Selection pane, hidden ones included.</td>
<td width="50%" valign="top"><sub>EVERY CHECK</sub><br><b><a href="docs/tools/badges-and-dock.md">Badges and the dock</a></b><br>One row of badges per visual, and a tab per tool when several checks are on.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/model-notes.md"><img src="media/model-notes-v3-thumb-v3.webp" width="100%" alt="Notes and Trace"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/arrange.md"><img src="media/arrange-v3-thumb-v3.webp" width="100%" alt="Arrange"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>MODEL VIEW</sub><br><b><a href="docs/tools/model-notes.md">Notes and Trace</a></b><br>Notes, text, shapes and containers beside tables, and the route between two tables.</td>
<td width="50%" valign="top"><sub>MODEL VIEW</sub><br><b><a href="docs/tools/arrange.md">Arrange: lay out the whole model</a></b><br>Every table on the layout placed in one of five styles, previewed first, put back in one click.</td>
</tr>
<tr>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/table-layout.md"><img src="media/table-layout-v3-thumb-v3.webp" width="100%" alt="Table layout"></a></td>
<td width="50%" valign="bottom" align="center"><a href="docs/tools/position-and-size.md"><img src="media/position-and-size-v3-thumb-v3.webp" width="100%" alt="Position and size"></a></td>
</tr>
<tr>
<td width="50%" valign="top"><sub>MODEL VIEW</sub><br><b><a href="docs/tools/table-layout.md">Table layout: box select, snap to grid</a></b><br>Move tables by hand: box select, move several at once, nudge, smart guides and a dot grid to snap to.</td>
<td width="50%" valign="top"><sub>MODEL VIEW</sub><br><b><a href="docs/tools/position-and-size.md">Position and size: align, distribute, size</a></b><br>Exact X, Y, W and H for the selected tables, Align, Distribute by a gap, and Same width or height.</td>
</tr>
</table>

Also: a searchable [page list](docs/tools/page-list.md) on the page arrows (Ctrl+Alt+P), and a few [extras](docs/reference.md#extras) for fun.

## Where your settings live

Your skin, switches and tool settings, Stencil blocks, templates and removed pages, viewer choices (folded menu sections, the last help tab) and Model view notes kept on this PC are saved in the mod's own storage folder, in a folder for your Windows user that only you, SYSTEM and Administrators can read. Since 1.10 they no longer live in Power BI's browser storage, so a repair or reinstall of Power BI keeps them. Versions before 1.10 kept them in Power BI's localStorage; the first start of 1.10 moves them over and deletes each old copy only after the new file was written and read back.

Disabling the mod keeps them for next time. **Uninstalling the mod, or resetting Windhawk, deletes the mod's storage folder and your settings with it.** Before you uninstall, open the help panel (Ctrl+Alt+H, or Help and keys in the menu) and click **Export my data** at the bottom: it saves everything as one JSON file where you choose in a Save dialog (Documents the first time).

A few keys can still be written to Power BI's browser storage, and only while they are needed: each change waits in `pbid-store-pending-<view>` until the mod confirms it (so it survives Power BI closing or crashing first), and when the mod's storage cannot take a value for a session, that value is kept in 1.9's old key with a `pbid-store-fallback-<key>` mark beside it. The next start that has the mod's storage folder moves what they hold over and removes them. A value over the storage size cap stays in the old key until it is small enough. Any left at the moment you uninstall stay in Power BI's browser profile.

## Documentation

- [Every tool](docs/README.md): one page each, with its clip, what it marks and how to use it
- [Reference](docs/reference.md): keys, settings, what the mod reads and keeps, privacy, and what to do when something looks wrong
- [Changelog](CHANGELOG.md): what changed in each release
- [Contributing](CONTRIBUTING.md): bug reports and ideas

## License

CC BY-ND 4.0 from version 1.0.1, see [LICENSE](LICENSE). Use it, at work too, and share unchanged copies, as long as you credit Reid Havens and link the license. Modified or rebranded versions may not be shared. Version 1.0.0 was released under the MIT License.

The skin names and the "Skins & Tools for Power BI" name belong to this project. Power BI is a trademark of Microsoft; this project is not affiliated with or endorsed by Microsoft.
