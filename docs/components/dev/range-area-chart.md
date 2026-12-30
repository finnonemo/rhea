# Range area chart: specifications

> **Draft, for review.** Draw it with any chart library or with plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Range area chart, and what to write in it, is in its [usage page](../range-area-chart.md).
> The tables are generated from the design's own values.

It shows how the value of a plan **may** turn out over the years, as ranges from a model. It is a projection, not a forecast of one result and not a promise of a return. Keep that true in every word on and around the chart, on screen and for a screen reader.

The screen must say what the projection assumes and show the risk warning. Their wording comes from Compliance: don't write your own.

## Anatomy

```
Readout                the period, and the middle estimate at the end; wraps
Plot row
  Plot column
    Plot               160 high
      Gridlines        top and middle dotted, base solid
      Bands            upside, normal, downside
      Lines            worst case, median
      Target line      optional, with its label
      Rule and dot     while scrubbing
      Empty text       when there is no data
    X labels           three
  Y labels             three, on the right
Legend                 optional, on by default: four entries
```

## From data to drawing

The data is one row for each period, with five values from your model: **P5, P20, P50 (the median), P80 and P95**. Pn is the value that n% of the modelled outcomes are below. The chart draws them and works out nothing of its own.

| Back to front | Drawn between | Share of modelled outcomes | Mark | Token |
| --- | --- | --- | --- | --- |
| **Upside band** | P80 and P95 | 15% | filled area | `--chart-band-upside` |
| **Normal band** | P20 and P80 | 60% | filled area | `--chart-band-normal` |
| **Downside band** | P5 and P20 | 15% | filled area | `--chart-band-downside` |
| **Worst case** | along P5 | 5% are below it | solid line | `--chart-neutral` |
| **Median** | along P50 | half are below it | solid line | `--chart-median` |

- The bands each have a lower and an upper edge. They touch and don't overlap; don't stack their values.
- The three bands hold 90% of the outcomes. The other 10% are outside them: 5% below the worst-case line, and 5% above the upside band, which is not drawn.
- **The worst-case line is not a floor.** 5% of the modelled outcomes are below it. Never call it the minimum or the least the user gets. **Open question 1**
- **The median is the middle estimate**, not the expected or likely amount. Half of the outcomes are below it.
- **The target is the user's own goal**, not a result of the model. Don't colour or word it as reached or on track.

| Question | Rule |
|---|---|
| Across | each period takes the same width, `x = index ÷ (number of periods − 1) × plot width`, and a missing period keeps its place. **Open question 9** |
| Between periods | one smooth curve that is monotone between points, so it never bulges past the data (`curveMonotoneX` in D3). Use the same method for every edge and line, so that neighbouring bands meet |
| Start | where all five values are equal, the fan begins as one point |
| Baseline | 0. Don't cut the axis |
| Top of the scale | the smallest round number (1, 1.2, 2, 2.5, 4, 5, 6, 8 or 10, times a power of ten) that holds the largest P95 and the target. **Open question 2** |
| Three Y labels | top, halfway, 0 |
| Three X labels | the first, middle and last period |
| Rounding | draw from the values as they are; round only the texts |
| Negative | a plan's value is never below 0. Treat one as a failed load. **Open question 10** |
| Values out of order, such as P20 under P5 | a failed load. Don't sort or clip them. **Open question 10** |
| Missing value | if any of the five is missing for a period, leave a gap in the whole fan and start again after it. Never draw 0 or join across it. **Open question 3** |
| One period only | there is no range over time to draw: show State=Empty's layout and give the values in the table. **Open question 3** |
| No rows | State=Empty |

## Color

![A Range area chart with a target while scrubbing, in Light and Dark, with the tokens of the three bands, the two lines and the target](pictures/range-area-chart-color.png)

| Part | Token |
| --- | --- |
| **Date** in the readout | `--text-secondary` |
| **Value** in the readout and the legend names | `--text-primary` |
| **Axis labels**, **target label** and **Empty text** | `--text-secondary` |
| **Dot** on the median | `--chart-median` |
| **Ring** round the dot | `--layer-01` |
| **Gridlines** and the **scrubber rule** | `--chart-gridline` |
| **Base line** and **target line** | `--chart-axis` |
| **Skeleton** plot | `--skeleton-background` |
| **Focus ring** | `--focus` |

- The bands are solid, at full opacity, with no outline. The upside and normal bands are faint against the page, and the worst-case line is faint against the downside band, most in Dark. **Open question 4**
- **Besides colour:** the bands keep their places, the upside one on top; the median is solid with the dot and readout; the target is dotted with a label. A band is matched to its legend square by shade only, so give the table of values below.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Date** | all | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Value** | all | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **X and Y labels, target label** | all | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Empty text, legend names** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Range area chart at rest and while scrubbing, with the plot height, the gaps, the dot and the text styles](pictures/range-area-chart-size.png)

| Part | px |
| --- | --- |
| Plot height | 160 `--spacing-13` |
| Readout, least height | 40 `--spacing-08` |
| Readout to plot, and plot block to legend | 12 `--spacing-04` |
| Plot to Y labels | 8 `--spacing-03` |
| Plot to X labels | 4 `--spacing-02` |
| Median and worst-case lines | 2 `--sizing-stroke-selected` |
| Dot, across | 12 `--spacing-04` |
| Ring round the dot | 2 |
| Scrubber rule, target line | 2, dash `4 4`, round ends |
| Top and middle gridlines | 2, dash `4 4`, round ends |
| Base line | 1, solid |
| Legend entries, between them / between rows | 16 / 8 |

- The chart fills the width of its container and its height follows its parts. On a phone it sits 16 in from each side.
- The Y labels are in a column of their own, as wide as its longest label, left-aligned. The plot takes the rest.
- The top Y label starts at the plot's top, the bottom one ends at its bottom, and the middle one is centred.
- The X labels are spread across the plot column: first at its start, last at its end.
- Let the lines and the dot show past the plot's edge by half their size. **Open question 11**
- **Target:** a dotted line in `--chart-axis` across the plot at the target's value, above the bands. Its label is 4 above its start, on the left, where the fan is narrow, in Caption 1.
- **Legend:** one entry per band and one for the worst case: a 12 mark (a square; a line for the worst case), 8, then the name in Subheadline, `--text-primary`. The square and line take the colour of what they name. The median has no entry: the readout stands for it. It takes no tap.

### Narrow and wide

- A wider place makes the plot wider. The height stays 160.
- The legend wraps to more rows. Its names are never cut.
- The Y labels are never cut; a longer one makes the plot narrower.
- The X labels never wrap or overlap. Where three don't fit, drop the middle one. **Open question 5**

## States

![Data, Scrubbing, Empty and Skeleton of a Range area chart, in Light and Dark](pictures/range-area-chart-states.png)

| State | Readout texts | Plot | Y labels | X labels | Legend, target |
| --- | --- | --- | --- | --- | --- |
| **Data** | shown | gridlines, bands and lines | shown | shown | shown, each optional |
| **Scrubbing** | shown | the same, with the rule and dot | shown | shown | shown, each optional |
| **Empty** | empty, the row stays | gridlines and the Empty text | hidden | shown | hidden |
| **Skeleton** | empty, the row stays | one flat block | hidden | hidden | hidden |

- **Loading:** Skeleton. Set `aria-busy="true"` on the chart's container until the data is in.
- **Keep the room:** the design's Skeleton has no X labels and no legend, so it is shorter than the chart with data. Reserve their height, so that nothing under the chart moves. **Open question 6**
- **Empty:** say that the plan has no data, centred in the plot, up to two lines.
- **Failed:** show the Empty layout with words that say the chart didn't load, and a retry [Button](button.md) under it. Never show an old or partial projection as if it were current. **Open question 7**

## Touch, pointer and keyboard

Scrubbing is the same as on the [Line chart](line-chart.md), and the keys are those of the [Area chart](area-chart.md):

- A sideways drag, or a press and hold of about 0.2 s, starts it; a pointer on the web starts it on hover. A swipe up or down scrolls the page (`touch-action: pan-y`).
- Left and Right move one period, Page Up and Page Down a tenth of the span, Home and End go to the first and last. Escape, or leaving, goes back to rest.

What is its own:

| When | Readout | Rule and dot |
|---|---|---|
| At rest | the plan's last period and its median | none |
| Scrubbing | the period under the finger and its median | on that period, the dot on the median line |

The readout gives no band values, and there is no label on the dot. In a gap, the rule moves to the nearest period with data.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The fan draws in from the start side when data arrives | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| The rule and dot appear and leave | 70 ms fade, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The rule, dot and readout follow the finger | none, they track it | the same |
| Skeleton to data | 110 ms crossfade | at once |

One selection haptic when scrubbing starts, none for each period.

## Figures

- **Readout value:** the median in baht with 2 decimals, `12,450,000.00 ฿`. No `K` or `ล้าน`. The figure has no word beside it saying it is an estimate: the screen's text around the chart must. **Open question 8**
- **Y labels:** short, `20 ล้าน` or `20M`.
- **Periods:** years in the Buddhist era in a Thai UI, `ปี 2578`.
- **Legend:** the band's name and its share, such as "Normal 60%". Don't show P20 or P80 to users.
- No `+` sign, percentage return or gain colour anywhere on the chart.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Drawing | `role="img"` with a name | image with an audio graph (`AXChartDescriptor`), the median and each edge as series | image with a description |
| Scrubbing | a focusable `role="slider"` over the plot | adjustable | two actions: earlier, later |
| Period read | `aria-valuetext`: period, "estimated median", value | the value | the state description |

**The name** is one passage, in this order:

1. that it is an estimate, and the last period;
2. the median, called the middle estimate;
3. each band's lower and upper value with its share: normal, then downside, then upside;
4. that 5% of outcomes are below the worst-case value, and 5% above the upside band;
5. the target, called the user's target;
6. that results are not guaranteed, in Compliance's words.

In Thai, for example: "ประมาณการมูลค่าแผน ณ ปี 2578 ค่ากลางโดยประมาณ 12,450,000 บาท ผลจำลอง 60% อยู่ระหว่าง 9,750,000 ถึง 14,900,000 บาท 15% อยู่ระหว่าง 7,500,000 ถึง 9,750,000 บาท 15% อยู่ระหว่าง 14,900,000 ถึง 17,900,000 บาท 5% ต่ำกว่า 7,500,000 บาท และ 5% สูงกว่า 17,900,000 บาท เป้าหมายของคุณ 10,000,000 บาท การลงทุนมีความเสี่ยง ผู้ลงทุนควรศึกษาข้อมูลก่อนตัดสินใจลงทุน"

- **Table of values:** one row per period, with a column for each of the five values. Head each in plain words, such as "20% of modelled outcomes are below this", and "estimated median" for the middle one. Don't write "percentile" or "P20". It may be hidden on screen, not from a screen reader. A missing value reads as "ไม่มีข้อมูล".
- **The readout's figure is never read alone:** on every platform it is read with "estimated median", at rest too.
- Never have a screen reader say less caution than the screen shows: the warning and the assumptions are read too.
- Hide the gridlines, the axis labels, the rule and the dot from screen readers. Keep the legend readable.
- Don't put the readout in a live region: the slider already says each period.
- **Large text:** the readout wraps, the value under the period, and is never cut. The Y column widens and the plot keeps 160. The target label may wrap: keep the line at its value and let the label grow upward. An Empty text that needs more room makes the plot taller.

## Example

One way to write it, not the only one. The figures are made up, and the warning's wording is to be confirmed by Compliance.

```html
<figure class="range-area-chart">
  <p class="readout"><span>ปี 2578</span> <span class="visually-hidden">ค่ากลางโดยประมาณ</span> <strong>12,450,000.00 ฿</strong></p>
  <div class="plot">
    <svg role="img" aria-label="ประมาณการมูลค่าแผน ณ ปี 2578 ค่ากลางโดยประมาณ 12,450,000 บาท …">…</svg>
    <div role="slider" tabindex="0" aria-label="เลือกปี"
         aria-valuemin="2569" aria-valuemax="2578" aria-valuenow="2578"
         aria-valuetext="ปี 2578 ค่ากลางโดยประมาณ 12,450,000.00 บาท"></div>
  </div>
  <table class="visually-hidden">
    <caption>ประมาณการมูลค่าแผน (บาท)</caption>
    <tr><th scope="col">ปี</th><th scope="col">ผลจำลอง 5% ต่ำกว่าค่านี้</th><th scope="col">20% ต่ำกว่าค่านี้</th>
        <th scope="col">ค่ากลางโดยประมาณ</th><th scope="col">80% ต่ำกว่าค่านี้</th><th scope="col">95% ต่ำกว่าค่านี้</th></tr>
        <tr><th scope="row">2578</th><td>7,500,000</td><td>9,750,000</td>
        <td>12,450,000</td><td>14,900,000</td><td>17,900,000</td></tr>
  </table>
</figure>
<p>การลงทุนมีความเสี่ยง ผู้ลงทุนควรศึกษาข้อมูลก่อนตัดสินใจลงทุน</p>
```

## Check your build

- [ ] Every colour comes from a token on this page, with no hex in the component.
- [ ] The bands meet with no gap or overlap, and no curve goes past its data.
- [ ] Nothing on screen or read aloud says the user will get an amount, or that the worst case is a minimum.
- [ ] The assumptions and the risk warning are on the screen, in words Compliance has approved.
- [ ] A missing value leaves a gap, never a drop to 0.
- [ ] A screen reader gets the passage and the table without scrubbing.
- [ ] Scrolling the page with a finger on the plot works, and so do the keys.
- [ ] Nothing under the chart moves when the data arrives.
- [ ] With reduced motion, nothing wipes or fades in.
- [ ] With text at 200%, the value is whole and no label overlaps.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-axis` | `Chart/chart-axis` | Navy/25A `#01172b40` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--chart-band-downside` | `Chart/chart-band-downside` | Green/110 `#00d060` | Green/130 `#00a24b` | Green/145 `#007f3b` | Green/145 `#007f3b` |
| `--chart-band-normal` | `Chart/chart-band-normal` | Green/60 `#66f1a6` | Green/145 `#007f3b` | Green/160 `#005c2b` | Green/160 `#005c2b` |
| `--chart-band-upside` | `Chart/chart-band-upside` | Green/20 `#ccfae1` | Green/160 `#005c2b` | Green/175 `#003a1b` | Green/175 `#003a1b` |
| `--chart-gridline` | `Chart/chart-gridline` | Navy/12A `#01172b1f` | White/15A `#ffffff26` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--chart-median` | `Chart/chart-median` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--chart-neutral` | `Chart/chart-neutral` | Navy/55 `#737f8a` | Grey/40 `#99999e` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **The name "Worst case".** The line is the 5th percentile, and results can be lower. This draft keeps the design's name and says what it is in the passage and the table. The name, and the Thai name in the legend, should be checked with Compliance.
2. **The top of the scale.** The design shows three labels, not how the top is chosen. This draft rounds up to the numbers above, the same as the Bar chart.
3. **Missing data and a single period.** The design draws neither. This draft gaps the whole fan, and shows one period as a table only.
4. **Faint marks and the target label.** Some bands and the worst-case line are under 3:1. A low target's label can cross the downside band, about 3:1 in Dark. These are known limits of the design.
5. **X labels on a narrow screen.** This draft drops the middle one when they don't fit.
6. **Skeleton height.** This draft reserves the room of the X labels and the legend.
7. **A failed load.** The design has no error state. This draft reuses the Empty layout with a retry button.
8. **"Estimate" on screen.** The readout shows the median to the satang with no word saying it is an estimate. Should the readout say so, or show a rounded figure? Until then this draft relies on the screen around the chart.
9. **Spacing across.** The design doesn't say how periods are spaced. This draft gives each the same width.
10. **Data that can't be right.** The design doesn't cover a negative value or values out of order. This draft treats both as a failed load.
11. **Marks at the plot's edge.** The design clips what is inside the plot, which halves the lines and the dot at the first and last periods. This draft lets them show past the edge.
