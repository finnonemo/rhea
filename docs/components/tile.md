# Tile

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A tile is a surface the user taps to choose or to go somewhere: a title and a description, an artwork or a label before them, a control or a chevron after (Base: "a button-like component that can contain additional controls for selection patterns"; Carbon: tiles are laid out in groups, in a colour apart from the page). Tile is two sets, because the behaviour sets the look (Base: "The behavior of a tile will dictate its appearance"):

- **Selection tile**: white with a hairline, a choice. It takes a Radio, a Checkbox or a Toggle, and draws a 3 navy stroke when `Selected=On`.
- **Action tile**: grey, no stroke. It opens a place or starts an action, with a Chevron, a Label, a Badge, a Thumbnail or a Display tag after its title.

A grid of entry points with centred labels is the [Narrow action tile](narrow-action-tile.md)'s, Uber's narrow Action tile.

## When to use

- **A choice among a few rich options**: a plan, a payment schedule, the asset classes a user cares about, each with a title and a detail. Selection tile (Base, Make selections; Carbon: options for single or multiple selection).
- **An action**: start a chat, open an account, share a statement. Action tile (Base, Trigger actions).
- **A place to go**: an entry point to a new destination, or a drill-down into more options. Action tile with a `Chevron` (Base, Navigate; Carbon: guide users to take actions or navigate).
- **Related facts or actions in one group**: a row of articles, a plan's actions. Action tile (Carbon: related groupings of information or actions).

## When not to use

- **Options of one line** (bank accounts, settings): [List item control](list-item.md) rows with a Radio, Checkbox or Toggle. A tile for each one-line option takes twice the room and reads as a heavier choice than it is.

- **Do**: One-line options, such as bank accounts: List item rows with a Radio.
- **Don't**: A tile for each one-line option: three tiles take the room of six rows.

- **A grid of entry points**, icons with centred labels: [Narrow action tile](narrow-action-tile.md).
- **A list of rows**: [List items](list-item.md) on the page, never rows inside a tile (Placement).
- **A message about the screen or the account**: a [Contextual banner](contextual-banner.md), an [In-line banner](banner.md) or a [Message card](message-card.md).
- **Something that floats over the page**, secondary information or an action revealed on a tap: a [Sheet](sheet.md) or a [Popover](popover.md). A tile sits on the page's own plane: no shadow, no elevation (Carbon, When not to use).
- **One on-off choice on its own**: a [List item control](list-item.md) with a Toggle, or a [Checkbox](checkbox.md). Selection tiles come in 2 or more (Base: "Tiles require the company of other tiles"). A lone Action tile is fine at the content's width: Base sends a single tile to its Card, which Action tile covers ([Narrow action tile](narrow-action-tile.md)).

## Anatomy

1. **Container**: holds the tile's content, on a surface of its own layer, `Background`, radius 12: Selection's white `layer-01` with a 2 `border-subtle` hairline, Action's grey `layer-02` with none. In a row of uneven tiles the surface fills the row's height.
2. **Leading content** (optional): an artwork (24, 36, or a 48 image) or a Label.
3. **Trailing content** (optional): a control (Radio, Checkbox, Toggle) on Selection; a Chevron, a Label, a Badge or a Thumbnail on Action; a Display tag on both.
4. **Title and Description**: the Label block. On `Layout=Stacked` they sit under the leading and trailing content; on `Inline`, between them.
5. **Slot** (optional, off): custom content under the Label block.

Base's anatomy is the same: a container, top content with leading and trailing elements side by side, and bottom content with a label and up to two paragraphs. Carbon names a Border on interactive tiles, as Selection's hairline.

## Two kinds

A group of tiles is one kind: Selection tiles for a choice, Action tiles for places and actions. An Action tile in a choice group reads as one more option, and a Selection tile among actions reads as a setting (Carbon: "Do match the tile variants in groups. Do not mix different variants of tiles in groups"; Base: selection tiles and action tiles are styled differently).

- **Do**: A choice is all Selection tiles: one look, one kind of tap.
- **Don't**: An Action tile inside the choice: it reads as one more option.

## Selection tiles

- **Single choice**: `Trailing content=Radio`. A tap selects the tile and clears the others, so one tile is on (Base, Single selection).
- **Several choices**: `Trailing content=Checkbox`, or `Toggle` for a setting that applies at once. Each tile is on or off on its own; a tap on one never changes another (Base, Multi-selection).
- **Show the control**: a tile with its Radio, Checkbox or Toggle tells the user what a tap does. Leave the control off (`Trailing content=None`, `Label`, `Badge` or `Display tag`) only where the heading says whether the choice is one or several, and how many: "เลือกได้สูงสุด 2 อย่าง" in the [Section heading](section-heading.md)'s description (Base, To use a control or not?).
- A Toggle row looks like the other Selection tiles: white with the hairline, and the selected stroke when on.

- **Do**: One choice: tapping a tile turns the others off, so one tile is on.
- **Don't**: Two tiles on in a single choice: the user can’t tell which one counts.

- **Do**: No control on the tiles, so the heading says how many can be chosen.
- **Caution**: No control and no count: the user can’t tell whether a third tap adds or swaps.

## Action tiles

- **One target**: a tap anywhere on the tile does one thing, so it holds no Button, Link or control of its own (Carbon, Clickable: "clickable tiles cannot contain separate internal CTAs"). `Trailing content=Chevron` where it opens a place.
- **A tile with a Button** is Carbon's base tile: the Button in its `Slot` is its one target, across the tile's width at the bottom (Carbon, Base: "span buttons in width at the bottom"), and the tile itself is not tappable and has no Chevron.

- **Do**: The whole tile is one target: a tap anywhere opens one place.
- **Don't**: A Button inside a tile that also opens: two targets in one, and a near miss does the other.

## Placement

- **A grid** 2 or 3 across on a phone, 8 between tiles; 16 for one column or a wide grid (Base, Mobile grids and Web grids). Never more than 3 across on a phone, so labels fit without truncating or breaking inside a word (Base).

- **Do**: Two or three across on a phone, 8 between: each label fits.
- **Caution**: Four across on a phone: labels break inside a word, and the last tile runs off the screen.

- **A row takes the height of its tallest tile.** Set each tile in a row to fill the row's height, and the row to hug. One tile may have a longer title; keep the `Description` on all or none.
- **A horizontal group** peeks the next tile 24 or more from the screen's edge, or it reads as the edge and the rest go unseen; on a small screen give the tiles a minimum width, 152 in Base's example, so labels don't truncate early (Base, Minimum peek size).

- **Do**: The next tile shows 24 or more from the screen’s edge: there’s more to scroll.
- **Don't**: The next tile shows less than 24: it reads as the screen’s edge, and the rest go unseen.

- **Never a container of rows**: stack [List items](list-item.md) on the page, under a [Section heading](section-heading.md).

- **Do**: Rows sit on the page: List items under a Section heading.
- **Don't**: Rows inside a tile: a tile is one target, not a box for a list.

## Leading and trailing content

- **Artwork**: `Artwork medium` (a 24 glyph), `Artwork large` (36), `Artwork custom` (a 48 image, radius 8) (Base, Artwork). `Label` puts a short headline before the title.
- **The same leading content across a group**, so the titles line up (Carbon, Layout: in a standard layout tiles match; as [Narrow action tile](narrow-action-tile.md)'s rule).

- **Do**: Every tile in the group takes the same leading content, so the titles line up.
- **Don't**: An icon, none and a label in one group: the titles start in three places.

- **Trailing**: a `Label` for an amount or a status (two lines, the trailing description under it); a `Badge` dot for something new inside; a `Thumbnail` for a document the tile opens; a `Title tag` (Selection tile, `Stacked`) for one short word right after the title, where the top right holds the control; set the title to hug when it fits one line beside it; a `Display tag` for one short word, green, at the top right, inline, on the title's line when there is no leading content (Base: badges and tags take up space in the layout when labels wrap).
- Labels wrap; they don't truncate (Base, Wrapping and truncation).

## Layout

- **`Stacked`**, the default: the leading and trailing content on a row above the Label block, as Base's and Carbon's tiles. For a grid, and for a choice with a description.

## States

- **Enabled** at rest; **Active** while pressed, the fill swapped for `layer-active-01` or `-02`.
- **Focus**: the ring outside the tile, a 2 gap and a 2 `Focus/focus` stroke, radius 16.
- **Skeleton** while the content loads: placeholder bars in the tile's own fill (Base, Loading).
- **Disabled**, Selection tile only: where the user should know the option exists but can't take it now, with the reason beside it ([Hierarchy](../hierarchy.md) rule 6). A `ban` icon stands where nothing is picked; a picked Radio or Checkbox keeps its grey mark, so the current choice still shows. Any other option the user can't take is left out of the group, and an Action tile has no Disabled.

## Content

- **Title**: names the option or the place in a few words, the same pattern across the group (plans as "แผน…", articles as their headline).
- **Description**: the one detail that tells the options apart: a date, a risk level, a duration. Not an instruction to tap.
- **Trailing label**: an amount or a value with its unit, written as Numbers and dates says.
- **The group's heading** says what the choice is and, without controls, how many can be chosen (Selection tiles).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Names the option in a few words | ลงทุนรายเดือน | แผนการลงทุนแบบรายเดือนที่ตัดเงินจากบัญชีของคุณโดยอัตโนมัติ | Tiles sit side by side: a long title wraps to three lines and the group goes uneven (Base: labels wrap) |
| Description | The one detail that tells the options apart | ตัดเงินทุกวันที่ 25 | แตะเพื่อเลือกแผนนี้ | The whole tile is the tap; an instruction repeats it, and a screen reader reads it as the hint |
| Trailing label | An amount with its unit, in the house format | 1,000 บาท | ประมาณหนึ่งพันบาท | A figure in digits, with its unit, compares at a glance (Numbers and dates) |
