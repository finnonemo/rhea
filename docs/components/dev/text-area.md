# Text area: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). When to use a Text area, and what to write in it, is in its [usage page](../text-area.md).
> The tables are generated from the design's own values.

It is a [Text field](text-field.md) for more than one line: it starts 3 lines high, grows with the text, and can count characters. Everything you need to build it is on this page.

## Anatomy

```
Title                Count   always a Title; the count is optional, at the right
Field                        the box
  Value or Placeholder       from the top, wraps
  Warning icon               only in Warning, on the first line
Line under the field         helper text (optional), or the state's message with its icon
```

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the value and the line under the field](pictures/text-area-color.png)

| State | Field fill | Field stroke | Title | Count | Value | Placeholder | Line under the field | State icon |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-negative` | `--icon-negative`, in the message |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-positive` | `--icon-positive`, in the message |
| **Warning** | `--field` | none | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-primary` | `--icon-warning`, in the field |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | none |

- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- **Icons** are Font Awesome Sharp Solid: `circle-exclamation` for Error, `circle-check` for Success, `triangle-exclamation` for Warning.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` at its smallest height, and a 120 × 16 bar of the same colour, radius 4, for the Title. No text and no count.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Count** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Value, placeholder** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, placeholder** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Value, placeholder** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Unlike Text field, the Title is Regular (400) on Medium and Small.

## Structure and size

![A Large field, 104 high with 16 on every side, 8 under its Title and 8 above its helper text, with the text styles of the Title, the count and the helper text](pictures/text-area-structure.png)

![Large, Medium and Small: all 104 high with 16 on every side; the text is smaller](pictures/text-area-size.png)

| Size | Field min height | Padding, all sides | Gap inside | Radius | Warning icon |
| --- | --- | --- | --- | --- | --- |
| **Large** | 104 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 |
| **Medium** | 104 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 |
| **Small** | 104 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the Field and the line under it; 8 between the Title and the count; 4 between a message and its icon, which is 15. The field fills its column's width.
- The Title and the line under the field wrap. The count stays on one line, at the Title's first line, and is never cut.
- The value and the placeholder wrap. Nothing ends in "…".
- With the Warning icon, the text stops 16 before it. On the web the `<textarea>` itself can be the box: put the icon over its right end, and widen its right padding to make room.
- Use the same size as the other fields of the form. Large is the default.

### Height

![An empty field, 3 lines high, beside one that has grown to hold five lines of text](pictures/text-area-height.png)

- At least 104: 3 lines of 24 with 16 above and below. It grows as the text wraps or gets a new line.
- It stops at 6 lines (176 high) and then scrolls inside.
- When the user enlarges text, the lines are higher and so is the field. Set the limits in lines, not in px.
- The user can't resize it: on the web, `resize: none`. The limit of 6 lines and no resizing are this draft's. **Open question 6**
- On the web use `field-sizing: content` with `min-height` and `max-height`; where a browser doesn't have it, set the height from `scrollHeight` as the user types. On iOS use `lineLimit(3...6)`, on Android `minLines = 3` and `maxLines = 6`.

## Character count

Use it only where the text should stay short. It reads `<count>/<limit>`, figures only, such as "38/200".

- It updates with each character. A space and a new line count as one. Count the same way as your server does. **Open question 1**
- **Over the limit,** the user can go on typing. Don't set `maxlength`, which would cut pasted text. The field shows Error, with a message that says by how much.
- The count keeps its colour in Error: the stroke, the icon and the message carry it.
- For a screen reader, tie the count to the field with `aria-describedby`. Announce how many characters are left from a separate, polite live region, not the count itself: once when 20 are left, and once when the text goes over. **Open question 2**

## States

![The ten states in Light and Dark](pictures/text-area-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` | while the pointer or finger is down |
| Active | `:focus`, reached by a click or a tap | while the user edits |
| Focus | `:focus`, reached from the keyboard | while the user edits, after moving to the field with the Tab key |
| Error | `aria-invalid="true"` | a required field is empty, or the text is over the limit |
| Success | your own class | the text was checked and passed. Not for "filled in" |
| Warning | your own class | the text can go through, but the user should check it, such as an account number typed into a message |
| Read-only | `readonly` | the user can't change it, and it is sent with the form. The text can be selected and copied |
| Disabled | `disabled` | while the form is being sent |

There is no Loading state.

**Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches a `<textarea>` however it was reached. Remember the last input in script: a Tab key press sets `data-input="keyboard"` on the page's root, a `pointerdown` sets `data-input="pointer"`. Active is the default, so a field still shows it is in use if the script doesn't run.

An Error, Success or Warning always comes with a message, which takes the helper text's place. It shows even where there is no helper text.

### When states combine

- **Error, Success or Read-only, in focus:** keep that state's fill and stroke, and add a ring outside the field: 2 thick in `--focus`, a 2 gap, radius 12. **Open question 3**
- **Disabled** wins over every other state.

## Behaviour

- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it. The height changes at once.
- **Enter** adds a new line. It never sends the form.
- Check for Error when the user leaves the field or tries to send, not before they reach it. Going over the limit shows at once. **Open question 5**
- Send the text as it was typed, with its new lines.
- There is no clear button.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<textarea>` with a `<label for>` | `UITextView` / `TextField(axis: .vertical)` | `EditText` / `TextField`, more than one line |
| Name | the Title, never the placeholder | the same | the same |
| Line under the field, and count | `aria-describedby` | hint | error text for an Error; the count as supporting text |
| Keyboard | Tab reaches it and leaves it; Enter adds a line | | |
| Disabled | out of the Tab order | announced as dimmed | announced as disabled |
| Read-only | stays in the Tab order | not editable | not editable |

## Example

One way to write it, not the only one.

```html
<div class="text-area">
  <label for="message">ข้อความถึงที่ปรึกษา</label>
  <span id="message-count">0/200</span>
  <textarea id="message" rows="3" placeholder="เช่น อยากเริ่มลงทุนเพื่อเกษียณ"
            aria-describedby="message-help message-count"></textarea>
  <p id="message-help">ไม่ต้องใส่เลขบัญชีหรือรหัสผ่าน</p>
  <p class="visually-hidden" aria-live="polite"></p>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] Text doesn't move when the stroke appears.
- [ ] The field starts at 3 lines, grows to 6 and then scrolls.
- [ ] Enter adds a line and doesn't send the form.
- [ ] Text pasted over the limit is all there, and the field says by how much it is over.
- [ ] A screen reader says the Title, the helper text and the count, and doesn't read the count at each key.
- [ ] A click or a tap shows Active; the Tab key shows Focus.
- [ ] With text at 200%, nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-warning` | `Icon/icon-warning` | Orange/115 `#d3540c` | Orange/85 `#f47b37` | Orange/90 `#f3742b` | Orange/90 `#f3742b` |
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

1. **What one character is.** The design doesn't say. In Thai, a vowel or tone mark above or below a letter is stored as its own character. This draft counts as the server does, so that the count and the server never disagree.
2. **When the count is read out.** The design says "near the limit" only. This draft says it at 20 left and when over.
3. **Focus on Error, Success and Read-only.** The design doesn't say how these show focus. This draft adds a ring outside the field, as [Text field](text-field.md) does.
4. **Hover.** The design has no hover look, so this draft shows no change on hover.
5. **When the limit's Error shows.** The design says both that Error is checked on leaving the field or sending, and that the field is in Error when over the limit. This draft shows it as soon as the text is over.
6. **Height.** The design leaves the longest height and a resize handle to the code. This draft stops at 6 lines, scrolls, and has no handle.
