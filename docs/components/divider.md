# Divider

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Divider is a 1-tall line across the content that sets two groups apart (Base: "a visual element used to separate sections of content"). It is decorative: it carries no meaning, and the groups it separates have their own headings or spacing. One weight, one colour (`border-subtle`) and one look on every platform (Base, List item: one look across iOS, Android and web).

Four things set content apart on a screen, and the Divider is the last of them:

| What sets it apart | Use it for | Source |
| --- | --- | --- |
| Space | blocks of one screen: a figure and its action, a card and the next | Carbon, Spacing; HIG, Layout |
| A [Section heading](section-heading.md) | a group that has a name; it starts the group below it | HIG, Lists and tables (the grouped style); Base, Section heading |
| A [List item](list-item.md)'s own `Bottom border` | the rows of one list, off on the last row | Base, List item; [List item](list-item.md) |
| A Divider | two groups of different content on one surface, where space alone doesn't tell them apart | Base, Divider |

## When to use

- **Between two groups of different content** on one surface, edge to edge (`Inset=None`): the account rows, then the settings rows (Base: module dividers group larger clusters of related sections). A Section heading may start the group below the line (Base's narrow Section heading example; [Section heading](section-heading.md)).
- **Between items of one group that aren't List items**, such as the fact blocks of a fund page, `Inset=Start` (Placement).
- **Each row of a list draws its own line**: a List item's `Bottom border`, off on the last row. A Divider is never placed between the rows of one list (Base, List item: cell dividers between cells).

- **Do**: A Divider between two groups. Each row draws its own line, none on the last.
- **Don't**: A Divider between the rows of one list: each row already draws its own line.

## When not to use

- **Where space already sets the blocks apart**: a figure and its action, a heading and its content. Add space before adding a line (Carbon, Spacing: space can make content sections "without having to use lines"; HIG, Layout: negative space, container shapes or separator lines).

- **Do**: Space sets the figure and its action apart.
- **Don't**: A line round every block: the space already sets them apart.

- **Do**: Tiles stand apart by their own background.
- **Don't**: A Divider between Tiles: their background already sets them apart.

- **To name a group**: a [Section heading](section-heading.md). A line says only that something changes; the heading says what.
- **To show meaning**: a Divider carries none. Not for a menu's groups, which [Menu](menu.md)'s own separator draws, nor as a handle that resizes a panel (Base, Specs: those are semantic dividers).

## Anatomy

One part: the **Line**, 1 tall, `border-subtle`, inside a Container that carries the inset. No text, no icon, no state.

## Placement

- **Only between content**: never after the last row or section of a page, and never under the last row of a group (Base, Drop last dividers).

- **Do**: Lines only between content: none under the last row.
- **Don't**: A line under the last row of the page.

- **`Inset=Start` within a group, `Inset=None` between groups**: Start begins where the text does (16, the side pad) and runs to the screen's edge, as Base's cell divider; None runs edge to edge, as Base's module divider (Base, Behavior).

- **Do**: Within one group, the line starts where the text does.
- **Don't**: Edge to edge within one group: it reads as a new group.

- **Horizontal only**: no vertical Divider yet. Set side-by-side content apart by space.

- **Do**: Figures side by side, set apart by space.
- **Don't**: A Divider turned on its side: Core has no vertical Divider yet.

- **No space of its own**: the layout that places it sets the gap above and below (call: Space above and below).

## Content

None: a Divider has no text a user reads.

No Focus ring: not interactive. No `iOS` pair: one look.
