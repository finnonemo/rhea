# Date field

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Date field takes a date the user types: a Text field with the date's format and a calendar glyph at its trailing edge (Carbon's Simple date input). It has no calendar of its own. The Date picker nests it over a calendar, and on iOS a date is [Date and time - Collapsed](date-and-time.md). Everything not written here is [Text field](text-field.md)'s.

## When to use

- A date the user knows without a calendar: a birth date, an ID card's expiry date, the date of a past purchase (Carbon, Simple date input: memorable and approximate dates). Typing it is quicker than paging back through months.
- Android and web. Not on iOS: use [Date and time - Collapsed](date-and-time.md).

- **Do**: A birth date the user knows: typed in a Date field.
- **Don't**: A calendar for a birth date: the user pages back through decades of months.

## When not to use

- A date the user schedules, or one whose day of the week or nearness to today matters: a transfer date, an appointment. Use the Date picker, which opens a calendar under its field and can grey out the days that can't be picked (Carbon, Calendar pickers; Min and max dates). Its field can still be typed in (Carbon: there should always be a simple way to type a date).

- **Do**: A transfer date: the Date picker shows the month, today and the days that can't be picked.
- **Don't**: A transfer date typed blind: the user can't see the day of the week or today.

- A range of dates: the Date picker's `Type=Range`, a start and an end Date field over one calendar (Carbon, Date range picker), never a [Slider](slider.md), whose range is of numbers (Carbon, Range slider).
- A date relative to now ("พรุ่งนี้", "สิ้นเดือนนี้"): a [Select](select.md) (Carbon, Related: relative dates).
- A time: [Date and time](date-and-time.md)'s Pickers.
- On iOS: [Date and time - Collapsed](date-and-time.md), never a Date field.

## Anatomy

A Date field is Text field's Title, Field and Detail line, with the calendar glyph at the Field's trailing edge (Carbon: label, date field, date format, icon).

1. **Title**: required. It names the date ("วันเกิด", "วันหมดอายุบัตร"), not the act of typing (Content; Carbon).
2. **Field**: the box. Its fill and its stroke on Focus, Active and Error pass 3:1.
3. **Date**: typed, day first, in the format the Helper text names (Date format). While the field is empty, the Placeholder shows the format.
4. **Calendar glyph**: says a date goes here. It is decoration, not a button: it opens nothing and takes no focus (Hit target).
5. **Helper text**: the format, or the state's message, under the field.

## Placement

The same as [Text field](text-field.md).

- **A column of full-width rows**: one Date field per row in the form's column, the Title above it, full width inside the 16 inset on a phone; the grid only at Regular width.
- **Helper and Error text** under the field, nearest it.
- Not on iOS (HIG's date picker is the compact picker button).

- **Do**: One per row, full width, in the form's column.
- **Don't**: Two across on a phone: the Titles and dates run out of room.

## Sizes

Three Sizes, by the Field's min height. The Date fields in one form take one Size, the same as the Text fields around them (Carbon, Sizes; as [Text field](text-field.md)).

| `Size` | Field | Use for |
| --- | --- | --- |
| Large | 56 | the default; a short form, or a Date field on its own on the screen (Carbon's large) |
| Medium | 48 | a long form, where the column runs past a screen |
| Small | 36 | a dense form or a tool, where space is tight (Carbon's small) |

- **Do**: One Size down the form.
- **Don't**: Sizes mixed in one form.

## Date format

- **The format in the Helper text**, which stays while the user types: "วัน/เดือน/ปี ค.ศ." (Carbon, Date format: "only including the date format as placeholder text … is problematic"). Keep `Helper` on.
- **The Placeholder shows the format** while the field is empty, "วว/ดด/ปปปป", never as the only place it is said, and it is never the accessible name, which is the Title.
- **Day, month, year**, two digits each for the day and month and four for the year, with slashes: `17/11/1994`. The year's era is named in the Helper text.

- **Do**: The format in the Helper text: it stays while the user types.
- **Don't**: The format only in the Placeholder: it disappears as soon as the user types.

## States

Eleven `State`s, as Text field's; a Date field passes through only a few in one task. Which to use when:

- **Error**: a date that doesn't exist ("31/02/1994"), one in the wrong format, or one past the limit the form allows, such as a birth date after today. The message says the limit or the format ("วันเกิดต้องไม่เกินวันนี้"). A required date left empty is an Error too, once the user tries to go on. The date is never corrected silently (Carbon, States and Min and max dates). Keep the set's red stroke, glyph and message.

- **Do**: A date past the limit: an Error that says the limit.
- **Don't**: A message that doesn't say what is allowed.

- **Two Date fields for a range** (the Date picker's Range): the Error goes only on the field at fault, so the user knows which to fix (Carbon, Validation).

- **Do**: Only the end date is wrong: the Error is on that field alone.
- **Don't**: Both fields in Error: the user can't tell which one to fix.

- **Read-only** for a date the user can't change in this form but that is sent with it: it stays in the focus order, so a keyboard reaches it and the date can be selected and copied. **Disabled** only for "can't interact", such as every field while the form is being sent: it leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and its value isn't sent (as [Text field](text-field.md)).

- **Do**: Read-only for a date the user can't change but that is sent.
- **Don't**: Disabled for it: the date leaves the Tab order and isn't sent.

- **Loading** while the date is checked, such as whether it is a working day. **Warning** for a date that can go through but that the user should check, such as a holiday that moves the transfer to the next working day. **Skeleton** while the screen first loads (Carbon, States). **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard; the keyboard's Focus ring is Text field's.

## Content

What a Title, the Placeholder, the Helper text, the date and an Error message say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | The date it asks for, with no colon | วันเกิด | กรุณากรอกวันเกิดของคุณ: | The Title says which date; the field already shows where to type (Carbon, Accessibility: labels describe the date) |
| Helper Text | The format, with the year's era | วัน/เดือน/ปี ค.ศ. | กรอกให้ถูกต้อง | The format stays on screen while the user types (Carbon, Date format) |
| Placeholder text | The format, in the field's order | วว/ดด/ปปปป | กรอกวันเกิด | An instruction repeats the Title; the format shows what to type until the first digit |
| Input text | Day, month, year, with slashes | 17/11/1994 | 11/17/1994 | A Thai reader reads the day first; month first reads as the 11th of the 17th month |
| Error message | What is wrong, and the limit or the format | วันเกิดต้องไม่เกินวันนี้ | ข้อมูลไม่ถูกต้อง | The user fixes the date from the message alone (Carbon, States) |

- Carbon's sentence case and Uber's three-letter months are English only. Uber's "omit zeros" (3/25/2018) is for dates shown as text; a typed field keeps two digits for the day and month, so every date has one length.
