# Area chart: specifications

> **Draft, for review.** Draw it with any chart library or with plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use an Area chart, and what to write in it, is in its [usage page](../area-chart.md).
> The tables are generated from the design's own values.

## Choose a Type

| Need | Use |
|---|---|
| One amount over time, such as a balance or a total saved | Basic |
| Parts of a total over time, at most three | Stacked |
| A change above and below a baseline that matters, such as money in and out | Positive and negative |

A price or fund NAV with a choice of period is a [Line chart](line-chart.md).

## Anatomy

```
Readout                the date, and the value at the end; the row stays when it is empty
Plot row
  Plot column
    Plot               160 high
      Gridlines        top and middle dotted, base solid
      Areas            one, three, or one split at the baseline
      Reference line   the baseline and its label: always drawn for Positive and negative
      Rule and dot     while scrubbing
      Empty text       when there is no data
    X labels           three
  Y labels             three, on the right
Legend                 Stacked only
```

## From data to drawing

The data is a list of points in date order, each with a value. Stacked has one value per series on each date.

| Question | Rule |
|---|---|
| What a mark means | the height of the area above the baseline is the value. Stacked: each band's thickness is one series, the top edge is the total |
| Across | as on the Line chart: each expected date takes the same width, `x = index ÷ (number of dates − 1) × plot width`, and a missing date keeps its place. **Open question 1** |
| Between points | straight segments, no smoothing |
| Baseline | 0 unless the screen sets another. Basic and Stacked start at it; don't cut the axis to make changes look larger |
| Top of the scale, Basic and Stacked | the smallest round number (1, 1.2, 2, 2.5, 4, 5, 6, 8 or 10, times a power of ten) that holds the largest value or total. **Open question 2** |
| Scale, Positive and negative | the baseline in the middle. Take the largest distance from it, round it up the same way, and use it above and below. **Open question 2** |
| Three Y labels | top, halfway, base |
| Three X labels | the first, middle and last date |
| Order, Stacked | the first series sits on the base, the next on top of it, in the legend's order. Keep the order the same on every date |
| Rounding | draw from the values as they are; round only the texts |
| Zero | a real value: the area meets the baseline there |
| Negative | use Positive and negative. Stacked takes no negative value |
| Every value 0 | a line on the base and the base label only. It is data, not Empty |
| Missing value | a gap: end the line and the fill, and start again at the next point. Never draw it as 0 or join across it. Stacked: if one series is missing, the total is unknown, so the whole stack has the gap. **Open question 3** |
| One point alone (one point of data, or between two gaps) | a dot 4 across in the series colour. **Open question 3** |
| No points | State=Empty |

**Stacked, more than three series:** draw several small charts instead. A fourth colour is too close to its neighbours.

**Positive and negative shows the change from the baseline:** the Y labels, the readout and the point read are differences, so the baseline reads 0 on the axis and its own label gives the amount it stands for.

**Positive and negative:** where a segment crosses the baseline, find the crossing on that segment and change colour there, not at the nearest point. In SVG, you can draw the whole area twice and clip one copy above the baseline and one below.

## Color

![The three Types while scrubbing, in Light and Dark, with the tokens of the lines, the fills and the dot](pictures/area-chart-color.png)

| Series | In code | Same colour as |
| --- | --- | --- |
| **First**, and Basic's only one | `--categorical-full-01` | `--chart-line-01` |
| **Second** | `--categorical-full-02` | `--chart-line-02` |
| **Third** | `--categorical-full-03` | `--chart-line-03` |

- **Basic:** a 2 line with a fill under it, from the series colour at 0.3 opacity at the highest point to clear at the baseline.
- **Stacked:** solid bands at full opacity that touch, with no line or gap between them.
- In every theme, each series takes the colour of the chart token beside it.

Positive and negative:

| Side of the baseline | Line | Fill | Dot while scrubbing |
| --- | --- | --- | --- |
| **Above** | `--chart-positive` | `--chart-positive-area` | `--chart-positive` |
| **Below** | `--chart-negative` | `--chart-negative-area` | `--chart-negative` |

| Part | Token |
| --- | --- |
| **Date** in the readout | `--text-secondary` |
| **Value** in the readout | `--text-primary` |
| **Axis labels** and **Empty text** | `--text-secondary` |
| **Gridlines** and the **scrubber rule** | `--chart-gridline` |
| **Base line** | `--chart-axis` |
| **Ring** round the dot | `--layer-01` |
| **Skeleton** plot | `--skeleton-background` |
| **Focus ring** | `--focus` |

- The fills are faint by design; the line carries the shape.
- On the baseline exactly, the value is neither gain nor loss: draw the dot in `--chart-neutral`. **Open question 4**
- **Besides colour:** above and below is told by the side of the labelled baseline and by the `+` or `-` of the value. Stacked's bands are matched to the legend by order and shade only, so give the table of values below.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Date** | all | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Value** | all | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **X and Y labels** | all | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Empty text** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Basic chart at rest and while scrubbing, with the plot height, the gaps, the dot and the text styles](pictures/area-chart-size.png)

| Part | px |
| --- | --- |
| Plot height | 160 `--spacing-13` |
| Readout, least height | 40 `--spacing-08` |
| Readout to plot, and plot block to legend | 12 `--spacing-04` |
| Plot to Y labels | 8 `--spacing-03` |
| Plot to X labels | 4 `--spacing-02` |
| Series line | 2 `--sizing-stroke-selected` |
| Dot, across | 12 `--spacing-04` |
| Ring round the dot | 2 |
| Scrubber rule | 2, dash `4 4`, round ends |
| Top and middle gridlines | 2, dash `4 4`, round ends |
| Base line | 1, solid |

- The chart fills the width of its container and its height follows its parts. On a phone it sits 16 in from each side.
- The Y labels are in a column of their own, as wide as its longest label, left-aligned. The plot takes the rest.
- The top Y label starts at the plot's top, the bottom one ends at its bottom, and the middle one is centred. The top gridline is 1 under the plot's top.
- The X labels are spread across the plot column: first at its start, last at its end.
- Let the line and the dot show past the plot's edge by half their size, so that the first and last points are whole. **Open question 9**
- **Baseline:** a dotted line 2 thick in `--chart-axis` across the plot, its label 4 above its start, Caption 1 in `--text-secondary`, one line. Place it at the baseline's value. Draw it above the areas and under the rule.
- **Legend** (Stacked): under the X labels, one entry per series, a 12 square mark, 8, then the name in Subheadline, `--text-primary`. Entries have 16 between them and wrap to more rows. It takes no tap.

### Narrow and wide

- A wider place makes the plot wider. The height stays 160.
- The Y labels are never cut or shortened on the screen's own. A longer label makes the plot narrower.
- The X labels never wrap or overlap. Where three don't fit, drop the middle one. **Open question 5**

## States

![Data, Scrubbing, Empty and Skeleton of a Basic chart, in Light and Dark](pictures/area-chart-states.png)

| State | Readout texts | Plot | Y labels | X labels | Legend, baseline |
| --- | --- | --- | --- | --- | --- |
| **Data** | shown | gridlines and areas | shown | shown | as set |
| **Scrubbing** | shown | the same, with the rule and dot | shown | shown | as set |
| **Empty** | empty, the row stays | gridlines and the Empty text | hidden | shown | hidden |
| **Skeleton** | empty, the row stays | one flat block | hidden | hidden | hidden |

- **Loading:** Skeleton. Set `aria-busy="true"` on the chart's container until the data is in.
- **Keep the room:** draw the Skeleton and the Empty chart at the height the chart will have with data, legend and X labels included, so that nothing under it moves. **Open question 6**
- **Empty:** say there is nothing to show, centred in the plot, up to two lines. With no Y labels, the plot takes the whole width.
- **Failed:** show the Empty layout with words that say the chart didn't load, and a retry [Button](button.md) under it. **Open question 7**

## Touch, pointer and keyboard

Scrubbing is the same as on the [Line chart](line-chart.md):

- A sideways drag on the plot, or a press and hold of about 0.2 s, starts it. A pointer on the web starts it on hover.
- A swipe up or down scrolls the page. On the web, set `touch-action: pan-y` on the plot. If the system takes the gesture (`pointercancel`), go back to rest.
- The rule and dot sit on the data point nearest the finger. The readout shows that point's date and value.
- When the finger lifts, or the pointer leaves, the rule and dot go and the readout shows the last date again. Nothing stays pinned.

What Area does its own way:

| Type | Readout | Dot |
|---|---|---|
| Basic | the value | on the line |
| Stacked | the total, no value per series | one, on the top edge |
| Positive and negative | the change from the baseline, with its sign | on the line, in the colour of its side |

In a gap, the rule moves to the nearest point that has data.

| Key | What happens |
|---|---|
| Tab, Shift + Tab | reaches the plot, one stop |
| Right, Left arrow | one point later, earlier |
| Page Up, Page Down | a tenth of the span later, earlier, at least one point |
| Home, End | the first, the last point |
| Escape, or focus leaves | back to rest |

The focus ring is 2, in `--focus`, round the plot, for the keyboard only.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The areas draw in from the start side when data arrives | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| The rule and dot appear and leave | 70 ms fade, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The rule, dot and readout follow the finger | none, they track it | the same |
| Skeleton to data | 110 ms crossfade | at once |

One selection haptic when scrubbing starts, none for each point.

## Figures

- **Readout value:** the full amount with 2 decimals and the unit after it, `1,250,000.00 ฿`. No `K` or `ล้าน`.
- **Sign:** only a change takes one: `+` above the baseline, `-` below, none at zero.
- **Y labels:** short, such as `2 ล้าน` or `2M`, with `+` and `-` for Positive and negative.
- **Dates:** short, in the Buddhist era in a Thai UI, `17 มี.ค. 69`.
- **A value that isn't there:** `-- ฿`.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Drawing | `role="img"` with a name | image with an audio graph (`AXChartDescriptor`) | image with a description |
| Scrubbing | a focusable `role="slider"` over the plot | adjustable | two actions: earlier, later |
| Point read | `aria-valuetext`: date and value | the value | the state description |

- **Name:** a sentence with the main finding: what is shown, the first and last date, the latest value, and the lowest and highest. Positive and negative adds the baseline and which side the latest value is on. For example "ยอดสะสมของพอร์ต ม.ค. ถึง ธ.ค. 69 ล่าสุด 1,500,000.00 บาท ต่ำสุด 500,000.00 บาท สูงสุด 1,500,000.00 บาท".
- **Table of values:** give every date and value in a table, one column per series and one for the total on Stacked. It may be hidden on screen, not from a screen reader. A missing value reads as "ไม่มีข้อมูล", never 0.
- Say what past figures are and no more. Don't describe a trend as what will happen next.
- Hide the gridlines, the axis labels, the rule and the dot from screen readers: the name, the point read and the table carry them.
- Don't put the readout in a live region: the slider already says each point.
- **Large text:** the readout wraps, the date on one row and the whole value under it. **Open question 8** The Y column widens, the plot keeps 160, the legend wraps. An Empty text that needs more room makes the plot taller.

## Example

One way to write it, not the only one.

```html
<figure class="area-chart">
  <p class="readout"><span>17 มี.ค. 69</span> <strong>1,500,000.00 ฿</strong></p>
  <div class="plot">
    <svg role="img" aria-label="ยอดสะสมของพอร์ต 17 ม.ค. ถึง 17 มี.ค. 69 ล่าสุด 1,500,000.00 บาท ต่ำสุด 875,000.00 บาท สูงสุด 1,500,000.00 บาท">…</svg>
    <div role="slider" tabindex="0" aria-label="เลือกวันที่"
         aria-valuemin="1" aria-valuemax="3" aria-valuenow="3"
         aria-valuetext="17 มี.ค. 69, 1,500,000.00 บาท"></div>
  </div>
  <table class="visually-hidden">
    <caption>ยอดสะสมของพอร์ต</caption>
    <tr><th scope="col">วันที่</th><th scope="col">บาท</th></tr>
    <tr><th scope="row">17 ม.ค. 69</th><td>1,200,000.00</td></tr>
    <tr><th scope="row">17 ก.พ. 69</th><td>875,000.00</td></tr>
    <tr><th scope="row">17 มี.ค. 69</th><td>1,500,000.00</td></tr>
  </table>
</figure>
```

## Check your build

- [ ] Every colour comes from a token on this page, with no hex in the component.
- [ ] A missing value leaves a gap, on screen and in the table.
- [ ] The area starts at the baseline, and Positive and negative changes colour exactly there.
- [ ] Positive and negative shows its baseline and label, and the value has its sign.
- [ ] Scrolling the page with a finger on the plot works.
- [ ] Arrows, Page Up, Page Down, Home, End and Escape work, and each point is read once.
- [ ] A screen reader gets the sentence and the table without scrubbing.
- [ ] Nothing under the chart moves when the data arrives.
- [ ] With reduced motion, nothing wipes or fades in.
- [ ] With text at 200%, the value is whole and no label overlaps.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

The series colours `--categorical-full-01` to `03` are named above; each has the value of its chart token.

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-axis` | `Chart/chart-axis` | Navy/25A `#01172b40` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--chart-gridline` | `Chart/chart-gridline` | Navy/12A `#01172b1f` | White/15A `#ffffff26` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--chart-line-01` | `Chart/chart-line-01` | Violet/105 `#643ebe` | Violet/50 `#b5a3e1` | Violet/65 `#9f87d8` | Violet/65 `#9f87d8` |
| `--chart-line-02` | `Chart/chart-line-02` | Blue/135 `#009eda` | Blue/65 `#8de0ff` | Blue/95 `#59d1ff` | Blue/95 `#59d1ff` |
| `--chart-line-03` | `Chart/chart-line-03` | Teal/155 `#1d5a4b` | Teal/100 `#46c3a4` | Teal/130 `#2d8c75` | Teal/120 `#34a085` |
| `--chart-negative` | `Chart/chart-negative` | Red/125 `#d60808` | Red/70 `#f97070` | Red/115 `#f30909` | Red/115 `#f30909` |
| `--chart-negative-area` | `Chart/chart-negative-area` | Red/15A `#f7323226` | Red/25A `#f7323240` | Red/25A `#f7323240` | Red/25A `#f7323240` |
| `--chart-neutral` | `Chart/chart-neutral` | Navy/55 `#737f8a` | Grey/40 `#99999e` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` |
| `--chart-positive` | `Chart/chart-positive` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--chart-positive-area` | `Chart/chart-positive-area` | Green/15A `#00e76b26` | Green/25A `#00e76b40` | Green/25A `#00e76b40` | Green/25A `#00e76b40` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Spacing across.** The design draws points but doesn't say how dates are spaced. This draft gives each expected date the same width, as the Line chart does, and keeps the place of a missing one.
2. **The top of the scale.** The design says where the scale starts, not how its top is chosen. This draft rounds up to the numbers above, the same as the Bar chart, and centres the baseline for Positive and negative, which can leave one half nearly empty.
3. **Missing and single points.** The design draws neither. This draft leaves a gap, gaps the whole stack, and shows a lone point as a dot 4 across.
4. **A value on the baseline.** The design has two colours, above and below. This draft draws the dot in the neutral chart colour.
5. **X labels on a narrow screen.** The design has three short labels. This draft drops the middle one when they don't fit.
6. **Skeleton and Empty heights.** The design's Skeleton is shorter than the chart with data: it has no X labels and no legend. This draft reserves their room.
7. **A failed load.** The design has no error state. This draft reuses the Empty layout with a retry button.
8. **The readout at large text.** The design keeps the date and value on one row, where they collide at large sizes. This draft wraps them.
9. **Marks at the plot's edge.** The design clips what is inside the plot, which halves the dot and the line at the first and last points and at the top. This draft lets them show past the edge.
