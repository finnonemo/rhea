# Date picker: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android, in px (dp on Android). On iOS, don't build it: use the system's date picker. When to use a Date picker, and what to write in it, is in [Date and time's usage page](../date-and-time.md).
> The tables are generated from the design's own values.

A Date picker is a [Date field](date-field.md) over a calendar. The user can **type** the date or **pick** it. With `Range` it is two fields, start and end, over one calendar.

## Which one do you need?

| The user | Web and Android | iOS |
|---|---|---|
| Types a date they know without a calendar: a birth date, a card's expiry date, the date of a past purchase | [Date field](date-field.md) | the system's date picker: [Date and time](date-and-time.md) |
| Schedules a date in a form, or needs the day of the week: a transfer date, an appointment | **Date picker** (this page) | the system's date picker |
| Gives a start and an end date in a form | **Date picker**, Range | [Date and time](date-and-time.md), Range |
| Sets a date with a time, or a date that is the value of a list row | [Date and time](date-and-time.md) | the system's date picker |
| Sets a time only | the platform's time picker, from [Date and time](date-and-time.md) | the system's time picker |

For a few fixed periods (1M, 3M, 1Y) use a [Segmented control](segmented-control.md). For "tomorrow" or "every 25th" use a [Select](select.md).

**The platform's own picker.** On iOS it is always the system's. On Android, the design names Material 3's `DatePicker` (`DateRangePicker` for a range) for the calendar. On the web, build the calendar yourself. **Open question 1**

## Anatomy

```
Fields                    Single: one Date field. Range: Start date and End date side by side
  Date field              a Title, the typed date, a calendar icon, a line under it
Calendar                  only while open, under the fields
  Header                  month and year, previous and next month
  Weekdays                Sunday first
  Weeks                   the days of one month
```

The fields are [Date fields](date-field.md), with their colours, states and type. The calendar is drawn as the Compact one of [Date and time](date-and-time.md), with the Android and web look. Take from that page only its look, its day roles, its grid keys and what is read at a month change. **Opening, closing, modality and focus are on this page**, and differ from a calendar opened from a date button.

## Structure and size

![A Single picker with its field, and a Range picker with two fields 8 apart](pictures/date-picker-size.png)

![A Single picker open: a calendar 370 wide, 4 under its field, with 17 November 2026 in the field and selected in the calendar](pictures/date-picker-open.png)

| Size | Field min height | Fields to calendar | Start field to End field | Calendar width |
| --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 4 `--spacing-02` | 8 `--spacing-03` | 370 |
| **Medium** | 48 `--sizing-control-medium` | 4 `--spacing-02` | 8 `--spacing-03` | 370 |
| **Small** | 36 `--sizing-control-small` | 4 `--spacing-02` | 8 `--spacing-03` | 370 |

- In px, with the token's name in code where it has one.
- The calendar looks the same at every Size.
- The fields fill the width of the form's column. The calendar lies over the screen, or pushes what is under it down. **Open question 2**
- Seven days of 48 and the calendar's padding of 12 at each side need 360. On a narrower column, this draft lets the calendar use the width of the screen, and lets the days get narrower but not lower. **Open question 3**

## States

![A Single picker closed and open and an empty Range picker, in Light and Dark](pictures/date-picker-states.png)

The picker has two states of its own, **closed** and **open**. Everything else is a state of a field or of a day.

| Part | States |
|---|---|
| Field | those of [Date field](date-field.md) |
| Day | today, selected, unavailable, and in a range: start, between, end |

## Typing and picking

- The typed date is day/month/year with a **Christian era** year, as on [Date field](date-field.md): "วัน/เดือน/ปี ค.ศ.". The calendar's month title is Buddhist era: "พฤศจิกายน 2569" for a field that says 2026. **Open question 4**
- The week starts on **Sunday**: อา จ อ พ พฤ ศ ส.
- A complete, valid date in the field selects that day and shows its month. Picking a day writes it in the field.
- **Which month opens:** the month of the selected date, else today's. Where the likely date is far from today, open on a nearer month.
- **First and last day, unavailable days:** draw them as unavailable, so they can't be picked. A typed date that falls on one is an Error on the field, which names the limit. Never accept a date and refuse it later.

## Range

| Step | Fields | Calendar |
|---|---|---|
| Nothing picked | both empty | no day selected |
| First pick | Start date filled | that day has the selected disc |
| Second pick | End date filled | discs at both ends, a band between |
| Another pick | a new Start date, End date empty | a new range begins |

- Name the date format once, in one line under the two fields, for both: "วัน/เดือน/ปี ค.ศ.", and tie it to each with `aria-describedby`. **Open question 8**
- The design gives the first pick as the start and the second as the end. The rest is the draft's: a second pick **before** the start becomes the new start; the same day twice is a range of one day; a range may run over unavailable days, and your form says if that is wrong. **Open question 5**
- A typed end before the start is an Error on the End date only: "วันสิ้นสุดต้องไม่ก่อนวันเริ่มต้น". Put an Error only on the field that is wrong.
- A range over two months keeps its band in both. Use one calendar, never one for each end.

## Behaviour

The design doesn't say what opens the calendar: the calendar icon is only a picture. All of this table is the draft's, except the closing by a tap outside or Escape. **Open question 6**

| The user | What happens |
|---|---|
| Clicks or taps a field | the calendar opens; the cursor stays in the field, so typing still works. On a touch screen, see Open question 6 |
| Presses Down or Alt+Down in a field | the calendar opens, and focus moves to the selected day, else today |
| Picks a day, Single | the field is filled, the calendar closes, focus goes back to the field |
| Picks a day, Range | the first pick keeps it open; the second closes it and puts focus on End date |
| Taps outside | it closes and keeps what was picked |
| Presses Escape, or Back on Android | it closes and focus goes back to the field it opened from |
| Tabs out of the calendar | it closes and focus moves on |

- Choosing a month with the previous or next button doesn't pick a date and doesn't close the calendar.
- A Read-only, Disabled or Loading field doesn't open it.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Opens | 110 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | crossfade |
| Closes | 70 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | crossfade |

## Accessibility

| | Web | Android |
|---|---|---|
| Field | `<input>` with a `<label>`, `role="combobox"`, `aria-haspopup="dialog"`, `aria-expanded`, `aria-controls` | a date `TextField`, read as expanded or collapsed |
| Calendar | `role="dialog"`, named by the month title; the days are a `grid` | Material 3's `DatePicker` or `DateRangePicker` |
| Range fields | named "วันเริ่มต้น" and "วันสิ้นสุด" | the same |

- `aria-expanded` needs a role that allows it, so this draft gives the input `role="combobox"`. The dialog is **not** `aria-modal`, because the user can go on typing in the field. **Open question 7**
- **Order:** the field, or Start date then End date, then into the calendar.
- **Inside the calendar** the roles, the keys, what is read at a month change and how today and the selected day are told apart are on [Date and time](date-and-time.md).
- Tell the user about the keys in the line under the field or in the dialog's description, for example "กดลูกศรลงเพื่อเปิดปฏิทิน".

## Example

One way to write it, not the only one.

```html
<label for="visit">วันที่นัดหมาย</label>
<input id="visit" type="text" inputmode="numeric" role="combobox" placeholder="วว/ดด/ปปปป"
       aria-haspopup="dialog" aria-expanded="true" aria-controls="visit-calendar" aria-describedby="visit-help">
<p id="visit-help">วัน/เดือน/ปี ค.ศ.</p>
<div id="visit-calendar" role="dialog" aria-labelledby="visit-month">
  <h2 id="visit-month" aria-live="polite">พฤศจิกายน 2569</h2>
  </div>
```

## Check your build

- [ ] On iOS, it is the system's own picker.
- [ ] The whole task works by typing alone, and by the keyboard alone in the calendar.
- [ ] A typed date and a picked date give the same value.
- [ ] Unavailable days can't be picked, and a typed one shows an Error that names the limit.
- [ ] Escape closes only the calendar, and focus goes back to the field.
- [ ] A Range shows both ends and the band, also over two months.
- [ ] The field says ค.ศ. and the calendar's title says the matching พ.ศ. year.
- [ ] With reduced motion, it fades only.

## Open questions

1. **Android.** The design names Material 3's picker, which has its own look and behaviour. How far to restyle it, and whether Android's system picker is enough, isn't said.
2. **Where the open calendar sits.** It is drawn right under the fields. Over the content or pushing it down isn't said; this draft lays it over, and above the field where there is no room below.
3. **Narrow screens.** The design's calendar is 370 wide, and doesn't say how it fits a phone 360 or 320 wide with margins.
4. **Two eras.** The usage page's Date picker samples show a typed "17/11/2569" with "พ.ศ.", against the rule that typed years are ค.ศ. This page follows the rule.
5. **Range cases.** The design gives only the first and second pick.
6. **Opening.** No control opens the calendar in the design. On a phone, a tap on the field would bring up the keyboard and the calendar together, and they don't both fit. This draft proposes, on touch screens, that a tap opens the calendar without the keyboard (`inputmode="none"`) and a second tap on the field brings the keyboard and closes the calendar. Another way is to make the calendar icon a button, which the design would have to draw with a 48 touch target.
7. **Dialog or modal.** The design names a dialog for the calendar; a modal one would not let the user type in the field while it is open.
8. **The format on a Range.** The usage page's sample has no helper text under Start date and End date, so the format isn't shown once they are filled. This draft asks you to show it once under the two fields.
