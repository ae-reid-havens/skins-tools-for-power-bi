[Back to the README](../README.md)

# Reference

- [Keys](#keys)
- [Extras](#extras)
- [Settings](#settings)
- [What it reads and keeps](#what-it-reads-and-keeps)
- [Privacy](#privacy)
- [When something looks wrong](#when-something-looks-wrong)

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
| Ctrl+Alt+V | Color vision |
| Ctrl+Alt+B | Bookmarks |
| Ctrl+Alt+P | Page list |
| Ctrl+Alt+N | Annotate (in Model view) |
| Ctrl+Alt+O | Arrange (in Model view) |
| Arrow / Ctrl+Arrow | Nudge the selected tables 1 or 10 units (Model view, Table layout) |
| Space+drag or middle button | Pan the diagram (Model view, Table layout) |
| Alt while dragging | Move or resize a table freely, without snap (Model view, Table layout) |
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
| Read the semantic model files | Reads the report's semantic model files (beside its .Report folder) so Arrange tables can place the marked date tables and the measure tables. Read-only. When off, the model is never read (off by default) |
| Let Stencil write report files | Off by default. When on, Stencil's Convert to visuals and Convert to background add their files to the open report's project folder, Refit scrims and Edit scrims rewrite the background image, and Layout QA's Fix moves visuals in their `visual.json` files, each after you allow it once for the report and click the button on a card that lists every file. No tool saves the report unless you click Save and continue or Save and apply on that card. Model view notes are saved in `<report>.model-notes.json` beside the .pbip. Changed files are copied to the mod's storage folder first (machine-wide; copies kept 7 days, the newest 20 always stay). Never replaces a visual or deletes a file in the report |
| Visual count in the status bar | The page's visual count on the status bar chip |
| Hidden surprises | An Easter egg and the Begin menu of Classic's Power BI 95 style. Off removes both |
| Keep the report's Filters pane colors | Shows the report's own Filters pane formatting instead of the skin's colors; turn on while designing it |
| Layout QA grid, in report pixels | The grid Layout QA draws and checks edges against; Power BI's Snap to grid uses 8 (default 8) |
| Layout QA marks edges off the grid | Amber marks on visuals with an edge off the grid; turn off for pages not built on a grid |
| Layout QA near-miss range, in report pixels | An edge this close to a neighbor's matching edge, or a gap this close to the page's usual gap, is marked as off (default 8) |
| Palette for Colors | Hex colors separated by commas or spaces, for example #118DFF, #12239E, #E66C37; empty uses the report theme's colors for a Power BI project, else Power BI's default theme colors |
| Palette tolerance | How far each color channel (0 to 255) may differ from a palette color and still count as on the palette (default 12) |
| Advanced > Hide the Analytic Endeavors group | Two links on the View ribbon, Our website and More free tools. Turn this on to hide the group (off by default) |

## What it reads and keeps

- **Files:** for a report saved as a Power BI project (`.pbip`), the mod reads that report's own
  JSON files (every `.json` under its `.Report` folder's `definition` and `StaticResources`
  folders), with no setting. It reads the `.pbip` Power BI started with, then any `.pbip` it opens
  or saves (File > Open, Recent, Save As), and again after each save. To find that report it
  watches the names of files Power BI opens and saves; it reads nothing else. With the **Read the
  semantic model files** setting on (off by default) it also reads the semantic model files, only
  from the `.SemanticModel` folder that the report's `definition.pbir` names (every `.tmdl` under
  its `definition` folder except cultures, or `model.bim`). **Report
  project folder** is only a fallback for a window where no `.pbip` was seen. **Sound file for
  Refresh done** reads that one file when Power BI starts and when the settings are saved. The
  mod also reads the Model view notes file beside the `.pbip` when there is one. Apart from
  Stencil's Add to report, its scrim edits, Layout QA's Fix and that notes file (and the copies
  they keep in the mod's storage folder, below), the mod writes no files. Model
  check never changes the model.
- **Model view notes** are written, with **Let Stencil write report files** on, only to
  `<report>.model-notes.json` in the report folder's own parent folder (next to the `.pbip`). The
  file is added once, then changed only if nobody changed it since, and never written with other
  files. A copy goes to the mod's storage folder first only when the file changed since the mod
  last wrote it (copies are kept 7 days; the newest 20 always stay).
- **Stencil's writes** (Convert to visuals, Convert to background, Refit scrims and Edit scrims'
  Save background) happen only with **Let Stencil write report files** on (off by default), only
  after you allow it once for each report and click the button on a card that lists every file by
  its path, and only inside the open report's own `.Report` folder (never the **Report
  project folder** setting's). The page never sends anything: while the setting is on, the mod
  asks each Power BI view about once a second whether a request is waiting, and writes it on its
  own thread. It may add new `visual.json` files, a new page's `page.json` and one
  `StencilFrames_*.svg` background image, and change `definition\report.json`,
  `definition\pages\pages.json` (only to add a new page) and one `page.json`. A new file never
  replaces one. A changed file is copied to the mod's storage folder first (kept 7 days, see below) and is written only if
  Power BI has not saved it since. Every folder written into must lead (through junctions and
  links) to a folder inside the report. Nothing in the report is ever deleted, except what the
  same request wrote when it fails part way. Refit scrims and Edit scrims change only that page's
  `StencilFrames_*.svg`, under the same rules. When the report may hold changes not saved yet,
  their card says so and its button reads **Save and continue**: it saves the whole report (every
  change, not only this one), then writes. **Cancel** saves and writes nothing. Convert instead
  waits until you save the report yourself. Power BI shows the changes after you click **Apply
  external changes**.
- **Layout QA's Fix** writes, with the same setting on and your allow once for the report, only
  after you click **Apply to report files** (or **Save and apply**, which saves the whole report
  first) on its card, whose rows name each `visual.json` by its path. It changes only the x, y,
  width and height numbers of each visual's position, with a copy kept first (7 days; the newest
  20 always stay).
- **Copies in the mod's storage folder:** each write keeps its copies in one
  `backups\<date-time>-<id>` folder in Windhawk's storage for this mod, which is machine-wide
  (under `%ProgramData%\Windhawk` in a regular install). Copies are kept 7 days (100 folders at
  most), and the newest 20 always stay. The mod deletes only its own old copy folders there; a
  folder whose name it did not make, a link, or a folder holding a link is never touched. When a
  write fails part way and something could not be put back, its folder is renamed `<name>-kept`
  (or, if it cannot be renamed, marked with a `KEEP.txt` inside) and kept until you remove it.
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
  color swatch, Copy build script, Copy as SVG) and never reads it.

## Privacy

Everything runs locally, inside Power BI Desktop. The mod loads only into `PBIDesktop.exe`, and its
script runs only in Power BI's own top-level page, not in custom visuals, sign-in pages or anything
else embedded there. It makes no network requests, has no telemetry and sends nothing anywhere.

The readable mod file is not obfuscated, so you can see what it does before you install it.

## When something looks wrong

Power BI changes its interface often. If an update leaves something looking wrong, pick **None**
in the Skins group or the menu, which puts Power BI back exactly as it was, or disable the mod in
Windhawk.
