# Skins & Tools for Power BI

A [Windhawk](https://windhawk.net) mod for Power BI Desktop. It restyles the whole Power BI
Desktop window with one of 13 skins and adds a set of tools for report authors: Stencil, Layout
QA, Filter map, Theme check, Colors, Color vision, Reading check, Model check, Bookmarks,
Interactions, Model view notes and Arrange. Your pinned tools sit at the bottom of Power BI's view
rail.

A skin never changes your report. It covers the app around the report (title bar,
ribbon, panes, page tabs, status bar, the Table, Model, DAX query and TMDL views, dialogs), and
the report page and its visuals look exactly as your report theme says. The tools draw on top of
the page and change the report only when you press their buttons.

Power BI is a trademark of Microsoft. This project is not affiliated with or endorsed by Microsoft.
The author of this mod is a Tabular Editor partner.

This repository holds the built mod, its demo media and these docs. Each
[release](https://github.com/ae-reid-havens/skins-tools-for-power-bi/releases) carries the mod
file to paste into Windhawk.

## Skins

![The 13 skins, one after another](media/skins-v1.webp)

*Picking a skin from the Skins group on the View ribbon.*

| Skin | Look |
|-|-|
| Blue Hills | Glossy blue title bar, beige chrome, a blue task-pane rail |
| Classic Grey | Grey 3D bevels, a navy gradient title bar, square corners |
| Stronghold | An iron band with rivets, a stone wall, red banner tabs, a bronze-framed ribbon |
| Gunmetal Console | Blue-grey steel plates with chamfers and rivets, amber readouts, scanlines |
| Hazard Suit | An amber HUD on black with a glow and corner brackets |
| Analytic Endeavors | Navy ground, a teal action color, an orange accent |
| Starship Panel | A black ground with pill buttons in orange, lilac, periwinkle and peach |
| Phosphor Terminal | One-color green phosphor, scanlines, glow, a blinking cursor |
| Neon Grid | Black space, glowing neon cyan edges, orange for the chosen item |
| High Contrast Ink | Black on white, every word at 7:1 contrast or better, a yellow focus ring, UI text a size up |
| Graph Paper | Warm off-white paper, a faint blue grid, pencil-grey text, red pen for the chosen item |
| Midnight Orchid | Deep blue-grey night, soft white text, purple structure, pink for the chosen item |
| Arctic Frost | Polar-night panes, snow-white text, frost-blue accents |

To pick one, open the **View** tab: a **Skins** group sits at the end of the ribbon. The status
bar also gets a small chip with the skin name and the page's visual count; click it, or press
**Ctrl+Alt+K**, for the menu. **Ctrl+Alt+]** and **Ctrl+Alt+[** step through the skins.
**None** puts Power BI back exactly as it was.

A skin covers the Report, Table, Model, DAX query and TMDL views and Power BI's dialogs, and
picking one in any view updates the others.
Skins look the same over Power BI's light and dark modes. The Filters pane is painted like the
other panes; turn on **Keep the report's Filters pane colors** while you design the report's own
filter pane formatting.

Everything is drawn with CSS gradients and Windows fonts, with no images. Midnight Orchid and
Arctic Frost take their colors from the MIT-licensed Dracula and Nord color schemes.

## The menu and the view rail

![The tools menu](media/menu-v2.webp)

*The menu from the status bar chip: tools grouped by job, then skins, extras and help.*

Press **Ctrl+Alt+K**, click the chip on the status bar, or click the **Tools** button at the bottom
of Power BI's left view rail. The tools come first, two to a row under a header per job; rest the
pointer on any item for what it does.

![The view rail](media/view-rail-v1.webp)

*Pinned tools at the bottom of the view rail: a tooltip, a click to turn Layout QA on, then the
Tools button.*

The view rail gets a block of its own under Power BI's views: your pinned tools, then the **Tools**
button. A click turns a pinned tool on or off; one that is on shows a quiet tile, and one that does
not work in the open view is dimmed, with a tooltip that says where it works. Pin a tool from the
pin at the end of its row in the menu. Right-click a pin (or Shift+F10) to turn it off, move it or
unpin it; drag to reorder, or press Alt+Shift+Up or Down. Pins that do not fit a short window fold
into a **Pinned** row at the top of the menu.

## Tools for report authors

The tools sit at the top of the menu, grouped by job: Plan (Stencil), Layout (Layout QA), Check
(Filter map, Theme check, Colors, Color vision, Reading check, Model check, Bookmarks), While
editing (Interactions) and Model view (Model view notes, Arrange). Each has its own key, and most
add a strip under the page with their counts and switches.

Tools change a report only when you press their buttons: Filter map's hide, show, lock and unlock
menu, Interactions' bar and Selection pane buttons, and Reading check's two card buttons. Stencil,
Layout QA's Fix and Model view notes write report files only with **Let Stencil write report
files** on (off by default); otherwise Stencil works through a script you run and Fix copies the
values.

### Stencil (Ctrl+Alt+S)

![Stencil](media/stencil-v1.webp)

*Drawing a page layout as blocks before building it.*

![Stencil templates and scrims](media/stencil-templates-v1.webp)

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
Stencil adds the files itself after a card that lists them. With it off, Stencil copies a
PowerShell script that writes the same files (new files only): save the report, paste the script
into PowerShell, then click **Apply external changes** in the bar Power BI shows. Convert never
overwrites a visual file that exists. **Copy page into stencil** turns the page's visuals (and
groups) into blocks for a redesign, and **Copy as SVG** puts the blocks on the clipboard at report
size, ready for Figma.

After the build, a scrim that no longer fits its visuals is outlined on the page. **Refit scrims**
fits them all, and **Edit scrims** moves or resizes any scrim on the page. Both write the
background image again (with the setting on).

When you remove a blocks page, its blocks go to a trash. **Restore** in the Build menu brings them
back. Nothing is deleted automatically.

### Layout QA (Ctrl+Alt+G)

![Layout QA](media/layout-qa-v1.webp)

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
position and size, written into that visual's own file (with **Let Stencil write report files** on;
otherwise it copies the values). **Fix all on this page** does every safe fix in one write, after a
card that lists each one. A fix that would run past the page edge or overlap another visual more is
never offered, and the card says why.

### Filter map (Ctrl+Alt+F)

![Filter map](media/filter-map-v1.webp)

*Each visual's filters by level, with the list on hover.*

A badge on every visual with its visual, page and report filters and its slicers and
cross-filters, spelled out on hover. Hover it for the list, with hidden and locked filters marked.
A menu (in the strip, and beside "Filters on this visual" in the Filters pane) hides, shows, locks
or unlocks every visual-level filter on the selected visual, on the page, or on every page. The map
updates by itself when a filter, slicer or cross-filter changes.

To read a visual's filters, the tool opens that visual's filter list out of sight. If that selects
the visual, your selection is put back. For a report saved as a Power BI project, the mod finds the
open report's `.pbip` by itself and each visual's own filters come from the saved report (see
"What it reads and keeps"). Without project files, a visual's own filters are read once it is
selected, and **Read each visual** in the strip steps through the page for you.

### Theme check (Ctrl+Alt+T)

![Theme check](media/theme-check-v1.webp)

*Visuals whose formatting differs from the report theme.*

A badge on every visual that sets its formatting differently from the report theme: "3 differ from
theme", colors outside the theme included. The card lists each setting with the value the theme
gives it. Settings the theme leaves open, where most of the page uses another value, are grey
information and off by default. For a report saved as a Power BI project, the mod finds the
project files by itself and reads them again after each save. For a `.pbix`, the check compares
each visual with most of the page.

### Colors (Ctrl+Alt+L, or Ctrl+Alt+A)

![Colors](media/colors-v1.webp)

*Text that is hard to read and colors off the palette, numbered and outlined on the page.*

One badge on every visual whose text, bars, lines or points are hard to read against what is
behind them (WCAG 2.1 AA or AAA, picked in the strip), or that draws colors off the palette. The
palette is the report theme's colors for a Power BI project, otherwise Power BI's default theme
colors, unless you type your own in the mod's settings. Hover the badge for each
finding, numbered and outlined on the page. Each stray color is also a swatch on the badge: point
at it to outline every part drawn in it, click it to copy the hex.

Power BI's default grey for axis labels, legends and card category labels (#888888 on white) is
3.54:1, below AA for normal-size text, so expect those flags on an untouched report. Not checked:
text over an image or a gradient, text a custom visual draws into a canvas, and the rest of
accessibility (alt text, tab order, color-only meaning).

### Color vision (Ctrl+Alt+V)

![Color vision](media/color-vision-v1.webp)

*Badges on the visuals whose colors merge, then the page simulated for each type.*

Can a reader with a color vision deficiency tell a visual's series and category colors apart? A
badge marks each visual where two colors merge for deuteranopia, protanopia or tritanopia. Its card
shows the colors as built and as each type sees them, the pairs that merge with both hex codes, and
replacements from the report theme or the Okabe-Ito set that stay apart for all three types, ready
to copy. When nothing passes, the card suggests another cue, such as data labels or markers. The
strip's **Simulate** switch shows the whole page as each type sees it.

### Reading check (Ctrl+Alt+R)

![Reading check](media/reading-check-v1.webp)

*Visuals that another visual overlaps, and header icons that differ from the defaults.*

A warning on every visual that another visual overlaps while Maintain layer order is off. In
reading view, a click brings the overlapped visual to the front. It also checks header icons
against AE defaults (off on slicers, cards, shapes, text boxes and images; on for charts, tables
and matrices with Pin off) or against your report's theme.

Two card buttons, **Turn header off** and **Turn on Maintain layer order**, press the matching
switches in Power BI's Format pane; save to keep the change. Headers come from the project files,
so header edits count after you save.

### Model check (Ctrl+Alt+M)

![Model check](media/model-check-v1.webp)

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

### Bookmarks (Ctrl+Alt+B)

![Bookmarks](media/bookmarks-v1.webp)

*The inspector inside Power BI's Bookmarks pane: a breakdown, the outlines on the page, then
search.*

An inspector inside Power BI's own Bookmarks pane, which it opens. It adds a search box, a **This
page only** switch and a heading per page, and glyphs on each bookmark for what it carries (page,
filters, slicers, visibility, sort, drill, highlight, spotlight). The chevron on a row opens a
breakdown with only what that bookmark sets.

Select a bookmark to outline its visuals on the page: dashed amber where it hides one, solid green
where it shows one, and a blue tag on each slicer it sets. By default a click still applies the
bookmark as Power BI does; **Only outlines it** makes a click inspect without applying. A bookmark
that names a visual no longer on its page gets a warning. Bookmarks never changes a bookmark. It
reads the saved files, so it shows the last save.

### Page list (Ctrl+Alt+P)

Right-click the Previous or Next page arrows at the bottom of Report view, or press **Ctrl+Alt+P**,
for a searchable list of pages in place of Power BI's own. Type to filter; arrow keys, Enter and
Esc work, with **First page** and **Last page**. Shift+right-click still opens Power BI's list.

### Interactions (Ctrl+Alt+I, on by default)

![Interactions](media/interactions-v1.webp)

*Edit interactions with every icon colored and the bar above the selected visual.*

![Interactions in the Selection pane](media/interactions-pane-v1.webp)

*The Selection pane's buttons: a visual, a group and a hidden card set from their rows, then the hidden card's outline.*

Shows while Edit interactions is on (select a visual, then Format > Edit interactions). The
active interaction icon on every other visual gets a color (None red, Filter blue, Highlight
green), and a bar above the selected visual sets every other visual to None, Filter or Highlight
in one click. Ctrl+Z undoes the changes one at a time.

With the Selection pane open (View > Selection), every row gets **Filter**, **Highlight** and
**None** buttons. A group row sets each visual in it, an **All visuals** row sets every shown
visual, and **Show hidden** outlines hidden visuals on the page. A hidden visual is set without
unhiding it: it shows for about a second while its icon is pressed, then hides again.

### Model view: notes, Trace and Arrange (Ctrl+Alt+N, Ctrl+Alt+O)

![Model view notes](media/model-notes-v1.webp)

*A note, a text, a container and a filter path on the model diagram.*

A **View, Annotate, Arrange** switch sits on the model diagram. In **Annotate** (Ctrl+Alt+N) you
add text, shapes, containers and notes beside tables from a tool rail or a right-click; select a
drawing to move, resize, copy or nudge it. Text and shapes are pinned to the nearest table and move
with it. **Group** starts from the tables you select. **Trace** lights up the shortest route
between two tables on Power BI's own relationship lines, and a shown trace is remembered per
layout.

**Arrange** (Ctrl+Alt+O) lays the open layout's tables out in one of three styles by dragging them
in Power BI, with **Put back**. Notes are saved in `<report>.model-notes.json` beside the `.pbip` (with
**Let Stencil write report files** on), so they travel with the project and Git, or they are kept
on this PC. If the file changes under your edits, the tool asks which notes to keep.

### Badges and the dock

![Badges and the dock](media/focus-dock-v1.webp)

*Several check tools on at once: one tab per tool in the dock, and the other tools' badges shrunk
to dots.*

The check tools put their badges in one row under each visual's bottom right corner. A badge shows
its severity by color and words, with no tool letter: red to fix, amber to look at, grey for
information, green for a pass while "show passes" is on. With two or more check tools on, the dock
under the page has a tab per tool. The tool whose tab is shown draws full badges; the others
shrink to a dot that keeps the tool's letter (F, T, C or R) and grow back to full size under the
pointer.

## Install

You need Windows, Power BI Desktop (the installer or the Microsoft Store build) and
[Windhawk](https://windhawk.net).

The mod is on its way into Windhawk's catalog. Until it is listed there, install it from a release:

1. Download `pbid-tweaks.wh.cpp` from the
   [latest release](https://github.com/ae-reid-havens/skins-tools-for-power-bi/releases/latest)
   (or from the release you want).
2. In Windhawk, choose **Create a New Mod**, replace everything in the editor with the file's
   contents, click **Compile Mod**, then **Exit Editing Mode**.

Once the catalog lists it, you can install it from Windhawk's **Explore** tab instead.

Then start Power BI Desktop. The mod adds its script as Power BI opens each view. Restart Power BI
after you enable, update or change the settings of this mod; an open window keeps what it had when
it opened.

## Keys

| Keys | What |
|-|-|
| Ctrl+Alt+K | Open the menu: tools, skins, extras, help |
| Ctrl+Alt+H | Help: what every mark means, the extras, every key and setting |
| Ctrl+Alt+] / [ | Next / previous skin |
| Ctrl+Alt+S | Stencil |
| Ctrl+Alt+G | Layout QA |
| Ctrl+Alt+F | Filter map |
| Ctrl+Alt+T | Theme check |
| Ctrl+Alt+L or Ctrl+Alt+A | Colors |
| Ctrl+Alt+R | Reading check |
| Ctrl+Alt+M | Model check |
| Ctrl+Alt+V | Color vision |
| Ctrl+Alt+B | Bookmarks |
| Ctrl+Alt+P | Page list |
| Ctrl+Alt+N | Annotate (in Model view) |
| Ctrl+Alt+O | Arrange (in Model view) |
| Alt+Shift+Up / Down | Move the focused pinned tool on the view rail |
| Ctrl+Alt+I | Interactions |
| Ctrl+Alt+C | Confetti |
| Esc | Close the menu, the help or a tooltip |

## Extras

Two side menus in the menu, most items with a **Try** button.

**Fun:** a splash when a skin is picked, notes on visual errors and finished refreshes, confetti
when a refresh finishes, and "Did you know facts" (a random Power BI fact in the publish dialog).

**Sounds** (all off by default): notes when you change skins, a sound when a refresh finishes
(Refresh done), a chime or wah-wah when a publish ends (Publish done), and Surprise sounds. You can
also name a sound file of your own for Refresh done (see Settings). The mod carries no audio
files. The visual count in the status bar chip is a separate switch.

**Hidden surprises:** an Easter egg, Chaos Mode, found with a classic cheat code, and a Begin menu
in the Power BI 95 style (a Classic skin style). Chaos Mode stays on (an assistant called Barry,
the Power BI 95 look, jokes and click gags) until you press **Esc twice** or type the code again;
a note at the bottom of the window says so. While it is on, each page with a pie or donut chart
shows a fake blue crash screen once; any key or click dismisses it. A plain key only dismisses it,
so Delete or an arrow key never touches the selected visual; keys with Ctrl, Alt or Win still work
(Ctrl+S still saves). The Begin menu's programs animate over the window for a few seconds. Neither
changes the report. Their sounds play only when Surprise sounds is on. The **Hidden surprises**
setting turns both off.

## Settings

In Windhawk, open the mod's **Settings** tab. Restart Power BI after changing any setting. A
choice you make inside Power BI (a skin, a switch, a tool's option) wins until these settings
change; then the settings apply.

| Setting | What it does |
|-|-|
| Skin | The starting skin, until you pick another in Power BI |
| Splash when a skin is picked | A splash when you pick a skin; on or off |
| Notes on visual errors and finished refreshes | A short note when a visual shows an error or a refresh finishes; on or off |
| Confetti when a refresh finishes | Confetti when a refresh finishes; on or off |
| Skin change notes | A few notes in the skin's style when you pick a skin (off by default) |
| Sound file for Refresh done | Full path to an .mp3, .wav, .ogg or .m4a under 2 MB, played when a refresh finishes (turn on Refresh done under Sounds in the menu); empty uses the skin's notes |
| Report project folder (optional) | Leave empty; the mod finds the open report. Only for a window where no .pbip was opened or saved; names the .Report folder (or .pbip file) to read instead |
| Model check | Reads the report's semantic model files (beside its .Report folder) and turns on Model check (Ctrl+Alt+M). When off, the model is never read (off by default) |
| Read my Tabular Editor Best Practice rules | Model check also uses your Tabular Editor BPARules.json files (C:\ProgramData\TabularEditor and TabularEditor3, then %LOCALAPPDATA%\TabularEditor and TabularEditor3). Rules stored in the model win. Read when Power BI starts and when the settings are saved, never written (off by default) |
| Let Stencil write report files | Off by default. When on, Stencil's Convert to visuals and Convert to background add their files to the open report's project folder after a card that lists them, Refit scrims and Edit scrims rewrite the background image, and Model view notes are saved in `<report>.model-notes.json` beside the .pbip. Never replaces a visual or deletes a file |
| Visual count in the status bar | The page's visual count on the status bar chip |
| Hidden surprises | An Easter egg and the Begin menu of Classic's Power BI 95 style. Off removes both |
| Keep the report's Filters pane colors | Shows the report's own Filters pane formatting instead of the skin's colors; turn on while designing it |
| Layout QA grid, in report pixels | The grid Layout QA draws and checks edges against; Power BI's Snap to grid uses 8 (default 8) |
| Layout QA marks edges off the grid | Amber marks on visuals with an edge off the grid; turn off for pages not built on a grid |
| Layout QA near-miss range, in report pixels | An edge this close to a neighbor's matching edge, or a gap this close to the page's usual gap, is marked as off (default 8) |
| Palette for Colors | Hex colors separated by commas or spaces, for example #118DFF, #12239E, #E66C37; empty uses the report theme's colors for a Power BI project, else Power BI's default theme colors |
| Palette tolerance | How far each color channel (0 to 255) may differ from a palette color and still count as on the palette (default 12) |

## What it reads and keeps

- **Files:** for a report saved as a Power BI project (`.pbip`), the mod reads that report's own
  JSON files (every `.json` under its `.Report` folder's `definition` and `StaticResources`
  folders), with no setting. It reads the `.pbip` Power BI started with, then any `.pbip` it opens
  or saves (File > Open, Recent, Save As), and again after each save. To find that report it
  watches the names of files Power BI opens and saves; it reads nothing else. With the **Model
  check** setting on (off by default) it also reads the semantic model files, only from the
  `.SemanticModel` folder that the report's `definition.pbir` names (every `.tmdl` under its
  `definition` folder except cultures, or `model.bim`). **Read my Tabular Editor Best Practice
  rules** (off by default) reads `BPARules.json` in `C:\ProgramData\TabularEditor`,
  `C:\ProgramData\TabularEditor3`, `%LOCALAPPDATA%\TabularEditor` and
  `%LOCALAPPDATA%\TabularEditor3`, when Power BI starts and when the settings are saved. **Report
  project folder** is only a fallback for a window where no `.pbip` was seen. **Sound file for
  Refresh done** reads that one file when Power BI starts and when the settings are saved. The
  mod also reads the Model view notes file beside the `.pbip` when there is one. Apart from
  Stencil's Add to report, its scrim edits, Layout QA's Fix and that notes file, the mod writes
  no files. Model
  check never changes the model.
- **Model view notes** are written, with **Let Stencil write report files** on, only to
  `<report>.model-notes.json` in the report folder's own parent folder (next to the `.pbip`). The
  file is added once, then changed only if nobody changed it since, with a copy kept in the mod's
  storage folder first. It is never written with other files.
- **Stencil's Add to report** writes only with **Let Stencil write report files** on (off by
  default), only after you allow it once for each report and click Add to report on a card that
  lists the files, and only inside the open report's own `.Report` folder (never the **Report
  project folder** setting's). The page never sends anything: while the setting is on, the mod
  asks each Power BI view about once a second whether a request is waiting, and writes it on its
  own thread. It may add new `visual.json` files, a new page's `page.json` and one
  `StencilFrames_*.svg` background image, and change `definition\report.json`,
  `definition\pages\pages.json` (only to add a new page) and one `page.json`. A new file never
  replaces one. A changed file is copied to the mod's storage folder first and is written only if
  Power BI has not saved it since. Every folder written into must lead (through junctions and
  links) to a folder inside the report. Nothing is ever deleted, except what the same request
  wrote when it fails part way. Refit scrims and Edit scrims change only that page's
  `StencilFrames_*.svg`, under the same rules. Power BI shows the changes after you click **Apply
  external changes**.
- **Stencil's Build script** (when that setting is off) copies a PowerShell script to the
  clipboard and changes nothing by itself. Only when you run it does it write into the report
  project folder. Each existing file it changes is first copied to a `.stencil-backup` folder
  beside the `.Report` folder.
  - Building visuals writes new visual files only (an existing visual file stops the script
    before it writes anything), and for a new page its `page.json`, with `pages.json` backed up
    and then updated.
  - Scrims (Convert to background, or "with scrims as background") write one new SVG under
    `StaticResources\RegisteredResources`, then update `definition\report.json` and the page's
    `page.json`. Both are backed up first and written through temporary files, so a failed write
    leaves the originals.
  - With `-Replace`, on a page that already has a scrims image, the old image moves into the
    backups (unless something else in the report uses it).
- **Browser storage:** choices made inside Power BI (skin, Classic's style, switches, tool
  settings, Stencil blocks, templates and removed pages' blocks) are kept in the Power BI page's
  localStorage under the key `pbid-skins`. Conveniences for you (folded menu sections, the last
  help tab, the dock tab, the one-time menu hint) are kept under `pbid-skins-ui`. Model view notes
  kept on this PC, and edits not yet saved to the notes file, are kept under `pbid-model-notes`.
  All three are per Windows user, in Power BI's WebView2 profile. Changing one of the mod's
  settings changes only that choice. Disabling the
  mod takes the skins and tools out of the open window and leaves all three keys for next time.
- **Clipboard:** the mod writes to it only when you click a copy action (a Layout QA label, a
  color swatch, Copy build script, Copy as SVG, Copy fix in Model check) and never reads it.

## Privacy

Everything runs locally, inside Power BI Desktop. The mod loads only into `PBIDesktop.exe`, and its
script runs only in Power BI's own top-level page, not in custom visuals, sign-in pages or anything
else embedded there. It makes no network requests, has no telemetry and sends nothing anywhere.

The readable mod file is not obfuscated, so you can see what it does before you install it.

## When something looks wrong

Power BI changes its interface often. If an update leaves something looking wrong, pick **None**
in the Skins group or the menu, which puts Power BI back exactly as it was, or disable the mod in
Windhawk.

## License

CC BY-ND 4.0 from version 1.0.1, see [LICENSE](LICENSE). Use it, at work too, and share unchanged
copies, as long as you credit Reid Havens and link the license. Modified or rebranded versions
may not be shared. Version 1.0.0 was released under the MIT License.

The skin names and the "Skins & Tools for Power BI" name belong to this project.
