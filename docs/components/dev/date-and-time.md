# Date and time: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Android and web look, in px (dp on Android). On iOS, use the system's date picker. When to use Date and time, and what to write in it, is in its [usage page](../date-and-time.md).
> The colours of the buttons and the text styles are generated from the design's own values; the calendar's sizes are read from the design file.

Date and time is one or two buttons that show a date and a time. A tap on the date opens a calendar; a tap on the time opens the platform's time picker. This page is also the home of **the calendar**, which [Date picker](date-picker.md) uses.

## Which one do you need?

| The user | Web and Android | iOS |
|---|---|---|
| Types a date they know without a calendar: a birth date, a card's expiry date, the date of a past purchase | [Date field](date-field.md) | the system's date picker |
| Schedules a date in a form, or needs the day of the week: a transfer date, an appointment | [Date picker](date-picker.md) | the system's date picker |
| Gives a start and an end date in a form | [Date picker](date-picker.md), Range | the calendar with a range. **Open question 1** |
| Sets a date with a time, or a date that is the value of a list row | **Date and time** (this page) | the system's date picker |
| Sets a time only | **Date and time**, Time: the platform's time picker | the system's time picker |

For a few fixed periods (1M, 3M, 1Y) use a [Segmented control](segmented-control.md). For "tomorrow" or "every 25th" use a [Select](select.md).

## Choose the platform's picker or your own

| Part | iOS | Android | Web |
|---|---|---|---|
| Calendar | `UIDatePicker`, `.compact` or `.inline` (SwiftUI `DatePicker`). Don't copy the look on this page | Material 3 `DatePicker`; `DatePickerDialog` for Compact | your own, as on this page |
| Time | the system's | Material's time picker | `<input type="time">` |
| Month and year list | the system's | the platform's | your own, such as two `<select>` (the draft's, **Open question 10**) |

**Open question 2** is how closely Android follows this page.

## Anatomy

```
Buttons                   Date, Time, or both
Calendar                  Compact (over the content) or Inline (in the page)
  Month and year          a button that opens the list of months and years
  Previous, next          one month back or forward
  Weekdays                Sunday first
  Weeks                   the days of one month; other months' places stay empty
  Time row                only with a date and a time, in the calendar
```

The buttons are the Small Secondary [Button](button.md). The arrows are the Medium Tertiary [Icon button](icon-button.md). The Time row is a [List item](list-item.md) with a time button.

## Color

![A one-date calendar and a range calendar in Light and Dark, with the tokens of the surface, the month, the weekdays, the ends and the band](pictures/date-and-time-color.png)

| Part | Token |
| --- | --- |
| **Surface**, Compact and Inline | `--layer-01` |
| **Month and year** | `--text-primary` |
| **Chevron** after the month | `--miscellaneous-interactive` |
| **Previous, next** arrows | `--icon-primary` |
| **Weekday** letters | `--text-secondary` |
| **Date and time buttons**: fill, label | `--button-secondary`, `--text-primary` |
| **Date or time button**, while its picker is open | `--button-secondary-active` |

- The Compact calendar has a shadow: y 8, blur 24, black at 12%.
- **Icons** are Font Awesome Sharp Solid: `chevron-left`, `chevron-right`.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Date and time buttons** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Month and year** | all | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Weekday letters** | all | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Day number** | all | Title 3 | 20 / 1.25 | 28 / 1.75 | 400 |
| **Time row: its title** | Date and Time only | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size. The calendar's days and weekdays don't grow: see [Large text](#large-text-and-narrow-screens).

## Structure and size

![A date button and a time button, 36 high and 8 apart, in a touch target 48 high, and the date button while its picker is open](pictures/date-and-time-collapsed.png)

![The Compact calendar: 12 of padding, the month and year button, and week rows 48 high](pictures/date-and-time-calendar.png)

![The Inline calendar with its Time row under the weeks](pictures/date-and-time-inline.png)

![A day is 48 high: the selected disc is 36, today's dot is 4 and the range band is 36 high](pictures/date-and-time-day.png)

| Part | Width | Height | Padding and gap | Radius |
| --- | --- | --- | --- | --- |
| **Date or time button** | its label | 36 | 16 `--spacing-05` at the sides | full |
| **Both buttons together** | their labels | 48, the touch target | gap 8 `--spacing-03` between them |  |
| **Compact calendar** | 370 | follows the weeks | 12 `--spacing-04` all round | 16 `--radius-lg` |
| **Inline calendar** | 370 | follows the weeks | 16 `--spacing-05` at the sides | none |
| **Header** | fills | 48 | 8 `--spacing-03` before the month |  |
| **Previous, next** | 48 | 48 | no gap between them | full |
| **Time row** | fills | 56 | a List item |  |
| **Weekdays** | seven equal columns | 20 | none |  |
| **Day** | a seventh of the width | 48 | no gap between days or weeks |  |
| **Disc** | 36 | 36 | centred in the day | full |
| **Today dot** | 4 | 4 | its top 39 from the top of the day, 1 under the number's line | full |

- In px, with the token's name in code where it has one.
- A month takes five or six weeks. Draw as many as it needs.
- Give the month and year button a touch target 48 high.

## Words and years

| Text | Write |
|---|---|
| Date button | the short date in the Buddhist era (พ.ศ.): "17 พ.ย. 69" |
| Time button | 24-hour: "11.30 น." |
| Month title | "พฤศจิกายน 2569" |
| Weekdays | อา จ อ พ พฤ ศ ส, the week starting on **Sunday** |

- The pictures use English words.
- Show the date itself, never "พรุ่งนี้". A time is Thailand's time unless it says otherwise.
- A **typed** date is in the Christian era: see [Date field](date-field.md). Store dates as calendar dates, with no time zone.

## States

![Eight kinds of day in Light and Dark, with the tokens of the number, the disc, the band and the dot](pictures/date-and-time-states.png)

| Day | Number | Disc, 36 | Band, 36 high | Dot |
| --- | --- | --- | --- | --- |
| **Default** | `--text-primary` | none | none | none |
| **Today** | `--link-primary` | none | none | 4 × 4, `--link-primary` |
| **Selected** | `--text-inverse` | `--layer-selected-inverse` | none | none |
| **Today and selected** | `--text-inverse` | `--layer-selected-inverse` | none | none |
| **Unavailable** | `--text-disabled` | none | none | none |
| **Range start** | `--text-inverse` | `--layer-selected-inverse` | right half, `--miscellaneous-highlight` | none |
| **In range** | `--text-primary` | none | full width, `--miscellaneous-highlight` | none |
| **Range end** | `--text-inverse` | `--layer-selected-inverse` | left half, `--miscellaneous-highlight` | none |

- **Today and the selected day differ without colour:** today has a dot under its number, and the selected day a filled disc. When today is selected, the dot goes. **Open question 3**
- **Hover** (web, with a pointer): the 36 disc takes `--layer-hover-01`.
- **Keyboard focus:** a 2 ring in `--focus`, outside the 36 disc with a 2 gap.
- **Unavailable** days can't be picked. There is no Error state: a day that can't be used is never picked and then refused.
- A date or time button whose picker is open takes the Active fill.
- There is no Skeleton.

## Behaviour

**Opening and closing**

| | Compact | Inline |
|---|---|---|
| Where | a popover right under its button | under its row, pushing the content down |
| Use it | where space is tight | in a list |
| Closes | a tap outside, Escape, or Back on Android. Changes are kept | a second tap on its button (the draft's) |

- **These rules, and the dialog and focus rules below, are for a calendar opened from a date button.** Under a [Date picker](date-picker.md)'s field, opening, closing, modality and focus follow that page.
- One picker is open at a time: opening another closes the first. Never put one in a Button dock or a Toolbar.
- **Which month opens:** the month of the selected date, else today's. Where the likely date is far from today, open on a nearer month.
- A pick takes effect at once. A Compact calendar stays open (the draft's). **Open question 4**
- The time button opens the platform's time picker. Where the exact minute doesn't matter, step by 5, 15 or 30 minutes.

**First day, last day, unavailable days**

- Set the first and last day that can be picked, and draw the days outside as unavailable. A transfer date starts today.
- Don't go to a month with no day that can be picked: disable the arrow (the draft's).

**Range**

- One calendar: the first pick is the start, the second the end, and the days between have the band. The row shows both: "17–24 พ.ย. 69".
- With only the start picked, it looks selected. A second pick before it becomes the new start. A third pick starts again. A range of one day, or over unavailable days, is allowed. These rules are the draft's. **Open question 5**

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The selected disc moves | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| Previous or next month: the days crossfade | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| Compact opens | 110 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | crossfade |
| Compact closes | 70 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | crossfade |

iOS uses the system's motion and haptics.

## Large text and narrow screens

- The days and the weekday letters stay at their size when the user enlarges text, because seven columns can't grow on a phone. Everything else grows. **Open question 6**
- Seven days of 48 and the padding need 360 for Compact and 368 for Inline. Narrower than that is **Open question 7**.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Date or time button | `<button aria-haspopup="dialog" aria-expanded>` | a button, read as expanded while open | a button, read as expanded while open |
| Compact calendar | `role="dialog"`, `aria-modal="true"`, named by the month title | the system's | the system's |
| Days | a `grid`; the `gridcell` itself takes focus, as in the WAI-ARIA date picker dialog | buttons | the system's |
| Day's name | the full date, "วันอังคารที่ 17 พฤศจิกายน 2569", not "17" | the same | the same |
| Today | `aria-current="date"` | "today" | "today" |
| Selected | `aria-selected="true"` | selected | selected |
| Unavailable | `aria-disabled="true"` | dimmed | disabled |
| Previous, next | "เดือนก่อนหน้า", "เดือนถัดไป" | the same | the same |

- **Where the attributes go:** `tabindex`, the full date (`aria-label`), `aria-selected`, `aria-current` and `aria-disabled` all sit on the `gridcell`, the element that has focus. One cell has `tabindex="0"`, the others `-1`.
- **Range:** say which day is the start, which the end and which are between, for example "วันเริ่มต้น" after the date. The words are the draft's. **Open question 8**
- **At a month change:** the month title is `aria-live="polite"`, so the new month and year are read once. With the arrow buttons, focus stays on the button. With the keys, focus moves to the day, and its full date is read.

**Focus**

- It starts on the selected day, else today, else the first day that can be picked.
- Tab order: month and year, previous, next, the days, the Time row. The days are **one** Tab stop.
- In a Compact dialog, Tab stays inside. Closing it puts focus back on the button that opened it.
- An Inline calendar is not a dialog: Tab goes on through the page.

**Keys in the days**

| Key | What it does |
|---|---|
| Left, Right | the day before or after |
| Up, Down | the same weekday a week before or after |
| Home, End | the first or last day of the week (Sunday, Saturday) |
| Page Up, Page Down | the month before or after |
| Shift + Page Up, Page Down | the year before or after (the draft's) |
| Enter, Space | picks the day (Space is the draft's) |
| Escape | closes the calendar |

- A key that would reach an unavailable day goes on to the next day that can be picked, in the same direction, into another month if needed. At the first or last day, nothing happens (the draft's). **Open question 9**

## Example

One way to write it, not the only one.

```html
<button type="button" aria-haspopup="dialog" aria-expanded="true">17 พ.ย. 69</button>
<div role="dialog" aria-modal="true" aria-labelledby="month">
  <h2 id="month" aria-live="polite"><button type="button">พฤศจิกายน 2569</button></h2>
  <button type="button" aria-label="เดือนก่อนหน้า"></button>
  <button type="button" aria-label="เดือนถัดไป"></button>
  <table role="grid" aria-labelledby="month">
    <thead><tr><th scope="col" abbr="วันอาทิตย์">อา</th></tr></thead>
    <tbody><tr>
      <td tabindex="-1" aria-disabled="true" aria-label="วันอาทิตย์ที่ 8 พฤศจิกายน 2569">8</td>
      <td tabindex="-1" aria-current="date" aria-label="วันจันทร์ที่ 9 พฤศจิกายน 2569">9</td>
            <td tabindex="0" aria-selected="true" aria-label="วันอังคารที่ 17 พฤศจิกายน 2569">17</td>
    </tr></tbody>
  </table>
</div>
```

## Check your build

- [ ] On iOS, it is the system's own picker.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] In grey only, you can still tell today, the selected day and an unavailable day.
- [ ] The keys above work, the days are one Tab stop, and Escape gives focus back to the button.
- [ ] A screen reader reads each day's full date, and the new month after a change.
- [ ] Unavailable days can't be picked by tap or keys.
- [ ] A range keeps its band across weeks and months.
- [ ] The week starts on Sunday, and years show as พ.ศ.
- [ ] With reduced motion, nothing moves.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--button-secondary-active` | `Button/button-secondary-active` | Navy/15A `#01172b26` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--layer-selected-inverse` | `Layer/layer-selected-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--link-primary` | `Link/link-primary` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--miscellaneous-highlight` | `Miscellaneous/highlight` | Indigo/10A `#1817e71a` | Indigo/25A `#1817e740` | Indigo/25A `#1817e740` | Indigo/25A `#1817e740` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Range on iOS.** The design draws a range calendar on iOS and names `UIDatePicker`, which picks one date. A custom view or another control is needed.
2. **Android.** The design names Material 3's picker and also draws its own look for Android.
3. **Today, selected or in a range.** A selected today has no dot, so only a screen reader can tell. There is no look for today inside a range or at its end; this draft keeps the dot on a day between, and drops it on an end, as on a selected day.
4. **After a pick.** Whether Compact closes by itself isn't said.
5. **Range cases.** The design gives only the first and second pick.
6. **Large text.** The days stay at one size. A text-only zoom on the web would not change them either.
7. **Narrow screens.** The design's calendar is 370 wide. This draft lets the days get narrower, not lower.
8. **Range words.** The design doesn't give what a screen reader says for a range.
9. **Keys and unavailable days.** The design says focus skips them, and not how.
10. **Other choices of this draft.** A second tap closing Inline, disabling a month arrow, Shift with Page Up and Page Down, Space to pick, and the web's month and year list aren't in the design.
