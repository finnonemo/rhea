# Date and time

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

Date and time picks a date, a time, or both, from a calendar (Carbon: Calendar picker; HIG: Date pickers). `Date and time - Collapsed` shows the value as one or two buttons in a row; tapping one opens `Date and time - Pickers` beside it: the month as a grid of days, with an optional Time row, a range with `Mode=Range`. It is iOS's own date picker and draws the same thing for Android and web (`iOS=False`). On Android and web, a date in a form of fields is the Date picker, a [Date field](date-field.md) over the same calendar.

## When to use

- A date the user schedules, or one whose day of the week or nearness to today matters: a transfer date, an appointment, an order that runs until a day (Carbon, Calendar pickers: scheduling; HIG).
- A date with a time: `Mode=Date and Time`; a time alone: `Mode=Time` on Collapsed, whose button opens the platform's time picker (HIG: Date, Time and Date and time modes).
- A date range: one calendar, `Mode=Range` (A range).
- Picking a date or a time from a collapsed row that opens its pickers beside it.

- **Do**: A transfer date: the calendar shows the day of the week, today, and the days that can't be picked.
- **Don't**: A list of dates in a Select: a long scroll, with no day of the week and no today.

## When not to use

- **A date the user knows without a calendar** (a birth date, an ID card's expiry, a past purchase): on Android and web, a [Date field](date-field.md); typing it is quicker than paging back through months (Carbon, Simple date input: memorable and approximate dates; [Date field](date-field.md)). On iOS it stays Date and time: there is no Date field on iOS, and the month title opens the list of months and years.

- **Do**: Android and web: a birth date the user knows is typed in a Date field.
- **Don't**: A calendar for a birth date: from today, the user pages back through decades of months.

- **A short, fixed set of periods**, such as a chart's 1M · 3M · 6M · 1Y: a [Segmented control](segmented-control.md), one tap each (HIG, Pickers: a short list doesn't need a picker; the Segmented control's period selector). A calendar range is for any two dates, not for a choice among a few.

- **Do**: A chart's period: a few fixed choices, one tap each, in a Segmented control.
- **Don't**: A calendar range for a chart's period: many taps for what one segment does.

- **A date relative to now, or a day that repeats**: a [Select](select.md). "พรุ่งนี้", "สิ้นเดือนนี้", a monthly debit day "ทุกวันที่ 25": a calendar shows one month's days, and these aren't one (Carbon, Related: relative dates and times are a select).

- **Do**: A debit day that repeats every month: a Select of the days.
- **Don't**: A calendar for a monthly debit day: it shows one month, but the day repeats every month.

- **A date in a form of fields on Android and web**: the Date picker, whose field can be typed in as well as picked from its calendar (Carbon: there should always be a simple way to type a date).
- **A wheel of arbitrary values**: the system's `.wheels`, or a [Select](select.md).

## Anatomy

`Date and time - Collapsed` above, `Date and time - Pickers` `Style=Inline` `Mode=Date and Time` under it (Carbon: label, date field, calendar, month and year controls, previous and next month, week day, day).

1. **Date**: a Secondary Button with the date, short Buddhist era (Content). It opens the Pickers.
2. **Time**: the same, with the time, 24-hour. It opens the platform's time picker.
3. **Month and year**: the month shown; tapping it opens the platform's list of months and years.
4. **Previous and next month**: two Tertiary Icon buttons.
5. **Days of the week**: อา to ส, Sunday first.
6. **Today**: marked by colour and a disc or a dot (`iOS=False`), never by colour alone.
7. **The selected day**: a filled disc.
8. **A day that can't be picked**: dimmed, skipped by focus (Limits).
9. **Time**: a List item row with the time, on `Mode=Date and Time`.

## Placement

- **`Style=Inline`** expands in place under its row, pushing the content below it down. One picker open at a time: opening another closes the first.

- **Do**: The calendar opens under its row and pushes the content below it down. The other date stays closed.
- **Don't**: Two calendars open at once: the user loses which row each one sets.

- **`Style=Compact`** is a popover over the content, anchored right under the Collapsed that opened it; it is the choice where space is tight (HIG, Compact). It closes when the user taps outside it, keeping the edits made (HIG), or presses Esc (Carbon).

- **Do**: Where space is tight: Compact opens over the content, right under the button that opened it.
- **Don't**: A calendar far from its button: the user can't tell which value it changes.

- Never in the Button dock or a Toolbar; on a phone and at Regular alike.

## A range

A start and an end date, such as a statement period, on one calendar: `Mode=Range`, the first tap the start and the second the end, the days between banded (Carbon, Date range picker). Its row shows both, "17–24 พ.ย. 69". Never two pickers, one for each end. In a form on Android and web, the Date picker's `Type=Range`, whose two fields are labelled start and end (Carbon, Content).

- **Do**: A statement period: one calendar shows the start, the end and the days between.
- **Don't**: A start and an end picked apart: the calendar never shows the days between.

## Limits

Set the first and the last day that can be picked, and draw the days outside them `State=Disabled`: a transfer date starts today, a fund's order before its cut-off (Carbon, Min and max dates: help prevent error). A day that can't be picked is never picked and then refused.

- **Do**: A transfer date: days before today are off, so the user can pick only a day the transfer can go.
- **Don't**: Every day open: the user can pick a past day and finds out only when the transfer fails.

- **The month it opens on**: the selected day's, else today's (Carbon: calendar pickers default to today). Where the likely date is far from today, open on a nearer month than today's (Carbon).
- **Minutes**: where the exact minute doesn't matter (an appointment slot), the time picker steps by 5, 15 or 30, a step that divides 60 (HIG, Pickers).

## States

- **Selected** on Collapsed while its picker is open: the open Button shows `State=Active` and is announced Expanded. **Default** otherwise.
- Days: Current (today), Selected, Disabled, and on a range Range start, In range and Range end; never colour alone.
- No Skeleton: the date is known before the picker shows. No Error: a day that can't be picked is Disabled (Limits). A Date picker's field takes the Date field's States.

## Content

What the Collapsed buttons say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Date › Label | The short Buddhist-era date: day, short month, two-digit year | 17 พ.ย. 69 | 17/11/2026 | A row's date is short and in the year Thai readers use (Numbers and dates) |
| Date › Label | The date itself, never a word for it | 18 พ.ย. 69 | พรุ่งนี้ | A word stops being true tomorrow; a relative date is a Select's (When not to use) |

- The month title is the long month and the Buddhist-era year, "พฤศจิกายน 2569"; days of the week are อา จ อ พ พฤ ศ ส.
- A time is in Thailand's time unless it says otherwise: name the zone only for a time elsewhere, such as a foreign market's open (Carbon: specific times specify a time zone).
- The Date picker's typed field follows the Date field's Content: day first with slashes, in the Christian era, with "วัน/เดือน/ปี ค.ศ." in the Helper text (Date field).
