# Button: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android); the iOS glass look isn't here. When to use a Button, and which one, is in its [usage page](../button.md).
> The tables are generated from the design's own values.

## Choose Hierarchy and Type

| Need | Use |
|---|---|
| The one action most people take next; one on a screen | Primary Default |
| Most other actions | Secondary Default |
| A way out: cancel, skip, not now | Tertiary Default |
| A branded moment, such as joining a membership | Primary Brand |
| Start a deletion, then confirm it | Secondary Danger, then Primary Danger |
| On an inverse surface such as a Snackbar, or over a photo or a map | Inverse |

A tap that only goes somewhere is a [Link](link.md).

## Anatomy

```
Touch target          at least 48 × 48, invisible
  Button              the pill
    Leading icon      optional
    Label             centred; a Subtitle may sit under it
    Trailing icon     optional
```

## Color

![Seven buttons in Light and Dark, one for each Hierarchy and Type, with the tokens of its fill and label](pictures/button-color.png)

| Hierarchy | Type | Fill | Fill, hover and keyboard focus | Fill, pressed | Label | Icon | Focus ring |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Primary** | Default | `--button-primary` | `--button-primary-hover` | `--button-primary-active` | `--text-on-color` | `--icon-on-color` | `--focus` |
| **Primary** | Brand | `--button-highlight` | `--button-highlight-hover` | `--button-highlight-active` | `--text-on-brand` | `--icon-on-brand` | `--focus` |
| **Primary** | Danger | `--button-danger` | `--button-danger-hover` | `--button-danger-active` | `--text-on-color` | `--icon-on-color` | `--focus` |
| **Primary** | Inverse | `--button-inverse` | `--button-inverse-hover` | `--button-inverse-active` | `--text-primary` | `--icon-primary` | `--focus-inverse` |
| **Secondary** | Default | `--button-secondary` | `--button-secondary-hover` | `--button-secondary-active` | `--text-primary` | `--icon-primary` | `--focus` |
| **Secondary** | Danger | `--button-secondary` | `--button-secondary-hover` | `--button-secondary-active` | `--text-negative` | `--icon-negative` | `--focus` |
| **Secondary** | Inverse | `--button-secondary-inverse` | `--button-secondary-inverse-hover` | `--button-secondary-inverse-active` | `--text-primary` | `--icon-primary` | `--focus` |
| **Tertiary** | Default | none | `--button-secondary-hover` | `--button-secondary-active` | `--text-primary` | `--icon-primary` | `--focus` |
| **Tertiary** | Danger | none | `--button-secondary-hover` | `--button-secondary-active` | `--text-negative` | `--icon-negative` | `--focus` |
| **Tertiary** | Inverse | none | `--button-tertiary-inverse-hover` | `--button-tertiary-inverse-active` | `--text-inverse` | `--icon-inverse` | `--focus-inverse` |

- **none** is no fill: the surface shows through.
- Secondary Inverse also has a 1 px border in `--border-subtle`, except when Disabled or Skeleton.
- Primary Inverse has a shadow: y 4, blur 16, black at 12%.
- The focus ring is 2 thick with a 2 gap outside the pill, on keyboard focus only (`:focus-visible`).

| Which | Disabled: fill | label | icon | Skeleton: fill |
| --- | --- | --- | --- | --- |
| All but the rows below | `--button-disabled` | `--text-disabled` | `--icon-disabled` | `--skeleton-element` |
| Primary Inverse | `--button-inverse-disabled` | `--text-inverse-disabled` | `--icon-inverse-disabled` | `--skeleton-element-inverse` |
| Tertiary Inverse | `--button-tertiary` | `--text-inverse-disabled` | `--icon-inverse-disabled` | `--skeleton-element-inverse` |

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | XSmall | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Label** | Small, Medium, Medium (Expressive) | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Large, Large (Expressive) | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Subtitle** | Medium and Large, Expressive too | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The Subtitle is in the Label's colour.

## Structure and size

![The six sizes, with the height, the padding, the gaps and the text style of each](pictures/button-size.png)

![Large and Medium with a Subtitle: the padding above and below is smaller, and the height is the same](pictures/button-subtitle.png)

![Small and XSmall in a touch target 48 high, and the focus ring round a button](pictures/button-touch-and-focus.png)

| Size | Min height | Min width | Padding left, right | Padding top, bottom | Padding top, bottom, with a Subtitle | Gap | Icon |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **XSmall** | 28 | none | 12 `--spacing-04` | 4 `--spacing-02` | not used | 4 `--spacing-02` | 13 |
| **Small** | 36 | none | 16 `--spacing-05` | 6 | not used | 4 `--spacing-02` | 15 |
| **Medium** | 48 | none | 24 `--spacing-06` | 12 `--spacing-04` | 3 | 8 `--spacing-03` | 15 |
| **Medium (Expressive)** | 48 | 256 | 16 `--spacing-05` | 12 `--spacing-04` | 3 | 8 `--spacing-03` | 15 |
| **Large** | 56 | none | 24 `--spacing-06` | 16 `--spacing-05` | 7 | 8 `--spacing-03` | 17 |
| **Large (Expressive)** | 56 | 256 | 24 `--spacing-06` | 16 `--spacing-05` | 7 | 8 `--spacing-03` | 17 |

- In px, with the token's name in code where it has one. Icons are Font Awesome Sharp Solid.
- The pill is fully round (`border-radius: 9999px`). Heights are minimums: it grows when the label wraps or the user enlarges text.
- The Label wraps at 200, or at the button's width when the button fills its column. Never cut it.
- Small and XSmall look smaller than 48 but still take a 48 × 48 tap. Keep two targets from overlapping.
- Medium is the default. Large is for the bar at the bottom of a screen and a sheet's footer. Buttons side by side share one size.

## States

![Primary, Secondary and Tertiary in each state, in Light and Dark](pictures/button-states.png)

| State | On the web | What happens |
|---|---|---|
| Hover | `:hover` | the fill changes |
| Keyboard focus | `:focus-visible` | the hover fill, and the ring |
| Pressed | `:active` | the fill changes |
| Loading | `aria-busy="true"` | the fill stays, a 24 spinner replaces the label and icons, and more taps do nothing. **Open question 1** |
| Disabled | `disabled` | avoid it: keep the button on, and say what is missing when it is tapped |
| Skeleton | no text | while the screen first loads |

- **Spinner**: a quarter arc in the Label's colour on a ring in `--border-on-color`, 20 across and 3 thick, one turn a second.
- The fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<button>`, with `type="button"` unless it submits | `Button` | `Role.Button` |
| Name | the Label, then the Subtitle | the same | the same |
| Keyboard | Tab reaches it, Enter or Space presses it | | |
| Loading | `aria-busy="true"` | busy | busy |
| Disabled | `disabled` | announced as dimmed | announced as disabled |

- A `<button>` does the keyboard for you. An `<a>` styled as a button doesn't take Space, so use one only for a [Link](link.md).
- An icon beside a label is decoration: hide it from a screen reader. A button with an icon and no label is an Icon button.

## Example

One way to write it, not the only one.

```html
<button type="submit" class="button button--primary button--large">ถัดไป</button>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The screen has at most one Primary.
- [ ] The Tab key shows the ring; a mouse click doesn't.
- [ ] Small and XSmall take a tap anywhere in 48 × 48.
- [ ] A second tap while Loading does nothing, and the button keeps its width.
- [ ] With text at 200%, a long Thai label wraps inside the pill and isn't cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-danger` | `Button/button-danger` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` |
| `--button-danger-active` | `Button/button-danger-active` | Red/145 `#9d0606` | Red/145 `#9d0606` | Red/145 `#9d0606` | Red/145 `#9d0606` |
| `--button-danger-hover` | `Button/button-danger-hover` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` |
| `--button-disabled` | `Button/button-disabled` | Navy/10A `#01172b1a` | Black/18A `#0000002e` | White/10A `#ffffff1a` | White/10A `#ffffff1a` |
| `--button-highlight` | `Button/button-highlight` | Yellow/100 `#f2f93c` | Yellow/125 `#d9e107` | Yellow/125 `#d9e107` | Yellow/125 `#d9e107` |
| `--button-highlight-active` | `Button/button-highlight-active` | Yellow/75 `#f5fb6d` | Yellow/75 `#f5fb6d` | Yellow/75 `#f5fb6d` | Yellow/75 `#f5fb6d` |
| `--button-highlight-hover` | `Button/button-highlight-hover` | Yellow/85 `#f4fa59` | Yellow/85 `#f4fa59` | Yellow/85 `#f4fa59` | Yellow/85 `#f4fa59` |
| `--button-inverse` | `Button/button-inverse` | Grey/0 `#ffffff` | Grey/90 `#1c1c1e` | Grey/90 `#1c1c1e` | Grey/90 `#1c1c1e` |
| `--button-inverse-active` | `Button/button-inverse-active` | Grey/15 `#d9d9de` | Grey/75 `#333335` | Grey/75 `#333335` | Grey/75 `#333335` |
| `--button-inverse-disabled` | `Button/button-inverse-disabled` | White/10A `#ffffff1a` | Navy/10A `#01172b1a` | Navy/10A `#01172b1a` | Navy/10A `#01172b1a` |
| `--button-inverse-hover` | `Button/button-inverse-hover` | Grey/10 `#e5e5ea` | Grey/85 `#242426` | Grey/85 `#242426` | Grey/85 `#242426` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-primary-active` | `Button/button-primary-active` | Navy/80 `#344555` | Navy/60 `#677480` | Navy/65 `#5a6875` | Navy/65 `#5a6875` |
| `--button-primary-hover` | `Button/button-primary-hover` | Navy/90 `#1a2e40` | Navy/60 `#677480` | Navy/65 `#5a6875` | Navy/65 `#5a6875` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--button-secondary-active` | `Button/button-secondary-active` | Navy/15A `#01172b26` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--button-secondary-hover` | `Button/button-secondary-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--button-secondary-inverse` | `Button/button-secondary-inverse` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/75 `#333335` | Grey/75 `#333335` |
| `--button-secondary-inverse-active` | `Button/button-secondary-inverse-active` | Grey/15 `#d9d9de` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--button-secondary-inverse-hover` | `Button/button-secondary-inverse-hover` | Grey/10 `#e5e5ea` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--button-tertiary` | `Button/button-tertiary` | Navy/0A `#01172b00` | White/0 `#ffffff00` | White/0 `#ffffff00` | White/0 `#ffffff00` |
| `--button-tertiary-inverse-active` | `Button/button-tertiary-inverse-active` | White/15A `#ffffff26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` |
| `--button-tertiary-inverse-hover` | `Button/button-tertiary-inverse-hover` | White/12A `#ffffff1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--focus-inverse` | `Focus/focus-inverse` | White/100 `#ffffff` | Black/100 `#000000` | Black/100 `#000000` | Black/100 `#000000` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-inverse` | `Icon/icon-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--icon-inverse-disabled` | `Icon/icon-inverse-disabled` | White/45A `#ffffff73` | Black/45A `#00000073` | Black/45A `#00000073` | Black/45A `#00000073` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-on-brand` | `Icon/icon-on-brand` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--icon-on-color` | `Icon/icon-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--skeleton-element-inverse` | `Skeleton/skeleton-element-inverse` | Grey/75 `#333335` | Navy/15 `#d9dcdf` | Navy/15 `#d9dcdf` | Navy/15 `#d9dcdf` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-inverse-disabled` | `Text/text-inverse-disabled` | White/45A `#ffffff73` | Black/45A `#00000073` | Black/45A `#00000073` | Black/45A `#00000073` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-on-brand` | `Text/text-on-brand` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Loading's width and focus.** The design hides the label but doesn't say how wide the button stays. This draft keeps the width it had. It also says a loading button can't be tapped; on the web, ignore the tap rather than setting `disabled`, which would drop keyboard focus.
