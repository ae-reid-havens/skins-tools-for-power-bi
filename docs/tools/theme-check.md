[Back to the README](../../README.md)

# Theme check (Ctrl+Alt+T)

<p align="center"><img src="../../media/theme-check-v3.webp" alt="Theme check" width="800"></p>

*Visuals whose formatting differs from the report theme.*

A badge on every visual that sets its formatting differently from the report theme: "3 differ from
theme", colors outside the theme included. The card lists each setting with the value the theme
gives it. Settings the theme leaves open, where most of the page uses another value, are grey
information and off by default. For a report saved as a Power BI project, the mod finds the
project files by itself and reads them again after each save. For a `.pbix`, the check compares
each visual with most of the page.
