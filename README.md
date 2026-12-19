# Snowflake Maker

Design a paper snowflake on screen, watch it unfold as you go, hand it to a child to decorate, then print it, fold it and cut it out for real.

It runs entirely in the browser. There is no account, no server and no build step, and designs never leave the device.

## What it does

- **Cut.** Draw the shapes to cut out of the folded paper: polyline slots (the default tool: click each corner of a zigzag cut), polygons, freehand shapes, circles, ellipses, rectangles and straight or curved slots. The unfolded snowflake updates with every cut, and paper that a cut separates from the middle falls away automatically.
- **Draw.** Decorate the snowflake with a pen. Strokes repeat around the snowflake like a kaleidoscope, or stay on a single wedge. Drawings are printed, not cut.
- **Stamps.** Ready-made pictures to put on a wedge: Florida in a Santa hat, a snowman, a Christmas palm tree, a Christmas tree, a star, a candy cane, a present, holly, a bauble and a Santa hat. Choosing the Stamp tool opens the pictures. They print, erase and 3D print like anything drawn by hand.
- **Select.** In Draw mode the Select tool picks up a line or a whole stamp: drag to move it, a corner to resize it, the round handle to turn it. With Snap on (or Shift held) it turns in 15° steps.
- **Move wedges.** With the Move wedges tool, drag one wedge of the whole snowflake onto another and their drawings swap places.
- **Mix and match.** Menu → *New from saved wedges* builds a new snowflake from wedges drawn on saved designs: choose how many wedges, which design's cuts to use, and which drawing goes on each wedge.
- **3D print.** Export a multi-colour 3MF ornament, with the drawings on one face and words and snowflakes on the other. Each word on the back can be given its own filament.
- **Kid mode.** Locks the screen down to a pen, an eraser, colour swatches, three pen sizes and undo, all with big buttons. See below.
- **Print and export.** At true size for Letter, Legal, Tabloid, A5, A4, A3, origami squares or a custom sheet:
  - a *fold-and-cut sheet*: the whole page, with the fold lines dashed and the parts to cut away shaded;
  - a *cutting template*: the folded wedge on its own, to lay on paper you have already folded;
  - the *finished snowflake*, as SVG or PNG.
- **Save.** Designs are kept in the browser, and can be exported to a `.snowflake.json` file to share or back up.
- **Offline.** Once loaded, it works without a connection.

## Using it

1. **Fold.** Choose a 30° wedge (12 layers, the default) or a 60° wedge (6 layers).
2. **Cut.** In Cut mode, draw the shapes to remove from the folded paper.
3. **Draw.** In Draw mode, choose how many wedges the drawing repeats over and decorate. Limit the pen to the markers you actually own in Menu → Settings.
4. **Print.** Menu → Print. Keep the scale at 100% in the print window, fold on the dashed lines, and cut away the shaded areas.

"How it works" in the menu has the folding instructions.

## Kid mode

The tool is meant to be set up by an adult and then handed to a small child to decorate. **Kid mode** (the button in the header) makes that safe:

- Only the pen, the eraser, colours, three pen sizes, undo and redo are left, and they are large.
- The menu, the cut tools, the wedge and paper settings, and Clear are hidden, and keyboard shortcuts are switched off, so a design cannot be lost or reshaped by accident.
- The eraser removes a line by tapping it or rubbing over it.
- Tapping the big snowflake does nothing; it cannot change which wedge is drawn on.
- To leave, a grown-up presses and holds the lock button for a second and a half.

Kid mode survives a reload, so a child who refreshes the page lands back in it.

In every mode the page is fixed in place: pinch-zoom, double-tap zoom, rubber-band scrolling and long-press menus are turned off, a second finger or a resting palm cannot start a stray line, and a stylus takes priority over touch.

## Installing as an app

Snowflake Maker is a progressive web app.

- **iPad / iPhone:** open it in Safari, tap Share, then *Add to Home Screen*.
- **Android / desktop Chrome or Edge:** use *Install the app* on the splash page, or the install icon in the address bar.

A browser visit starts on a splash page that explains the tool. The installed app skips it and opens straight into the tool. (The splash page is still available from Menu → About.)

## Running it locally

Everything is in `index.html`. Any static file server will do:

```sh
python -m http.server 8765
```

Then open <http://localhost:8765>. Opening the file directly also works, but saving and offline support need it to be served.

| File | Purpose |
| --- | --- |
| `index.html` | The whole application: markup, styles and script |
| `manifest.webmanifest` | Name, colours and icons for the installed app |
| `sw.js` | Service worker that keeps it available offline |
| `icons/` | App icons |

## Deploying

Pushing to `main` publishes the site to GitHub Pages through `.github/workflows/pages.yml`. A file added to the site must also be added to the "Collect site files" step there.

## Licence

[MIT](LICENSE)
