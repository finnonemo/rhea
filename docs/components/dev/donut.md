# Donut: specifications

> **Draft, for review.** Build it with any chart library or with plain SVG: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Donut is under Choose a chart, below.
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

## Choose a Size

| Need | Use |
|---|---|
| A chart beside or above labels that name each part | Large |
| A small mark inside a control that already has words, such as a chip | Small |

Small is decoration. It is never a chart on its own.

## Anatomy

```
Box                    120 or 20, fixed; no padding
  Track                a full ring under the parts
  Parts                one arc each, from 12 o'clock, clockwise
Legend                 not part of the Donut: your screen puts it beside or under
```

The Donut has no centre text, no labels, no title and no axes. A total or a title is the screen's own text.

## From data to drawing

- A part is an arc. Its angle is its share of the whole: 360° × value ÷ total.
- The baseline is 12 o'clock. The first part starts there and the others follow clockwise.
- There is no scale and there are no ticks: the full ring is 100%.
- **Draw by running total.** Each arc starts at 12 o'clock and ends at its own share plus every share before it. The first part is on top and the last at the bottom, so paint the longest arc first. Arcs that only meet edge to edge can leave a hairline of track.
- Neighbours touch: there is no gap and no line between them. **Open question 2**
- Draw with the unrounded values. Round only the figures you write.
- A single part fills the ring.

## How the parts add up

| Case | What to do |
|---|---|
| The parts in order | Largest first, อื่นๆ (Other) last. A set with its own order, such as asset classes, keeps that order |
| Two to eight parts | One colour each, 1 to 8 in order |
| Nine parts or more | The eight first in order keep their colours; the rest become one part, อื่นๆ, in the Other colour, drawn last. Its value is the sum of theirs, unrounded |
| The data already has a part named Other | It joins อื่นๆ. There is never a second one |
| Rounded shares total 99.99% or 100.01% | Show two decimals. Round each share down, then add 0.01 to those that lost the most, until the figures total 100.00%. **Open question 1** |
| You receive only rounded percentages, totalling 99.90% to 100.10% | Draw each as its share of their total, so that rounding leaves no hole. **Open question 1** |
| The parts really cover less than the whole | The rest of the ring stays as the track. Don't stretch the parts |
| A very small part | Draw its true share: there is no minimum arc. It may be too thin to see, so the legend must name it. A share above zero that rounds to 0.00% reads `<0.01%`. **Open question 3** |
| A part that is zero | No arc. Its legend row may stay, at `0.00%` |
| A negative value | It is not a part of a whole. Don't draw the Donut: show them as a list of names and figures. **Open question 4** |
| Every part is zero | The track alone |

- A part keeps its colour when the order changes. Use the same colour for the same part on every chart of the same data.
- Two Donuts side by side, now and after, give each fund the same colour in both. A fund at zero has no arc in that ring.
- If a set has its own order and more than eight members, not counting its own Other, fold the smallest ones. **Open question 5**

## Color

![The nine part colours, one quarter ring each, in Light and Dark, with their tokens](pictures/donut-color.png)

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

| Part of the Donut | Token |
| --- | --- |
| **Track** | `--chart-empty` |
| **Track, loading** | `--skeleton-background` |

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

- Never use the colours of gain and loss for parts. A green or red part reads as good or bad.
- Colour is never the only sign. A Large Donut always has a legend or labels that name each part. A [List item](list-item.md) row for each part, with its figure, is the usual legend.
- On the surface token `--layer-01` the colours of parts 1 to 8 and Other pass 3:1, except part 4 in Dark, at 2.99 to 1. Of the asset colours, unit-trust doesn't pass in Light (1.65 to 1), so it always needs its name and figure beside it. On a Tile, some fall under 3:1. Name each part and give its figure.
- On a chip, a Small Donut's colours may not pass 3:1. That is allowed only because it is decoration.

## Structure and size

![A Large Donut in a 120 box with a 16.8 ring, and a Small one in a 20 box with a 4 ring, the parts touching](pictures/donut-size.png)

| Size | Box | Ring | Hole across | Inner radius |
| --- | --- | --- | --- | --- |
| **Large** | 120 × 120 | 16.8 | 86.4 | 0.72 of the outer |
| **Small** | 20 × 20 | 4 | 12 | 0.6 of the outer |

- The size is fixed. It doesn't grow with its container, with text size or on a wide screen.
- The legend goes beside the Donut, or under it where there is no room beside. **Open question 6**
- Two Large Donuts sit side by side under their own column labels, aligned to the start of each column, not stretched.
- The Donut goes in the content of the page, never in a button dock or a toolbar.
- On a narrow screen the legend moves and wraps first. The ring never shrinks.

## States

![Data, Empty and Skeleton at both sizes, in Light and Dark](pictures/donut-states.png)

| State | What shows |
|---|---|
| Data | the parts over the track |
| Empty | the track alone |
| Loading (Skeleton) | the track in the skeleton colour, no parts, the same box, so nothing moves when data arrives |
| Failed | the track alone, and each legend value reads `--`, with a message the screen shows. **Open question 7** |

Never draw equal parts to stand for no data. There is no Hover, Pressed or Focus look. A Small Donut has no Skeleton of its own: the control it is in shows its loading look.

## Behaviour

- **The Donut is static.** A tap, a press or a pointer over an arc shows nothing: no tooltip, no highlight.
- A finger that starts on it scrolls the page.
- Where a part opens a detail, the tap target is its legend row, not the arc. A Small Donut's tap belongs to its control.

| Change | Android and web | Reduced motion |
|---|---|---|
| Data arrives: the arcs sweep clockwise from 12 o'clock | 150 ms, `cubic-bezier(0, 0, 0.38, 0.9)`. iOS: `.smooth` | at once |
| Skeleton to data: a crossfade | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. iOS: `.snappy` | at once |

There is no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Large | `role="img"` | an image | an image |
| Large, name | `aria-label` | accessibility label | content description |
| Small | `aria-hidden="true"` | `accessibilityHidden` | `importantForAccessibility="no"` |

- **The name is a sentence with the main finding**, built from the data: what the whole is, then the largest parts and their shares, such as "สัดส่วนปัจจุบัน: หุ้นมากที่สุด 40.00% รองลงมาคือตราสารหนี้ 30.00%".
- **The data must be readable as text.** The legend is a real list, one item a part, with name and figure. Where the screen has no such list, add a visually hidden table of every part. **Open question 8**
- The arcs are not read one by one and take no focus.
- Where the list beside it names every part and its figure, hide the Donut from the screen reader, so it isn't read twice.
- With large text, the ring stays the same and the legend grows and wraps.

## Figures

- Shares show two decimals, with no space before the sign: `40.00%`.
- Amounts take a comma for thousands, two decimals and a space before the unit: `250,000.00 ฿`.
- Use one unit for every row: all shares or all amounts.
- Parts have no plus or minus sign.

## Example

One way to draw a Large part, not the only one. `share` is the part's running total, from 0 to 1.

```js
function arc(share) {
  const R = 60, r = 43.2, end = 2 * Math.PI * share, big = share > 0.5 ? 1 : 0;
  const at = (radius, a) => `${60 + radius * Math.sin(a)} ${60 - radius * Math.cos(a)}`;
  return `M${at(R, 0)} A${R} ${R} 0 ${big} 1 ${at(R, end)} L${at(r, end)} A${r} ${r} 0 ${big} 0 ${at(r, 0)} Z`;
}
```

Paint the paths from the longest to the shortest. At a share of 1 this path is empty: draw a circle with a 16.8 stroke instead.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The first part starts at 12 o'clock and the parts run clockwise.
- [ ] Twelve parts draw as eight and อื่นๆ.
- [ ] Shares of one third each show figures that total 100.00% and leave no hole.
- [ ] A part at zero draws nothing. A negative value never draws a ring.
- [ ] Every part is named in text beside the chart, or in a hidden table.
- [ ] A screen reader reads one sentence, not the arcs, and skips a Small Donut.
- [ ] A finger dragged over the ring scrolls the page.
- [ ] With reduced motion, nothing sweeps.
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

## Open questions

1. **Rounding.** The design says shares total 100.00, but not how. This draft gives the spare 0.01 steps to the shares that lost the most. Where a figure must be shown exactly as its source sends it, this may not be allowed: then show the source's figures and don't force the total. The 99.90% to 100.10% range for drawing already rounded percentages is also this draft's.
2. **A line between parts.** The design's notes describe a 1 line in the surface colour between parts, but the built design draws none. This draft follows the built design. Without the line, two neighbours are told apart by colour alone, so the legend and its figures matter more.
3. **A very small part.** The design gives the ring no minimum arc. This draft draws the true share and relies on the legend. Writing `<0.01%` is also this draft's: the design only says two decimals.
4. **A negative value.** The design doesn't say. This draft doesn't draw the chart and lists the names and figures. A Bar chart of the Gain/loss type is another choice, where the figures are gains and losses.
5. **Folding a set with its own order.** The design folds a ninth part into อื่นๆ, but doesn't say which ones when a set with more than eight members, not counting its own Other, is not ordered by size. This draft folds the smallest and keeps the others in the set's order.
6. **Narrow screens.** The design puts the legend beside or under the Donut, without a width where it moves. This draft moves it under when its longest name would wrap beside the ring.
7. **Failed to load.** The design has no Failed look. This draft uses the empty ring, `--` in the legend and the screen's own message.
8. **No legend.** The design expects a legend or labels beside a Large Donut. This draft asks for a hidden table where neither lists every part.
