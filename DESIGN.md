# Design guide

The widget went through several looks. This page explains the choices, so you can pick one or make your own.

## The two designs in this repository

| | Crayon | Poster |
|---|---|---|
| Look | Waxy crayon strokes and a loose ink line on near white paper | Thick dark outlines, hard shadows, flat bright colours |
| Small tile | A dial per limit, with a needle | A filled card per limit, with a large number |
| Best for | A friendly desktop, and matching the crayon app icon | Reading the number from across the desk |
| Weak point | Numbers in the tile are smaller | Louder, and the normal view is about 60 points taller |
| Font | Shantell Sans | Bricolage Grotesque and DM Sans |

**Suggestion:** start with Crayon if the widget is always on screen, because it is calmer. Choose Poster if you mostly glance at it from a distance.

## Rules worth keeping in any style

1. **One colour per limit.** Blue is the session, green is the week, violet is a single model's weekly limit.
2. **Keep orange and red for warnings only.** Then a colour change always means something.
3. **Show the number as well as the colour.** Not everyone can tell the colours apart.
4. **Mark the time that has passed.** 40% used means little until you know how much of the week is gone.
5. **Design the small tile for about 200 x 120 points.** macOS did not make the window any smaller in our tests, so a thin strip leaves empty space.

## Ideas for other styles

- **Plain Mac:** system font, no outlines, thin bars. Blends in, but has the least character.
- **Glass:** pale tile, frosted track, soft highlights. Good for the icon, harder to read as a widget.
- **Terminal:** black background, one green, monospaced text. Clear and compact, but strict.

## Prompts to restyle it

Attach the HTML file, or work in the chat where you published it.

> Restyle this widget to match [a page, an app, or a mood]. Keep one colour per limit, and keep orange and red for warnings only. Show me the normal view and the small tile in light and dark mode before you update it.

> Redraw the app icon in [a style]. Show me three versions at large size and at Dock size, on a light and a dark background, with the weak point of each.

## Build it from scratch

> Build a floating Mac widget as an artifact I can install as a desktop app. It should show how much of my Claude plan I have used. Get the figures by running `claude -p /usage --output-format json` and reading the `result` text. Show the session limit, the weekly limit and any limit for a single model, each with a percentage, a bar and a countdown to its reset. Add a small tile view, a menu bar item, a shortcut to show or hide it, and light and dark mode.

These are the problems we hit, so tell Claude about them early:

- **The usage lines vary.** Some have extra text, such as `23% used · 2h 44m of 5h · resets 2am`. Allow anything between "used" and "resets".
- **A limit can be missing.** Say so on screen instead of leaving a gap.
- **The Claude app's zoom also zooms the widget.** Compare the window's width in points with the page's width, and correct for the difference.
- **The window has a minimum size.** Fill it instead of fighting it.
- **Dragging needs an element with real height.** If the tile is fixed in place, put the drag area on the tile, not on the page body.
- **Keep each refresh light.** Turn off hooks, MCP servers and saved sessions for the usage command.
