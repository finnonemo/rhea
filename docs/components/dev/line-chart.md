# Line chart: specifications

> **Draft, for review.** Build it with any chart library or plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Line chart, and what to write in it, is in its usage page.
> The tables are generated from the design's own values.

## Choose Type, Style and Size

| Need | Use |
|---|---|
| One price or value over time | Type=Single |
| Up to ten funds, compared by return in % | Type=Compare (Medium and Neutral only) |
| The period ends higher than it began | Style=Positive |
| The period ends lower | Style=Negative |
| Level, or not known | Style=Neutral |
| The page's main chart | Size=Medium |
| A chart in a card | Size=Small |
| The screen picks the period somewhere else | no period selector |

Style belongs to the data of the period. It changes when the user picks another period.

![A Line chart of one series with its period selector, a Small chart in a card, and a comparison of ten funds with a list under it](pictures/line-chart-types.png)

The lines and figures in these pictures are samples drawn by hand. In the comparison they don't match each other or the axis: build yours from the rules below.

## From data to drawing

The design draws sample lines. The rules for turning data into a line are this draft's, where marked.

| Mark | Means |
|---|---|
| Line | the value at each date, joined by straight segments, with no smoothing |
| Area | decoration under the line. It adds no value |
| Gridlines | guides. In a comparison they carry the three axis labels |
| Dot | the data point being read |

- Draw the points in date order, the oldest at the leading edge. Give each expected point, such as each trading day, the same width: the first is at the left edge of the plot, the last at the right. A day the market is closed takes no room. **Open question 1**
- Keep the values as the data gives them. Round only the text you show, never the line's position.

### Scale and axis ticks

**One series** has no Y axis labels and no Y title. The readout gives the value.

- The range runs from the lowest to the highest value of the period. It doesn't have to start at zero, because a line shows direction, not size.
- The highest value sits 15% of the plot's height below the top, and the lowest 25% above the base. **Open question 1**
- A value used by a [reference line](reference-line.md) is part of the range, with room above it for its label.
- The plot's base line is its bottom edge. It is **not** zero.

**A comparison** draws each fund's return from the start of the period: `(value ÷ first value − 1) × 100`.

- The Y axis is at the right of the plot, with three labels: `+M%` at the top, `0%` in the middle and `-M%` at the base.
- M is the first of 1, 2, 5, 10, 20, 50, 100 and so on that is at least the largest return, up or down. The axis stays the same on both sides of 0%, even when every fund is on one side. **Open question 1**
- A value `r` is at `y = H ÷ 2 − (r ÷ M) × (H ÷ 2 − 1)` from the top of a plot `H` high.
- Every line starts at 0%, at the start of the period.
- A fund that starts later than the period starts its line at 0% on its first date, and its return counts from there. **Open question 2**

### X axis

For every chart with time along the X axis: three labels, naming the first, middle and last points of the plot, aligned to the start, the centre and the end. A longer period doesn't add labels; write them shorter.

### Missing, single and level data

| Data | Draw |
|---|---|
| A value is missing | a break in the line and in the area. Never a zero, and never a line across the gap |
| One point between two gaps | a dot 4 across, twice the width of the line |
| Only one point in the period | the same dot in the middle of the plot, Style=Neutral. **Open question 2** |
| Every value the same | a level line in the middle of the plot |
| A negative value | the same rules; the range goes below zero |
| No data at all | the Empty state |
| A very large number of points | you may thin them for drawing, but keep the first, the last, the highest, the lowest and every gap |

## Anatomy

```
Line chart             the width of its container, no fill, no padding
  Readout              date and value of the point being read; keeps its room at rest
  Plot                 the touch area
    Gridlines          dotted lines, and the solid base line
    Area               one series only; none when Neutral
    Line               one, or up to ten
    Reference line     optional; one series only
    Scrubber           rule and dot, while the user reads a point
    Empty text         Empty state only
  Y axis               comparison only, at the right of the plot
  X axis               three labels
  Legend               comparison only: one row a fund
  Period selector      optional
```

- The [Reference line](reference-line.md) is a dotted line across the plot at one value, with a label. It is off unless the screen turns it on.
- The period selector is a [Segmented control](segmented-control.md), `Size=Small`, with `1D 1W 1M 3M 6M YTD 1Y 3Y MAX`.
- The legend's rows are [List items](list-item.md): a short line in the fund's colour, the fund's name, and its return with a sign.
- A title and a headline value above the chart are the screen's, not part of it.

## Color

![A Line chart being read when Positive, Negative and Neutral, and a comparison of ten funds, in Light and Dark, with the tokens of the lines, the areas, the gridlines and the texts](pictures/line-chart-color.png)

| Style | When | Line | Scrubber dot | Area, at the top of its gradient |
| --- | --- | --- | --- | --- |
| **Positive** | the period ends higher than it began | `--chart-positive` | `--chart-positive` | `--chart-positive-area` |
| **Negative** | the period ends lower | `--chart-negative` | `--chart-negative` | `--chart-negative-area` |
| **Neutral** | level, or not known | `--chart-neutral` | `--chart-neutral` | no area |

| Part | Token |
| --- | --- |
| **Gridlines**, dotted | `--chart-gridline` |
| **Base line**, and the 0% line of a comparison | `--chart-axis` |
| **Scrubber rule** | `--chart-gridline` |
| **Dot’s ring** | `--layer-01` |
| **Readout value** | `--text-primary` |
| **Readout date**, **axis labels**, **empty text** | `--text-secondary` |
| **Skeleton plot** | `--skeleton-background` |
| **Focus ring** round the plot | `--focus` |

- The area is a gradient from the area token at the line's highest point to fully clear at the base of the plot.
- The line's colour never carries the news alone: see Text alternative. Gridlines and areas are faint by design.
- In a comparison, funds take the colours in the list's order:

| Fund, in list order | Its line, dot and legend mark |
| --- | --- |
| 1 | `--chart-line-01` |
| 2 | `--chart-line-02` |
| 3 | `--chart-line-03` |
| 4 | `--chart-line-04` |
| 5 | `--chart-line-05` |
| 6 | `--chart-line-06` |
| 7 | `--chart-line-07` |
| 8 | `--chart-line-08` |
| 9 | `--chart-line-09` |
| 10 | `--chart-line-10` |

- Ten colours can't be told apart by everyone. The list's order, its names and its figures, and the highlight below, are what tell the lines apart. **Open question 3**

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Readout date** | all | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Readout value** | all | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **X and Y axis labels** | all | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Empty text** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Use figures of one width: `font-variant-numeric: tabular-nums`, or `.monospacedDigit()`.

## Structure and size

![A Medium and a Small Line chart being read, with the plot's height, the gaps between the rows and the text styles](pictures/line-chart-size.png)

| Size | Plot height | Between the rows | Readout row, at least | Line width | Dot, without its ring | Plot to Y axis |
| --- | --- | --- | --- | --- | --- | --- |
| **Medium** | 160 `--spacing-13` | 12 `--spacing-04` | 40 `--spacing-08` | 2 `--sizing-stroke-selected` | 12 `--spacing-04` | 8 `--spacing-03` |
| **Small** | 96 `--spacing-12` | 8 `--spacing-03` | 32 `--spacing-07` | 2 `--sizing-stroke-selected` | 8 `--spacing-03` | no Y axis |

- In px, with the token's name in code where it has one.
- The chart fills the width of its container. On a phone it sits 16 in from the screen's edges; on a wide screen it stays within the content column.
- The rows from the top: Readout, the plot with its X axis, the legend, the period selector.
- Line ends and joins are round.
- Don't let the plot clip the dot or half of the line at its edges.

### Gridlines

**Every chart:** gridlines are horizontal only, with no vertical gridlines, tick marks or axis line beside the labels. A dotted gridline is 2 wide, dash `4 4`, round ends, in the gridline colour. A solid line, 1 wide, in the axis colour marks what values are read from.

**Line chart:**

| Line | Where | Look |
|---|---|---|
| Top | 1 below the top of the plot | 2 wide, dotted: dash `4 4`, round ends |
| Middle | half the plot's height | the same. In a comparison it is the 0% line: solid, 1 wide |
| Base, one series | the bottom edge of the plot | solid, 1 wide |
| Base, comparison | 1 above the bottom edge | dotted, as the top |

The top Y label aligns with the top of the plot, the middle one is centred on the 0% line, and the base one aligns with the bottom.

## Figures

| Figure | Write | Example |
|---|---|---|
| Money | the number, then `฿`, 2 decimals | `12.40 ฿` |
| NAV per unit | 4 decimals | `12.4000 ฿` |
| Return in the legend and the data table | a sign, 2 decimals, `%`; no sign at zero | `+12.50%`, `-1.10%`, `0.00%` |
| Y axis labels | whole percent | `+10%`, `0%`, `-10%` |
| Date in a Thai UI | Buddhist era, short | `30 ก.ย. 69` |
| Time of day | 24-hour | `09.30 น.` |
| X axis labels | the shortest form that names the point | `ก.ค.`, `พ.ย.`, `09.30 น.` |
| No figure | two hyphens, with the unit | `-- ฿` |

The minus sign is a hyphen-minus. Use commas for thousands. Don't shorten to K or M in the readout or the table.

## States

![A Line chart with data, being read, empty and loading, in Light and Dark](pictures/line-chart-states.png)

| State | What shows |
|---|---|
| Data | the line, the labels, the legend in a comparison. The readout row is empty |
| Scrubbing | the rule, the dot and the readout, while the user reads a point |
| Empty | gridlines, the X axis, and a line of text in the middle of the plot, up to two lines: "ไม่มีข้อมูลในช่วงนี้". No line and no reference line. A comparison keeps its legend rows, each with `--%` |
| Loading (Skeleton) | the plot filled with the skeleton colour. No gridlines, labels, line or legend. Keep their room, so that nothing moves when data arrives |
| Failed | not drawn by the design. Show the Empty layout with "โหลดข้อมูลไม่สำเร็จ" and a retry [Button](button.md) under the plot. **Open question 4** |

The period selector stays usable in every state, so that the user can pick another period. There is no Hover, Pressed or Disabled look on the plot.

## Behaviour

### Scrubber

![The plot being read, with its touch area boxed and the dot's size, and a comparison with a dot on each of ten lines](pictures/line-chart-scrubber.png)

**Every chart:** the scrubber is a dotted rule the height of the plot (2 wide, dash `4 4`) centred on the nearest data point. The inputs below, the scrolling and the dismissal hold for every chart that has one.

**Line chart:** a dot sits on the line where the rule crosses it. It has a 2 ring outside it, so it is 16 across on Medium and 12 on Small.

| Input | Starts it | Ends it |
|---|---|---|
| Touch | a sideways drag, or press and hold for 200 ms | the finger lifts |
| Mouse | hover over the plot; a held button keeps it when the pointer leaves | the pointer leaves, or the button lifts outside |
| Keyboard | an arrow, Page, Home or End key on the focused plot | Esc, or focus leaves. **Open question 5** |

- While it moves, the rule and the dot jump from point to point with no animation. Nothing stays pinned after it ends.
- A swipe that starts up or down on the plot scrolls the page. On the web, set `touch-action: pan-y` on the plot. If the system takes the gesture away (`pointercancel`), hide the scrubber.
- The whole plot is the touch area: it is at least 96 high, more than the 48 a target needs.
- Over a gap there is no point to read; go to the nearest point that has a value.
- In a comparison there is one rule and a dot on every line that has a value at that date.

### Readout

**Every chart:**

- One row above the plot. The date is at the start and the value at the end. The row stays in place, so nothing moves when its texts change.
- The row is at least as high as the table says and grows with large text. The value is never cut: it moves under the date when the two don't fit one line.

**Line chart:**

- The texts show only while the user reads a point. Another chart may show them at rest.
- A comparison shows the date alone. The figures stay in the legend rows and don't change.
- The screen may also show the value in its own headline while the user reads a point.

### Period

- Picking a period loads that period's data, and may change the Style.
- The plot keeps its height while it loads.

### Highlight one fund

A tap or click on a legend row highlights that fund: the row shows as selected, the other rows dim, and the other nine lines drop to 20% opacity. No fund is hidden. A second tap on the same row clears it. **Open question 6**

### Narrow and wide

- The plot keeps its height at every width; only its width changes.
- The dot, the line width and the text sizes never shrink.
- When the X labels would touch, drop the middle one first. **Open question 7**
- The Y axis is as wide as its longest label, and the plot takes the rest.
- A long fund name wraps in its row; its figure stays whole.

### Motion and haptics

| Change | Web and Android | Reduced motion |
|---|---|---|
| The line draws in from the leading edge when data arrives | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| A new period replaces the line | 110 ms crossfade, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The line turns from one Style to another | 110 ms, the same curve | the same |
| The scrubber appears and goes | 70 ms fade, the same curve | at once |
| The rule, dot and readout follow the finger | none | the same |
| Loading to data | 110 ms crossfade, the same curve | at once |

- On iOS use `.smooth` for the draw-in and `.snappy` for the rest.
- **Haptics:** one selection tick when a touch starts the scrubber. None for each point and none at the ends.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| The plot | `role="img"` with `aria-label` | an image with `AXChartDescriptor`, for Audio Graphs | an image with a content description |
| Reading points | a separate `role="slider"` element over the plot | adjustable | two custom actions: earlier and later |
| The point read | `aria-valuetext` | the accessibility value | the state description |
| Legend row | a button with `aria-pressed` | a button, selected trait | a button, selected state |

- Put the slider beside the image, not inside it: a screen reader doesn't see what is inside `role="img"`.
- The slider's name says what it does, such as "ดูราคาทีละจุด". Its value text is the date and the value: "30 ก.ย. 69, 12.40 บาท".
- In a comparison, the value text is the date, and the return of the highlighted fund when there is one. **Open question 8**
- Hide the gridlines, the area, the rule, the dot, the axis labels and the readout row from screen readers. Don't make the readout a live region.
- Announce the new text alternative politely when the user picks another period, and when loading ends.
- Never use colour alone. The text alternative says the change in words, and a headline value beside the chart shows its sign.

### Text alternative

One sentence with the main finding, built from the data:

| Chart | Sentence |
|---|---|
| One series | "ราคา 1 ปี: จาก 10.20 เป็น 12.40 บาท เพิ่มขึ้น 21.57%" |
| With a reference line | the same, then its label and value: "เป้าหมาย 12.50 บาท" |
| Comparison | the period, the number of funds, the highest and the lowest return |
| Empty or failed | the text on screen |
| Loading | that the chart is loading |

State what happened. Don't say or suggest what will happen next. If the screen must show a warning beside past performance, its wording comes from Compliance.

### Data table

Every chart also gives its data as a table, hidden from sight or behind a "show table" control. **Open question 9**

- The caption is the chart's text alternative.
- One series: two columns, date and value. A comparison: a date column and one column for each fund, in the legend's order.
- One row for each point, in date order, with the same formats as on screen.
- A missing value is `--`, read as "ไม่มีข้อมูล". Never write 0 for it.
- A reference line's name and value go in the caption.

### Keyboard

| Key | What happens |
|---|---|
| Tab, Shift + Tab | the plot is one stop; then each legend row; then the period selector |
| Left, Right arrow | the point before or after |
| Page Up, Page Down | a tenth of the period back or forward |
| Home, End | the first and the last point |
| Enter or Space on a legend row | highlights the fund, or clears it |
| Esc | hides the scrubber |

The first key press starts at the last point. The focused plot has a 2 ring round it in the focus colour.

### Large text

The readout and the labels grow, and the plot keeps its height. The period selector follows [its own rules](segmented-control.md). Legend rows grow with their text.

## Example

One way to write it, not the only one.

```html
<figure class="line-chart">
  <div class="readout" aria-hidden="true"></div>
  <div class="plot">
    <svg role="img" aria-label="ราคา 1 ปี: จาก 10.20 เป็น 12.40 บาท เพิ่มขึ้น 21.57%">…</svg>
    <div class="scrubber" role="slider" tabindex="0" aria-label="ดูราคาทีละจุด"
         aria-valuemin="0" aria-valuemax="251" aria-valuenow="251"
         aria-valuetext="30 ก.ย. 69, 12.40 บาท"></div>
  </div>
  <table class="visually-hidden">…</table>
</figure>
```

```css
.plot { position: relative; block-size: 160px; touch-action: pan-y; }
.plot svg { inline-size: 100%; block-size: 100%; overflow: visible; }
.scrubber { position: absolute; inset: 0; }
path.series { fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; vector-effect: non-scaling-stroke; }
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A missing value leaves a break, never a zero or a line across it.
- [ ] One point, a level series and no data each draw as the table says.
- [ ] The dot sits on the line at the first and last points and isn't clipped.
- [ ] Scrolling the page with a finger on the plot works.
- [ ] Arrows, Page Up, Page Down, Home, End and Esc work on the focused plot.
- [ ] A screen reader says the sentence, and each point as the user moves.
- [ ] The data table holds the same figures as the chart.
- [ ] With text at 200%, nothing is cut and the value is whole.
- [ ] With reduced motion, the line doesn't draw in.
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
| `--chart-line-09` | `Chart/chart-line-09` | Magenta/90 `#f8479f` | Magenta/30 `#fdc2df` | Magenta/55 `#fb8ec4` | Magenta/55 `#fb8ec4` |
| `--chart-line-10` | `Chart/chart-line-10` | Yellow/150 `#919605` | Yellow/120 `#e7f007` | Yellow/135 `#bcc306` | Yellow/135 `#bcc306` |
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

1. **The scale.** The design draws sample lines and doesn't say how the range is chosen or how points are spaced along X. This draft gives the range of the data, 15% of room above and 25% below, equal width for each expected point, and a comparison axis that is the same on both sides of 0%.
2. **Short data.** The design doesn't say how one point or a fund with a shorter history looks. This draft draws a dot, and counts a late fund's return from its first value.
3. **Telling ten lines apart.** The lines have no labels and no other mark than colour. This draft relies on the list and the highlight. A label at each line's end may be needed.
4. **Failed.** The design draws no failed state. This draft uses the empty layout with a message and a retry button.
5. **Leaving the scrubber.** The design covers a finger. This draft adds Esc and loss of focus for keyboards.
6. **Clearing a highlight.** The design doesn't say. This draft clears it on a second tap.
7. **Narrow screens.** The design says the screen picks labels that fit. This draft drops the middle one when they don't.
8. **Reading a comparison.** The design doesn't say what is read at a point. Ten returns in one value would be too long, so this draft reads the date and the highlighted fund.
9. **The data table.** The design doesn't include one. This draft asks for it, because a sentence can't give every value.
