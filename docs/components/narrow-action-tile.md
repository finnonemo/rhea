# Narrow action tile

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Narrow action tile is one destination in a grid: an entry point, a service, a theme of funds, an article.

## When to use

- **Entry points and services**, 3 across: ซื้อกองทุน, ออมหุ้น, ขายคืน (Base: Narrow action tiles, its Home screen).
- **Content led by its image**, 2 across or in a horizontal group: articles and campaigns, จัดพอร์ตแรก over อ่าน 5 นาที (Base: its full-bleed tiles; HIG, Collections: "ideal for showing image-based content").

## When not to use

**Narrow action tile, Action tile, Selection tile or List item.** Pick by what the user does with the group and how much each one has to say:

| The group | Use | Why |
| --- | --- | --- |
| Actions that need a line of explanation, a Chevron or an amount | [Action tile](tile.md), one column | Its labels start at the left and have the row's width |
| A choice, one or several | [Selection tile](tile.md) | It shows which is on; this tile has no selected look |
| Names and figures to read or compare, or a long list | [List item](list-item.md) | One column, figures in line |

- **Do**: A name of a word or two says it all: Narrow action tiles in a grid.
- **Do**: Each action needs a line to explain it: Action tiles in a column.

- **A choice among several, or a switch**: [Selection tiles](tile.md) (Base: selection and action tiles are styled differently). Don't mix the kinds in one group either ([Tile](tile.md); Carbon: "Do not mix different variants of tiles in groups").

- **Do**: A choice is Selection tiles: the Radio and the stroke show which one is on.
- **Don't**: The same choice as Narrow action tiles: nothing shows which one is on.

- **Text to read down or compare**: [List items](list-item.md) (HIG, Collections: "Consider using a table instead of a collection for text").

- **Do**: Names and figures to compare: List items, one under another.
- **Don't**: The same rows as tiles: the figures sit in two columns and are hard to compare.

- **A single tile on its own**: one [Action tile](tile.md) at the content's width (Base: "Tiles require the company of other tiles"; it sends a lone tile to its Card, which Core's wide tile covers).

- **Do**: One action on its own: an Action tile at the content’s width.
- **Don't**: A Narrow action tile alone: it looks like the rest of the grid is missing.

## Leading content

- **Do**: A service or an action: a glyph.

- **Every tile in a grid takes the same `Leading content`**, so the names line up (Carbon: in a standard layout tiles are "the same in height and width").

- **Do**: Every tile takes the same leading content, so the names line up.
- **Don't**: An image, a glyph, a cover and none in one grid: the names start at four heights.

## One target

- **A tap anywhere on the tile opens one place**, so it holds no Button, Link or control, in its `Slot` either. The `Slot` takes something to read, such as a Value (Carbon, Clickable: such tiles "cannot contain separate internal CTAs"; as [Action tiles](tile.md)).

- **Do**: The whole tile is one target: a tap anywhere opens the theme.
- **Don't**: A Button inside the tile: two targets in one, and a near miss does the other.

## Placement

- **A grid 2 or 3 across on a phone**, 8 between tiles and 16 around the group; never more than 3 across, so names fit without truncating (Base: Breakpoints, Specs). On the web, 16 between (Base).

- **Do**: Two or three across on a phone, 8 between: each name fits on its line.
- **Caution**: Four across on a phone: names break inside a word and the row goes uneven.

- **A horizontal group** peeks the next tile at least 24 from the screen's edge, with a minimum tile width of 152 on small screens (Base: Horizontal scroll).

- **Do**: The next tile shows 24 or more from the screen’s edge: there’s more to scroll.
- **Don't**: The next tile shows less than 24: it reads as the screen’s edge, and the rest go unseen.

- **Labels wrap** (Base: Wrapping and truncation); a row of tiles takes the height of its tallest. Set each tile in a row to fill the row's height, and the row to hug. One tile may have a `Highlight` or a longer name; keep the `Description` on all or none.
- HIG has no tile, so Uber's placement stands, as Tile's. Its nearest page, Collections, also asks for "the standard row or grid layout".

## Marking what is new

- **A Badge dot** on a glyph tile, **a Display tag** of one short word over a cover or an image: both sit at the top right, over the content, and move nothing (Base: absolutely positioned "when the top content contains an image or is center-aligned"). No Display tag with `Leading content=None`.
- **Only the tiles that are new or on offer carry one.**
- Pick a cover that leaves its top right corner clear.

- **Do**: One tag, on the tile that is new: the eye goes to it.
- **Don't**: A tag on every tile: nothing stands out.

## States

- **Enabled** at rest; **Active** while pressed, the fill swapped for `layer-active-02`.
- **Focus**: the ring outside the tile, a 2 `Focus/focus` stroke, radius 16.
- **Skeleton** while the grid loads: the same number of tiles, each with its `Leading content`, so nothing jumps when they fill (Base's Loading tile).

- **Do**: While the grid loads, its tiles keep their places, so nothing jumps.
- **Do**: On the keyboard, a ring outside the tile shows where the focus is.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | A word or two that name the place or the action, the same pattern across the grid | ซื้อกองทุน | ไปที่หน้ารวมกองทุนทั้งหมดเพื่อเลือกซื้อ | A tile 3 across leaves 76 for the name; a long one wraps to several lines and the row goes uneven |
| Description | One short fact about what is inside: a count, a duration, a risk level | 12 กองทุน | แตะเพื่อดูกองทุน | The whole tile is the tap: an instruction says nothing new |
| Highlight | The offer itself, with its figure | ค่าธรรมเนียม 0% | โปรโมชันพิเศษสำหรับคุณ | The figure is what the user weighs; "special" tells them nothing |
