![Banner](./workdocs/assets/decaf-logo.svg)
## @decaf-ts/styles

Sass design tokens and utility stylesheets shared by decaf-ts web applications: CSS custom properties, Ionic theme token overrides, grid/flex/width/spacing/visibility/typography utilities, animations and dark-palette rules.


![Licence](https://img.shields.io/github/license/decaf-ts/styles.svg?style=plastic)
![GitHub language count](https://img.shields.io/github/languages/count/decaf-ts/styles?style=plastic)
![GitHub top language](https://img.shields.io/github/languages/top/decaf-ts/styles?style=plastic)

[![Build & Test](https://github.com/decaf-ts/styles/actions/workflows/jest-coverage.yaml/badge.svg?event=pull_request)](https://github.com/decaf-ts/styles/actions/workflows/jest-coverage.yaml)
[![CodeQL](https://github.com/decaf-ts/styles/actions/workflows/codeql-analysis.yml/badge.svg)](https://github.com/decaf-ts/styles/actions/workflows/codeql-analysis.yml)[![Snyk Analysis](https://github.com/decaf-ts/styles/actions/workflows/snyk-analysis.yaml/badge.svg)](https://github.com/decaf-ts/styles/actions/workflows/snyk-analysis.yaml)
[![Release](https://github.com/decaf-ts/styles/actions/workflows/release-on-merge-pr.yml/badge.svg?event=pull_request)](https://github.com/decaf-ts/styles/actions/workflows/release-on-merge-pr.yml)

![Open Issues](https://img.shields.io/github/issues/decaf-ts/styles.svg)
![Closed Issues](https://img.shields.io/github/issues-closed/decaf-ts/styles.svg)
![Pull Requests](https://img.shields.io/github/issues-pr-closed/decaf-ts/styles.svg)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)

![Forks](https://img.shields.io/github/forks/decaf-ts/styles.svg)
![Stars](https://img.shields.io/github/stars/decaf-ts/styles.svg)
![Watchers](https://img.shields.io/github/watchers/decaf-ts/styles.svg)

![Node Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdecaf-ts%2Fstyles%2Fmaster%2Fpackage.json&label=Node&query=$.engines.node&colorB=blue)
![NPM Version](https://img.shields.io/badge/dynamic/json.svg?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdecaf-ts%2Fstyles%2Fmaster%2Fpackage.json&label=NPM&query=$.engines.npm&colorB=purple)

Documentation available [here](https://decaf-ts.github.io/styles/)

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


### How to Use

#### Install and import the compiled CSS

```bash
npm install @decaf-ts/styles
```

The package entry (`main` / `style`) is `dist/main.min.css`. Import it once in your
app entry, before component styles:

```ts
import "@decaf-ts/styles/dist/main.min.css";
```

The unminified build is `dist/main.css`. Exports are exposed through
`"./dist/*"`: the `style` condition resolves to `dist/*` (compiled CSS) and the
`sass` condition resolves to `src/*` (the SCSS source). Every source file is emitted
with the same relative path, so individual utilities can be imported selectively:

```ts
import "@decaf-ts/styles/dist/core.css";
import "@decaf-ts/styles/dist/components/flex.css";
import "@decaf-ts/styles/dist/components/grid.css";
```

For Sass consumers, the package declares `"sass": "./src/main.scss"`. With a bundler
that honours the `sass` field or the `sass` export condition, the `"sass"` condition
resolves `@decaf-ts/styles/dist/*.scss` to `src/*.scss`; for example
`@use "@decaf-ts/styles/dist/main.scss";`. The Sass `$dcf-*` variables are not
`!default`-configurable through `@use ... with()`, so customise the compiled `--dcf-*`
custom properties instead (see below).

`npm run build` compiles every `.scss` under `src/` into `dist/` preserving relative
paths (`main.css`, `core.css`, `components/*.css`, `components/variables/*.css`).
`npm run build:prod` runs the same build and adds a `.min.css` next to every file
(`main.min.css`, `core.min.css`, `components/*.min.css`) using autoprefixer and
cssnano. `dist/` is git-ignored and generated by the build.

#### Tokens and theming

`src/core.scss` defines the `:root` token set. Override tokens on `:root` (or a
theme selector) after importing the stylesheet:

```css
:root {
  --dcf-color-primary: #3460dc;
  --dcf-border-radius: 8px;
  --dcf-spacement: 1.25rem;
}
```

Common token families:

- colors: `--dcf-color-primary`, `--dcf-color-tertiary`, `--dcf-color-success`,
  `--dcf-color-warning`, `--dcf-color-danger`, `--dcf-color-light`, `--dcf-color-medium`,
  `--dcf-color-dark`, plus the `-rgb`, `-contrast`, `-shade` and `-tint` companions, and
  `--dcf-color-gray-0` to `--dcf-color-gray-10` (see known issues for the currently
  missing base `--dcf-color-secondary` token);
- layout: `--dcf-width-s|m|l|xl`, `--dcf-border-radius-xsmall|small|large`,
  `--dcf-spacement-*`, `--dcf-margin-*`, `--dcf-padding-*`;
- surfaces/text: `--dcf-text-color`, `--dcf-color-text`, `--dcf-card-background`,
  `--dcf-content-background`, `--dcf-input-fill-background`, `--dcf-default-dynamic-font`;
- effects: shadows (`--dcf-box-shadow`, `-small`, `-medium`, `-large`, `-xlarge`).

Dark theme: add the `dcf-palette-dark` class to a root element to activate the inline
dark rules from `core.scss` (Ionic field borders, labels, select text, icon fills and
scrollbars), and import the separately compiled dark palette
`@decaf-ts/styles/dist/components/variables/decaf-dark.css` for the `--dcf-background-color`,
`--dcf-card-background`, `--dcf-color-step-*` and Ionic `ios`/`md` dark tokens. The
`--ion-color-*` variables are mapped to the decaf tokens automatically by
`src/components/variables/ionic.scss` (except the currently unset secondary base noted
below).

#### Utility classes

- **Grid:** `.dcf-grid` with child widths `.dcf-child-width-1-2`, `-1-3`, `-1-4`,
  `-1-5`, `-1-6`, `-auto`, `-expand` and responsive `@s`, `@m`, `@l`, `@xl` variants;
  grid gap modifiers `.dcf-grid-small`, `.dcf-grid-medium`, `.dcf-grid-large`, row and
  column variants.
- **Flex:** `.dcf-flex`, `.dcf-flex-inline`, direction (`-row`, `-column`, `-reverse`),
  alignment (`-left`, `-center`, `-right`, `-between`, `-around`, `-top`, `-middle`,
  `-bottom`, `-stretch`), wrapping and sizing (`-1`, `-auto`, `-none`).
- **Width:** `[class*="dcf-child-width"]` container children with responsive
  breakpoint suffixes (`-1-2@s`, …).
- **Spacing:** `.dcf-margin`, `.dcf-padding` with size suffixes `-xsmall`, `-small`,
  `-medium`, `-large`, `-xlarge`, `-2xlarge`, direction suffixes (`-top`, `-bottom`,
  `-left`, `-right`), `-remove` variants and auto margins
  (`-auto`, `-auto-vertical`, `-auto-top`, …).
- **Visibility:** `[hidden]`, `.dcf-hidden`, `.dcf-hidden-empty:empty`, responsive
  `.dcf-hidden@s`, `@m`, `@l`, `@xl`, `@2xl`, `.dcf-visible@s`…`@2xl`,
  `.dcf-hidden-touch`/`.dcf-hidden-notouch`, and Sass mixins
  `hiddenOn($breakpoint, $rule)` and `visibleOn($breakpoint)`.
- **Typography:** `.dcf-text-lead`, `-meta`, `-small`, `-large`, `-default`, weight
  classes, alignment and transform classes, color helpers `.dcf-color-*`.
- **Animations:** `.dcf-animation-*` modifiers for fade, scale, slide and their
  `-small`/`-medium`/`-large` and `-reverse`/`-fast`/`-medium` variants.

```html
<div class="dcf-grid dcf-grid-small dcf-child-width-1-3@m dcf-margin">
  <div class="dcf-flex dcf-flex-middle dcf-padding-small">Card</div>
</div>
```

#### Scripts

| Script | Purpose |
| --- | --- |
| `npm run build` | Compile every SCSS source to `dist/` (dev). |
| `npm run build:prod` | Compile and minify to `dist/*.min.css`. |
| `npm run watch` | Rebuild on SCSS changes during development. |
| `npm test` | Jest build verification (`tests/system/build.test.ts`). |
| `npm run test:all` | Run all Jest tests. |
| `npm run lint` / `lint-fix` | ESLint on repository scripts/config. |

#### FAQ / Known issues

- **`Cannot resolve @decaf-ts/styles` from the package root.** The `exports` map only
  exposes `./dist/*` and `./package.json`; import a concrete stylesheet such as
  `@decaf-ts/styles/dist/main.min.css` or `@decaf-ts/styles/dist/components/flex.css`.
- **`dist/main.min.css` is missing after clone.** `dist/` is git-ignored. Run
  `npm run build:prod` (or install from the published package, which ships `dist/`).
- **Styles look partially applied.** `main.scss` forwards the tokens, utilities and
  Ionic fixes and imports the Inter font from Google Fonts, but it does not load
  Ionic's own CSS; import Ionic's CSS in the host app as well.
- **Customizing SCSS variables.** The `$dcf-*` variables in
  `src/components/variables/decaf.scss` are plain declarations (not `!default`), so
  `@use ... with()` cannot configure them; override the compiled `--dcf-*` custom
  properties on `:root`/your theme selector instead (or fork the Sass variables).
- **Dark mode needs the class and the dark palette import.** No media query activates
  dark tokens; add `dcf-palette-dark` to `<html>`/`<body>` (typically from the app's theme
  service). `src/main.scss` does not forward `variables/decaf-dark.scss`, so import
  `@decaf-ts/styles/dist/components/variables/decaf-dark.css` as well when you need the
  full dark token palette.
- **Secondary color base token missing (source gap).** `src/core.scss:67` defines
  `--dcf-color-secondary-rgb`, `-contrast`, `-shade` and `-tint` but not the base
  `--dcf-color-secondary`; `.dcf-color-secondary` and `--ion-color-secondary` therefore
  resolve to an unset variable until the source adds the base value. Set
  `--dcf-color-secondary` yourself as a workaround.
- **`--dcf-font-family` is unset.** `src/components/base.scss:7` sets
  `font-family: var(--dcf-font-family)`, but `core.scss` defines only
  `--dcf-default-dynamic-font` / `--dcf-dynamic-font`; define `--dcf-font-family` in your
  theme (or use `--dcf-default-dynamic-font`) if you rely on that base rule.



### Related

- [decaf-ts/for-angular](https://github.com/decaf-ts/for-angular) — Angular components that consume these tokens and utilities.
- [decaf-ts/for-react](https://github.com/decaf-ts/for-react) — React components that import `@decaf-ts/styles/dist/main.min.css`.
- [decaf-ts](https://github.com/decaf-ts) — the full module and plugin catalogue.


### Social

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/decaf-ts/)




#### Languages

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![NodeJS](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![ShellScript](https://img.shields.io/badge/Shell_Script-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)

## Getting help

If you have bug reports, questions or suggestions please [create a new issue](https://github.com/decaf-ts/styles/issues/new/choose).

## Contributing

I am grateful for any contributions made to this project. Please read [this](./workdocs/tutorials/Contributing.md) to get started.

## Supporting

The first and easiest way you can support it is by [Contributing](./workdocs/tutorials/Contributing.md). Even just finding a typo in the documentation is important.

Financial support is always welcome and helps keep both me and the project alive and healthy.

So if you can, if this project in any way. either by learning something or simply by helping you save precious time, please consider donating.

## License

This project is released under the [Mozilla Public License 2.0](./LICENSE.md).

By developers, for developers...
