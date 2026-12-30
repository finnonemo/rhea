# Allocation bar: specifications

> **Draft, for review.** Build it with any chart library or with plain HTML or SVG: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use an Allocation bar, and what to write near it, is in its [usage page](../allocation-bar.md).
> The tables are generated from the design's own values.

## Choose a chart

| What the user needs to see | Use |
|---|---|
| The parts of one whole, now, with a row as wide as the column | Allocation bar |
| The parts of one whole with no such row: two splits side by side (now and after), or a small mark inside a labelled control | Donut |
| Values across categories or periods | Bar chart |
| A split that repeats, such as month by month | Bar chart, Stacked |
| Several figures compared for each item, or one exact figure looked up among many | Table |
| One value over time | Line chart |
| One amount toward one goal, or one task | Progress bar |

- One split with a row to itself takes the Allocation bar, not a Donut: lengths are easier to compare than angles.
- Don't draw a ring or an Allocation bar for each month. The totals are lost: use the stacked Bar chart.
- One item's details, a name and its value down the screen, are a list, not a Table.
- Put a Table under a chart only where the user needs the exact figures.

## Choose a Legend and a Size

| Need | Use |
|---|---|
| The user needs each figure | Legend=List, the default: one row a part |
| The bar sits on a Tile, or a part uses the unit-trust colour | Legend=List: the name and figure carry the meaning |
| The names are enough, as in an overview | Legend=Inline: names in a row that wraps |
| Your screen already labels each part | Legend=None, often with Size=Small |

Size is Medium unless the place calls for a thinner bar (Small).

## Anatomy

```
Title and total        your screen's own text, above; not part of the component
Bar                    the whole, always the same width as its container
  Track                shows where no part is
  Parts                one each, as wide as its share, from the leading edge
Legend                 List rows, an Inline row, or none
```

## From data to drawing

- Each part is a rectangle. Its width is its share of the whole.
- The baseline is the leading edge. Parts follow each other in the order below. In a right-to-left language they start at the right. **Open question 1**
- There is no scale, no axis, no tick and no gridline: the whole bar is 100%.
- **Width of a part:** (bar width − gaps) × share, where gaps are 2 between each two parts. It is never under 4.
- Where a small part is held at 4, the others share what is left, in proportion to their shares. **Open question 2**
- Draw with the unrounded values. Round only the figures you write.
- A single part fills the bar.

## How the parts add up

| Case | What to do |
|---|---|
| The parts in order | Largest first, อื่นๆ (Other) last. A set with its own order, such as asset classes, keeps that order |
| Two to eight parts | One colour each, 1 to 8 in order |
| Nine parts or more | The eight first in order keep their colours; the rest become one part, อื่นๆ, in the Other colour, drawn last. Its value is the sum of theirs, unrounded |
| The data already has a part named Other | It joins อื่นๆ. There is never a second one |
| Rounded shares total 99.99% or 100.01% | Show two decimals. Round each share down, then add 0.01 to those that lost the most, until the figures total 100.00%. **Open question 3** |
| You receive only rounded percentages, totalling 99.90% to 100.10% | Draw each as its share of their total, so that rounding leaves no hole. **Open question 3** |
| The parts really cover less than the whole | The end of the bar stays as the track. Don't stretch the parts |
| A very small part | It is 4 wide at least, and the legend gives its figure. A share above zero that rounds to 0.00% reads `<0.01%`. **Open question 2** |
| A part that is zero | No part in the bar. Its legend row may stay, at `0.00%` |
| A negative value | It is not a part of a whole. Don't draw the bar: show them as a list of names and figures. **Open question 4** |
| Every part is zero | The track alone |

- A part keeps its colour when the order changes. Use the same colour for the same part on every chart of the same data.
- A part and its legend mark always take the same colour.
- If a set has its own order and more than eight members, not counting its own Other, fold the smallest ones. **Open question 5**

## Color

![An Allocation bar with an Inline legend and with a List legend, in Light and Dark, with the tokens of the track and the parts](pictures/allocation-bar-color.png)

| Part | Fill | What it shows in every theme |
| --- | --- | --- |
| **1** | `--categorical-full-01` | `--chart-line-01` |
| **2** | `--categorical-full-02` | `--chart-line-02` |
| **3** | `--categorical-full-03` | `--chart-line-03` |
| **4** | `--categorical-full-04` | `--chart-line-04` |
| **5** | `--categorical-full-05` | `--chart-line-05` |
| **6** | `--categorical-full-06` | `--chart-line-06` |
| **7** | `--categorical-full-07` | `--chart-line-07` |
| **8** | `--categorical-full-08` | `--chart-line-08` |
| **อื่นๆ (Other)** | `--chart-other` | `--chart-other` |

| Part of the bar | Token |
| --- | --- |
| **Track, and the gaps between parts** | `--chart-empty` |
| **Track, loading** | `--skeleton-background` |

- The gaps show the track's colour.
- Where the parts are a set with its own colours, use those instead, such as for asset classes:

| Asset class, in this order | Token |
| --- | --- |
| unit-trust | `--domain-asset-allocation-unit-trust` |
| derivatives | `--domain-asset-allocation-derivatives` |
| gold | `--domain-asset-allocation-gold` |
| government-bond | `--domain-asset-allocation-government-bond` |
| equity | `--domain-asset-allocation-equity` |
| warrant | `--domain-asset-allocation-warrant` |
| fixed-income | `--domain-asset-allocation-fixed-income` |
| cash | `--domain-asset-allocation-cash` |
| miscellaneous | `--domain-asset-allocation-miscellaneous` |

- Never use the colours of gain and loss for parts, or a product's accent colour.
- Colour is never the only sign. The legend, or your screen's labels, name every part.
- On the surface token `--layer-01` the colours of parts 1 to 8 and Other pass 3:1, except part 4 in Dark, at 2.99 to 1. Of the asset colours, unit-trust doesn't pass in Light (1.65 to 1), so it always needs its name and figure beside it. On a Tile, some fall under 3:1, so use the List legend there.
- Legend text is `--text-primary`.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Legend label** | Inline | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Row label** | List | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Row figure** | List | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The bar has no text on it.

## Structure and size

![The bar at Medium and Small, with its height and the gap between parts, and the space from the bar to an Inline legend](pictures/allocation-bar-size.png)

| Size | Bar height | Gap between parts | Radius | Narrowest part | Bar to legend |
| --- | --- | --- | --- | --- | --- |
| **Medium** | 16 `--spacing-05` | 2 `--spacing-01` | 4 | 4 `--spacing-02` | 12 `--spacing-04` |
| **Small** | 8 `--spacing-03` | 2 `--spacing-01` | 4 | 4 `--spacing-02` | 8 `--spacing-03` |

- In px, with the token's name in code where it has one.
- The track and every part have the same radius. The corners are smoothed (60%); where a platform can't, a plain radius will do.
- The bar fills its container: the content column, or the inside of a Tile. On a phone it sits 16 in from the screen's edges.
- **Inline legend:** 16 between items and 8 between rows, from the leading edge. Each item is a mark and a name, 8 apart. A long name wraps inside its item, at 280 at the widest.
- **List legend:** one [List item](list-item.md) row a part, the mark in the part's colour, the name, and the figure at the end. The rows have no fill, so their edges line up with the bar.
- The bar goes under its title or total, in the content of the page, never in a button dock or a toolbar.
- On a narrow screen the legend wraps and grows. The bar keeps its height, and no part goes under 4.

## States

![Data, Empty and Skeleton at Medium and Small, in Light and Dark](pictures/allocation-bar-states.png)

| State | What shows |
|---|---|
| Data | the parts and the legend |
| Nothing held yet | the track alone over the legend rows, each at `0.00 ฿` |
| Empty | the track alone, with no legend, where your screen labels it |
| Failed to load | the track alone, and each row's figure reads `-- ฿`, with a message the screen shows |
| Loading (Skeleton) | the track in the skeleton colour, with no parts and no legend, at the bar's height |

- Never draw equal parts to stand for no data.
- The legend comes in when the data arrives. Keep its space while loading, so that the page below doesn't move. **Open question 6**
- There is no Hover, Pressed or Focus look on the bar.

## Behaviour

- **The bar is static.** A tap, a press or a pointer over a part shows nothing: no tooltip, no highlight, and no scrubbing.
- A finger that starts on it scrolls the page.
- Where a part opens a detail, its List row does that, with a chevron and the row's own touch target.

| Change | Android and web | Reduced motion |
|---|---|---|
| Data arrives: the parts grow from the leading edge | 150 ms, `cubic-bezier(0, 0, 0.38, 0.9)`. iOS: `.smooth` | at once |
| Skeleton to data: a crossfade | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. iOS: `.snappy` | at once |

There is no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Bar | `role="img"` | an image | an image |
| Bar, name | `aria-label` | accessibility label | content description |
| Legend | a list (`<ul>`) | a list | a list |

- **The name is a sentence with the main finding**, built from the data: what the whole is, then the largest parts and their shares, such as "สัดส่วนสินทรัพย์: หุ้นมากที่สุด 40.00% รองลงมาคือตราสารหนี้ 30.00%".
- **The data must be readable as text.** The legend is read after the bar, in the bar's order. An Inline legend has no figures, and Legend=None has no legend: then give every part and figure in a visually hidden table, or in your screen's own labels. **Open question 7**
- The parts are not read one by one and take no focus.
- With large text, the legend wraps and grows; the bar stays the same.

## Figures

- The title says what the whole is, such as มูลค่าพอร์ต, and the total follows it where the whole is an amount.
- Shares show two decimals, with no space before the sign: `40.00%`.
- Amounts take a comma for thousands, two decimals and a space before the unit: `250,000.00 ฿`.
- Use one unit for every row. Shares total 100.00; amounts total the figure above the bar.
- Parts have no plus or minus sign.

## Example

One way to write it, not the only one. `flex-grow` is each share from 0 to 1, unrounded.

```html
<div class="bar" role="img" aria-label="สัดส่วนสินทรัพย์: หุ้น 60.00% ตราสารหนี้ 40.00%">
  <span style="flex-grow: 0.6; background: var(--categorical-full-01)"></span>
  <span style="flex-grow: 0.4; background: var(--categorical-full-02)"></span>
</div>
```

```css
.bar { display: flex; gap: 2px; height: 16px; overflow: hidden;
       border-radius: 4px; background: var(--chart-empty); }
.bar span { flex-basis: 0; min-width: 4px; border-radius: 4px; }
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Twelve parts draw as eight and อื่นๆ.
- [ ] A part of 0.1% is still 4 wide, and nothing runs past the bar.
- [ ] Shares of one third each show figures that total 100.00% and leave no track at the end.
- [ ] A part at zero draws nothing. A negative value never draws a bar.
- [ ] Every part is named in text, and the figures can be read without the bar.
- [ ] A screen reader reads one sentence for the bar, then the legend.
- [ ] A finger dragged over the bar scrolls the page.
- [ ] With text at 200%, long names wrap and nothing is cut.
- [ ] With reduced motion, nothing grows or slides.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-empty` | `Chart/chart-empty` | Navy/8 `#ebecee` | Grey/60 `#545456` | Grey/75 `#333335` | Grey/75 `#333335` |
| `--chart-line-01` | `Chart/chart-line-01` | Violet/105 `#643ebe` | Violet/50 `#b5a3e1` | Violet/65 `#9f87d8` | Violet/65 `#9f87d8` |
| `--chart-line-02` | `Chart/chart-line-02` | Blue/135 `#009eda` | Blue/65 `#8de0ff` | Blue/95 `#59d1ff` | Blue/95 `#59d1ff` |
| `--chart-line-03` | `Chart/chart-line-03` | Teal/155 `#1d5a4b` | Teal/100 `#46c3a4` | Teal/130 `#2d8c75` | Teal/120 `#34a085` |
| `--chart-line-04` | `Chart/chart-line-04` | Magenta/145 `#9d0651` | Magenta/105 `#f6248d` | Magenta/100 `#f73294` | Magenta/130 `#c80867` |
| `--chart-line-05` | `Chart/chart-line-05` | Red/85 `#f85151` | Red/55 `#fb8e8e` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--chart-line-06` | `Chart/chart-line-06` | Red/170 `#560303` | Red/95 `#f73c3c` | Red/120 `#e50909` | Red/85 `#f85151` |
| `--chart-line-07` | `Chart/chart-line-07` | Green/145 `#007f3b` | Green/70 `#4dee97` | Green/40 `#99f5c4` | Green/40 `#99f5c4` |
| `--chart-line-08` | `Chart/chart-line-08` | Indigo/130 `#1110a2` | Indigo/55 `#807ff2` | Indigo/70 `#5d5dee` | Indigo/70 `#5d5dee` |
| `--chart-other` | `Chart/chart-other` | Navy/50 `#808b95` | Grey/40 `#99999e` | Grey/40 `#99999e` | Grey/40 `#99999e` |
| `--domain-asset-allocation-cash` | `Domain/Asset allocation/cash` | Green/155 `#006830` | Green/125 `#00ad50` | Green/125 `#00ad50` | Green/125 `#00ad50` |
| `--domain-asset-allocation-derivatives` | `Domain/Asset allocation/derivatives` | Red/145 `#9d0606` | Red/95 `#f73c3c` | Red/100 `#f73232` | Red/100 `#f73232` |
| `--domain-asset-allocation-equity` | `Domain/Asset allocation/equity` | Orange/100 `#f26414` | Orange/100 `#f26414` | Orange/100 `#f26414` | Orange/100 `#f26414` |
| `--domain-asset-allocation-fixed-income` | `Domain/Asset allocation/fixed-income` | Green/130 `#00a24b` | Green/100 `#00e76b` | Green/100 `#00e76b` | Green/100 `#00e76b` |
| `--domain-asset-allocation-gold` | `Domain/Asset allocation/gold` | Yellow/150 `#919605` | Yellow/85 `#f4fa59` | Yellow/85 `#f4fa59` | Yellow/85 `#f4fa59` |
| `--domain-asset-allocation-government-bond` | `Domain/Asset allocation/government-bond` | Blue/135 `#009eda` | Blue/100 `#50cfff` | Blue/100 `#50cfff` | Blue/100 `#50cfff` |
| `--domain-asset-allocation-miscellaneous` | `Domain/Asset allocation/miscellaneous` | Navy/50 `#808b95` | Grey/40 `#99999e` | Grey/40 `#99999e` | Grey/40 `#99999e` |
| `--domain-asset-allocation-unit-trust` | `Domain/Asset allocation/unit-trust` | Yellow/130 `#cad206` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` |
| `--domain-asset-allocation-warrant` | `Domain/Asset allocation/warrant` | Purple/100 `#aa46c3` | Purple/85 `#b762cc` | Purple/100 `#aa46c3` | Purple/100 `#aa46c3` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Right to left.** The design says the leading edge. This draft reads that as the right in a right-to-left language.
2. **Small parts.** The design gives a part 4 at least, but not where the width comes from. This draft takes it from the other parts, in proportion. Writing `<0.01%` for a share that rounds to zero is also this draft's: the design only says two decimals.
3. **Rounding.** The design says shares total 100.00, but not how. This draft gives the spare 0.01 steps to the shares that lost the most. Where a figure must be shown exactly as its source sends it, this may not be allowed: then show the source's figures and don't force the total. The 99.90% to 100.10% range for drawing already rounded percentages is also this draft's.
4. **A negative value.** The design doesn't say. This draft doesn't draw the chart and lists the names and figures. A Bar chart of the Gain/loss type is another choice, where the figures are gains and losses.
5. **Folding a set with its own order.** The design folds a ninth part into อื่นๆ, but doesn't say which ones when a set with more than eight members, not counting its own Other, is not ordered by size. This draft folds the smallest and keeps the others in the set's order.
6. **Loading with a legend.** The design hides the legend while loading and says nothing shifts, which holds for the bar alone. This draft keeps the legend's space where the number of parts is known.
7. **A text table.** The design expects the legend or your screen's labels to give the data. This draft asks for a hidden table where neither gives the figures.
