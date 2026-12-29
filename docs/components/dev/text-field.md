# Text field: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). When to use a Text field, and what to write in it, is in its [usage page](../text-field.md).
> The tables are generated from the design's own values.

## Anatomy

```
Title                        always shown, above the field
Field                        the box
  Value or Placeholder       one line
  Unit                       optional: ฿, หน่วย or %, after the value
  Warning icon or spinner    only in those states
Line under the field         helper text, or the state's message with its icon
```

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the value and the line under the field](pictures/text-field-color.png)

| State | Field fill | Field stroke | Title | Value | Placeholder | Line under the field | Icon |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-negative` | `--icon-negative`, in the message |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-positive` | `--icon-positive`, in the message |
| **Warning** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-primary` | `--icon-warning`, in the field |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | spinner, in the field |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | none |

- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- The unit takes the value's colour.
- **Icons** are Font Awesome Sharp Solid: `circle-exclamation` for Error, `circle-check` for Success, `triangle-exclamation` for Warning.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` and a 120 × 16 bar of the same colour, radius 4, for the Title. No text.
- **Spinner**: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second. At 24 the ring is 20 across and 3 thick; at 20 it is 15 and 2.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Value, placeholder, unit** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, placeholder, unit** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Value, placeholder, unit** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field, 56 high with 16 at each side, 8 under its Title and 8 above its helper text, with the text style of each](pictures/text-field-structure.png)

![Large, Medium and Small: 56, 48 and 36 high, with 16 at each side, and the text style of the Title](pictures/text-field-size.png)

| Size | Field min height | Padding left, right | Gap inside | Radius | Warning icon | Spinner |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 | 24 |
| **Medium** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |
| **Small** | 36 `--sizing-control-small` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the Field and the line under it; 4 between a message and its icon, which is 15. The field fills its column's width.
- Heights are minimums. The field grows when the user enlarges text; never fix its height.
- Use one size in a form. Large is the default.
- The Title and the line under the field wrap. The value and the placeholder stay on one line and end in "…".

## States

![The eleven states in Light and Dark](pictures/text-field-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` | while the pointer or finger is down |
| Active | `:focus`, reached by a click or a tap | while the user edits |
| Focus | `:focus`, reached from the keyboard | while the user edits, after moving to the field with the Tab key |
| Error | `aria-invalid="true"` | the value is wrong, or a required field is empty after the user tries to go on. Not before the user reaches the field |
| Success | your own class | the value was checked and passed. Not for "filled in" |
| Warning | your own class | the value can go through, but the user should look at it |
| Read-only | `readonly` | the user can't change it, and it is sent with the form |
| Loading | `aria-busy="true"` | the value is being checked |
| Disabled | `disabled` | while the form is being sent |

**Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches a text input however it was reached. Remember the last input in script: a Tab key press sets `data-input="keyboard"` on the page's root, a `pointerdown` sets `data-input="pointer"`. Active is the default, so a field still shows it is in use if the script doesn't run.

An Error, Success or Warning always comes with a message, which takes the helper text's place.

### When states combine

- **Error, Success or Read-only, in focus:** keep that state's fill and stroke, and add a ring outside the field: 2 thick in `--focus`, a 2 gap, radius 12. Without it, a user sent back to a wrong field can't see where they are. This is the draft's proposal.
- **Disabled** wins over every other state.

## Behaviour

- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.
- Pick the keyboard for the content: `type="email"`, `type="tel"`, `inputmode="numeric"`.
- For a password, a search, a PIN or OTP, or a flow's main amount, use that component instead.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input>` with a `<label for>` | `UITextField` / `TextField` | `EditText` / `TextField` |
| Name | the Title, never the placeholder | the same | the same |
| Line under the field | `aria-describedby` | hint | error text for an Error |
| Keyboard | Tab reaches it, and typing edits it | | |
| Disabled | out of the Tab order | announced as dimmed | announced as disabled |
| Read-only | stays in the Tab order | not editable | not editable |

## Example

One way to write it, not the only one.

```html
<div class="field">
  <label for="email">อีเมล</label>
  <input id="email" type="email" autocomplete="email"
         placeholder="เช่น somchai@example.com"
         aria-invalid="true" aria-describedby="email-message">
  <p id="email-message">อีเมลต้องมี @ เช่น somchai@example.com</p>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] Text doesn't move when the stroke appears.
- [ ] A click or a tap shows Active; the Tab key shows Focus.
- [ ] A focused field always shows it, in Error and Read-only too.
- [ ] Clicking the Title puts the cursor in the field.
- [ ] An Error shows a stroke, an icon and a message, and a screen reader reads the message with the field.
- [ ] With text at 200%, nothing is cut off except a long value or placeholder.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-warning` | `Icon/icon-warning` | Orange/115 `#d3540c` | Orange/85 `#f47b37` | Orange/90 `#f3742b` | Orange/90 `#f3742b` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--support-success` | `Support/support-success` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-placeholder` | `Text/text-placeholder` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Hover.** The design has no hover look, so this draft shows no change on hover.
2. **Small is 36 high**, under the 48 touch target other controls keep. The design allows it for a field; on a phone, prefer Medium or Large.
