# Amount field: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use an Amount field, and what to write in it, is in its [usage page](../amount-field.md).
> The tables are generated from the design's own values.

It is the one amount a money flow is for, typed large at the top of the screen, with no box round it. For an amount among other fields of a form, use a [Text field](text-field.md) with a unit.

## Choose a Text style

| Text style | Use for |
|---|---|
| Display 1 | the default: the amount an order screen is for |
| Large Title | a sheet, a screen with a unit choice above the field, or a long amount |
| Title 1 | where room is tight, and the smallest a long amount steps down to |

`Align=Center` is for the top of an order screen. `Align=Start` is for a sheet, and under a Baht or Units choice.

## Anatomy

```
Label                        what the amount is for
Description                  optional: the minimum and maximum
Amount                       one block, centred in itself
  Figure or Placeholder      one line, typed; the placeholder is 0
  Caret                      while the user types
  Unit                       ฿, หน่วย or %, one step smaller than the figure
Quick amounts                optional: a row of small buttons that scrolls sideways
Line at the foot             helper text, or the error icon and message
```

## Color

![Enabled, empty, Focus, Active, Error and Disabled in Light and Dark, with the tokens of the stroke, the label, the figure, the unit and the line at the foot](pictures/amount-field-color.png)

| State | Stroke round the amount | Label | Description | Figure | Placeholder | Unit | Line at the foot |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | none | `--text-primary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-secondary` | `--text-helper` |
| **Focus** | `--focus`, 2 | `--text-primary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-secondary` | `--text-helper` |
| **Active** | none | `--text-primary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-secondary` | `--text-helper` |
| **Error** | `--support-error`, 2 | `--text-primary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-secondary` | `--text-negative` |
| **Disabled** | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` |

- The number after a stroke is its width. Draw it inside the amount's block, so that nothing moves when it shows.
- **Error** adds the Font Awesome Sharp Solid `circle-exclamation`, 15, in `--icon-negative`, 4 before the message. The figure keeps its colour.
- With `Align=Center`, the message takes the rest of the line and is centred in it, so the icon sits at the left edge of the field. **Open question 9**
- **Caret**: `--miscellaneous-interactive`, 2 wide, as tall as the figure's line.
- **Quick amounts** are Secondary, pill, Small [Buttons](button.md).
- **Skeleton**, while the screen first loads: a bar of 80 × 8 for the Label and one bar for the amount, both in `--skeleton-background`, with square corners. No unit, no buttons, no line at the foot.

## Units

| Unit | Shows after the figure | Decimals, at most | A screen reader says |
| --- | --- | --- | --- |
| **Baht** | `฿`, after a no-break space | 2 | "บาท" |
| **Units** | `หน่วย`, after a no-break space | 4 | "หน่วย" |
| **Percent** | `%`, with no space | 2 | "เปอร์เซ็นต์" |

- The unit is set by the screen, not typed by the user. It always follows the figure.
- To let the user choose between baht and units, put a [Segmented control](segmented-control.md) above the field. The unit itself is not a button.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | All | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Description** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Figure, placeholder** | Display 1 | Display 1 | 92 / 5.75 | 102 / 6.375 | 700 |
| **Figure, placeholder** | Large Title | Large Title | 34 / 2.125 | 48 / 3 | 700 |
| **Figure, placeholder** | Title 1 | Title 1 | 28 / 1.75 | 40 / 2.5 | 700 |
| **Unit** | Display 1 | Large Title | 34 / 2.125 | 48 / 3 | 400 |
| **Unit** | Large Title | Title 1 | 28 / 1.75 | 40 / 2.5 | 400 |
| **Unit** | Title 1 | Title 2 | 22 / 1.375 | 32 / 2 | 400 |
| **Line at the foot** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Set `font-variant-numeric: tabular-nums` (iOS `.monospacedDigit()`) on the figure. The current font files have no tabular figures yet, so digits may still shift.

## Structure and size

![A Display 1 field, 375 wide: 8 between its parts, a 102 high amount with 8 at each side, the quick amounts and the helper text](pictures/amount-field-structure.png)

![The three Text styles, each with a longer figure: Display 1 with 10,000, Large Title with 1,250,000 and Title 1 with 1,250,000,000](pictures/amount-field-size.png)

| Text style | Amount min height | Padding left, right | Figure to unit | Radius | Skeleton bar |
| --- | --- | --- | --- | --- | --- |
| **Display 1** | 102 | 8 `--spacing-03` | 0 | 8 `--radius-sm` | 160 × 40 |
| **Large Title** | 48 | 8 `--spacing-03` | 0 | 8 `--radius-sm` | 120 × 16 |
| **Title 1** | 40 | 8 `--spacing-03` | 0 | 8 `--radius-sm` | 80 × 16 |

- In px, with the token's name in code where it has one.
- 8 between the Label block, the amount, the quick amounts and the line at the foot. No gap between the Label and the Description.
- The field fills its column. The amount's height is a minimum, and the whole field takes a tap: a tap on the amount's row puts the caret in the figure.
- The row of quick amounts is at least 48 high, with 8 between buttons. Each button is 36 high with a 48 touch target.
- The row clips what scrolls past it, so it can also clip a button's focus ring. Give the row 4 of padding and -4 of margin on every side.
- The Label, the Description and the message wrap. The figure is one line and is never cut.

### A long amount

The figure never wraps, is never cut and is never shortened to `K` or `M`. It steps down one Text style at a time.

1. Measure the padding, the figure, the caret and the unit with the real font, at the user's text size.
2. When they are wider than the field, use the next smaller Text style: Display 1, then Large Title, then Title 1. The figure, the unit, the caret and the min height change together.
3. When the user deletes digits and the larger style fits again, go back up. Never go above the style the screen chose.
4. Don't scale the font to other sizes.

If Title 1 is still too wide, this draft scrolls the figure sideways and keeps the caret in view. **Open question 1**

## States

![The six states in Light and Dark](pictures/amount-field-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Focus | `:focus`, reached from the keyboard | the user moved to the field with the Tab key. A stroke, and the caret |
| Active | `:focus`, reached by a click or a tap | the user types. The caret, no stroke |
| Error | `aria-invalid="true"` | under the minimum, over the maximum or the balance, or refused by the system |
| Disabled | `disabled`, on the input and the buttons | while the order is being sent |
| Skeleton | your own class | while the screen first loads |

- **Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches an input however it was reached. Remember the last input in script, as for a [Text field](text-field.md).
- There is no Success, Warning or Read-only. An amount the user can't change is shown as a [Value](../value.md), not as a field.
- **Error in focus:** keep the error stroke and add a ring outside it: 2 thick in `--focus`, a 2 gap, radius 12. **Open question 2**

## Typing the amount

Use one text input: `<input type="text" inputmode="decimal">`. Don't use `type="number"`: it can't show commas, and the mouse wheel and arrow keys change its value.

### What the field accepts

| The user types | The field does |
|---|---|
| a digit | adds it at the caret |
| `.` | adds it once. A second one is ignored. In an empty field it becomes `0.` |
| one decimal more than the unit allows | ignores it. Never round |
| a digit after a lone `0` | replaces the `0`, so `05` becomes `5`. `0.5` stays |
| `,` | ignores it, and says to use `.` (see below) |
| `-`, a space, a letter | ignores it |
| a Thai digit, ๐ to ๙ | writes it as 0 to 9 |

The caps on decimals come from the design. The rules for `.`, zeros, ignored keys and Thai digits are this draft's. **Open question 3**

### Commas, decimals and the caret

- Add a comma every three digits of the whole part, as the user types. Decimals get none.
- After adding or moving commas, put the caret after the same number of digits (and point) as before. Never reuse the old character position.
- Backspace just after a comma deletes the digit before the comma. The Delete key just before one deletes the digit after it.
- Never add `.00`. When the field loses focus, remove a point with nothing after it, and keep the rest as typed.
- While an input method is still composing, don't reformat.
- The design uses `.` for decimals on every device. **A risk:** on a number pad that offers `,` for decimals, `1,50` becomes `150`, 100 times too much. So when the user types `,`, this draft ignores it and says "ใช้จุด (.) สำหรับทศนิยม" at the foot. Test each keyboard you ship. **Open question 4**

### Paste

This draft's rules. **Open question 5**

1. A paste goes in at the caret, or replaces the selection. Check the whole result, not only the pasted part.
2. Remove spaces and the field's own unit: `฿` or `บาท` in a baht field, `หน่วย` in a units field, `%` in a percent field. Another unit refuses the paste, so `10%` never becomes 10 baht.
3. Accept only digits with at most one `.`, no more decimals than the unit allows, and commas only in groups of three. So `1,250.50 ฿` is accepted, and `1.25M`, `-500` and `1250,50` are not.
4. Accepted: format it as typed text. Refused: leave the field as it was, and say "วางได้เฉพาะตัวเลข" at the foot until the next key.

Never cut or round a pasted amount. Don't set `maxlength`: it counts the commas and cuts a paste without telling the user.

### Quick amounts

- **Add** (`+1,000`): adds to the figure, and is never shown as selected.
- **Set** (`25%`, `ทั้งหมด`): puts that amount in the field. Where the row must show which one holds, use [Selection tags](selection-tag.md).
- `ทั้งหมด` on a sell order changes the unit to Units and fills in every unit held, as a figure.
- Write them in full. Three or four are enough.
- A tap doesn't have to open the keyboard. Keep it open if it is already open.

### Limits and sending

- The field starts empty. The placeholder is `0`, and is never the minimum or an instruction.
- Say the minimum and maximum in the Description before the user types.
- Don't stop the user from typing past a limit, and never change their figure to the limit. Show an Error that names the limit, when they stop typing or tap the main button. Remove it when the amount is allowed. This draft takes "stop typing" as 1 second. **Open question 6**
- Send the amount as a decimal string without commas, such as `"10000.50"`. Don't use a binary floating-point number for money. The server checks the limits again.
- An amount is private financial data. Keep it out of URLs, logs, analytics and error reports.

## Behaviour

- The number pad opens on focus.
- A stroke changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.
- Commas, a new Text style and a quick amount appear at once, with no animation.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="text" inputmode="decimal">` with a `<label for>` | a text field with the decimal pad | `EditText`, `inputType="numberDecimal"` |
| Name | the Label, never the placeholder | the same | the same |
| Value | the figure; the unit in words through `aria-describedby` | the figure and the unit in words | the same |
| Description, helper | `aria-describedby` | hint | read after the value |
| Error | `aria-invalid="true"`, the message in `aria-describedby` | read when it appears | error text |
| Keyboard | Tab: the field, then each quick amount. Arrow keys only move the caret | | |
| Disabled | out of the Tab order | found, announced as dimmed | found, announced as disabled |

- **The unit is read as a word.** Hide the visible `฿` from screen readers, and add the word in a visually hidden element that the input points to. A web input can't put the unit inside its own value. **Open question 7**
- Put the message in an element that is already on the page with `aria-live="polite"`, so that a new Error is read.
- A quick amount is a `<button>`. Name it in full, for example "เพิ่ม 1,000 บาท", and after a tap announce the new amount once.
- Don't announce a change of Text style or a comma.

## Example

One way to write it, not the only one.

```html
<div class="amount-field">
  <label for="amount">จำนวนเงินที่ต้องการโอน</label>
  <p id="amount-limits">ขั้นต่ำ 1,000 บาท</p>
  <div class="amount">
    <input id="amount" type="text" inputmode="decimal" autocomplete="off" placeholder="0"
           aria-describedby="amount-unit amount-limits amount-message">
    <span aria-hidden="true">&nbsp;฿</span>
    <span id="amount-unit" class="visually-hidden">บาท</span>
  </div>
  <div class="quick-amounts">
    <button type="button" aria-label="เพิ่ม 1,000 บาท">+1,000</button>
    <button type="button" aria-label="เพิ่ม 10,000 บาท">+10,000</button>
  </div>
  <p id="amount-message" aria-live="polite">แก้ไขได้ก่อนยืนยัน</p>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Typing in the middle of `1,000,000` keeps the caret at the right digit.
- [ ] Backspace just after a comma deletes a digit.
- [ ] Baht and percent stop at 2 decimals, units at 4, and nothing is rounded or padded.
- [ ] Pasting `1,250.50 ฿` works, and pasting `1.25M` changes nothing.
- [ ] A long amount steps down a Text style, and steps back up when digits are deleted.
- [ ] A screen reader says the Label, the figure and the unit in words.
- [ ] A focused quick amount shows its whole ring.
- [ ] A click or a tap shows the caret only; the Tab key shows the stroke too.
- [ ] With text at 200%, no digit is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-placeholder` | `Text/text-placeholder` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Past Title 1.** The design doesn't say what happens when a figure doesn't fit at Title 1. This draft scrolls it sideways.
2. **Focus on an Error.** The Focus and Error strokes are drawn in the same place. This draft adds a ring outside for focus.
3. **What the keys do.** The design gives live commas and the decimal caps only. This draft sets the rules for `.`, leading zeros, ignored keys and Thai digits.
4. **A number pad with `,` for decimals.** The design uses `.` only. Ignoring `,` turns `1,50` into `150` on such a pad, and leaves no way to type decimals. This draft warns the user. Should the field take `,` as the decimal point there?
5. **Paste.** The design doesn't say. This draft refuses anything that isn't clearly a number, and shows "วางได้เฉพาะตัวเลข", which is new copy.
6. **When an Error shows.** The design says once the user stops typing, with no time. This draft uses 1 second.
7. **The unit for a screen reader.** The design asks for the value to be read with its unit in words, but not how on the web.
8. **Hover.** The design has no hover look, so this draft shows no change on hover.
9. **The error icon when centred.** The design draws the icon at the left edge of the field, away from its centred message. This page follows the design. Should the icon sit beside the message?
