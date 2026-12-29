# Colors

How to use v3's colour tokens in a product. Values: [Theme tokens](tokens/theme.md).

## Which token

A colour goes through two tiers: a **Primitive** (`Navy/100`) holds the hex, and a **Theme token** (`text-primary`, `layer-01`) aliases a Primitive in each theme: Light, Ash, Onyx and Dark (Theme colour concept). Use the Theme token. A Primitive doesn't change with the mode. In code too, a Theme variable points to a Primitive variable and never holds a hex.

| You are colouring | Use |
|---|---|
| Text | `Text/*`; a link is `Link/*` |
| An icon | `Icon/*` |
| A page | `Background/*` |
| A card, sheet or other container on the page | `Layer/*` |
| A field's fill | `Field/*` |
| A line or outline | `Border/*` |
| A status, as an outline, a fill or a bar: success, warning, error, info | `Support/*` |
| A status icon beside its message | `icon-positive`, `icon-warning`, `icon-negative` |
| A gain or a loss, as text | `text-positive`, `text-negative` |
| A gain or a loss, as a chart mark | `chart-positive`, `chart-negative` |
| A category: an asset class, a sector, a tax-saving fund | `Domain/*` |
| A risk level | `Risk/*`, in the set for the thing rated: the investor, the fund or the credit rating |

- `*-on-color` goes on a colour fill, `*-on-brand` on the brand yellow, and `*-inverse` on a fill that inverts with the mode (`background-inverse`).
- A gain is not a status: don't use `Support/*` for it.
- `Risk/*` is a fill, never text, and is always shown with the level's number or name.
- `Accent/*` is not a chart palette, and has the same value in every theme.
- Tag, Banner, Button and Notification have tokens of their own, which the component carries. Don't use them elsewhere, with one exception, below.

## Coloured text with no meaning of its own

Text or an icon that is blue, purple or orange only to tell it apart takes Tag's colour for a label with no fill, `Tag/<Colour>/Tertiary/color`, so it matches the tags beside it. Before you reach for it:

1. It means a gain, a loss, a status or a link: take that token.
2. It names a category or a type: use the Display tag component.
3. Neither: take `Tag/<Colour>/Tertiary/color`. It passes 4.5:1 on the four surfaces under [Contrast](#contrast), in every theme.

On a colour fill, text is `text-on-color` whatever its hue, as a Primary tag's is.

## Names in code

A CSS variable takes the last part of the token's path when that says its group, else the whole path:

```css
:root {
  /* Primitives: the only place a hex is written */
  --black-85a: #000000d9;
  --white-100: #ffffff;
  --grey-70: #3a3a3c;
  --grey-85: #242426;
  --grey-90: #1c1c1e;
  --green-100: #00e76b;

  /* Theme */
  --text-primary: var(--black-85a);       /* Text/text-primary */
  --layer-01: var(--white-100);           /* Layer/layer-01 */
  --accent-green-100: var(--green-100);  /* Accent/Green/100 */
}
[data-theme="ash"] {
  --text-primary: var(--white-100);
  --layer-01: var(--grey-70);
}
[data-theme="onyx"] {
  --text-primary: var(--white-100);
  --layer-01: var(--grey-85);
}
[data-theme="dark"] {
  --text-primary: var(--white-100);
  --layer-01: var(--grey-90);
}
```

`[data-theme]` is an example: use the switch your product has. The [migration guides](../getting-started/migrating/README.md) list the name of every token.

## Contrast

The floor is WCAG 2.2 AA. `Text/*` and `Link/*` tokens are made to pass 4.5:1 on `background-primary`, `background-secondary`, `layer-01` and `layer-02` in every theme. On any other fill, check the pair. Disabled text has no target, so never put something the user must read in `text-disabled`.
