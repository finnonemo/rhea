# Stepper: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Stepper, and what to write in it, is in its [usage page](../stepper.md).
> The tables are generated from the design's own values.

A Stepper sets a small whole number, with a minimum, a maximum and a fixed step. The user taps minus or plus, or types the number. For an amount of money, use an [Amount field](amount-field.md) or a [Text field](text-field.md).

## Anatomy

```
Title                        always shown, above the field
Field                        the box
  Value                      a whole number, typed or stepped
  Unit                       optional, after the value
  Warning icon or spinner    only in those states
  Minus, Plus                two icon buttons at the right end
Line under the field         helper text, or the state's message with its icon
```

## Color

![Eight states in Light and Dark, with the tokens of the fill, the stroke, the value and the line under the field](pictures/stepper-color.png)

| State | Field fill | Field stroke | Title | Value | Unit | Line under the field | State icon | Minus and plus |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | none | `--icon-primary` |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | none | `--icon-primary` |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | none | `--icon-primary` |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | none | `--icon-primary` |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-negative` | `--icon-negative`, in the message | `--icon-primary` |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-positive` | `--icon-positive`, in the message | `--icon-primary` |
| **Warning** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-primary` | `--icon-warning`, in the field | `--icon-primary` |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | none | hidden |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-secondary` | `--text-helper` | spinner, in the field | `--icon-primary` |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | none | `--icon-disabled` |

The two buttons are Tertiary [Icon buttons](icon-button.md), with the icons `minus` and `plus`:

| Button | Fill | Icon | Ring |
| --- | --- | --- | --- |
| **Enabled** | none | `--icon-primary` | none |
| **Hover** | `--button-secondary-hover` | `--icon-primary` | none |
| **Pressed** | `--button-secondary-active` | `--icon-primary` | none |
| **Keyboard focus** | `--button-secondary-hover` | `--icon-primary` | `--focus` |
| **At its limit, or Disabled** | none | `--icon-disabled` | none |

- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- **Icons** are Font Awesome Sharp Solid: `circle-exclamation` for Error, `circle-check` for Success, `triangle-exclamation` for Warning.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` and a 120 × 16 bar of the same colour, radius 4, for the Title. No text and no buttons.
- **Spinner**: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second. At 24 the ring is 20 across and 3 thick; at 20 it is 15 and 2.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 700 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Value, unit** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, unit** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Value, unit** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field, 56 high, with 16 before the value, 16 before the buttons, 8 under its Title and 8 above its helper text](pictures/stepper-structure.png)

![Large, Medium and Small: 56, 48 and 36 high](pictures/stepper-size.png)

![The two buttons' touch targets, 48 × 48, on a Large field and on a Small one, where they reach past the field](pictures/stepper-touch.png)

| Size | Field min height | Padding left | Padding right | Gap inside | Radius |
| --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 16 `--spacing-05` | 0 | 16 `--spacing-05` | 8 `--radius-sm` |
| **Medium** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 0 | 16 `--spacing-05` | 8 `--radius-sm` |
| **Small** | 36 `--sizing-control-small` | 16 `--spacing-05` | 0 | 16 `--spacing-05` | 8 `--radius-sm` |

| Size | [Icon button](icon-button.md) size | Circle | Touch target | Icon | Warning icon | Spinner |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | Tertiary, Medium | 48 × 48 | 48 × 48 | 17 | 17 | 24 |
| **Medium** | Tertiary, Small | 36 × 36 | 48 × 48 | 15 | 15 | 20 |
| **Small** | Tertiary, XSmall | 28 × 28 | 48 × 48 | 13 | 15 | 20 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the field and the line under it; 4 between a message and its icon, which is 15. No gap between the two buttons.
- Minus comes first, then plus, at the right end.
- On Small, each 48 target reaches 6 above and below the field. Don't clip it.
- Heights are minimums. The field grows when the user enlarges text. When the value and unit don't fit, the unit drops under the value.
- Use one size in a form, the same as its text fields. Large is the default.
- Keep values to about three digits.

## Unit

![A Stepper with its unit, months, right after the value](pictures/stepper-unit.png)

- The unit follows the value, in the same text style, with no gap of the layout's own.
- Put a no-break space before `฿`, `หน่วย` or a word, and none before `%`.
- A count's own word, such as `คน` or `งวด`, can be the unit.
- The unit is shown, never typed by the user. It takes the Unit colour in the table above, and dims with the value.

## Limits

![A Stepper at its minimum with minus off, and one at its maximum with plus off](pictures/stepper-limits.png)

- Always set a minimum and a maximum, and say the range in the helper text.
- At the minimum, turn minus off. At the maximum, turn plus off.
- Start at the value most people pick. Don't start empty.

## States

![The eleven states in Light and Dark](pictures/stepper-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` on the input | while the pointer or finger is down on the field, not on a button |
| Active | `:focus`, reached by a click or a tap | while the user types |
| Focus | `:focus`, reached from the keyboard | the user moved to the field with the Tab key |
| Error | `aria-invalid="true"` | the number is past a limit, a required field is empty, or the system refuses it |
| Success | your own class | the number was checked and passed |
| Warning | your own class | the number can go through, but the user should check it |
| Read-only | `readonly`, no buttons | the user can't change it, and it is sent with the form |
| Loading | `aria-busy="true"` | the number is being checked. The buttons stay on |
| Disabled | `disabled`, on the input and both buttons | while the form is being sent |
| Skeleton | your own class | while the screen first loads |

- The state sits on the input, and the field takes its look from it, with `:has()`. Don't use `:focus-within`: a focused button would light the field.
- **Telling Focus from Active on the web:** as for a [Text field](text-field.md).
- **Focus** draws the focus stroke and one ring outside the field: 2 thick in `--focus`, a 2 gap, radius 12. The design shows this ring as a sample beside the component, not in the Focus state itself. **Open question 8**
- **Error, Success or Read-only, in focus:** keep that state's look and add the same ring. **Open question 1**

## Stepping

- A tap changes the value by one step at once, with no animation and no haptic.
- **Never go past a limit.** A step that would, stops at the limit.
- With a typed value at or above the maximum, plus is off and minus goes to the maximum.
- With a typed value at or below the minimum, minus is off and plus goes to the minimum.
- From an empty field, a tap puts in the minimum.
- **Press and hold** repeats the step. The design asks for the platform's own rate. The web has none, so this draft waits 500 ms, then steps every 100 ms. Stop when the pointer or finger lifts, leaves the button or is cancelled, at a limit, and when the page loses focus. **Open question 2**

## Typing

- Whole numbers only. Use `inputmode="numeric"`.
- Don't accept `.`, `,`, `-`, `+` or `e`.
- A typed number past a limit stays as typed and shows an Error that says the limit, such as "ต้องไม่เกิน 9 คน". Don't change it for the user.
- Check it when the user leaves the field, or tries to go on. **Open question 3**
- With `type="number"`: hide the browser's own arrows, and stop the mouse wheel from changing the value while the field has focus.

## Keyboard

| Key, in the field | Does |
|---|---|
| Arrow Up | one step up, up to the maximum |
| Arrow Down | one step down, down to the minimum |
| Home | goes to the minimum |
| End | goes to the maximum |
| Page Up, Page Down | nothing of their own |
| Tab | field, then minus, then plus |

- Space or Enter on a button steps once. Holding the key may repeat, and stops at the limit.
- Home, End, Page Up and Page Down are this draft's. A number input doesn't move to its limits by itself, so write Home and End yourself. **Open question 4**

## Behaviour

- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="number">` (a spinbutton) and two `<button>`s | a text field on the number pad, and two buttons | `EditText`, `inputType="number"`, and two buttons |
| Name | the Title | the same | the same |
| Buttons' names | "ลด" or "เพิ่ม", then the Title | the same | the same |
| Value and limits | `value`, `min`, `max`, `step` | the value | the value |
| Line under the field | `aria-describedby` | hint | error text for an Error |
| Error | `aria-invalid="true"` | read when it appears | the same |
| Disabled | out of the Tab order | found, announced as dimmed | found, announced as disabled |
| Read-only | stays in the Tab order | not editable | not editable |

- **After a button press**, focus stays on the button, so the new value isn't read by itself. Put the value and its unit, such as "3 คน", in a hidden `role="status"` element. When a button is held, say only the last value.
- **A button at its limit must not lose focus.** A `disabled` button can drop focus to the page. On the web, use `aria-disabled="true"` and ignore the press, with the same look. **Open question 5**
- A unit is read with the value: tie it to the input with `aria-describedby`.
- When the message changes to an Error, have it read with `aria-live="polite"`.

## Example

One way to write it, not the only one.

```html
<label for="travellers">จำนวนผู้เดินทาง</label>
<div class="stepper">
  <input id="travellers" type="number" inputmode="numeric" min="1" max="9" step="1" value="2"
         aria-describedby="travellers-help">
  <button type="button" aria-label="ลดจำนวนผู้เดินทาง" aria-controls="travellers">
    <span class="icon icon-minus" aria-hidden="true"></span>
  </button>
  <button type="button" aria-label="เพิ่มจำนวนผู้เดินทาง" aria-controls="travellers">
    <span class="icon icon-plus" aria-hidden="true"></span>
  </button>
</div>
<p id="travellers-help">1–9 คน</p>
<p class="visually-hidden" role="status"></p>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] No tap, key, hold or wheel takes the value past a limit.
- [ ] Holding a button stops when you let go, and at the limit.
- [ ] A typed number past a limit stays, with an Error that says the limit.
- [ ] At a limit the button looks off and keeps keyboard focus.
- [ ] A screen reader says the new value after a button press.
- [ ] On Small, the whole 48 target of each button works.
- [ ] Read-only has no buttons and can still be copied.
- [ ] With text at 200%, no digit is cut or hidden under a button.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-secondary-active` | `Button/button-secondary-active` | Navy/15A `#01172b26` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--button-secondary-hover` | `Button/button-secondary-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-warning` | `Icon/icon-warning` | Orange/115 `#d3540c` | Orange/85 `#f47b37` | Orange/90 `#f3742b` | Orange/90 `#f3742b` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--support-success` | `Support/support-success` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Focus on Error, Success and Read-only.** The design doesn't say. This draft adds the ring outside the field.
2. **Hold timing.** The design says the platform's rate. This draft uses 500 ms, then 100 ms, on the web.
3. **When to check a typed number.** The design says when an Error applies, not when to check it. This draft checks when the user leaves the field.
4. **Home, End and Page keys.** The design names no keys.
5. **A button at its limit.** The design's note says `disabled`. This draft uses `aria-disabled` so that keyboard focus isn't lost.
6. **The field's Hover.** The design has no hover look for the field. The buttons have their own.
7. **Stepping from empty or past a limit.** The design doesn't say.
8. **The ring for keyboard focus.** The Focus state draws a stroke only. A sample beside it adds a ring outside the field. This page draws both.
