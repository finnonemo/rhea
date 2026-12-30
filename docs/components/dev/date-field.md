# Date field: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). On iOS, don't build it: use the system's date picker. When to use a Date field, and what to write in it, is in its [usage page](../date-field.md).
> The tables are generated from the design's own values.

A Date field is a [Text field](text-field.md) for a date the user **types**. It has a calendar icon and a fixed format, and no calendar of its own.

## Which one do you need?

| The user | Web and Android | iOS |
|---|---|---|
| Types a date they know without a calendar: a birth date, a card's expiry date, the date of a past purchase | **Date field** (this page) | the system's date picker: [Date and time](date-and-time.md) |
| Schedules a date in a form, or needs the day of the week: a transfer date, an appointment | [Date picker](date-picker.md) | the system's date picker |
| Gives a start and an end date in a form | [Date picker](date-picker.md), Range | [Date and time](date-and-time.md), Range |
| Sets a date with a time, or a date that is the value of a list row | [Date and time](date-and-time.md) | the system's date picker |
| Sets a time only | the platform's time picker, from [Date and time](date-and-time.md) | the system's time picker |

For a few fixed periods (1M, 3M, 1Y) use a [Segmented control](segmented-control.md). For "tomorrow" or "every 25th" use a [Select](select.md).

## Anatomy

```
Title                        always shown, above the field: which date it is
Field                        the box
  Date or Placeholder        one line
  Spinner or warning icon    only in those states
  Calendar icon              at the trailing end; only a picture
Line under the field         helper text with the format, or the state's message with its icon
```

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the date, the calendar icon and the line under the field](pictures/date-field-color.png)

| State | Field fill | Field stroke | Title | Date | Placeholder | Calendar icon | Line under the field | State icon |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | none |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | none |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | none |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | none |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-negative` | `--icon-negative`, in the message |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-positive` | `--icon-positive`, in the message |
| **Warning** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-primary` | `--icon-warning`, in the field |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | none |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--icon-primary` | `--text-helper` | spinner, in the field |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--icon-disabled` | `--text-disabled` | none |

- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- **Icons** are Font Awesome Sharp Solid: `calendar`, `circle-exclamation` for Error, `circle-check` for Success and `triangle-exclamation` for Warning.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` and a bar of the same colour for the Title. No text and no icon. The states picture draws the bar in the middle: put it at the start, as on [Text field](text-field.md).
- The spinner is the [Text field](text-field.md)'s.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Date, placeholder** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Date, placeholder** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Date, placeholder** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field, 56 high with 16 at each side, 8 under its Title and 8 above its helper text, with the calendar icon at the end](pictures/date-field-structure.png)

![Large, Medium and Small: 56, 48 and 36 high, with 16 at each side, and the text style of the Title](pictures/date-field-size.png)

| Size | Field min height | Padding left, right | Gap inside | Radius | Calendar icon |
| --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 |
| **Medium** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 |
| **Small** | 36 `--sizing-control-small` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the Field and the line under it; 4 between a message and its icon. The field fills its column's width.
- Heights are minimums. The field grows when the user enlarges text; never fix its height.
- Use one size in a form, the same as its other fields. Large is the default.
- One field in each row on a phone, the Title above it.

## Date format and years

| Rule | What to do |
|---|---|
| Order | day, month, year, with slashes: `17/11/1994` |
| Digits | two for the day, two for the month, four for the year |
| Year | **Christian era (ค.ศ.)** in a typed field |
| Helper text | always on, and names the format and the era: "วัน/เดือน/ปี ค.ศ." |
| Placeholder | the format, "วว/ดด/ปปปป". Never the only place that says it |

- Dates that the screen only **shows** (a list row, a calendar's month title) are in the Buddhist era (พ.ศ.): "17 พ.ย. 69". So convert with care: B.E. year = C.E. year + 543. **Open question 1**
- Store and send the date as a calendar date (`1994-11-17`), with no time and no time zone, so that it can't move by a day.
- The design doesn't say what else to accept. This draft takes digits only and adds the slashes itself, so that a numeric keyboard is enough. A pasted `17/11/1994` works too. **Open question 2**
- Never correct a date silently: `31/02/1994` is an Error, not 3 March.

**Limits.** Where the form has a first or a last day, or days it can't take, check the typed date against them and say the limit in the Error: "วันเกิดต้องไม่เกินวันนี้".

## States

![An empty field and the eleven states in Light and Dark](pictures/date-field-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` | while the pointer or finger is down |
| Active | `:focus`, reached by a click or a tap | while the user types |
| Focus | `:focus`, reached from the keyboard | while the user types, after moving here with Tab |
| Error | `aria-invalid="true"` | the date doesn't exist, has the wrong format or is outside the limits; or a required field is empty after the user tries to go on |
| Success | your own class | the date was checked and passed. Not for "filled in" |
| Warning | your own class | the date can go through, but the user should check it: a holiday that moves a transfer |
| Read-only | `readonly` | the user can't change it, and it is sent with the form |
| Loading | `aria-busy="true"` | the date is being checked |
| Disabled | `disabled` | while the form is being sent |

- Telling Focus from Active on the web, and the ring of a field in Error or Read-only that has focus, are as on [Text field](text-field.md).
- An Error, Success or Warning always comes with a message, which takes the helper text's place. So that the format stays known, name it in a format Error: "กรอกเป็น วว/ดด/ปปปป (ค.ศ.)".

## Behaviour

- A tap anywhere in the field puts the cursor in it. The calendar icon is not a button: it opens nothing and takes no focus.
- Check the date when the user leaves the field, not while they type. **Open question 3**
- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="text" inputmode="numeric">` with a `<label for>` | not used: the system's date picker | `TextField` with a date keyboard |
| Name | the Title, never the placeholder | | the Title |
| Format and message | `aria-describedby` | | supporting text; error text for an Error |
| Calendar icon | `aria-hidden="true"` | | no content description |
| Disabled | out of the Tab order | | announced as disabled |
| Read-only | stays in the Tab order | | not editable |

- **What is read:** the Title, the field's role, the date, then the helper text with the format.
- Tab stops on the field once. There are no other keys than a text input's.

## Example

One way to write it, not the only one.

```html
<div class="field">
  <label for="birth">วันเกิด</label>
  <input id="birth" type="text" inputmode="numeric" autocomplete="bday"
         placeholder="วว/ดด/ปปปป" aria-describedby="birth-help">
  <span class="icon icon-calendar" aria-hidden="true"></span>
  <p id="birth-help">วัน/เดือน/ปี ค.ศ.</p>
</div>
```

`autocomplete="bday"` is for a birth date only, and a browser may fill it in another format: read it and write it your way.

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] `17112026` typed on a numeric keyboard shows as `17/11/2026`.
- [ ] `31/02/1994` shows an Error and keeps what was typed.
- [ ] A date outside the limits shows an Error that names the limit.
- [ ] A year that looks like พ.ศ. (2537) is not saved as a ค.ศ. year.
- [ ] The helper text stays while the user types, and a screen reader reads it with the field.
- [ ] A tap on the calendar icon only puts the cursor in the field.
- [ ] With text at 200%, nothing is cut off.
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
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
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

1. **Two eras on one screen.** Typed dates are ค.ศ. and shown dates are พ.ศ. A birth year typed as 2537 is easy to do. This draft treats it as outside the limits and says "กรอกปีเป็น ค.ศ."; the design gives no message for it.
2. **What may be typed.** The design gives the format only. Adding the slashes, and taking a pasted date, are the draft's.
3. **When to check.** The design doesn't say. This draft checks when the user leaves the field, and again when they send the form.
