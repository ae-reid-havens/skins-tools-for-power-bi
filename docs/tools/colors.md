[Back to the README](../../README.md)

# Colors (Ctrl+Alt+L, or Ctrl+Alt+A)

<p align="center"><img src="../../media/colors-v3.webp" alt="Colors" width="800"></p>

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
