# Table: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Table, and what to write in it, is in its [usage page](../table.md).
> The tables are generated from the design's own values.

A Table compares the same figures across rows. A row opens nothing. Where a tap on a row should open a page, use [List items](list-item.md).

## Anatomy

```
Toolbar                  optional: search, icon actions, one button. The batch bar takes its place
Table                    named by its title
  Header row             one column label each, some of them sort buttons
  Body row               one for each item
    Before the cells     optional: expand button, then checkbox or radio
    Cells                the first one names the row
  Expanded row           optional, under the row that opened it
Pagination               web only, optional
```

![A table of three funds with a header row. The NAV column is sorted, and the Value column can be sorted](pictures/table-anatomy.png)

## Which cell

| Type | Holds | Aligned |
|---|---|---|
| Text | words, with an optional second line, leading icon or trailing tag | left |
| Number | a figure, with its unit | right |
| Tag | a status tag | left |
| Badge | words and a count | left |
| Avatar | a small avatar and words | left |
| Icon | an icon and words | left |
| Button | one Tertiary, XSmall [Button](button.md) | left |
| Input | one [Text field](text-field.md), Small | left |

A column label follows its column: left over words, right over figures.

## Color

![A header row and a body row when plain, hovered, zebra and selected, in Light and Dark, with their tokens](pictures/table-color.png)

**Rows**

| Row | Fill |
| --- | --- |
| **Header** | `--layer-02` |
| **Body** | none |
| **Body, pointer over it** | `--layer-hover-01` |
| **Body, every other row (zebra)** | `--layer-02` |
| **Body, selected** | `--layer-selected-01` |
| **Line under a row, 1** | `--border-subtle` |

**Text and icons**

| Part | Enabled | Disabled |
| --- | --- | --- |
| Cell text | `--text-primary` | `--text-disabled` |
| Second line | `--text-secondary` | `--text-disabled` |
| Icon in a cell | `--icon-secondary` | `--icon-disabled` |
| Column label | `--text-secondary` | no such state |
| Sort arrow | `--icon-secondary` | no such state |
| Text of an expanded row | `--text-secondary` | no such state |

- Body rows have no fill of their own, so the surface under the table shows through.
- Use a line under each row **or** zebra, never both.
- A selected row keeps its selected fill under the pointer.
- The last row keeps its line when Pagination or more rows follow. It drops it at the foot of a card or screen.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Cell text** | all | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Second line** | Medium, Large | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Column label** | all | Footnote | 13 / 0.8125 | 20 / 1.25 | 700 |
| **Text of an expanded row** | all | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Count in the batch bar** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Count in the batch bar** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Text and column labels wrap, and the row grows. A figure is never cut or broken.
- Give figures `font-variant-numeric: tabular-nums` (iOS: `.monospacedDigit()`), so that digits line up.

## Structure and size

![A cell at Medium, Small and Large and a figure cell, with their heights, padding and text styles](pictures/table-size.png)

**By Size.** Every row of one table takes one Size, the header row too.

| Size | Row and cell min height | Cell padding left, right | Padding top, bottom: text | Padding top, bottom: figure, button, field | Padding top, bottom: column label |
| --- | --- | --- | --- | --- | --- |
| **Medium** | 56 | 8 `--spacing-03` | 14 | 4 `--spacing-02` | 14 |
| **Small** | 48 `--sizing-hit-target` | 8 `--spacing-03` | 12 `--spacing-04` | 0 `--spacing-00` | 12 `--spacing-04` |
| **Large** | 72 | 8 `--spacing-03` | 14 | 12 `--spacing-04` | 14 |

![A row with an expand button and a checkbox: the margin at each end and the column for the controls](pictures/table-edges.png)

**Edges and gaps**

| Part | Value |
| --- | --- |
| Margin at each end of a row | 8 `--spacing-03` |
| Column before the cells (checkbox, radio, expand), at least | 48 `--sizing-hit-target` each way, one for each control |
| Between cells | 0 `--spacing-00` |
| Cell icon, its box | 20 wide |
| Between an icon or avatar and the text | 8 `--spacing-03` |
| Column label to its sort arrow | 4 `--spacing-02` |
| Sort arrow, its box | 20 wide |
| Expanded row padding left, right, bottom | 16 `--spacing-05` |
| Expanded row padding top | 0 `--spacing-00` |

- In px, with the token's name in code where it has one. Heights are minimums.
- A cell's padding and the row margin together put the first and last text 16 from the table's edge. Fills and lines run edge to edge.
- Medium is the default. Use Small for a long table of short figures, Large for rows with a second line or a control.
- The table fills its container. The columns share the width equally unless you fix one. Fix the width of a figure or date column for every row.
- Text sits in the middle of the row. Where cells of one row wrap to different heights, align them all to the top.

## States

![A text cell and a figure cell when enabled, focused and disabled, in Light and Dark](pictures/table-states.png)

| What | State | On the web |
|---|---|---|
| Body row | Hover | `:hover`, on every row, even though a row does nothing. No hover on touch |
| Body row | Selected | the checkbox or radio is checked |
| Column label that sorts | Keyboard focus | a 2 ring in `--focus`, **inside** the cell |
| Cell | Keyboard focus | the same ring, only if you build a grid. A plain cell takes no focus. **Open question 7** |
| Cell | Disabled | dimmed, and its button or field is `disabled`. Say why elsewhere on the screen |

A row and a cell have no tap, no Pressed look and no Skeleton. A row's fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion it is instant.

## Sorting

![A column label that can be sorted, sorted ascending, sorted descending, and on a figure column](pictures/table-sort.png)

| Column | Arrow | `aria-sort` on its `<th>` |
|---|---|---|
| Can't be sorted | none | leave it out |
| Can be sorted, not the sorted one | two-way (`arrow-up-arrow-down`) | leave it out |
| Sorted, smallest or A first | `arrow-up` | `ascending` |
| Sorted, largest or Z first | `arrow-down` | `descending` |

- One column sorts the rows at a time.
- The first tap on a column sorts words A to Z and figures from the largest down. A tap on the sorted column reverses it.
- Put a `<button>` inside the `<th>`, holding the label and the arrow, and let it fill the cell. It is at least 48 high.
- The arrow is always visible on a column that can be sorted: a touch screen has no hover to show it.
- The order changes at once, with no motion. Say the new order in a polite live region, as "เรียงตาม NAV จากมากไปน้อย". **Open question 1**
- With pages, sort the whole list, not only the page shown, and go back to page 1. **Open question 1**

## Selection

![A header checkbox showing some rows selected, one selected row and one row not selected](pictures/table-selection.png)

| Need | Use | Header row |
|---|---|---|
| Several rows | a [Checkbox](checkbox.md) on each row, icon only | a checkbox that selects all |
| One row | a [Radio](radio.md) on each row | empty, the same width |

**The select-all checkbox**

| Rows selected | It shows | A tap |
|---|---|---|
| none | unchecked | selects all |
| some | mixed (the minus) | selects all |
| all | checked | clears all |

- "All" means the rows of the page shown. Where there are more, say so in words and offer to select them. **Open question 2**
- A tap selects only through the checkbox or radio. A tap elsewhere in the row does nothing.
- Name each row's box by the row, for example "เลือก Fund A". Name the header box "เลือกทั้งหมด".
- Radios of one table share one `name`, so arrows move between them.

## Toolbar and batch bar

![The toolbar, the batch bar and the skeleton toolbar, in Light and Dark](pictures/table-toolbar.png)

The toolbar holds a Small [Search field](search-field.md), up to three Small Tertiary [Icon buttons](icon-button.md) and one Small Secondary [Button](button.md). Each is optional.

| Size | Min height | Padding left, right | Gap | Use over rows that are |
| --- | --- | --- | --- | --- |
| **Medium** | 56 `--sizing-control-large` | 16 `--spacing-05` | 8 `--spacing-03` | Medium or Large |
| **Small** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 8 `--spacing-03` | Small |

| Part | Toolbar | Batch bar |
| --- | --- | --- |
| Fill | `--layer-01` | `--background-inverse` |
| Line at the bottom | `--border-subtle` | none |
| Count | none | `--text-inverse` |
| Line before Cancel | none | `--border-inverse` |

Once a row is selected, **the batch bar takes the toolbar's place**: the count, the actions for those rows as Small Tertiary Inverse Buttons, a 1 × 24 line and Cancel.

- The swap is instant, and focus stays where it is.
- Say the count in a polite live region ("เลือก 2 รายการ"). Keep that region on the page before the bar appears, or nothing is read.
- While the bar shows, turn off the actions inside the rows.
- Cancel clears the selection and brings the toolbar back. Move focus to the select-all box, as Cancel is gone. **Open question 3**

## Expanded rows

- The button before the cells is a Small Tertiary Icon button: `chevron-down` when closed, `chevron-up` when open. It comes before the checkbox.
- The button has `aria-expanded` and `aria-controls`, and a name with the row's: "ดูรายละเอียด Fund A". Keep the name when it opens.
- The expanded content is its own row right after, with one cell across all columns. It holds a short paragraph, left aligned.
- The open row drops its line, so the two read as one. The expanded row has the line.
- It opens and closes at once, with no motion. Focus stays on the button.
- A form or a long task doesn't belong here. Give it a page or a sheet.

**Open question 4**: whether two rows can be open at once.

## Sideways scrolling

A phone fits three or four columns. With more, the table scrolls sideways and **the column that names the row stays put**. The header row stays in view when the rows scroll.

The design doesn't draw a pinned column. This draft's answers are **Open question 5**:

- Pin the naming column, and the column before it that holds the controls.
- A pinned cell needs a solid background. The row fills are see-through, so paint the surface's own colour first and the row's fill on top.
- Once scrolled, draw a 1 line in `--border-subtle` at the pinned column's right edge.
- Put the table in a box that scrolls, with `tabindex="0"`, `role="region"` and the table's title as its name, so that the arrow keys scroll it. Give it the focus ring.
- Set `scroll-padding` as wide as the pinned column, so that a focused control never hides under it.
- Never scroll the whole page sideways, and keep the toolbar and Pagination still.

## Figures

- Figures and their column label sit at the right. Words sit at the left.
- Use the same decimal places down a column: `1,250.00`, not `1250`.
- The unit goes with each figure, not in the label.
- A change carries its sign, so colour is never the only cue. Its colours are the [Value](value.md)'s.
- A missing figure shows `--`, and is read as "ไม่มีข้อมูล".

## Empty, loading and error

The design draws a skeleton for the toolbar and for Pagination only. It has no skeleton row, empty table or error. This draft's answers are **Open question 6**:

| Case | What shows | For a screen reader |
|---|---|---|
| First load | skeleton toolbar and Pagination; the table when its rows are in | `aria-busy="true"` on the area |
| Loading again (sort, page) | keep the old rows | `aria-busy="true"` on the table; say the result |
| No rows yet | the header row, then an [Empty state](empty-state.md) across all columns | it is read as text |
| Nothing found | the same, with a way to clear the search; the toolbar stays | say "ไม่พบรายการ" in a live region |
| Failed | the same place, with what happened and a button to try again | `role="alert"` |

Never show a row of zeros for data that didn't load.

## On a phone

| Topic | What changes |
|---|---|
| Columns | three or four; more scroll sideways with the first pinned |
| Two columns only | not a Table: use List items, a term and its value |
| Hover | none |
| Long lists | no Pagination in an app: load more rows as the user reaches the end |
| Margins | keep the row margins, so text lines up with the title above |
| Large text | labels and text wrap and rows grow; more columns go off screen and scroll |

## Accessibility

| Part | On the web |
|---|---|
| Table | `<table>` with `<thead>` and `<tbody>`. Never rows made of `<div>` |
| Name | `<caption>`, or `aria-labelledby` the title |
| Column label | `<th scope="col">`, with `aria-sort` as above |
| First cell of a row | `<th scope="row">`, styled as a cell |
| Cell | `<td>` |
| Empty control column in the header | a `<td>`, or a `<th>` with hidden words such as "ขยาย" |
| Sort arrow, cell icons, lines | hidden from a screen reader; an icon that says something needs words |
| Selected row | the checked box says it |

In an app, each row is one stop, read as "column label: value" for each cell. Say ascending or descending on the sorted column label.

**Keyboard**, on the web:

| Key | What happens |
|---|---|
| Tab, Shift + Tab | the next or previous control: sort buttons, expand, checkbox, buttons and fields, row by row |
| Enter, Space | sorts, opens or presses |
| Space | checks a box |
| Arrows | scroll the scrolling box when it has focus |

Cells with no control take no focus. A screen reader moves through them with its own table keys. **Open question 7**

## Example

One way to write it, not the only one.

```html
<div class="table-scroll" tabindex="0" role="region" aria-labelledby="funds-title">
  <table class="table">
    <caption id="funds-title">กองทุนตัวอย่าง</caption>
    <thead>
      <tr>
        <td><input type="checkbox" aria-label="เลือกทั้งหมด"></td>
        <th scope="col">กองทุน</th>
        <th scope="col" class="number" aria-sort="descending">
          <button type="button">NAV <span aria-hidden="true">↓</span></button>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><input type="checkbox" aria-label="เลือก กองทุน ก"></td>
        <th scope="row">กองทุน ก</th>
        <td class="number">12.3456 ฿</td>
      </tr>
    </tbody>
  </table>
</div>
<p class="visually-hidden" role="status"></p>
```

## Check your build

- [ ] It is a real `<table>`, and a screen reader says the column label with each cell.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Sorting works with Enter and Space, and only the sorted column has `aria-sort`.
- [ ] Select-all shows mixed when some rows are checked, and says "mixed".
- [ ] The batch bar's count is read when rows are selected.
- [ ] Figures line up at the right under a label at the right.
- [ ] At 320 wide, the table scrolls by touch and by keyboard, and the names stay put.
- [ ] A focused control is never under the pinned column or the header row.
- [ ] A long Thai name wraps, and no figure is cut.
- [ ] With text at 200%, nothing is cut.
- [ ] Empty, loading and failed each look and read differently.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-inverse` | `Background/background-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--border-inverse` | `Border/border-inverse` | White/100 `#ffffff` | Black/100 `#000000` | Black/100 `#000000` | Black/100 `#000000` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-02` | `Layer/layer-02` | Navy/5 `#f2f3f4` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--layer-selected-01` | `Layer/layer-selected-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **After a sort.** The design says the order changes at once. It doesn't say what is read, or what sorting does with pages.
2. **Select all with pages.** The design says the header box selects all, not whether that means this page or every page.
3. **Focus after Cancel.** The design doesn't say where it goes.
4. **Several rows open.** The design doesn't say. This draft allows it, as closing a row the user is reading moves the page.
5. **The pinned column.** The design says it stays put, and draws neither its edge nor how the keyboard scrolls. A box that scrolls sideways also becomes the box the header sticks to, so to keep both the header and the column in view, give the box its own height and let it scroll both ways.
6. **Empty, loading and error.** A skeleton for rows and cells, and the looks of an empty and a failed table, are not designed.
7. **Grid keys.** The design says arrow keys move between cells. That needs `role="grid"` and changes how a screen reader reads the table. This draft uses a plain table with Tab, and keeps a grid for a table that is mostly fields.
8. **The sort arrow on a figure column.** The arrow sits after the label, so a right label ends before its figures' edge. This draft keeps the design; putting the arrow before the label would line them up.
