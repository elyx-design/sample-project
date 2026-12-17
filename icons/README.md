# Icons

SVG icons, grouped into folders by their pixel grid: `12 pixels/`,
`20 pixels/`, and `24 pixels/`.

## Guidelines

- Add an icon to the folder that matches its grid, and end its name with the
  size, for example `search-20.svg`.
- Draw icons in a single color so a layer's `fill` can tint them with a color
  token.
- Import an icon from the `.elyx` file that uses it, for example
  `import "icons/20 pixels/close-20.svg" as close20`.
- The `icons-large` collection in `elyx.collections.json` shows the
  `24 pixels/` folder in the Collections panel.

Raster images belong in `images/`.
