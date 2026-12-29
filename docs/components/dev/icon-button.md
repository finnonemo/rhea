# Icon button: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android); the iOS glass look and the grouped toolbar buttons aren't here. When to use an Icon button, and which one, is in its [usage page](../icon-button.md).
> The tables are generated from the design's own values.

An Icon button shows no words. **Give every one a name** for a screen reader: see [Accessibility](#accessibility).

## Choose Hierarchy and Type

| Need | Use |
|---|---|
| Most icon actions | Secondary Default |
| Inside a surface that has its own edge: a bar, a banner, a sheet header, a list row | Tertiary Default |
| The one main action of a screen, such as add | Primary Default |
| A branded moment | Primary Brand |
| Start a deletion, then confirm it | Secondary Danger |
| Over a photo, a map or a header | Primary or Secondary Inverse |
| On an inverse surface such as a Snackbar | Tertiary Inverse, or Primary Inverse for a filled one |

- Use a [Button](button.md) with a label when people may not know the icon.
- The last step of a deletion is a Button with a label. Never use Primary Danger on an Icon button, although the design has it.
- Don't put Tertiary over a photo, or alone on a page.

## Anatomy

```
Touch target          at least 48 × 48, invisible
  Circle              width = height
    Icon              one glyph, centred; a spinner takes its place while Loading
  Focus ring          keyboard focus only, outside the circle
```

## Color

![Six icon buttons in Light and Dark, one for each common Hierarchy and Type, with the tokens of its fill and icon](pictures/icon-button-color.png)

| Hierarchy | Type | Fill | Fill, hover and keyboard focus | Fill, pressed | Icon and spinner arc | Focus ring |
| --- | --- | --- | --- | --- | --- | --- |
| **Primary** | Default | `--button-primary` | `--button-primary-hover` | `--button-primary-active` | `--icon-on-color` | `--focus` |
| **Primary** | Brand | `--button-highlight` | `--button-highlight-hover` | `--button-highlight-active` | `--icon-on-brand` | `--focus` |
| **Primary** | Danger | `--button-danger` | `--button-danger-hover` | `--button-danger-active` | `--icon-on-color` | `--focus` |
| **Primary** | Inverse | `--button-inverse` | `--button-inverse-hover` | `--button-inverse-active` | `--icon-primary` | `--focus-inverse` |
| **Secondary** | Default | `--button-secondary` | `--button-secondary-hover` | `--button-secondary-active` | `--icon-primary` | `--focus` |
| **Secondary** | Danger | `--button-secondary` | `--button-secondary-hover` | `--button-secondary-active` | `--icon-negative` | `--focus` |
| **Secondary** | Inverse | `--button-secondary-inverse` | `--button-secondary-inverse-hover` | `--button-secondary-inverse-active` | `--icon-primary` | `--focus` |
| **Tertiary** | Default | none | `--button-secondary-hover` | `--button-secondary-active` | `--icon-primary` | `--focus` |
| **Tertiary** | Inverse | none | `--button-tertiary-inverse-hover` | `--button-tertiary-inverse-active` | `--icon-inverse` | `--focus-inverse` |

- **none** is no fill: the surface shows through.
- Secondary Inverse also has a 1 px border in `--border-subtle`, except when Disabled or Skeleton.
- Primary Inverse has a shadow: y 4, blur 16, black at 12%, except when Disabled or Skeleton.
- Primary and Secondary of Type Default, Brand and Danger have a soft shadow in every state: y 8, blur 40, black at 12%. Tertiary has none. **Open question 1**
- The focus ring is 2 thick with a 2 gap outside the circle, on keyboard focus only (`:focus-visible`).

| Which | Disabled: fill | icon | Skeleton: fill |
| --- | --- | --- | --- |
| All but the rows below | `--button-disabled` | `--icon-disabled` | `--skeleton-element` |
| Primary Inverse | `--button-inverse-disabled` | `--icon-inverse-disabled` | `--skeleton-element-inverse` |
| Tertiary Default | none | `--icon-disabled` | `--skeleton-element` |
| Tertiary Inverse | none | `--icon-inverse-disabled` | `--skeleton-element-inverse` |

## Structure and size

![The five sizes, with the width and height of the circle and the size of the icon](pictures/icon-button-size.png)

![Small and XSmall in a touch target of 48 by 48, and the focus ring round a button](pictures/icon-button-touch-and-focus.png)

| Size | Circle, width and height | Icon size | Touch target |
| --- | --- | --- | --- |
| **XSmall** | 28 `--sizing-control-xsmall` | 13 | 48 × 48 |
| **Small** | 36 `--sizing-control-small` | 15 | 48 × 48 |
| **Medium** | 48 `--sizing-control-medium` | 17 | 48 × 48 |
| **Large** | 56 `--sizing-control-large` | 20 | 56 × 56 |
| **XLarge** | 64 `--sizing-control-xlarge` | 28 | 64 × 64 |

| Size | Use for |
|---|---|
| XLarge | a floating action over content or a map |
| Large | an important action over a photo or a header |
| Medium | the default: bars and content |
| Small | a banner's close, compact rows, beside a heading |
| XSmall | inside a row |

- Sizes are in px, with the token's name in code where it has one. The circle is fully round (`border-radius: 9999px`) and has no padding.
- The icon is one glyph from Font Awesome Sharp Solid. It is never a word, a number or initials.
- Small and XSmall look smaller than 48 but still take a 48 × 48 tap. Keep two targets from overlapping.
- Buttons side by side share one Size. A bar holds three at most; put the rest in a [Menu](../menu.md) behind an `ellipsis-vertical` button.

## States

![Primary, Secondary and Tertiary in each state, in Light and Dark](pictures/icon-button-states.png)

| State | On the web | What happens |
|---|---|---|
| Hover | `:hover` | the fill changes |
| Keyboard focus | `:focus-visible` | the hover fill, and the ring |
| Pressed | `:active` | the fill changes |
| Loading | `aria-busy="true"` | the fill stays, a spinner replaces the icon, and more taps do nothing. **Open question 4** |
| Disabled | `disabled` | avoid it: an icon alone can't say what is missing |
| Skeleton | no button | a plain circle while the screen first loads |

- **Spinner**: a quarter arc in the icon's colour on a ring in `--border-on-color`, 20 across and 3 thick in a 24 box at every Size, one turn a second.
- The fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it. With reduced motion the spinner doesn't turn.

## Behaviour

- **Tooltip, web only:** show the name in a [Tooltip](../tooltip.md) after 100 ms of hover, and at once on keyboard focus. Close it 300 ms after the pointer leaves the button and the tip, and at once on blur or Esc.
- A phone has no tooltip. There the icon alone must say what it does, or use a Button with a label.
- **A button that turns something on and off**, such as sound: keep one name and set `aria-pressed`, or change the name with the icon ("ปิดเสียง", then "เปิดเสียง"). Don't do both. **Open question 2**
- **Danger:** the tap on Secondary Danger opens a confirmation. It doesn't delete yet.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<button type="button">` | `Button` | `Role.Button` |
| Name | `aria-label` | `accessibilityLabel` | `contentDescription` |
| The icon | `aria-hidden="true"` | hidden | no description of its own |
| Keyboard | Tab reaches it, Enter or Space presses it | | |
| Loading | `aria-busy="true"` | busy | busy |
| Disabled | `disabled` | announced as dimmed | announced as disabled |

- **Name the action, not the picture**: "ค้นหากองทุน", not "แว่นขยาย". Write it in the language of the screen.
- An icon font reads out its own characters if you don't hide it.
- The tooltip shows the same words as the name. Make sure a screen reader says them once: don't also link the tooltip with `aria-describedby`.
- **What is read:** the name, then "button".
- **Large text:** the circle is a fixed size, and the icon outgrows it at the largest text sizes. **Open question 3**

## Example

One way to write it, not the only one.

```html
<button type="button" class="icon-button icon-button--secondary icon-button--medium" aria-label="ค้นหากองทุน">
  <span class="icon" aria-hidden="true">magnifying-glass</span>
</button>
```

## Check your build

- [ ] Every button has a name that says its action.
- [ ] A screen reader says the name once, and never the icon's own name.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The Tab key shows the ring and the tooltip; a mouse click shows no ring.
- [ ] Small and XSmall take a tap anywhere in 48 × 48.
- [ ] A second tap while Loading does nothing, and focus stays on the button.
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

## Open questions

1. **The soft shadow.** The design draws it on Primary and Secondary (Default, Brand, Danger), while [Button](button.md) has none. This draft keeps it, as the design shows it.
2. **A button that is "on".** The design has no selected look. Where the icon has a natural pair (sound on, sound off), this draft changes the icon. Where it has none (a favourite heart), this draft uses the Regular glyph for off and Solid for on, with `aria-pressed`.
3. **Large text.** This draft keeps the circle and the icon at their fixed sizes, and on iOS shows the name in the Large Content Viewer.
4. **Loading and focus.** The design says a loading button can't be tapped. On the web, ignore the tap rather than setting `disabled`, which would drop keyboard focus.
