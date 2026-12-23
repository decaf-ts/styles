### Description

`@decaf-ts/styles` is the shared stylesheet layer used by the decaf-ts Angular and React
integrations. Its Sass sources compile to plain CSS and expose:

- **Design tokens** (`src/core.scss`): `--dcf-*` custom properties for colors (primary,
  tertiary, success, warning, danger, light, medium, dark and `gray-0`…`gray-10`),
  default dynamic font, horizontal widths, spacing, border radii and shadows;
- **Dark palette** (`src/components/variables/decaf-dark.scss`): the full
  `dcf-palette-dark` token set for Ionic `ios`/`md` themes, compiled separately and
  not forwarded by `src/main.scss`;
- **Ionic overrides** (`src/components/variables/ionic.scss`): maps the `--dcf-*`
  color palette onto `--ion-color-*` so Ionic components follow the decaf theme;
- **Utilities** (`src/components/`): `dcf-grid` responsive grid, `dcf-flex`,
  `dcf-child-width`, margins/paddings, visibility, typography and animations;
- **Ionic fixes** (`src/main.scss` + `src/core.scss`): normalises Ionic inputs, selects,
  textareas, popovers, buttons, error/helper text and the inline `dcf-palette-dark` rules.

The package is pure SCSS/CSS; it has no runtime JavaScript and no framework dependency.
Class names are prefixed `dcf-`; the root entry is compiled to `dist/main.css` and
`dist/main.min.css` by `npm run build` / `npm run build:prod`.
