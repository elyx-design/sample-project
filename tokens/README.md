# Tokens

Tokens are shared values referenced throughout the Elyx design system. They
provide a single source of truth for colors, strings, spacing, typography, and
corner radii, and sit beneath the design hierarchy:

```
tokens / icons / images
  -> design/controls
    -> design/blocks
      -> design/screens
        -> design/flows
```

Use `tokens/` for values that should remain consistent across multiple files.
Context files override the default token sets for a particular context:

- `colors.dark.elyx` declares `@context(appearance="dark")` and gives colors
  their dark values. `appearance` is Elyx's built-in light and dark context.
- `strings.fr.elyx` declares `@context(lang="fr")` and translates the
  project's text in `strings.elyx` into French.

Design files always reference the base token, such as
`colors.theme.contrastStrongest`. Elyx resolves it to the light or dark value
from the canvas's appearance, so design files never import a context file.

## Best practices

- Group related token families into focused files such as `colors.elyx`,
  `spacing.elyx`, `typography.elyx`, `radius.elyx`, and `strings.elyx`.
- Within `colors.elyx`, keep values that are the same in both appearances in
  `primitives`, `palette`, and `status`, and group appearance-dependent values
  by role in `theme`, `controls`, `surfaces`, and `gradients`.
- Use `base` and `contrast` names for appearance-dependent neutral colors, and
  omit prefixes already supplied by a group name, such as `status.visible` and
  `controls.foreground`.
- Export token sets that other files need to import, and import them under
  lowercase aliases that match their file names, such as `colors` and `spacing`.
- Reference tokens instead of hard-coding values that appear in multiple places.
- Use clear names that describe a token's purpose or value consistently.
- Keep the same token structure in appearance and locale overrides so references
  remain stable across contexts.
- Define default values in the base token file and only override values that need
  to change for an appearance or locale.
- Keep units and naming patterns consistent within each token family.
- Store reusable values here, but keep component structure and screen-specific
  layout in their appropriate folders.

Reusable UI elements belong in `design/controls/`, larger interface sections
belong in `design/blocks/`, and complete views belong in `design/screens/`.
