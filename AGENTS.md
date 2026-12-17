# Project context

This is the Elyx sample project. `.elyx` files contain the designs, and
`elyx.json` contains project settings. `readme.md` introduces the project.

## Structure

- `design/controls/` holds the smallest reusable elements, such as buttons, text
  fields, tags, and avatars.
- `design/blocks/` combines controls into reusable sections, such as cards,
  forms, menus, and navigation areas.
- `design/screens/` holds complete views and standalone states.
- `design/flows/` collects screens on one canvas and connects them into
  journeys.
- `tokens/` holds shared colors, typography, spacing, radii, and strings, with
  dark appearance and French locale overrides.
- `images/` and `icons/` hold the project's assets. New assets are written to
  `images/`.
- `index.elyx` is the project's welcome canvas.

Each folder above has a `README.md` with its own guidelines. Read it before
changing files in that folder.

## Project settings

- `elyx.json` sets the project's color space (sRGB, written as `rgb()`), default
  text font, the folders that hold assets, and the files in the project.
  Its `exports` make `design/screens/` importable from other projects as
  `@sample-project/design/screens/...`.
- `elyx.collections.json` defines the Collections panel's folder galleries for
  icons, controls, blocks, and screens.

## Dependency direction

```text
tokens / icons / images
  -> design/controls
    -> design/blocks
      -> design/screens
        -> design/flows
```

Imports may stay within a layer or point to a lower layer. They must not point
upward. For example, a control must not import a block, and a block must not
import a screen.

## Light and dark appearance

`appearance` is the built-in context for light and dark. `tokens/colors.elyx`
holds the light values and `tokens/colors.dark.elyx` overrides them under
`@context(appearance="dark")`. Always reference the base token, such as
`colors.theme.contrastStrongest`, and never import `colors.dark.elyx` from a
design file. A file that should always render dark declares
`@with-context(appearance="dark")` on its `file {}` block, as
`design/screens/videoEditing.elyx` does.

## Working in this project

- Follow the patterns in existing `.elyx` files.
- Reference tokens instead of repeating colors, sizes, and strings. Put
  user-facing text in `tokens/strings.elyx` and its French translation in
  `tokens/strings.fr.elyx`.
- Import token files under lowercase aliases that match their file names:
  `colors`, `spacing`, `typography`, `radius`, and `strings`.
- Keep this file current as the project evolves.
