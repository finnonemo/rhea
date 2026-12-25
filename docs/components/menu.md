# Menu

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A menu is a short list of actions or choices that opens from a button and closes when one is picked (Carbon: "a set of actions relevant to a specific control, interface area, data element, or application view"; Base: lists of actions and navigational lists). The button is the set's `Expand=False` trigger, an overflow ⋮ or ⋯; `Expand=True` draws the open menu over it. Its rows are `_Menu Items`, with a Symbol where it helps and a checkmark column where the menu holds a choice; `_Menu Items - Submenus` rows, `_Menu Section Title`s and `_Menu Separator`s organise them. On iOS a Control Group of three quick actions may sit on top.

## When to use

- Actions on the screen or on one item, when there is no room to show them all: an overflow ⋮ in a top bar, a card or a list row (Carbon, Menu buttons: "usually used in rows or cards"; Carbon, Declutter interface).
- More than three icon actions in a bar or a card: keep the most used and move the rest into an overflow menu (Carbon, Overflow menu in cards).
- A view setting that takes effect at once, such as a sort order or a list or grid view, with a checkmark on the one in effect (HIG, Toggled items).
- A short list of places to go (Base, Usage: navigational lists).

## When not to use

- **A value in a form, or a filter**: a [Select](select.md).

- **Do**: a value the form keeps: a Select shows the choice once the list closes.
- **Don't**: a Menu from a button for a form's value: once it closes, the form doesn't show what was chosen.

- **Choices tied to something the user just did**, such as leaving an unfinished order or discarding a draft: an [Action Sheet](action-sheet.md). The app opens it; a menu opens only when the user asks for it (HIG, Action sheets: "people expect a menu to appear when they choose to reveal it").

- **Do**: choices tied to something the user just did (leaving an unfinished order): an Action Sheet.
- **Don't**: a Menu the app opens by itself: people expect a menu only when they open it.

- **Many or complex inputs** (checkboxes, fields, a range): a [Sheet](sheet.md), or a [Popover](popover.md) at Regular width (Carbon, When not to use: complex inputs; Carbon, Overflow versus popover). A menu holds actions and choices, never a form.
- **A long list, or one people search**: a [Sheet](sheet.md) with a [Search field](search-field.md) over [List items](list-item.md) (Length).
- **A confirmation**: an [Alert](alert.md). **Top-level navigation**: a [Tab Bar](tab-bar.md) or a [Sidebar](sidebar.md).

## Anatomy

1. **Control Group** (`Show Control Group`, off): three `_Menu Quick Action`s, on iOS (Quick actions).
2. **Section title**: names the group under it.
3. **Item**: an optional Symbol, the Label, an optional Subtitle, and the checkmark column when `Menu has Selection=True`.
4. **Submenu item**: a chevron; `Open=True` expands its rows under it.
5. **Separator**: between groups.

Both looks share the tree, the sizes and the rows; only the surface differs (`iOS` handling).

- **Do**: Android and web (iOS=False): a white surface, radius 12, with the Floating shadow. Same rows, same sizes.

## Placement

- A menu **opens from its trigger's corner and covers the trigger**. `Anchor` Top right for a trigger at the trailing edge, Top left at the leading edge, so it never leaves the screen (Carbon, Alignment: the trigger stays at the top, left or right by the space there is).
- A Pattern places it as a layer over the screen, never in the Page component. One menu is open at a time.
- It closes when a row is picked, on a tap outside it, and on Esc; opened from the keyboard, the first row takes focus (Carbon, Interactions and Behaviors).

- **Do**: at the trailing edge, Top right: the menu opens from the trigger's corner, covers it and stays on the screen.
- **Don't**: Top left at a trailing trigger: the menu runs past the edge of the screen.

## Groups and order

- **Most used first**, or in the order the task takes (Carbon, Ordering and grouping; HIG, Organization).
- **Related rows together**, a Separator between groups; keep a related row in its group even when it is used less (HIG). A Section title names a group whose rows don't say it alone ("เรียงตาม") (Base, Menu items: headers and dividers organise).

- **Do**: related rows together, the most used first, a separator between groups.
- **Don't**: related rows apart and no separators: the user reads the whole list to find one.

## Danger

A row that deletes or cancels something takes `Danger=True` (the red label and symbol) and sits **last, in its own group** after a Separator (Carbon, Dividers: they set apart "actions that might have a significant impact on the user's data"; Carbon, Danger state). Where it can't be undone, it asks first, in an [Alert](alert.md) or an [Action Sheet](action-sheet.md).

- **Do**: a destructive action last, after a separator, in red (Danger=True).
- **Don't**: the destructive action first and plain, beside the everyday ones: one slip and the order is gone.

## Length

- **Do**: a few rows, all in view. A long choice opens on its own screen: "สับเปลี่ยนกองทุน…" says more is coming.
- **Don't**: fifteen funds in a menu: a long list to scan, with no search. Past about 10 rows, use a Sheet with a Search field.

## Selection

A menu that holds a choice sets `Menu has Selection=True` on **every** row, so the labels line up whether a row is checked or not; the checkmark marks the choice in effect, one for a single choice, several for a multiple one (Carbon, Action items and Single-select and multi-select; HIG, Toggled items). A row that turns one thing on and off takes a label that says what it will do ("ซ่อนกราฟ" while the chart shows), or a checkmark (HIG).

- **Do**: one checkmark on the choice in effect; every row keeps the checkmark column (Menu has Selection=True), so the labels line up.
- **Don't**: only the checked row keeps the column: the labels jump and the list is harder to scan.

## Submenus

Sparingly, and **one level** only. When one word starts three rows or more, they go in a submenu named for it, and its rows drop the word (HIG, Submenus; Carbon, Actions associated with a shared label). A submenu of more than about five rows is a menu of its own (HIG). A submenu row stays enabled when its rows are all unavailable, so people can see what it holds (HIG). `Open=True` expands the rows under it, on both looks.

- **Do**: a word on three rows goes in a submenu named for it; its rows drop the word. One level only.
- **Don't**: the same words on every row: the user reads "เรียงตาม" three times to find the difference.

## Symbols

A Symbol where it helps people find a row: a standard glyph for a common action (`share-nodes`, `pen`, `trash`), on **every row of a group or none** of them; no Symbol where no glyph says what the row does (HIG, Icons, updated June 2026).

- **Do**: a symbol on every row of a group, standard ones for common actions, or none at all.
- **Don't**: symbols on some rows only: the labels no longer line up and the bare rows look less important.

## Quick actions

`Show Control Group` on iOS only, for **three actions people use most**, each a short label under its Symbol; the rest stay in the list (HIG, iOS: the medium layout, as Notes' Scan, Lock and Pin). Android and web keep every action in the list: Carbon and Uber Base draw no quick actions.

- **Do**: iOS: three actions people use most, with short labels, in the Control Group (Show Control Group); the rest in the list.

## States

- **Disabled** dims a row the user can't run now but can later, such as ขาย before any units are held. A row the user may never run (a permission they lack) is left out (Carbon, States). A menu whose rows are all unavailable still opens (HIG, Labels).
- **Hover, Pressed and Focus** are for `iOS=False` on the web: Focus on the row the keyboard is on, the first row when the menu opens (Carbon, States and Interactions). iOS draws its own.
- No Skeleton: the menu opens with its rows.

## Content

- **Label**: a verb for an action ("แชร์", "ยกเลิกคำสั่งซื้อ"), a noun for a choice ("ชื่อ", "ราคาล่าสุด"); a few words, the word that tells rows apart first (HIG, Labels; Carbon, Overflow). It wraps, never cut (Text styles).
- **"…"** ends a label whose row asks for more before it runs, on another screen or sheet ("สับเปลี่ยนกองทุน…") (HIG).
- **Section title**: a noun for its group ("เรียงตาม", "มุมมอง").
- **Subtitle**: only where the label doesn't say enough, one line.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | A verb for what the row does, in a few words | แชร์ | กดที่นี่เพื่อแชร์กองทุนนี้ให้เพื่อน | Short labels scan fast and stay on one line (HIG, Labels; Carbon, Overflow) |
| Label | "…" when the row asks for more before it runs | สับเปลี่ยนกองทุน… | สับเปลี่ยนกองทุน | The ellipsis says another step opens; without it the switch looks instant (HIG, Labels) |
