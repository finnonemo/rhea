# Legend: specifications

> **Draft, for review.** Build it with any chart library or with plain HTML: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Legend, and what to write in it, is in its [usage page](../legend.md).
> The tables are generated from the design's own values.

## Choose a Layout and a Mark

| Need | Use |
|---|---|
| Names under a chart | Layout=Inline: a row that wraps |
| Beside a chart, or long names | Layout=Column: one item a line |
| Each series has an amount the user needs | Layout=List: list rows |
| Parts of a whole, or bars | Mark=Square, the default |
| Lines on one plot | Mark=Line |
| An upright bar as the mark | Mark=Pill. The design offers it without a rule for when. **Open question 1** |

A chart with one series has no legend: its title names it.

## Anatomy

```
Legend                 the items, in the chart's order
  Item                 Inline and Column
    Mark               Square, Pill or Line, in the series colour
    Name               what the series is
    Value              optional, such as the figure at a touched point
  Row                  List: a List item with the mark, the name and the figure
```

## From data to drawing

- One item for each series or part the chart shows, in the same order as the chart.
- For parts of a whole, the order is largest first and อื่นๆ (Other) last, unless the set has its own order. Parts after the eighth are one item, อื่นๆ. The rules are under "How the parts add up" in [Donut](donut.md) and [Allocation bar](allocation-bar.md).
- A series keeps its colour and its name on every chart of the same data.
- A series at zero may stay, at `0.00`. A series with no value reads `--`, never `0`.
- There are ten line colours. A chart with more than ten lines needs another design. **Open question 2**

## Color

![The mark and name of series 1 to 10 and Other, in Light and Dark, with the token each mark shows](pictures/legend-color.png)

| Series | Square and Pill fill | Square and Pill show | Line mark |
| --- | --- | --- | --- |
| **1** | `--categorical-full-01` | `--chart-line-01` | `--chart-line-01` |
| **2** | `--categorical-full-02` | `--chart-line-02` | `--chart-line-02` |
| **3** | `--categorical-full-03` | `--chart-line-03` | `--chart-line-03` |
| **4** | `--categorical-full-04` | `--chart-line-04` | `--chart-line-04` |
| **5** | `--categorical-full-05` | `--chart-line-05` | `--chart-line-05` |
| **6** | `--categorical-full-06` | `--chart-line-06` | `--chart-line-06` |
| **7** | `--categorical-full-07` | `--chart-line-07` | `--chart-line-07` |
| **8** | `--categorical-full-08` | `--chart-line-08` | `--chart-line-08` |
| **9** | `--categorical-full-09` | `--chart-line-09` | `--chart-line-09` |
| **10** | `--categorical-full-10` | `--chart-line-10` | `--chart-line-10` |
| **อื่นๆ (Other)** | `--chart-other` | `--chart-other` | `--chart-other` |

- A mark takes the same token as the part or line it names. Where a set has its own colours, such as asset classes, the mark takes the set's token, as the chart does.
- Series 9 and 10 are for lines. A chart of parts stops at 8 and Other.
- Colour is never the only sign: the name is always there. A mark alone is only for a place where text beside it already names the series.
- On the surface token `--layer-01` the series colours pass 3:1, except series 4 in Dark, at 2.99 to 1. The name carries the meaning.
- A List row uses a larger square, the list item's own, in the same colour.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Name** | Default, Dimmed | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Name** | Selected | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Value** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Row name** | List | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Row figure** | List | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The Inline, Column and List layouts, with the gaps between items and the height of the rows](pictures/legend-size.png)

![An item with each mark, with its height, the gaps and the text style](pictures/legend-item-size.png)

| Part | Size |
| --- | --- |
| **Mark box**, least width | 12 |
| **Pill**, width × height | 6 × 20, square corners |
| **Mark to name, name to value** | 8 `--spacing-03` |
| **Inline**, between items | 16 `--spacing-05` |
| **Inline**, between rows | 8 `--spacing-03` |
| **Column**, between items | 8 `--spacing-03` |
| **List**, between rows | 0 `--spacing-00` |

- In px, with the token's name in code where it has one.
- An item is 24 high for a one-line name. Its mark box is at least 12 wide, so names line up.
- The Square and Line marks are Font Awesome Sharp Solid glyphs, `square-small` and `minus`, at 13 on a 20 line. Draw the same shapes if you don't use the font.
- The legend takes the width of its container and starts at the leading edge, in line with the chart. It goes under the chart, or beside it in Column.
- A long name wraps, between any two characters if it must, at 280 at the widest. It is never cut and has no ellipsis. The value stays on one line.
- On a narrow screen nothing is dropped: names wrap, the legend grows, and a Column beside a chart moves under it. **Open question 3**
- A List row is a [List item](list-item.md), Size Small, with its value at the end. It is 48 high for a one-line name.

## States

![Each mark with a value when Default, Selected and Dimmed, in Light and Dark](pictures/legend-states.png)

| State | Name and value | Name weight | Mark opacity |
| --- | --- | --- | --- |
| **Default** | `--text-primary` | 400 | 100% |
| **Selected** | `--text-primary` | 700 | 100% |
| **Dimmed** | `--text-secondary` | 400 | 30% |

- Selected and Dimmed are only for a legend that can be tapped: one series is Selected and all the others are Dimmed.
- Dimmed text still passes contrast. The dimmed mark doesn't, on purpose: the name beside it says what it is.
- While the chart loads, hide the legend. It has no Skeleton of its own. When a chart failed to load, a List row's figure reads `--`.

## Behaviour

A legend is **static** unless the chart uses it to pick out a series.

| Input | Tappable legend |
|---|---|
| Tap or click an item | that series is Selected, the others Dimmed, in the legend and in the chart |
| Tap the Selected item again | all go back to Default. **Open question 4** |
| Pointer over an item | no change. **Open question 4** |
| Escape | back to Default. **Open question 4** |
| A finger that moves | scrolls the page; nothing is picked |

- Each item's touch target is 48 tall, centred on the item. Set 24 between rows, so that targets don't overlap.
- The change takes 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`; on iOS, `.snappy`. Keep it with reduced motion: it is colour and weight only. Give the selection haptic.
- A Value may show the figure at the point the user touches on the chart. It is extra: nothing the user must know waits for a touch.
- A row that opens a detail is a [List item](list-item.md) with a chevron, not a legend item.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Legend | a list, or a `group` when tappable, with a name | a container with a name | a container with a name |
| Static item | a list item | text | text |
| Tappable item | `<button aria-pressed>` | a button, with the selected trait | a button, with the selected state |
| Mark | `aria-hidden="true"` | hidden | not important for accessibility |
| Keyboard | Tab reaches each tappable item in series order; Enter or Space picks it | | |

- **What is read:** the name, then the value. A tappable item also says whether it is selected.
- The group's name is "Legend" in the screen's language, or a better one such as what the chart shows.
- On the web, a tappable item shows a focus ring round it for the keyboard, 2 in `--focus`. **Open question 5**
- Don't announce a Value that changes while a finger moves over the chart. Give the figures in the chart's text table.
- With large text, names wrap and the legend grows.

## Figures

- Shares show two decimals, with no space before the sign: `40.00%`.
- Amounts take a comma for thousands, two decimals and a space before the unit: `250,000.00 ฿`.
- Use one unit in one legend.

## Example

One way to write a tappable Inline legend, not the only one.

```html
<div class="legend" role="group" aria-label="คำอธิบายสัญลักษณ์">
  <button type="button" aria-pressed="true">
    <span class="mark" aria-hidden="true" style="background: var(--categorical-full-01)"></span> หุ้น
  </button>
  <button type="button" aria-pressed="false">
    <span class="mark" aria-hidden="true" style="background: var(--categorical-full-02)"></span> ตราสารหนี้
  </button>
</div>
```

A static legend is a `<ul>` with the same content in `<li>` elements.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The items follow the chart's order and colours.
- [ ] A long Thai name with no spaces wraps and stays inside the screen.
- [ ] A screen reader reads each name and value, and not the mark.
- [ ] A tappable item says whether it is selected, can be reached with Tab, and has a 48 target that doesn't overlap the next row.
- [ ] Selected shows by weight, not by colour alone.
- [ ] With text at 200%, nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-line-01` | `Chart/chart-line-01` | Violet/105 `#643ebe` | Violet/50 `#b5a3e1` | Violet/65 `#9f87d8` | Violet/65 `#9f87d8` |
| `--chart-line-02` | `Chart/chart-line-02` | Blue/135 `#009eda` | Blue/65 `#8de0ff` | Blue/95 `#59d1ff` | Blue/95 `#59d1ff` |
| `--chart-line-03` | `Chart/chart-line-03` | Teal/155 `#1d5a4b` | Teal/100 `#46c3a4` | Teal/130 `#2d8c75` | Teal/120 `#34a085` |
| `--chart-line-04` | `Chart/chart-line-04` | Magenta/145 `#9d0651` | Magenta/105 `#f6248d` | Magenta/100 `#f73294` | Magenta/130 `#c80867` |
| `--chart-line-05` | `Chart/chart-line-05` | Red/85 `#f85151` | Red/55 `#fb8e8e` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--chart-line-06` | `Chart/chart-line-06` | Red/170 `#560303` | Red/95 `#f73c3c` | Red/120 `#e50909` | Red/85 `#f85151` |
| `--chart-line-07` | `Chart/chart-line-07` | Green/145 `#007f3b` | Green/70 `#4dee97` | Green/40 `#99f5c4` | Green/40 `#99f5c4` |
| `--chart-line-08` | `Chart/chart-line-08` | Indigo/130 `#1110a2` | Indigo/55 `#807ff2` | Indigo/70 `#5d5dee` | Indigo/70 `#5d5dee` |
| `--chart-line-09` | `Chart/chart-line-09` | Magenta/90 `#f8479f` | Magenta/30 `#fdc2df` | Magenta/55 `#fb8ec4` | Magenta/55 `#fb8ec4` |
| `--chart-line-10` | `Chart/chart-line-10` | Yellow/150 `#919605` | Yellow/120 `#e7f007` | Yellow/135 `#bcc306` | Yellow/135 `#bcc306` |
| `--chart-other` | `Chart/chart-other` | Navy/50 `#808b95` | Grey/40 `#99999e` | Grey/40 `#99999e` | Grey/40 `#99999e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **When to use Pill.** The design offers it and gives no rule. This draft leaves it to the screen.
2. **More than ten lines.** The design has ten line colours and no rule past them.
3. **Narrow screens.** The design puts a Column beside a chart, without a width where it moves. This draft moves it under when a name would wrap beside the chart.
4. **Clearing a selection, and the pointer.** The design gives the Selected and Dimmed looks, not how to go back or what a pointer does. This draft clears on a second tap or Escape, and changes nothing on hover.
5. **The focus ring.** The design says it goes round a tappable item, without its size. This draft uses a 2 ring.
