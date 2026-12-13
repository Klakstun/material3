# Material 3 CSS (classless)

A pure-CSS Material Design 3 library. **Link one file and your native HTML elements restyle themselves.** No JavaScript, no framework, no dependencies, no classes, no custom tags.

```html
<link rel="stylesheet" href="material3/material3.css">

<button>Confirm</button>
<button variant="outlined">Cancel</button>

<article>
  <h2>Card title</h2>
  <p>Card content.</p>
</article>

<label variant="outlined"><input placeholder=" "><span>Email</span></label>
```

Open `demo.html` to see everything.

## Browser support

Modern evergreen browsers (roughly 2024+): `@layer`, `:is()`, `:has()`, `light-dark()`, `color-mix()`, registered `@property`, CSS nesting, `:user-invalid`. Without `light-dark()` colors don't resolve, so there is no partial fallback mode.

## The one trade-off: it styles native elements globally

That's the point of this design, but it means `<button>`, `<nav>`, `<article>`, `<header>` (as a child of `<body>`), `<hr>`, `<mark>`, `<dialog>`, `<menu>`, `<progress>`, headings and `<p>` all change appearance on any page that loads it. Plain `<ul>`/`<ol>` are deliberately left alone. Everything lives in cascade layers (`md.tokens < md.base < md.components`), so any **unlayered** CSS you write beats the library without `!important`. Native text element defaults use `:where()` (zero specificity).

## Element map

| Component | Write this |
|---|---|
| Button | `<button>` (filled). Also `<a role="button">`, `<input type="button\|submit\|reset">` |
| Button variants | `variant="tonal \| outlined \| text \| elevated"` |
| Leading icon | `icon="＋"` (glyph or icon-font ligature; not on `<input>`) |
| Icon button | `<button variant="icon \| icon-filled \| icon-tonal \| icon-outlined" aria-label="…">♥</button>` |
| Icon toggle | add `aria-pressed="true\|false"` |
| FAB | `variant="fab \| fab-small \| fab-large \| fab-extended"`, optional `tone="primary\|secondary\|tertiary\|surface"` |
| Card | `<article>` (elevated), `variant="filled \| outlined"`; link in the heading = clickable card; `<footer>` = actions |
| Text field | `<label [variant="outlined"]><input placeholder=" "><span>Label</span><small>Help</small></label>` (also `<textarea>`) |
| Search | `<label><input type="search" placeholder="Search"></label>` |
| Checkbox / radio | `<label><input type="checkbox"> Text</label>`, `<input type="radio">` |
| Switch | `<label><input type="checkbox" role="switch"> Text</label>` |
| Slider | `<input type="range">` |
| Assist / suggestion / input chip | `<button variant="assist \| suggestion \| input">` (`elevated` attribute available) |
| Filter chip | `<label variant="chip"><input type="checkbox"> Text</label>` |
| Top app bar | `<header>` as a child of `<body>` (or `variant="small \| center \| medium \| large"`); `sticky` attribute |
| Navigation bar | `<nav><a href icon="⌂" aria-current="page">Home</a> …</nav>` |
| Rail / drawer | `<nav variant="rail">` / `<nav variant="drawer">` |
| Dialog | `<dialog popover id="x">` (+ `<h2>`, `<p>`, `<footer>`); `static` to render in place |
| Snackbar | any element with `role="status"` |
| Tooltip | `<button>…<span role="tooltip">Text</span></button>` |
| Linear progress | `<progress value="60" max="100">`, or no value for indeterminate |
| Circular progress | `<progress variant="circular" value="60" max="100" style="--value:60">`, no value = spinner; `size="small\|large"` |
| Divider | `<hr>` (`hr[inset]`) |
| List | `<menu><li leading="☺" trailing="12:30">Title<small>Support</small></li></menu>` |
| Menu | `<menu variant="menu">` or `<menu popover>` |
| Badge | `<mark>3</mark>`, `<mark></mark>` is a dot, `corner` pins it |
| Segmented buttons | `<fieldset variant="segmented"><legend>…</legend><label><input type="radio" name="x"> A</label>…</fieldset>` |
| Type scale | native `h1`–`h6`, `p`, `small`; or `typescale="title-medium"` on anything |

Common attributes: `disabled` / `aria-disabled="true"`, `aria-current`, `aria-invalid="true"`, and `data-state="hover|focus|pressed|dragged"` to force a state (docs, screenshots).

## What CSS can and can't do here

- **Dialogs, snackbars, menus** can't open themselves. Use the HTML `popover` attribute with `popovertarget`/`popovertargetaction` (no JS; Esc and click-outside work), or write your own logic. Anchoring a menu to its trigger, auto-dismissing snackbars, and extra focus trapping are out of scope.
- **Text fields** need `placeholder` (a single space is fine); that is how a pure-CSS floating label knows the field is empty.
- **Outlined field notch**: the floated label cuts the border using a background. On a non-default surface, set `--md-text-field-notch` on the field to that color.
- **Slider**: the browser's native range control themed with `accent-color`. A custom filled track needs the value as a CSS number, which only JS can supply.
- **Circular progress**: a native `<progress>` can't expose its value to CSS, so determinate rings need `--value` as well as the real attributes.
- **Indeterminate checkboxes** are a DOM property, not an HTML attribute. The style exists for when your code sets it.
- **Icons** are whatever you put in `icon="…"`: glyphs, emoji, or ligature names if you load an icon font (the default stack tries "Material Symbols Outlined").

## Files

```
material3/
├── material3.css      single entry point; @imports everything into layers
├── tokens.css         shape, elevation, state layers, motion, focus ring
├── themes.css         color roles (light + dark via light-dark())
├── typography.css     type scale tokens + native text defaults
├── base.css           shared state layer + focus ring
├── components/        buttons, icon-buttons, fab, cards, text-fields,
│                      selection, chips, navigation, feedback, miscellaneous
├── demo.html
└── README.md
```

## Design tokens

All on `:root`.

- **Color** `--md-sys-color-*`: `primary`, `on-primary`, `primary-container`, `on-primary-container` (same four for `secondary`, `tertiary`, `error`), `surface`, `surface-dim`, `surface-bright`, `surface-container-lowest|low|(none)|high|highest`, `on-surface`, `on-surface-variant`, `outline`, `outline-variant`, `inverse-surface`, `inverse-on-surface`, `inverse-primary`, `scrim`, `shadow`.
- **Type** `--md-sys-typescale-<role>` and `…-tracking`, roles `display|headline|title|body|label` × `large|medium|small`.
- **Shape** `--md-sys-shape-corner-{none,extra-small,small,medium,large,extra-large,full}` (0, 4, 8, 12, 16, 28px, pill).
- **Elevation** `--md-sys-elevation-0` … `-5`.
- **State layers** `--md-sys-state-{hover,focus,pressed,dragged}-opacity` (.08, .10, .10, .16); `…-disabled-content-opacity` .38, `…-disabled-container-opacity` .12.
- **Motion / focus** `--md-sys-motion-*`, `--md-sys-focus-ring-{color,width,offset}`. Transitions collapse under `prefers-reduced-motion`; looping progress animations slow down instead of stopping.

## Theming

`:root` sets `color-scheme: light dark`, so the page follows `prefers-color-scheme`. Force a theme anywhere with `data-theme="light"` or `data-theme="dark"` (works on any subtree).

Each color is `light-dark(light, dark)`. Re-brand by overriding roles in your own CSS:

```css
:root {
  --md-sys-color-primary:              light-dark(#006A60, #4FDBC8);
  --md-sys-color-on-primary:           light-dark(#FFFFFF, #003731);
  --md-sys-color-primary-container:    light-dark(#9EF2E4, #005048);
  --md-sys-color-on-primary-container: light-dark(#00201C, #9EF2E4);
}
```

Generate a full accessible role set from a seed color with Google's Material Theme Builder, then paste the values into `light-dark()` pairs. Scope a palette to a region by setting the same properties on any element.

## Conventions

- Components keep private state in `--_*` custom properties; only `--md-*` is public API.
- Components set `background-color`, never the `background` shorthand: the state layer is painted via `background-image`.
- Custom attributes (`variant`, `icon`, `tone`, `leading`, `trailing`) are only used where HTML has no native way to express the choice.
