# Table

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Table lays data out in rows and columns under a header row, so the user can compare the same figures across rows (Carbon; Base). It is built from `Table`, a Slot of `Table row`s, each a Slot of `Table cell`s, or `Table header cell`s in the header row; `Table expanded row` sits under an expanded row. A [Table toolbar](pagination.md) sits over it, and on the web [Pagination](pagination.md) under it.

## When to use

- Several items compared on the same figures, a column per figure under a header: funds by return and fee, a NAV history, a list of transactions (Carbon: to organise and display data; Base: to compare and analyse).
- Where the user looks for one item or one figure among many to finish a task, or sorts the rows to find it (Carbon).

- **Do**: funds compared on the same figures: a Table, one column per figure.
- **Don't**: one fund's details in two columns: use List items, a term and its value.

## When not to use

- **Do**: holdings the user taps to open: List items, each with its figures.
- **Don't**: the same holdings in a Table: a Table row opens nothing.

- **The shape of the numbers**: a trend over time or the parts of a whole is a chart, a Line chart, Bar chart or [Range area chart](range-area-chart.md); put a Table under it only where the user needs the exact figures (HIG Charts: a chart shows a few key points and the trend).
- **A spreadsheet, or data the user edits cell by cell**: not a Table (Carbon: not a replacement for a spreadsheet application). A field in a cell (`Type=Input`) is for one value in a row, not a grid of them.
- **A display more complex than rows and columns**, or a Table inside a Table or inside a small container such as a Tile or a Sheet's corner: give it a page of its own (Carbon, Placement).

## Anatomy

A Table is a header row and body rows of cells (Carbon; Base, Data table).

1. **Header row**: `Table row` `Type=Header`, `layer-02`, with a `Table header cell` per column.
2. **Column header**: its label, and the sort arrow on a sorted or sortable column (Sorting).
3. **Body row**: `Table row` `Type=Body`, one per item.
4. **Figure**: a `Table cell` `Type=Number`, right-aligned (Columns and alignment).
5. **Second line**: a few words under a cell's Label.
6. **Divider**: under each row, or Zebra instead (Divider or Zebra).

## Placement

- **At the content's width, its margins matching the content around it**: `Margins` on, so the first and last column's text sits 16 in, on the line of the title above (Base: Flushed margins). `Margins` off only where the content around it sits 8 in. Give a Table the most width the screen has; never a small container, never a Table inside a Table (Carbon).
- **The Table toolbar above it, at the left** (Base, Data table: search at the top left; [Pagination › Table toolbar](pagination.md)).
- **The header row stays in view while the rows scroll** (Base, Data table).

- **Do**: Margins on: the Table's text lines up with the title above it.
- **Don't**: Margins off on a screen: the Table's text sits off the title's line.

## Columns and alignment

- **Three or four columns on a phone**; more scroll sideways, the first column staying put where it names the row (Carbon: a table has three or more columns; Base, Data table: a header column stays fixed on a sideways scroll). Two columns are a term and its value: [List item](list-item.md)s (When not to use).

- **Do**: three columns on a phone: each figure reads on one line.
- **Don't**: six columns on a phone: the figures run into each other.

- **Do**: figures and their header to the right: the digits line up.
- **Don't**: figures to the left: the digits of different lengths don't line up.

- **`Vertical alignment=Top`** where the cells of one row wrap to different heights; `Center` otherwise (Base: Vertical alignment).

## Sizes

Three Sizes, the row's min height. Every row of one Table, the header row included, takes one Size (Carbon: header and row heights match; Base: one Size per Table).

| `Size` | Row | Use for |
| --- | --- | --- |
| Medium | 56 | the default |
| Small | 48 | a long Table of short figures, where more rows should fit (Carbon's small; Base: Cell density) |
| Large | 72 | rows with a Second line, or cells that hold a control (Carbon: extra large for two lines of content) |

The Table toolbar and Pagination take the rows' Size; under Large rows they are Medium ([Pagination](pagination.md)).

- **Do**: the header row and the rows at one Size.
- **Don't**: a Small header row over Large rows.

## Divider or Zebra

- **Do**: a long list of figures: Zebra on every other row, no Divider.
- **Don't**: Zebra and a Divider together: two cues for one thing.

- The last row keeps its Divider when Pagination or more rows follow; it drops it at the foot of a card or screen.

## Sorting

- **A sortable column says so**: `Sortable` on its `Table header cell` shows the two-way arrow, since a touch screen has no hover to reveal it (Carbon shows it on hover; Carbon, Accessibility: say which tables sort).
- **One column sorts the rows at a time**: its arrow points the way it sorts (`Sorted=Ascending` or `Descending`), and the other columns go back to the two-way arrow. A tap on a sorted header reverses it (Carbon; Base, Data table; HIG, macOS). Text columns sort A to Z, figures from the largest down first.

- **Do**: one column sorted, its arrow shows the order; the others show they can sort.
- **Don't**: two columns with an arrow each: the user can't tell which sets the order.

## Selection

- **Several rows: `Selection=Checkbox`**, with the header row's Checkbox to select all, Indeterminate when some are selected. **One row: `Selection=Radio`**, its action in the Table toolbar (Carbon, Selectable).
- A selected row turns `Selected` on, and its own Checkbox or Radio is set on that instance.
- **Once rows are selected, the batch bar takes the Table toolbar's place**: the count, the actions for the selected rows, and Cancel; the actions inside the rows are off while it shows (Carbon, Batch actions; Base, Data table; [Pagination › Table toolbar](pagination.md)).

- **Do**: several rows picked with Checkboxes; the batch bar shows what to do with them.
- **Don't**: Radios to pick several rows: a Radio picks only one.

## Expansion

- **A little more about one row**: `Expansion=Collapsed` on the rows, `Expanded` on the open one with its Divider off, and a `Table expanded row` placed after it with a short paragraph (Carbon, Expandable).
- **Content that feels cramped there, or a task, gets its own page or a Sheet**, reached from the row (Carbon).

- **Do**: an expanded row: a short note about the fund, under its row.
- **Don't**: a form inside an expanded row: give the task its own page.

## States

- **Disabled** on a cell whose value can't be used now; the reason is said elsewhere on the screen.
- **Loading**: Carbon shows a skeleton, never a spinner.

## Wrapping

- **Labels wrap, figures stay whole**: a long fund name or a Thai label wraps to a second line and the row grows; a figure is never cut.
- **Header labels wrap too, never cut**: a column label is a control label, and Thai runs long.

- **Do**: a long fund name wraps to a second line; the figure stays whole.
- **Don't**: names cut to one line: the user can't tell the funds apart.

## Content

What a cell's Label, its Second line and a figure say. Base's Table page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Second line | A few words of context, not a sentence | หุ้นสหรัฐ | กองทุนนี้ลงทุนในหุ้นสหรัฐอเมริกาผ่านกองทุนหลักเป็นหลัก | A sentence wraps the row to three lines; detail goes in an expanded row or on the fund's page (Carbon, Expandable) |
| Value › Value text | A figure with its decimals, the same places down the column; the unit is the Value's | 1,250.00 | 1250 | The digits line up and read the same down a column |

- **Column headers**: one or two words, a noun, with no colon or full stop (Carbon: one or two words; HIG: nouns or short noun phrases, no ending punctuation). The unit goes with each figure, not in the header.
- **Title**: what the rows have in common, above the Table, from the screen (Carbon: the title and an optional description). It also names the Table for a screen reader.
- Carbon's and HIG's case rules are English only: Thai has no case.
