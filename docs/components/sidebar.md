# Sidebar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Sidebar is the column of an app's top-level destinations down the leading edge of a wide screen (Base: "a column of links"; HIG: it "lets people navigate between areas of your app"). One destination is selected: the one the screen belongs to. More destinations go in groups under Section Headers. At MD and LG it collapses to a 64 column of glyphs; from XL it shows each title too. It is the main navigation at Regular width, as the [Tab Bar](tab-bar.md) is at Compact width; it is not [Tabs](tabs.md), which split one screen, nor [Breadcrumbs](breadcrumbs.md), which lead back up from a deep page.

## When to use

- **An app's top-level destinations at Regular width on web**, from MD (500) up: หน้าหลัก, ค้นหา, ตลาด, พอร์ต, แจ้งเตือน, each a section with its own screens (Base: "quick access to various pages or sections"; HIG). At MD and LG it shows collapsed, 64 wide (`Expanded=False`); from XL it shows expanded, as wide as the template's `Sidebar View` (240 · 320 · 360).
- **On iPad only where the Screen template draws one**: the Content and Detailed layouts in landscape. Every other iPad screen shows the Tab Bar's `Layout=Top` (Screen templates; HIG: "consider using a tab bar first").
- **More destinations than a Tab Bar holds**, or ones the user moves between often (Carbon: "more than five" items, or switching "frequently"). The rest go in groups under Section Headers, in its `More` Slot (Items and groups).

- **Do**: A wide screen: the Sidebar runs down the leading edge and holds the app’s destinations.
- **Don't**: A Tab Bar stretched across a wide screen: it is the phone’s navigation.

## When not to use

**Sidebar, Tab Bar, Tabs or Breadcrumbs.** All four move the user around; they differ in what they move between:

- **Sidebar**: the app's destinations at Regular width. It stays on every screen of each one.
- **[Tab Bar](tab-bar.md)**: the same destinations at Compact width (SM). A Screen template shows one or the other by Breakpoint, never both.
- **[Tabs](tabs.md)**: one screen's peer sections, such as a fund's ภาพรวม, ผลตอบแทน and เอกสาร, in the page beside the Sidebar (Carbon: content beneath a sub-menu goes in "tabs within the page"; Base lists Tabs as related).
- **[Breadcrumbs](breadcrumbs.md)**: the path back up from a page deeper than the Sidebar's two levels, in the page, under the top bar (Base: side navigation "can be combined with" breadcrumbs).

- **Do**: The Sidebar keeps the app’s destinations, ตลาด selected; the fund’s sections are Tabs in the page.
- **Don't**: The fund’s sections in the Sidebar: they take the place of the app’s destinations.

- **Do**: Two levels in the Sidebar; the fund’s page under them shows its path in Breadcrumbs.
- **Don't**: A third level in the Sidebar: the column grows long and hard to scan.

- **Actions and settings**: a navigation column holds destinations. An action goes in the page, next to what it acts on; settings go in a Sheet.

- **Do**: The action sits in the page, next to what it acts on.
- **Don't**: A button in the Sidebar: it holds places to go, not things to do.

## Anatomy

A Sidebar is a Header, its items and a Footer, in one column (Carbon: links and sub-menus in one panel; the kit's `Sidebar`).

1. **Header**: on web the ` Finnomena` mark; on iOS the kit's toolbar and Search field.
2. **Item, selected**: the destination the screen belongs to, on the Capsule.
3. **Item**: a glyph and a title, 48 tall. `Item 1…5` are the fixed destinations.
4. **Section Header**: names a group and opens or closes it, in `More`.
5. **Item under it**: a row of the group, in `More`.
6. **Footer**: one row, ย่อเมนู, that collapses the column to 64 and back.

## Placement

- **The leading edge, full height**: below the window's top, from the top of the screen to the bottom (Carbon: "fixed to the left edge" and "the full height"; HIG: "the leading side"). At Compact width the Tab Bar takes its place.
- Its widths are ours: 64 at MD and LG, 240 at XL, 320 at XXL, 320 or 360 by layout (Screen templates). Uber's Side navigation page gives no anchor, width or breakpoint.
- It may sit beside Breadcrumbs or a Toolbar - Top (Uber), and may be hidden, but not by default (HIG; Shown by default).

- **Do**: At the leading edge, from the top of the screen to the bottom.
- **Don't**: At the trailing edge: the user looks for it on the leading side.

## Collapsed and expanded

`Expanded` binds `Sidebar/Expanded`, so the Breakpoint picks it: collapsed (64, glyphs only) at MD and LG, expanded (glyphs and titles) from XL. A collapsed item keeps its title as its accessible name (Text styles).

- **Do**: MD and LG: the collapsed 64 column, glyphs only, so the page keeps its width.
- **Do**: XL and wider: the expanded Sidebar, glyphs and titles.

- **A glyph on every item** (HIG: "familiar symbols"): the collapsed column shows nothing else. Take the products' glyphs; the row swaps regular for solid when selected.

- **Do**: Each item has a glyph, so the collapsed column still reads.
- **Don't**: Items with no glyph: collapsed, the column goes blank.

## Items and groups

- **`Item 1…5` are the fixed destinations**, the same ones, in the same order, as the Tab Bar's, so a switch of Breakpoint keeps the user's place. Section Headers and indented rows (`_Sidebar Item`, `Indent Level` 1) go in `More`, which is empty by default.
- **Past five, group the rest** under Section Headers, which open and close (Carbon: the left panel for "more than five secondary navigation items"; HIG: "group hierarchy with disclosure controls").

- **Do**: Past five items, the rest go in groups under Section Headers, which open and close.
- **Don't**: Ten items in one flat list: the user reads them all to find one.

- **Two levels at most**: a top-level item and the rows under it, `Indent Level` 0 and 1. A page deeper than that is reached from the page, with Breadcrumbs above its title (HIG: "no more than two levels of hierarchy"; Carbon: "does not support three tiers"). The set keeps `Indent Level=2` (Base draws three levels); screens don't use it.

## Selection

- **One item selected**: the destination the screen belongs to, and it stays selected on every screen inside it, as deep as the user goes (Carbon: the current page is marked, `aria-current="page"`; as the [Tab Bar](tab-bar.md)). Under a group, the selected row is the one in the group; its Section Header stays open.

- **Do**: A fund’s page deep in ตลาด: ตลาด stays selected.
- **Don't**: Nothing selected: the user can’t tell which part of the app they are in.

## Shown by default

- **Do**: Shown when the screen opens; ย่อเมนู at its foot collapses it.
- **Don't**: Hidden behind a menu button on a wide screen: the user has to find it first.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Item 2 › Title | One short noun: the destination's name, the same one the Tab Bar gives it | ตลาด | ไปที่ตลาดการลงทุน | The user meets the same name at every width; HIG: "succinct, descriptive labels", "omit unnecessary words" |
| Item 2 › Title | A place, not an action | ตลาด | ซื้อกองทุน | An item leads to a section; a verb reads as a button (When not to use) |

- A Section Header names its group in one short noun: บัญชี, ช่วยเหลือ (HIG: "succinct, descriptive labels to title each group").
- A `Detail` is a count only ("3"), never a sentence.
- Carbon's sentence case is English only: Thai has no case.
