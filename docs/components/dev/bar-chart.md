# Bar chart: specifications

> **Draft, for review.** Build it with any chart library or with plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Bar chart, and what to write in it, is in its usage page. Rules it shares with the other charts are on the [Line chart's page](line-chart.md).
> The tables are generated from the design's own values.

## Choose a Type, Size and Legend

| Need | Use |
|---|---|
| One value in each period or category | Type=Simple |
| Parts that add up to a total, in each category | Type=Stacked, with Legend=Inline |
| Gains and losses, or money in and out | Type=Gain/loss |
| A screen's own chart | Size=Medium |
| A card | Size=Small |

The Y axis and the reference line are off unless the screen turns them on.

## Anatomy

```
Readout                its row is always there; its words show only while scrubbing
  Label                the column's X label
  Value                the column's value; Stacked: its total
Chart
  Y axis               optional: three labels, at the top, middle and base gridlines
  Plot                 gridlines, one column a category, the zero or base line
    Reference line     optional: a line at one value, with its label above the right end
    Scrubber rule      while scrubbing
  X axis               one label a column, centred under it
Legend                 Stacked
```

The chart has no title and no axis titles. The screen's heading names what is shown and its unit.

## Color

![Simple, Stacked, Gain/loss and scrubbing Bar charts in Light and Dark, with the tokens of the bars, the lines and the text](pictures/bar-chart-color.png)

| Part | Colour |
| --- | --- |
| **Bar**, Simple | Categorical 01 (`--categorical-full-01`): `--chart-line-01` |
| **Bar above zero**, Gain/loss | `--chart-positive` |
| **Bar below zero**, Gain/loss | `--chart-negative` |
| **Gridlines** and the **scrubber rule** | `--chart-gridline` |
| **Base line** and **zero line** | `--chart-axis` |
| **Reference line** | `--chart-axis` |
| **Axis labels**, **Readout label**, **Empty text**, **Reference line label** | `--text-secondary` |
| **Readout value**, **Legend names** | `--text-primary` |
| **Skeleton plot** | `--skeleton-background` |
| **Focus ring** | `--focus` |

**Series order.** A Stacked column takes these from the base up, and every column and the legend keep the same order.

| Series | Token | Colour it takes |
| --- | --- | --- |
| **1** | `--categorical-full-01` | `--chart-line-01` |
| **2** | `--categorical-full-02` | `--chart-line-02` |
| **3** | `--categorical-full-03` | `--chart-line-03` |
| **4** | `--categorical-full-04` | `--chart-line-04` |
| **5** | `--categorical-full-05` | `--chart-line-05` |
| **6** | `--categorical-full-06` | `--chart-line-06` |
| **7** | `--categorical-full-07` | `--chart-line-07` |
| **8** | `--categorical-full-08` | `--chart-line-08` |

- The picture shows three series. With more than eight, add the smallest ones into one "อื่น ๆ" (other) series. **Open question 1**
- **Colour is not the only cue.** A series is also told by its place in the stack, which follows the legend. A loss is also told by being below the zero line.
- In Light, the colours of series 3 and 4 are close to each other. Check that pair in your build. **Open question 2**
- Gridlines and the base line are faint by design. The labels and the readout carry every value.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Readout label** | both | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Readout value** | both | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Axis labels, Reference line label** | both | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Empty text** | both | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Legend names** | both | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Bar charts at Medium and Small, while scrubbing and with a legend, with the plot height, the gaps and the text styles](pictures/bar-chart-size.png)

| Size | Plot height | Between columns | Readout min height | Readout to chart, chart to legend | Y axis to plot | Plot to X labels |
| --- | --- | --- | --- | --- | --- | --- |
| **Medium** | 160 `--spacing-13` | 8 `--spacing-03` | 40 `--spacing-08` | 12 `--spacing-04` | 8 `--spacing-03` | 4 `--spacing-02` |
| **Small** | 96 `--spacing-12` | 4 `--spacing-02` | 32 `--spacing-07` | 8 `--spacing-03` | 8 `--spacing-03` | 4 `--spacing-02` |

- In px, with the token's name in code where it has one.
- The chart fills its container's width. The plot keeps its height at every width.
- Columns share the plot's width equally. The gap between them is fixed, and each bar fills its column.
- A bar has a radius of 4, with 60% corner smoothing where the platform has it, on the end away from zero only. In a stack, only the top segment that is drawn has it. Segments touch, with no gap.
- Gridlines: at the top, middle and base, 2 wide, dash `4 4`, round caps.
- The base line, or the zero line on Gain/loss, is solid and 1 high.
- The scrubber rule is like a gridline, upright, the full height of the plot, through the middle of the column.
- The reference line is 2 wide, dash `4 4`, round caps, across the plot. Its label is 4 above it, 4 in from the right end. It is drawn over the bars.
- Legend: names in a row that wraps, 16 apart, each 8 after its square mark. It takes no tap.
- In a right-to-left language, mirror the order of the columns and put the Y axis on the right.

## From data to drawing

**Baseline and scale**

- **The scale always starts at zero.** Never cut the axis, and never start it at the smallest value.
- **Simple and Stacked:** zero is the base of the plot. The top is a round number at or above the largest value, or the largest total of a stack. The middle is half of the top.
- **Gain/loss:** zero is in the middle, and the two halves have the same scale. The top is a round number at or above the largest amount, gain or loss, and the base is the same number with a minus. A chart with only gains keeps the zero line in the middle.
- **A round number** is 1, 1.2, 2, 2.5, 4, 5, 6, 8 or 10, times a power of ten. **Open question 3**
- A reference value counts too: the scale always reaches it.
- Bar height = the amount without its sign ÷ the top × the height from zero to the top.

**Zero, small and missing**

| The value | The plot shows | The readout and the table say |
|---|---|---|
| Above or below zero | a bar, at least 1 high | the value |
| Exactly zero | no bar | "0 บาท" |
| Missing | no bar | "ไม่มีข้อมูล" (no data) |

- Never draw a missing value as zero, and never fill it in from its neighbours. Its column and its X label stay.
- In the plot, zero and missing look the same. **Open question 4**
- A bar shorter than 4, or narrower than 8, takes a smaller radius so that it keeps its shape.
- One value is one wide column. Show a number with a label instead of a chart. **Open question 5**
- Round only the words. Bar heights come from the full value.

**Negative values** belong to Gain/loss. Simple and Stacked hold zero or more: a series that can be below zero can't be stacked.

**Order**

- Periods run from the oldest on the left to the newest on the right.
- Categories with no order of their own keep the order the screen gives, the same each time.
- A stack keeps series 1 at the base in every column, even when another series is larger there.

**Grouped bars** (bars side by side in one category) are not in this design. If a screen needs them, this draft puts the series from left to right in series order, with the same colours, 1 apart inside a group, and the column gap between groups. **Open question 6**

**More columns**

The gap stays 8 (Medium) or 4 (Small), and the bars get narrower. With 343 of plot and no Y axis:

| Columns | Bar width, Medium | Bar width, Small |
|---|---|---|
| 6 | 50.5 | 53.8 |
| 12 | 21.3 | 24.9 |
| 21 | 8.7 | 12.5 |

- **Labels:** when neighbouring X labels would touch, show every second or third one, and always the newest. Never shrink, turn or cut a label.
- **Bars:** keep each at least 8 wide, room for its two round corners. When it would be narrower, group into longer periods (months into quarters) or show a shorter span. **Open question 7**

## States

![A Bar chart with data, while scrubbing, empty and loading, in Light and Dark](pictures/bar-chart-states.png)

| State | What shows | What goes |
|---|---|---|
| Data | bars, gridlines, labels | the readout's words |
| Scrubbing | the same, with the rule and the readout | nothing; no bar is dimmed |
| Empty | gridlines, X labels and "ไม่มีข้อมูลในช่วงนี้" in the middle | bars, the readout's words, the reference line |
| Skeleton (loading) | a block in the plot's place | gridlines, labels, legend, reference line |

- The readout row and the plot keep their height in every state.
- The loading look drops the X labels and the legend, so as designed the chart is shorter then: by 22, and by 36 more with a legend at Medium (32 at Small). This draft keeps their space empty in code, so that nothing moves when data arrives. **Open question 10**
- A chart whose values are all zero or missing still has periods: draw it as Data, not Empty.
- A failed load has no look of its own. The screen says so and offers to try again. **Open question 8**

## Behaviour

| Input | What happens |
|---|---|
| Drag sideways on the plot, or press and hold about 0.2 s | scrubbing starts: the rule goes to the nearest column and follows the finger |
| Swipe up or down on the plot | the page scrolls |
| Lift the finger | the rule and the readout's words go; no column stays chosen |
| Pointer | hover starts it and the rule follows; leaving the plot ends it |
| Tab, then Left and Right arrows | moves one column; Home and End go to the first and last |
| Escape | ends scrubbing |

- The whole plot is the touch target. A finger in a gap takes the nearest column. A tap on one bar does nothing more.
- On the web, set `touch-action: pan-y` on the plot, so that the page still scrolls, and end scrubbing on `pointercancel`.
- A screen that doesn't want the gesture leaves it off and keeps the Data state. Keep the table of values then.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Bars grow from zero when data arrives | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| New data replaces the bars: their heights move | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| Skeleton to data: crossfade | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The rule and readout follow the finger | no delay | the same |

Give one selection haptic when scrubbing starts, as on the Line chart, and none for each column.

## Figures

- The value in the readout is in full, with its unit: "8,500 บาท". Y labels may be short: "10K".
- On Gain/loss, give the sign: "+5,000 บาท", "-3,200 บาท". The minus sign is a hyphen-minus.
- X labels are short enough for a column: a month "ม.ค.", a quarter "Q1". Where years show, use the Buddhist era in Thai.
- Past values don't say what comes next. Don't extend the bars into the future or add a forecast. Where a screen needs a risk warning, Compliance gives its words.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| The picture | `role="img"` on the plot | image with `AXChartDescriptor` | image |
| Name | `aria-label`: one sentence with the main finding | the same | content description |
| Moving through columns | a separate `role="slider"` over the plot | adjustable while scrubbing | actions for the earlier and the later column |
| What is read at a column | `aria-valuetext`: "เม.ย. 8,500 บาท" | the same | the same |
| Table of the data | a `<table>`, visually hidden or behind a "ดูตาราง" control | the chart descriptor | a list the user can open |

- Write the name from the data, for example "ยอดออมรายเดือน 6 เดือน: สูงสุด เม.ย. 8,500 บาท ต่ำสุด ม.ค. 4,000 บาท". Add the reference line's label when it shows.
- The table has every column and, on Stacked, every series and the total. It is the only place a single segment's value is read, so never leave it out. Add the reference line as a row.
- Hide the bars, gridlines, axis labels, legend marks and the rule from the screen reader.
- The plot is one focus stop, with a 2 ring around it.
- Don't announce the same column twice: while the slider has focus, `aria-valuetext` speaks. For a pointer or a finger, the readout may be an `aria-live="polite"` region. **Open question 9**
- **Large text:** the readout row grows, and the value moves under the label when both don't fit. Labels grow and thin out. The plot keeps its height.
- **Reduced motion:** nothing grows or tweens.

## Example

One way to write it, not the only one. It draws three months on a top of 10,000.

```html
<figure class="bar-chart">
  <svg viewBox="0 0 343 160" role="img" aria-label="ยอดออมรายเดือน 3 เดือน: สูงสุด มี.ค. 8,000 บาท">
    <line class="gridline" x1="0" y1="1" x2="343" y2="1"/>
    <line class="gridline" x1="0" y1="80" x2="343" y2="80"/>
        <path class="bar" d="M0 159 V99 q0-4 4-4 H105 q4 0 4 4 V159 Z"/>
    <path class="bar" d="M117 159 V68 q0-4 4-4 H222 q4 0 4 4 V159 Z"/>
    <path class="bar" d="M234 159 V36 q0-4 4-4 H339 q4 0 4 4 V159 Z"/>
    <line class="base" x1="0" y1="159.5" x2="343" y2="159.5"/>
  </svg>
  <table class="visually-hidden">
    <caption>ยอดออมรายเดือน</caption>
    <tr><th>ม.ค.</th><td>4,000 บาท</td></tr>
    <tr><th>ก.พ.</th><td>6,000 บาท</td></tr>
    <tr><th>มี.ค.</th><td>8,000 บาท</td></tr>
  </table>
</figure>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Every axis starts at zero.
- [ ] A missing value shows no bar and reads as no data, never as 0.
- [ ] A negative value goes down from a zero line in the middle.
- [ ] Every column has its series in the same order, and so does the legend.
- [ ] A finger can scroll the page from the plot, and dragging sideways scrubs.
- [ ] Nothing moves when data arrives or when scrubbing starts.
- [ ] With 12 columns at 343, no label touches another.
- [ ] A screen reader says the finding, then each column, and can reach the table.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-axis` | `Chart/chart-axis` | Navy/25A `#01172b40` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--chart-gridline` | `Chart/chart-gridline` | Navy/12A `#01172b1f` | White/15A `#ffffff26` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--chart-line-01` | `Chart/chart-line-01` | Violet/105 `#643ebe` | Violet/50 `#b5a3e1` | Violet/65 `#9f87d8` | Violet/65 `#9f87d8` |
| `--chart-line-02` | `Chart/chart-line-02` | Blue/135 `#009eda` | Blue/65 `#8de0ff` | Blue/95 `#59d1ff` | Blue/95 `#59d1ff` |
| `--chart-line-03` | `Chart/chart-line-03` | Teal/155 `#1d5a4b` | Teal/100 `#46c3a4` | Teal/130 `#2d8c75` | Teal/120 `#34a085` |
| `--chart-line-04` | `Chart/chart-line-04` | Magenta/145 `#9d0651` | Magenta/105 `#f6248d` | Magenta/100 `#f73294` | Magenta/130 `#c80867` |
| `--chart-line-05` | `Chart/chart-line-05` | Red/85 `#f85151` | Red/55 `#fb8e8e` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--chart-line-06` | `Chart/chart-line-06` | Red/170 `#560303` | Red/95 `#f73c3c` | Red/120 `#e50909` | Red/85 `#f85151` |
| `--chart-line-07` | `Chart/chart-line-07` | Green/145 `#007f3b` | Green/70 `#4dee97` | Green/40 `#99f5c4` | Green/40 `#99f5c4` |
| `--chart-line-08` | `Chart/chart-line-08` | Indigo/130 `#1110a2` | Indigo/55 `#807ff2` | Indigo/70 `#5d5dee` | Indigo/70 `#5d5dee` |
| `--chart-negative` | `Chart/chart-negative` | Red/125 `#d60808` | Red/70 `#f97070` | Red/115 `#f30909` | Red/115 `#f30909` |
| `--chart-positive` | `Chart/chart-positive` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **More than eight series.** The design has eight colours and doesn't say what comes after. This draft adds the smallest series into "other".
2. **Series 3 and 4 in Light.** The two colours are close and the segments touch. The design has no second cue but order. This draft relies on order, the legend and the table.
3. **The top of the scale.** The design shows example labels, with no rule. This draft takes the round numbers listed above.
4. **Zero and missing look the same.** This draft leaves both without a bar and tells them apart in words. A mark for missing data would need a design.
5. **One or two columns.** The design fills the width, so bars get very wide. This draft shows a number for one value and keeps the design's fill for two or more.
6. **Grouped bars.** Not designed. The order and gaps above are a proposal.
7. **The narrowest bar.** The design doesn't say. This draft keeps 8, which allows 21 columns at Medium and 28 at Small on 343 with no Y axis.
8. **A failed load.** The design has no error look. This draft leaves it to the screen.
9. **Two announcements.** The design makes the readout a live region and the keyboard reads the column too. This draft speaks once.
10. **Height while loading.** The design's loading look is shorter than the chart with data. This draft keeps the full height.
