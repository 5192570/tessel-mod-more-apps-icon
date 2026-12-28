# More apps icon

A mod for the bar of the [Tessel](https://github.com/GloriousEggroll/tessel-desktop) desktop, for use with tessel-mods. It
changes the icon of the "More apps" button, which shows three dots.

**Icon** is one of

- **Triangle:** points where the pop-up opens: up on a bottom bar, down on a top bar, toward the middle on a side bar.
- **Your picture:** the built-in grid, or a picture file of yours (SVG, PNG, JPG, WebP and some more).
- **Three dots:** Tessel's own icon.

An SVG that names one colour at most is drawn in the bar's text colour. Other pictures keep their colours. A copy of your
file is used, at most 128×128 and in its own proportions, so you may move or delete the original.

Needs tessel-mods 0.5.0 or newer, and python3-pillow for pictures other than SVG. Tested with tessel-dock 0.1.0-53 and 0.1.0-54.

Not made or endorsed by the Tessel project. Licence: GPL 3 or later.
