# The Academia: Pixel Map Maker

A tile map editor for pixel-art games that runs in the browser. Everything is in one `index.html` file, with no build step and nothing to install.

## Features

- Layers you can reorder by dragging, lock, hide, merge and fade
- Brush, eraser, fill, line, rectangle, circle, eyedropper, stamp and select tools
- Tileset and image import, with sprite extraction
- Per-map collision painting
- Color-coded grid cursor showing valid and invalid placement
- Project save, export, and PNG export
- Customizable title, font, logo, mascot, banner and background

## Run it

Download this repository and open `index.html` in a desktop browser.

## Publish with GitHub Pages

1. Upload these files to the root of a repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Save. The site address appears on the same page after a minute or two.

## Shortcuts

| Key | Action |
|---|---|
| B / V / E | Brush / Select / Eraser |
| F / L / R | Fill / Line / Rectangle |
| I / C | Eyedropper / Collision |
| G | Toggle grid |
| Space + drag, mouse wheel | Pan, zoom |
| Ctrl+Z, Ctrl+Shift+Z | Undo, redo |
| ? | All shortcuts |

## Collision data

Each map in an exported project has a `col` array of `"x,y"` grid cells.

## Notes

- Projects are saved in your browser. Export them to keep a backup.
- Interface customizations stay in the browser and are not part of exported projects.
- Some title fonts load from Google Fonts and need an internet connection.
