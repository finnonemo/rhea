# Select: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The field looks the same on web, iOS and Android, in px (pt, dp). When to use a Select, and what to write in it, is in its [usage page](../select.md).
> The tables are generated from the design's own values.

A Select looks like a [Text field](text-field.md), but the user chooses the value from a list. Three things differ: a chevron, no typing, and what Active means.

## Choose how to build it

| Where | Use |
|---|---|
| Web | the browser's own `<select>`, styled as this field. The browser draws the list |
| Web, where the list must look the same in every browser | your own button and list: [Your own list](#your-own-list) |
| iOS | a button that opens the system's menu |
| Android | an exposed drop-down menu |

Start with the browser's `<select>`: the keyboard, the screen reader and the phone's own picker then work with no extra code. **Open question 1**

## Anatomy

```
Title                        always shown, above the field
Field                        the box; all of it opens the list
  Prompt or value            one line
  Spinner                    only while Loading
  Chevron                    down; up while the list is open
Line under the field         helper text, or the state's message with its icon
```

In a bar whose own label names it, a Select may drop the Title and the line under the field. The name is then that label: see [Accessibility](#accessibility).

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the value, the chevron and the line under the field](pictures/select-color.png)

| State | Field fill | Field stroke | Title | Prompt or value | Chevron | Line under the field | Icon |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-helper` | none |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-helper` | none |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-helper` | none |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--icon-primary`, up | `--text-helper` | none |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-negative` | `--icon-negative`, in the message |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-positive` | `--icon-positive`, in the message |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-primary` | hidden | `--text-helper` | none |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--icon-primary`, down | `--text-helper` | spinner, in the field |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--icon-disabled`, down | `--text-disabled` | none |

- The number after a stroke is its width. Draw the stroke inside the field, so that it doesn't move the text, for example as an inset `box-shadow`.
- The prompt has the same colour as a chosen value, not a placeholder's. So its words must say what to do: "เลือกประเภทบัญชี".
- **Icons** are Font Awesome Sharp Solid: `chevron-down`, `chevron-up`, `circle-exclamation` for Error and `circle-check` for Success. The chevron is only a picture, not a button.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` and a 120 × 16 bar of the same colour, radius 4, for the Title. No text and no chevron.
- **Spinner**: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second. At 24 the ring is 20 across and 3 thick; at 20 it is 15 and 2.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 700 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Prompt, value** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Prompt, value** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Prompt, value** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field, 56 high with 16 at each side and before the chevron, 8 under its Title and 8 above its helper text, with the text style of each](pictures/select-structure.png)

![Large, Medium and Small: 56, 48 and 36 high, with 16 at each side and before the chevron, and the text styles of the Title and the value](pictures/select-size.png)

![A Small field with no Title, 36 high, at the top of a touch target 48 high](pictures/select-touch.png)

| Size | Field min height | Padding left, right | Gap inside | Radius | Chevron | Spinner |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 | 24 |
| **Medium** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |
| **Small** | 36 `--sizing-control-small` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the Field and the line under it; 4 between a message and its icon, which is 15. The field fills its column's width.
- Heights are minimums. The field grows when the user enlarges text; never fix its height.
- Use the same size as the other fields of the form. Large is the default. Small is for a dense form or a bar.
- The touch target is at least 48 high. On Small with no Title, the design puts the extra 12 below the field.
- The Title and the line under the field wrap. The value stays on one line and ends in "…" before the spinner and the chevron.

## States

![The ten states in Light and Dark](pictures/select-states.png)

| State | `<select>` | Your own button | When |
|---|---|---|---|
| Enabled | default | default | |
| Pressed | `:active` | `:active` | while the pointer or finger is down |
| Focus | `:focus` | `:focus`, `aria-expanded="false"` | the field has focus and the list is closed |
| Active | while its list is open | `aria-expanded="true"` | the list is open; the chevron points up |
| Error | `aria-invalid="true"` | the same | a required Select still shows its prompt after the user tries to go on, or the choice can't be used |
| Success | your own class | the same | the choice was checked and passed. Not for "chosen" |
| Read-only | see below | `aria-readonly="true"` | the user can't change it, and it is sent with the form |
| Loading | `aria-busy="true"` | the same | the options are being fetched |
| Disabled | `disabled` | the same | while the form is being sent |

- **Active is not Text field's Active.** There it means typing; here it means the list is open.
- A browser may not tell CSS that a `<select>` is open. If yours doesn't, keep the Focus look and the chevron down.
- **Read-only** has no chevron and opens nothing. A `<select>` has no `readonly`, so draw an `<input readonly>` with the chosen words, and send the value in a hidden input.
- **Loading** opens nothing until the options are there. When they fail to load, show an Error that says how to try again. **Open question 2**
- There is no Warning and no Hover look.
- An Error or Success always comes with a message, which takes the helper text's place.

### When states combine

- **Error, Success or Read-only, in focus from the keyboard:** keep that state's fill and stroke, and add a ring outside the field: 2 thick in `--focus`, a 2 gap, radius 12. **Open question 3**
- **Error or Success, with the list open:** keep that state's stroke, and turn the chevron up. **Open question 3**
- **Disabled** wins over every other state.

## Behaviour

- A tap anywhere on the field opens the list. Choosing an option puts it in the field and closes the list. A tap outside, or Escape, closes it and changes nothing.
- The field starts on its prompt. Start on a value only where most users would keep it.
- The prompt is not an option: the user can't choose it again from the list.
- An Error goes away once the user chooses an option that can be used.
- A stroke or fill changes, and the chevron turns, in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion, colours still change and the chevron swaps at once.

### Your own list

- Draw it as the [Menu](menu.md) for Android and web: the same surface, rows and motion, with a check on the chosen row. Keep the check's column on every row, so that the words line up.
- It opens under the field, and above it only where there is no room below.
- Make it as wide as the field, with a gap of 4. **Open question 4**
- One short line for each option, with no icon.
- Keep the list short. When it is long, or the user already knows the answer, use a [Search field](search-field.md) over a list instead.

## Accessibility

| | Web, `<select>` | Web, your own | iOS | Android |
|---|---|---|---|---|
| Element | `<select>` | `<button type="button" role="combobox">`, `aria-haspopup="listbox"` | `Picker` with the menu style, or `UIButton` with a menu | `ExposedDropdownMenuBox` or `Spinner` |
| Name | the Title, from `<label for>` | the Title, from `aria-labelledby` | the Title | the Title |
| Value | the chosen option | the button's own text | the value | the value |
| List | the browser's | `role="listbox"`, named by the Title; each row `role="option"` with `aria-selected` | the system's | the system's |
| Line under the field | `aria-describedby` | the same | hint | error text for an Error |
| Disabled | out of the Tab order | the same | found, read as dimmed | found, read as disabled |

- **The prompt is never the name.** With no Title on screen, give the Select the bar's label as its name.
- **Read-only** stays in the Tab order.
- **Your own needs `role="combobox"`:** a plain button can't say that it is invalid or read-only. **Open question 5**

**Keyboard**, which `<select>` gives you and your own list must copy. Browsers differ a little on a closed `<select>`; leave theirs as it is. **Open question 6**

| Key | List closed | List open |
|---|---|---|
| Tab | moves to the field, and on to the next | closes the list, changes nothing, and moves on |
| Space, Enter | opens the list | chooses the row and closes the list |
| Down, Up | opens the list | moves between rows |
| Home, End | nothing | first row, last row |
| A letter | nothing | moves to the next option that starts with it |
| Escape | nothing | closes the list and changes nothing |

- When your own list opens, start on the chosen row, or on the first. Focus stays on the button, and `aria-activedescendant` names the current row. **Open question 5**
- When the list closes with a choice or Escape, focus is on the field.

## Example

One way to write it, not the only one.

```html
<div class="field">
  <label for="type">ประเภทบัญชี</label>
  <select id="type" name="type" required aria-invalid="true" aria-describedby="type-message">
    <option value="" disabled hidden selected>เลือกประเภทบัญชี</option>
    <option value="savings">ออมทรัพย์</option>
    <option value="current">กระแสรายวัน</option>
    <option value="fixed">ฝากประจำ</option>
  </select>
  <p id="type-message">เลือกประเภทบัญชีเพื่อไปต่อ</p>
</div>
```

`disabled hidden` keeps the prompt out of the open list. Take away the browser's own arrow with `appearance: none`, and draw the chevron.

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] Text doesn't move when the stroke appears.
- [ ] A tap on the Title, the value, the chevron or the space between them reaches the field.
- [ ] The keyboard alone can open the list, choose, and close it without a change.
- [ ] A screen reader says the Title, then the value, and reads an Error's message with the field.
- [ ] A focused field always shows it, in Error and Read-only too.
- [ ] A long value ends in "…" before the chevron.
- [ ] With text at 200%, nothing is cut off except a long value.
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
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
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

1. **Which one on the web.** The design allows both a `<select>` and your own list. This draft starts with `<select>`.
2. **Loading.** The design doesn't say if the list opens while its options load, or what to show when they fail. This draft keeps it closed, and uses Error.
3. **States together.** The design draws one state at a time, and its ring only on an Enabled field. This draft keeps the state's own stroke, and adds the ring for the keyboard, as Text field does. In Focus, the 3 px stroke alone shows it.
4. **The list's place and width.** The design says under the field, and no more. This draft makes it as wide as the field and 4 below it, the gap a Selection tag keeps from its menu.
5. **The role of your own button.** The design names a button that opens a list, and moves focus into the list. This draft adds `role="combobox"`, so that Error and Read-only can be read out. With that role, focus stays on the button.
6. **Keys.** The design doesn't list any. The table is this draft's.
7. **The Title's weight.** It is bold here, and Medium or Regular in Text field, so the two don't match in one form. This page shows the design as it is now.
