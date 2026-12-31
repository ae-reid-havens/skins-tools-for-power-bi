# Changelog

## 1.10.3

One fix from the Windhawk catalog review.

### Fixed

- **Turning the mod off now undoes it in every Power BI window,** including one where Windows refuses the usual way in. Before, such a window kept the mod's page tools until Power BI restarted.

## 1.10.2

Small fixes from the Windhawk catalog review.

### Fixed

- **An export saved after a long wait in the Save dialog now says "Saved".** Before, a save made more than 10 minutes after the click wrote the file without a message.
- **If Windows can't put an export in place of the file you chose to replace, the message names the file that holds it,** so the export isn't lost.
- **Turning the mod off closes only the Save dialog,** not other windows on its thread.
- **The README says that a value too large for the mod's storage stays in Power BI's browser storage** until it is small enough.

## 1.10.1

Export my data asks where to save, and two fixes from the Windhawk catalog review.

### Changed

- **Export my data opens a Save dialog** that starts in Documents, so you choose where the file goes. Cancel saves nothing.

### Fixed

- **Turning the mod off while a Power BI window or dialog is closing no longer risks a crash.** The mod now waits for that close to finish before it unloads.
- **The README lists what Skins & Tools can still keep in Power BI's browser storage,** and when each key is removed.

## 1.10.0

Your Skins & Tools data moves to the mod's own storage, and Theme check and Header check read Power BI's style presets.

### Changed

- **Your settings, Stencil blocks, templates, viewer choices and PC notes are saved in the mod's own storage, not in Power BI's browser storage.** A repair, reinstall or reset of Power BI's browser profile keeps them, and large Stencil work no longer runs into the browser's storage limit. The first start moves what 1.9 saved and deletes each old copy only after the new file was written and read back.
- **Several Power BI windows follow each other's changes** (skin, switches, Stencil blocks, templates) within a few seconds, and two windows editing different reports both keep their work.

### Added

- **Export my data** at the bottom of the help panel saves your settings, Stencil blocks, templates, removed pages, viewer choices and PC notes as one JSON file in your Documents folder. Use it before you uninstall the mod: uninstalling removes the mod's storage folder. It also shows how many values from an older version were kept aside because a newer one was already saved.

### Fixed

- **A closed Power BI window or dialog no longer keeps a timer and a window of the mod's running for the rest of the session.** The mod now lets go of a web view when Power BI closes it.
- **Theme check compares each visual with the style preset it uses.** The preset the visual chose (or its type's default preset, else Base) comes first, then the theme's style for the type and for every visual. A data label turned off by hand on a chart whose preset turns labels on is now a difference. Each theme value on the card names where it came from (the preset, the theme's style for the visual type, or its style for all visuals), and the card's last line names the preset the visual was compared with. A preset the theme does not have counts as Base.
- **Theme check says when it reads the last save.** Formatting changed since the last save shows after you save, and the card says so.
- **The style preset choice itself is no longer listed as a setting,** so it never shows as a difference or as unlike most of the page.
- **Header check reads the header settings of the visual's style preset** and reports them as the theme's.

## 1.9.2

New recordings of the tools, and help pages that match the current build.

### Changed

- **The README and help pages show the current build.** Sixteen clips are recorded again, with the Analytic Endeavors group on the View ribbon, Bookmarks' page cards and icons, and Stencil's scrim bar.
- **The menu and view rail page describes the Analytic Endeavors group** and the setting that hides it, and says a tool that is on is lit like Power BI's own buttons.
- **The Scrims page describes selecting a block inside a scrim,** the **‹ Block** button, and the Edit scrims bar under the page with Stencil's color menu.

### Fixed

- **In Model view's Annotate, a relationship line takes clicks only where it is drawn.** Today Power BI already limits a line's clicks to its stroke; this keeps the inside of a bend clickable if that ever changes.

## 1.9.1

### Changed

- **The mod's description of Bookmarks matches what it does now:** the inspector in Power BI's own Bookmarks pane, its page cards, icons and "2 of 6" group headings, and the breakdown on each row's glyphs.

## 1.9.0

The Bookmarks pane shows each page as a card, and icons tell pages, groups and bookmarks apart.

### Added

- **By page shows each page as a card.** A page's heading and its bookmarks sit in one box that runs nearly to the pane's edges, so names keep their room.
- **Icons on every row:** a page on each heading, a folder on each group and a bookmark on each bookmark, with the names lined up.
- **A group with bookmarks on several pages shows on each of them,** headed with that page's share ("2 of 6") and its bookmarks there under it. Folding it on any page folds the whole group; its first heading keeps Power BI's rename and More options.

### Changed

- **A bookmark's glyphs and the caret that opens what it carries are one button** at the right of the row, with one highlight. The caret shows while you point at the row.
- **More options takes less room,** leaving more of each name.

### Fixed

- **Stencil blocks deleted from a copied report stay deleted.** A report folder copied from another one takes that report's blocks once; emptying the copy used to bring them back after Power BI restarted.

## 1.8.3

Fixes to selecting scrims in Stencil, to the Edit scrims bar, and to clicking drawings in Model view.

### Fixed

- **A click on a block in Stencil selects the block,** also when its scrim wraps other blocks. The block's **Scrim** button selects the scrim, and the scrim's bar now starts with a **‹ Block** button that goes back to the block.
- **The Edit scrims bar no longer sits on top of Stencil's strip.** It takes the strip's place under the page, and the strip comes back when the editor closes, so its Edit scrims and Refit buttons can no longer throw away or overwrite your edits.
- **Edit scrims offers every scrim color,** with the same menu as Stencil: theme colors, light tints, neutrals and a hex box.
- **Esc in an Edit scrims x, y, w or h box puts the value back** instead of closing the editor without asking.
- **Stencil's "scrims off" count stays right** while Edit scrims is open.
- **The x, y, w and h boxes' arrows match the bar,** dark or light in every skin and in Power BI's own look, and no longer cover the numbers.
- **Drawings among related tables take clicks in Annotate.** Power BI's layer of relationship lines covered them, so a group frame or shape inside it could not be selected, moved or right-clicked. The lines still take their own clicks.

## 1.8.2

A setting to hide the Analytic Endeavors group, and a readme that starts with what the mod does.

### Added

- **Advanced > Hide the Analytic Endeavors group,** a new setting, off by default. Turn it on to hide the group with Our website and More free tools on the View ribbon. Restart Power BI after changing it, as with every setting.

### Changed

- **The mod's readme opens with what the mod does;** the Visit analyticendeavors.com button and the note about Analytic Endeavors follow it.
- **The mod lists analyticendeavors.com as its homepage** in Windhawk.

## 1.8.1

A fix to the readme's button, so this version can go into Windhawk's catalog.

### Fixed

- **The Visit analyticendeavors.com button in the mod's readme now uses an image stored in this repository,** because Windhawk's catalog accepts images only from GitHub and Imgur.

## 1.8.0

An Analytic Endeavors group on the View ribbon, with links to our website and our other free tools.

### Added

- **An Analytic Endeavors group sits after Skins on the View ribbon,** with two small buttons: **Our website** and **More free tools**. Each opens analyticendeavors.com in your default browser. Nothing is sent until you click one.

## 1.7.3

A Filter map card opened just after a redraw shows where its filters come from.

### Fixed

- **A Filter map card opened right after the page redraws keeps its slicer and cross-filter sources.** When a redraw kept a badge as it was, a card opened within the next moment could list those rows without their numbered pins or the "from ... (a click)" text, while the outlines on the page were right.

## 1.7.2

Steadier Filter map badges and cards, and a clean Drawings panel in Model view.

### Fixed

- **Filter map badges no longer blink when you first hover them on a page.** Each redraw used to rebuild every badge and its row while the page's filters were still being read. A badge whose content has not changed now stays as it is, and one whose content changed is redrawn at once.
- **Moving from a held card to another badge shows that badge's card and outlines,** such as the slicer behind a filter. Before, the next card could open without outlining its sources. Closing a card with Esc, or opening another tool, no longer opens the next badge's card, and a color swatch with its own tip keeps it.
- **Opening the Drawings list in Model view no longer leaves a black band** above the panel. The panel docks below the diagram as before, and the space above it takes the diagram's own background color.

### Changed

- The small tab that joined each badge row to its visual is gone; hovering a badge still outlines its visual.

## 1.7.1

Writes ask before they save, list every file, and the copies they keep no longer pile up.

### Changed

- **No tool saves the report on its own.** Refit scrims, Edit scrims' Save background and Layout QA's Fix used to press Power BI's Save when the report might hold unsaved changes. Now their card says so, and the button reads **Save and continue** (Layout QA: **Save and apply**): it saves the whole report, every change and not only this one, then writes. **Cancel** saves and writes nothing. With "Let Stencil write report files" off, nothing is saved: the script is copied, with a reminder to save before you run it.
- **Refit scrims and Edit scrims ask like Convert does.** The allow card the first time for a report, then a card that names the image file. The allow is shared by Convert, the scrims and Layout QA's Fix, and Fix asks for it too.
- **Every write card lists every file** by its path in the report folder (changed files first, in a box that scrolls), where Convert's card counted visuals and images. Layout QA's Fix and Fix all name each `visual.json` by its full path.
- Write cards open beside the button you clicked, or in the middle of the window when there is none, and no button takes the focus when one opens.
- Convert still refuses while the report has unsaved changes ("Save the report first"), as before.
- The README, the tool pages and the mod's page now say that a new Model view note records the name Power BI shows for your signed-in account and the date, saved with the notes.
- README clips re-recorded in the AE skin at one 16:10 size, with 16:10 tiles.
- The setting that reads the semantic model files is now named **Read the semantic model files** (off by default, as before); Arrange tables uses it to place the marked date tables and the measure tables.

### Fixed

- **Copies in the mod's storage folder are bounded.** Copies are kept 7 days (100 folders at most), and the newest 20 always stay; older ones are deleted when the mod starts reading the report and after each write. The mod deletes only its own copy folders, never through a link. Model view notes are copied only when the file changed since the mod last wrote it, not at every pause in typing. A write that fails part way and cannot put everything back keeps its copies in a folder ending in `-kept` (or marked with a `KEEP.txt` when it cannot be renamed), which is never deleted.
- **Save and continue writes only once the save has landed.** If Power BI's save has not been read back within the wait, nothing is written and the toast says "The save has not finished"; a second try with still nothing saved goes ahead (Power BI writes nothing when there is nothing to save). A refusal right after the save is retried once, only for the same report and page, after a read of the files, with the file made again from that read.
- **Keys in Edit scrims' write card stay with the card:** Esc closes the card (not the editor), and the arrows no longer nudge a scrim behind it. Closing the editor closes its card.
- Layout QA's card shows the exact `visual.json` path Fix writes, also when a folder is named apart from the visual's name.
- The mod deletes old copies through a held handle at each level, so a folder cannot be swapped for a link while it is being emptied, and it runs the start-up cleanup after the first read of the report.
- **The Position and size card's tooltips say px,** matching the Gap (px), X (px), Y (px), W (px) and H (px) labels, as do help and the docs.
- The README, the mod's readme and help describe what the write tools do, the allow, the cards and the copies.
- The mod's source names the headers it uses (`<cwchar>`, `<cstdio>`, `<cstdlib>`).

### Removed

- Model check is withdrawn for now.

## 1.7.0

Table layout for placing tables by hand, and a rebuilt Arrange.

### Added

- **Table layout (in Model view, on by default):** what the diagram lacks for placing tables by hand. Drag on the empty diagram to box select; Shift adds and Ctrl switches tables in or out. Arrow keys nudge 1 unit and Ctrl+Arrow 10. Red smart guides show where a table's edges or center line up with another's. Snap steps a table along a 10 or 20 unit grid as you move or resize it, live, and Alt moves freely. A dot grid appears while you drag or resize, and **Show grid** keeps it on. Panning moves to Space+drag and the middle mouse button.
- **Position and size card:** in Power BI's Properties pane whenever tables are selected. X, Y, W and H apply to every selected table. Align left, center, right, top, middle or bottom; Distribute across or down by an exact gap you type, or evenly with the gap empty; Same width and Same height.
- **Arrange, Top to bottom and Right to left:** two more styles beside AE middle-out, Star and Left to right.
- **Arrange, Apply:** one step moves every table into place; Put back still returns them.
- **Arrange, Fit to screen:** a checkbox on the Arrange tab, off by default. On a model of 20 tables or more it folds long columns so the layout comes out close to the diagram's shape.
- **Arrange, measures column and a grid for lone tables:** in every style, measures tables sit in a column of their own and tables with no relationships in a square grid beside it.
- **Arrange, Align tables:** AE middle-out only, on by default. Each column packs its tables level with the tables they link to.
- **Arrange, Card size:** Keep, Same height or Fit columns, for the tables after they are placed.

### Changed

- **A tool that is on is lit like Power BI's own buttons.** This replaces 1.6.0's quiet tile: the rail icon takes the selected color, flat, with no box or ring.
- **Rail icons are centered** in their buttons in every skin (they sat 0.6 px right and 1.5 px low).
- **AE middle-out has its own layout:** the facts in one column, the calendar stacked above them, and a table linked only to a calendar beside it. A calendar may look up a table, and a one to one extension sits one level farther out.
- **Star is offered for models of 3 facts or fewer.** On a bigger model its chip is grayed out with a tooltip, and AE middle-out lays the model out.
- Help and the README describe Table layout and the new Arrange options.

### Fixed

- Arrange no longer spreads AE middle-out's tables far apart, and no longer leaves the tables with no relationships in one row along the bottom.
- A measures table is recognized only when it has measures and at most one visible column, so a field parameter table goes to the grid.

## 1.6.0

Everything since 1.2.2. Versions 1.3 to 1.5 were built but not released on their own, so their changes are listed here.

### Added

- **View rail:** a block at the bottom of Power BI's left view rail with your pinned tools and a Tools button that opens the menu beside the rail. Pin from the menu; right-click a pin to turn it off, move it or unpin it; drag to reorder. A tool that is on shows a quiet tile, and one that does not work in the open view is dimmed with a tooltip saying where it works.
- **Bookmarks (Ctrl+Alt+B):** an inspector inside Power BI's own Bookmarks pane. It adds search, a This page only switch and a heading per page, glyphs for what each bookmark carries, and a breakdown under the row with only what it sets. Selecting a bookmark outlines its visuals on the page: dashed amber where it hides, solid green where it shows, and a blue "sets" tag on each slicer it sets. "Only outlines it" makes a click inspect without applying. Read-only.
- **Color vision (Ctrl+Alt+V):** a badge on each visual whose series or category colors merge for readers with deuteranopia, protanopia or tritanopia, with replacements from the report theme or the Okabe-Ito set to copy, and a switch that simulates the whole page.
- **Page list:** right-click the Previous or Next page arrows, or press Ctrl+Alt+P, for a searchable list of pages with First page and Last page. Shift+right-click still opens Power BI's own list.
- **Layout QA Fix:** writes a marked visual's suggested position into its own file (position and size only), with "Let Stencil write report files" on.
- **Model view modes:** a View, Annotate and Arrange switch on the diagram. Arrange (Ctrl+Alt+O) lays the open layout's tables out in one of three styles by dragging them in Power BI, with Put back. Annotate (Ctrl+Alt+N) has a tool rail, an edit bar and a bottom panel; drawings can be selected, moved, resized, copied and nudged; Group starts from the tables you select.
- **Trace:** click a start table and an end table to light up the shortest route over the layout's relationships, on Power BI's own lines. A shown trace is remembered per layout.
- Model check (since withdrawn).
- **Reading check (Ctrl+Alt+R):** warns on every visual that another visual overlaps while Maintain layer order is off, and checks header icons against AE defaults or the report's theme. Two card buttons, "Turn header off" and "Turn on Maintain layer order", press Power BI's own Format pane switches.
- **Model view notes (Ctrl+Alt+N, in Model view):** text, shapes and containers on the diagram, notes beside tables, and traces, in Annotate or from a right-click. Text and shapes are pinned to the nearest table and move with it. Notes are saved in `<report>.model-notes.json` beside the .pbip (with "Let Stencil write report files" on), so they travel with the project and Git, or kept on this PC. A file changed under your edits asks which notes to keep.
- **Stencil templates:** a gallery of ten templates in three groups (Overview, Detail, Compare), each with or without scrims, plus your own and the older layouts.
- **Stencil scrims:** select blocks (Shift+click, Shift+drag a box, Ctrl+A) and Frame them (Ctrl+G) into a scrim with its own fill, padding, corners and border. A gap setting snaps blocks one, two or three grid steps apart. Convert to background draws the scrims as one page background image.
- **Stencil writes the files itself** when the new setting "Let Stencil write report files" is on (off by default): Convert to visuals and Convert to background add their files after a card that lists them. Changed files are copied to the mod's storage folder first and written only if Power BI has not saved them since. With the setting off, Stencil copies the PowerShell script as before.
- **Scrims after the build:** a scrim that no longer fits its visuals is outlined on the page with how far it is off. Refit scrims fits them all; Edit scrims moves or resizes any scrim on the page and writes the background image again. Unsaved changes are saved first.
- **Interactions in the Selection pane:** with Edit interactions on, every row gets Filter, Highlight and None. A group row sets each visual in it, an All visuals row sets every shown visual, and Show hidden outlines hidden visuals on the page.
- **Interactions on hidden visuals:** a hidden visual is set from its row, or from the icons on its outline, without unhiding it. It shows for about a second while its icon is pressed, then hides again.
- **Fun and Sounds side menus:** "Did you know facts" puts a random Power BI fact in the publish dialog; Publish done plays a chime or a wah-wah when a publish ends; Refresh done plays a sound when a refresh finishes. Sounds stay off by default.

### Changed

- **Tools menu:** two columns under group headers (Plan, Layout, Check, While editing, Model view). Every row ends in the same slot, so shortcuts and pins line up.
- Page switches are fast again with the mod loaded: six page switches took 7 to 9 s of style work before and 0.2 s now.
- Changing one Windhawk setting changes only that setting. Before, any change reset every choice kept in Power BI, including the skin and pins.
- With no skin, the menu, tooltips, toasts, panels and Help follow Power BI's Light and Dark modes through Power BI's own colors.
- One keyboard focus ring for every control the mod adds, copied from Power BI's.
- "Keep this view light" is now "Power BI's own look".
- A fault in the mod is caught and logged instead of raising Power BI's error dialog.
- Check badges show severity by color and words, without the F, T and C tool letters; focus-mode dots keep the letter.
- Tips and cards stay on screen: they open where they fit and scroll when they do not.
- Shorter, plainer text in menus, cards, tips and help.
- Text on the skin's accent color is black or white, whichever contrasts.
- Pop-ups no longer close on the mod's own scripted events or when the pointer leaves the window.
- Interactions reads Power BI's icons in any display language.
- The release ships one readable mod file; the minified copy is gone.
- A blocks page that was removed keeps its blocks in a trash, with Restore in Stencil's Build menu. Nothing is deleted automatically.
- Convert on a page that is not saved yet waits for the save instead of failing.

### Fixed

- Office icons keep their own colors under a skin. In Dark mode, Blue Hills drew the Power Automate icon in a pale tint (2.35:1); it now shows Power BI's blue.
- Stronghold's Minimize button reads clearly (2.48:1 before).
- Overlays, rails, the dock and pinned cards hide while the File menu is open.
- Arrange could leave a table halfway with Model check (since withdrawn) on; each step now waits for its frame and a second pass fixes any table not in place.
- Visuals inside groups pair with their saved files at every zoom.
- Stencil's strip no longer greys the page behind the template gallery.
- Visuals inside groups read exactly where Power BI draws them, at every zoom.
- Badge cards survive Power BI redrawing the visual under them.
- Phosphor Terminal skin: "Require single selection" stays on one line in filter cards.

## 1.2.2

Answers the two functionality notes in the Windhawk catalog's review of 1.2.1.

### Changed

- Chaos Mode's fake crash screen: a plain key now only dismisses it, so Delete no longer removes the selected visual and an arrow key no longer nudges it. A key with Ctrl, Alt or Win still dismisses it and does its usual job (Ctrl+S still saves), and a click still dismisses it.

### Fixed

- Filter map notices Ctrl+Z and Ctrl+Y on every keyboard layout, Cyrillic and Greek included, and also when Ctrl is let go before the Z or Y key comes up.
- Theme check and Filter map find visuals inside groups: a grouped visual's saved position, which is relative to its group, is now read as its place on the page, nested groups included. Stencil keeps grouped blocks where they are, and a shape is matched to its saved file again.

## 1.2.1

Answers the Windhawk catalog's second review of 1.2.0.

### Changed

- Disabling or updating the mod with Power BI open never keeps it loaded. Before, when WebView2 still held one of the mod's handlers, a file call was still running, or a hand-over window was left 15 seconds after a disable, the mod stayed in Power BI until it closed, and an update then loaded a second copy beside it. Now each web view's thread is reached through the mod's own window on that thread, and the disable waits up to two minutes for the rest, then lets Windhawk unload the mod.
- Chaos Mode, the Easter egg, shows a small note at the bottom of the window for as long as it is on: press Esc twice, or type the code again, to leave it.
- The sounds of Chaos Mode and of the Begin-menu programs play only when Skin sounds is on (off by default), like the mod's other sounds.
- Filter map reads the visuals again only after a click or key on the report canvas, in the Filters pane or in the Bookmarks pane, or an undo or redo (Ctrl+Z, Ctrl+Y, Power BI's Undo and Redo buttons), instead of after any click anywhere. The ribbon, the Format, Visualizations, Fields and Selection panes and saving no longer start a pass. Changes in the Filters pane, and new files after a save, still refresh it.
- The readme describes Chaos Mode as a mode that stays on until you leave it, says how to leave it, mentions its crash screen on pages with pie or donut charts, and says its sounds follow Skin sounds. "What it reads and keeps" lists every file the Stencil frames script writes and no longer says the Stencil script never overwrites a file that exists. The Skin sounds and Hidden surprises settings and the help say the same.

### Fixed

- Badge cards in Report view pin on a click again. Power BI's Report view page has no PointerEvent constructor, so the click threw before the card opened.
- Chaos Mode's fake crash screen no longer swallows the key that dismisses it, so Ctrl+S still saves.
- Disabling the mod during an Interactions "set all" run ends the run, and no bar or colored icons come back.
- Disabling the mod during a Filter map run across every page no longer switches back to your page or shows a toast afterwards.
- Disabling the mod while Stencil waits for a fresh save to be read no longer builds, copies the script or shows a toast afterwards.

## 1.2.0

The first release for the Windhawk catalog. It holds every change since 1.0.2; 1.0.3 and 1.1.0 were never released on their own.

### New

- The tools find the open report by themselves when it is saved as a Power BI project (.pbip): the report Power BI was started with, then any report it opens, and again after each save. Theme check, the theme palette in Colors, Filter map and Stencil compare with what was just saved. The "Report project folder" setting is now only a fallback for a window where no .pbip was opened, and a change to it reaches open windows at once.
- Save As to a new folder is followed. The tools switch to the new report instead of reading the old one.
- Stencil saves templates (Build menu), starts a page from a searchable list of layouts and your templates, and keeps groups of blocks together. Blocks are drawn by dragging, 28 more visual types are in a menu, and Ctrl+C, Ctrl+X and Ctrl+V work inside Stencil only. Convert to visuals sits on the strip.
- Stencil can draw card frames as the page's background image (Convert to background, or the "with frames as background" switch in Build). A build asked for just after a save waits for the saved report to be read instead of failing.
- Classic has two styles, Clean and Power BI 95 (silver panes, heavy bevels, a teal desktop and a taskbar with a clock), picked beside the Skins gallery.
- A new "Hidden surprises" setting, on by default. It covers an Easter egg and the Begin menu in the Power BI 95 style. Turn it off and both are gone, along with their key listener. Neither changes the report.

### Changed

- Disabling or updating the mod with Power BI open now unloads it cleanly instead of keeping it loaded until Power BI closes.
- Filter map costs less while it is on, ignores typing in text fields, and the badge words open in a panel within the visual's width. Interactions' bar shows progress and the result of a run across all visuals.
- Badge cards and the menu no longer flicker. A card has a line saying what it counts, and Colors shows a swatch beside the nearest palette color.
- The Add data screen of an empty report keeps Power BI's own colors under every skin.
- The Power BI 95 look follows "Keep the report's Filters pane colors".
- The readme, settings and help say to restart Power BI after enabling, updating or changing the mod's settings, and describe more exactly which tools press Power BI's own buttons and which files are read.
- 64-bit only, matching Power BI Desktop.

### Fixed

- Hotkeys leave typing alone: in a text box, the formula bar, DAX query view or TMDL view, Ctrl+Alt+[ and ] are left for typing, which matters on keyboards that type [ and ] with AltGr (German, French, Nordic, Czech and more). Letter hotkeys also work on Cyrillic, Greek and Polish layouts.
- Changing a mod setting no longer deletes Stencil blocks, and a failed save now shows one warning.
- A report project folder under OneDrive or a synced SharePoint library is read in full, with junctions and folder links skipped. A .pbip whose report folder has accents or another script now works.
- Disabling the mod puts Power BI's tab underline back and stops every timer the tools started.
- A bulk run in Filter map across pages stops with a warning when a page does not open in time.
- The menu closes properly when it was opened with Ctrl+Alt+K in a view without a status bar.
- Stencil counts a block as built only when the visual under it is of the block's type, so a pie block over a column chart is no longer skipped by Convert or removed by Clear built.

## 1.0.2

- Stencil's build script carries the project folder inside its encoded data, so no folder name can be read as PowerShell code, whatever quotes it contains.
- Stencil's Build accepts a project folder typed with backslashes, the way Explorer copies paths.
- The menu and the help panel credit the mod's author.

## 1.0.1

- New license: CC BY-ND 4.0. Use it, at work too, and share unchanged copies with credit;
  modified or rebranded versions may not be shared. 1.0.0 was released under the MIT License.
- The mod's readme in Windhawk states the license.

## 1.0.0

The first public release.

- 13 skins for the whole Power BI Desktop window, every view and dialog included: Blue Hills,
  Classic Grey, Stronghold, Gunmetal Console, Hazard Suit, Analytic Endeavors, Starship Panel,
  Phosphor Terminal, Neon Grid, High Contrast Ink, Graph Paper, Midnight Orchid and Arctic Frost.
  Pick one from the Skins group on the View ribbon, the status bar chip or Ctrl+Alt+K. None puts
  Power BI back as it was. Skins never change the report page or its visuals.
- Tools for report authors:
  - Stencil: draw a page layout as see-through blocks, then copy a PowerShell script that builds
    them as real visuals in the report project folder (new files only).
  - Layout QA: a grid, rulers and a label on every visual, with marks for edges and gaps that are
    a few pixels off.
  - Filter map: each visual's visual, page and report filters and its slicers and cross-filters,
    plus a menu to hide, show, lock or unlock visual-level filters in bulk.
  - Theme check: visuals whose saved formatting differs from the report theme.
  - Colors: text, bars, lines and points that are hard to read (WCAG AA or AAA), and colors off
    the palette.
  - Interactions: colored icons in Edit interactions and a bar that sets every other visual to
    None, Filter or Highlight at once.
- A help page (Ctrl+Alt+H) with what every mark means, every key and every setting.
- Extras, each a switch in the menu: a splash when a skin is picked, short notes on visual errors
  and finished refreshes, confetti when a refresh finishes, skin sounds (off by default), the
  visual count in the status bar, and an optional sound file of your own for the confetti.
- Works with Power BI's light and dark modes. Runs locally, makes no network requests, and reads
  files only for the report project folder and sound file settings.
