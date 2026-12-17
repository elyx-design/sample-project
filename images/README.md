# Images

Raster images used across the project, grouped by purpose:

- `background/` for full-bleed photos and backgrounds
- `intro/` for the welcome canvas in `index.elyx`
- `misc/` for logos, covers, and product shots
- `profileImgs/` for avatar photos
- `thumbnails/` for video and gallery thumbnails

## Guidelines

- New assets are written here. Put each one in the folder that matches its
  purpose, or add a new folder when none fits.
- Import an image from the `.elyx` file that uses it, for example
  `import "images/background/sea.jpg" as sea`.
- Use clear camelCase names that describe the image, not where it is first used.

Vector icons belong in `icons/`.
