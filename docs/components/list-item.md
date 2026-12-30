# List item

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A List item is one row of a vertical list: a leading part, a title with an optional subtitle, and a trailing part, often a control or an indicator (Base, Anatomy). Rows stack so the eye can scan down them; the whole row is usually the tap target (Base). `List item` shows or opens something, `List item control` carries a Toggle, Checkbox, Radio or Stepper, and `Draggable list` is a row the user reorders.

## When to use

- Settings, menus and navigation: rows that open a page or a list (Base, When to use; HIG). A settings list on the page: `การแจ้งเตือน` › with a Chevron, `รับข่าวสารทางอีเมล` with a Toggle, `ภาษา` with Detail `ไทย` and a Chevron.
- A list of the same kind of thing to scan: accounts, holdings, documents, search results (Base; Carbon, Structured list: browse information in a group).
- A choice of one or several options, where each option needs more than a label (Base: selection patterns; Carbon, Structured list: Selectable).

## When not to use

- **A plain list of checkboxes**: Checkbox `Type=Full-bleed`, `Alignment=Right`. `Trailing=Checkbox` is for a row that needs a leading part beside its box (`List item control` has no Chevron or Detail). One list never mixes the two: their titles differ in weight.

- **Do**: A plain checklist: Checkbox rows, Alignment=Right.
- **Don't**: List item rows for a plain checklist: Trailing=Checkbox is for a row that needs a leading part.

- A form's consent box: Checkbox `Type=Inset`.
- Data compared across columns under headers: a [Table](table.md) (Carbon: more than one column header is a Structured list or a data table).
- Content nested more than one level, or long paragraphs per row: a page of its own, reached from a row (Carbon, Contained list).

## Anatomy

1. **Leading** (optional): a glyph at `Small` 20, `Medium` 24 or `Large` 36, or artwork at `Custom` (`_List item image`, an Avatar, a Brand mark) (Base: 16 · 24 · 36).
2. **Label + Subtitle**: the title, `Headings/Headline`, over an optional subtitle, `Utility/Footnote` (Base: up to three labels; ours two).
3. **Right content**: the `Trailing` part, a Detail, a Value, a control or the indicators (`Chevron`, `Symbol`, `Info`, `Checkmark`, `Unread`) (Base, Trailing content).
4. **Divider**: the row's `Bottom border`, 16 in from each side.
5. **Edit control** and **Grabber** (optional): the first and last parts of an editing list (Editing and reordering).

## Placement

- Rows on the page, no container: stacked in the page component's scrolling content, at the content's width (full width on a phone). A Selection row (`List item control`) is not inset or outlined (against Uber's inset 16 and 12 radius).
- A [Section heading](section-heading.md) above a group where the screen has one (Base; HIG: headers over groups).

- **Do**: Rows on the page at the content's width, under a Section heading.
- **Don't**: Rows inset in an outlined card: a List item has no container of its own.

- Each row's own `Bottom border` is the cell divider, off on the last row of a group; a Divider (`Inset=None`) only between large groups (Base, Dividers: never on the last cell).

- **Do**: Dividers between rows only: the last row's Bottom border is off.
- **Don't**: A divider under the last row: a cell divider sits between rows, never after the last.

- A List item and a Checkbox row stack in one list: they share their sides, row, line and states.

## Leading

- **One artwork size per list.** Pick one `Leading` value for the rows of a list, so the titles and the dividers line up down the screen (Base, Stick to one artwork size).

- **Do**: One artwork size down the list: the titles and dividers line up.
- **Caution**: Mixed artwork sizes: the titles and dividers no longer line up.

- **No grey circle behind a glyph.** Grey is a button's look, so a glyph on a grey circle reads as a second tap target. In a row whose whole surface is the target, the glyph is bare (`Leading` Small, Medium or Large), and an Avatar `Artwork=Icon` swapped into `Custom` takes a colour, not `Color=Neutral` or `Light Grey` (Base, Eliminate gray backgrounds for artwork).

- **Do**: A bare glyph at Leading=Medium when the whole row is the target.
- **Don't**: A glyph on a grey circle: grey is a button's look, so it reads as a second target.

- In `Custom`, a rounded photo is `_List item image`, a round one Avatar `Artwork=Image`, a symbol on a filled circle Avatar `Artwork=Icon`, a bank or card mark a Brand mark. Image rows: a fund with `_List item image`, one line 56 and two lines 72; a person with Avatar `Small` `Artwork=Image`.
- A chart legend row: `Leading=Small` with the `square` glyph, its fill bound on the instance to the Domain set token the chart slice uses (`Domain/Asset allocation/equity`, not a raw Primitive). A chart with no Domain set binds the Extension's `Categorical/Full/01` upward in sequence (Figures).

## Trailing

- **A Chevron leads into a list of options**: a page of settings, the saved accounts, the plans. It doesn't say that a row is tappable, and it doesn't move a flow forward (Base, Restrict the use of chevrons; HIG: a disclosure indicator reveals the next level). `Trailing=Disclosure` is the iOS kit's detail-and-chevron cell; `Chevron` stays the row's navigation.

- **Do**: A Chevron where the row opens a list to choose from, here the saved accounts.
- **Don't**: A Chevron on a row that moves the flow forward: a Chevron promises a list, not the next step.

- **Info explains the row**: it shows more about the row's content, such as how a fee is worked out. A row that opens a page takes the Chevron, not Info (HIG, iOS: an info button doesn't support navigation).

- **Do**: Info where a tap explains the row, here how the fee is worked out.
- **Don't**: Info on a row that opens a page: going deeper is the Chevron's job.

- **One indicator per row.** `Symbol`, `Info`, `Checkmark`, `Unread` and `Chevron` are each one glyph; a row that needs several is content to split into rows. One status glyph that isn't a target of its own is fine. No Tag or badge inline with the title: it breaks screen readers, truncation and translation (Base, Avoid several icon indicators; Do not use tags inline with text).

- **Do**: One indicator per row, here a star for a fund the user follows.
- **Don't**: Four glyphs on one row: when a row needs this many, split it into rows.

- **Detail** is the row's current value (`ภาษา` · `ไทย`), one line; a date never truncates. **Pop-up** shows the chosen option and opens the choice in place (iOS's pop-up button). **Button** is a Link, and the only thing in its row that can be tapped: the row itself does nothing.

## Controls and selection

- `List item control` for a row with a Toggle, Checkbox, Radio or Stepper. The nested control shows the state; the row takes the tap (Base: the whole row, one target). The Stepper's Icon buttons are their own targets.
- **A choice of one**: a Radio on each row, or a `Checkmark` on the chosen row; a choice of several: `Trailing=Checkbox`. A Toggle turns a setting on or off and never picks between rows (HIG: an options list marks the chosen row with a checkmark; Carbon, Structured list: one selected row at a time). A bank account to pick: `Leading=Custom` with a Brand mark, the account name and number as Label and Subtitle, `Trailing=Radio`; the last row's `Bottom border` off.

- **Do**: A choice of one: a Radio on each row, the whole row the target.
- **Don't**: Toggles for a choice of one: a Toggle turns a setting on or off; it doesn't pick between rows.

## Figures

- A holding row: fund name and AMC as Label and Subtitle, `Trailing=Value` with the percent below.
- One change figure: `Trailing=Value` with the exposed Value set to `Unit=Percent` or `Baht` and `Change=Positive` or `Negative`; a balance over a change: `Second value` on, set the same way.
- Subtitle or Subtitle value, not both: `Subtitle value` is a figure under the name (an allocation, grey; a return, green or red), `Subtitle` is text. With both on, both show.
- The Holdings list: `Leading=Small` with the `square` glyph in the fund's Categorical colour, the fund name as Label, `Subtitle value` on with the allocation % (Change=None, grey), `Change` on with the change in ฿ over the change in %, and the balance as Value. Turn `Change` on only where names are short: beside it the name gets about 90–106 on a 375 screen and wraps. The Holdings rows bind `Categorical/Full/01` to `-03` in sequence.

- **Do**: Change on where the fund names are short: the figures line up down the list.
- **Caution**: Change beside long names: on a 375 screen the name gets about 100 and wraps. Keep Change for short names.

- A chart legend: the slice name as Label, `Trailing=Value` with the exposed Value at `Unit=Percent`, `Change=None`; `Size=Small` beside a chart, one row per slice in the chart's order, a folded slice last on `Chart/chart-other`, the last row's `Bottom border` off. `Chevron` only when the row opens the slice; a legend that does nothing is text in code.

## Unread

`Unread` on, with `Chevron`, for a row whose destination holds something the user hasn't seen (`พอร์ตแนะนำ` ›, `บทวิเคราะห์` ›); a read row beside it has no dot. `Trailing=None`, `Label` or `Value` only. The dot is the only mark: the title keeps its weight. The feature clears it when the user opens the row, and the row's name ends "new" ([Badge](badge.md), read from Base and HIG). Not a count: a number of new items is Badge `Content=Count` on a Tab or an Icon button, not on a row.

- **Do**: A dot before the Chevron where the destination holds something new; the title keeps its weight, and a read row has none.

## Editing and reordering

- Let people reorder a list they own, such as a watchlist, even where they can't add or remove rows (HIG, Best practices): `Draggable list` rows, the Grabber last, and Move up and Move down in each row's actions for assistive technology.

- **Do**: A list the user orders, here a watchlist: Draggable list rows, the Grabber last, Move up and Move down for assistive technology.

- An edit list: saved accounts with `Edit control` Remove on each row, and an Add row at the end. A multi-select edit list (pick messages to delete) with Selected or Unselected on each row: selection in an editing list is the edit control's, not a Checkbox (HIG: an edit mode before selecting).

## Sizes

- **Medium** (56 one line, 72 two lines), the default, for most lists.
- **Small** (48, one line) for a dense list: Accordion's Content as `Size=Small` List items, and a statement list of one-line rows, `Trailing=Value`. A row that needs a Subtitle or a Second value is Medium. Base's standard and compact sizes are the same pair (Base, Specs).

## States

- **Active** is the press, a fill on the row; a selected row shows its Checkbox, Radio or Checkmark, not a fill (HIG: an options list highlights a row briefly, then marks it).
- **Focus** is the keyboard's stop, a stroke inside the row.
- **Disabled** greys every text and icon in the row and its nested controls.
- **Skeleton**: while a list loads, `State=Skeleton` on each row, the leading box kept.

- **Do**: While the list loads: State=Skeleton on each row, as many rows as the screen will show.

- **A row that does nothing** keeps the Hit target, Active and Focus in Figma, but code renders it as text, not a button or link. Base's screen readers likewise don't announce most rows as buttons (Base, Specs).

## Content

- **Label**: a noun or a short phrase for what the row holds, a few words; the structure is the same on every row of a list (Carbon, List item; HIG: keep item text succinct).
- **Subtitle**: one line of detail that tells rows apart (an account number, a provider), no final punctuation; a row never holds paragraphs: long content goes on the page the row opens (Carbon: concise lines, not paragraphs; HIG).
- **Detail**: the current value, a word or a figure.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | A few words for what the row holds | การแจ้งเตือน | กดที่นี่เพื่อตั้งค่าการแจ้งเตือนของคุณ | Rows are scanned down the list; the row itself is the action, so "กดที่นี่" adds nothing (Carbon; HIG) |
| Subtitle | One line that tells rows apart, no final punctuation | บัญชีออมทรัพย์ | บัญชีนี้เป็นบัญชีออมทรัพย์ที่ใช้รับเงินปันผล | The subtitle wraps without a line limit, so a sentence makes a row two or three times taller than its neighbours (Carbon: concise, not paragraphs) |
| Detail | The current value, one word or figure | ไทย | ภาษาที่ใช้อยู่ตอนนี้คือภาษาไทย | Detail is one line and takes its width from the title; a sentence is cut off (Text styles) |
