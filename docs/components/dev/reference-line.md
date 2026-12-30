# Reference line: specifications

> **Draft, for review.** Build it with any chart library or plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Reference line, and what to write in it, is in its [usage page](../reference-line.md).
> The tables are generated from the design's own values.

A dotted line across a chart's plot at one value, such as a target or a limit, with a short label. It is a part of a chart, such as the [Line chart](line-chart.md), and never stands alone. A chart has at most one.

## Choose the Label position

| Need | Use |
|---|---|
| Most charts | Label position=Right: the label above the line's right end |
| A chart built for it, such as the Area or Range area chart, or a right end taken by the data | Label position=Left |

## From data to drawing

- The line's height comes from its value, on the chart's own scale. The scale is the chart's: see [Scale and axis ticks](line-chart.md#scale-and-axis-ticks).
- The line spans the plot's whole width.
- Keep the value inside the chart's range, with at least 22 above the line for the label. On a short plot, widen the range upwards until it fits. **Open question 1**
- A value that isn't known draws no line and no label. Zero is a value like any other.
- The label says the line's name and its value. On a chart with no Y axis it is the only place the number shows.
- The line stays when the data has a gap under it.

## Anatomy

```
Plot
  Gridlines
  Bars or series
  Reference line
    Label              above the line, at one end; one line
    Line               the width of the plot
  Scrubber             drawn over the reference line
```

![The reference line in a chart with its label at the right, with its label at the left, and under the scrubber's rule](pictures/reference-line-chart.png)

## Color

![A chart with a reference line in Light and Dark, with the tokens of the line and the label](pictures/reference-line-color.png)

| Part | Token |
| --- | --- |
| **Line** | `--chart-axis` |
| **Label** | `--text-secondary` |

- The line is faint by design. The label carries the name and the number.
- The label has no background.
- Keep the label on. A part can hide it, but then nothing states the value.
- The line is stronger than the dotted gridlines, so the two read apart.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | all | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Use figures of one width, as the chart's other figures.

## Structure and size

![The reference line with its label at the right and at the left: the gap to the line, the inset and the text style](pictures/reference-line-size.png)

| Line width | Label to line | Label inset, at its end | Room above the line |
| --- | --- | --- | --- |
| 2 `--sizing-stroke-selected` | 4 `--spacing-02` | 4 `--spacing-02` | 22 |

- In px, with the token's name in code where it has one.
- The line is dotted: dash `4 4`, round ends.
- The label's bottom edge is 4 above the line. The label ends 4 inside the plot.

## Figures

Write the value as the rest of the screen does, with its unit after: `เป้าหมาย 12.50 ฿`, `เป้าหมาย 15,000 บาท`. Keep the label to a few words. See the chart's [figures](line-chart.md#figures).

## States

| The chart is | The reference line |
|---|---|
| showing data | shows |
| being read | shows, under the scrubber |
| empty, loading or failed | hidden |
| a comparison (Line chart) | not offered |

It has no states of its own.

## Behaviour

- It takes no touch, pointer or focus. A drag or hover on it reaches the plot under it: on the web, `pointer-events: none`.
- The label never wraps or gets cut. Keep it short enough for the narrowest plot; the longer reason goes in the screen's own text. **Open question 2**
- Where the label would cross the data, move it to the other end. **Open question 3**
- The label never moves off the line, and doesn't shrink on a narrow screen.

| Change | Web and Android | Reduced motion |
|---|---|---|
| The value changes | the line moves in 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |

On iOS use `.snappy`. It appears with the chart's content and gives no haptic.

## Accessibility

- Hide the line and its label from the screen reader, on every platform, so the label isn't read twice.
- Add the label to the chart's [text alternative](line-chart.md#text-alternative): "ราคา 1 ปี: จาก 10.20 เป็น 12.40 บาท เพิ่มขึ้น 21.57% เป้าหมาย 12.50 บาท".
- Add the name and value to the chart's [data table](line-chart.md#data-table).
- It is no focus stop.
- With large text the label grows and stays on one line, and needs more room above the line.
- A target is not a forecast. Don't word the label or the sentence as though the value will be reached.

## Example

One way to write it, not the only one, inside the chart's SVG.

```html
<g class="reference-line" aria-hidden="true">
  <text x="339" y="44" text-anchor="end">เป้าหมาย 12.50 ฿</text>
  <line x1="0" x2="343" y1="53" y2="53" />
</g>
```

In SVG, `y` of a text is its baseline. Here the label's 18 high box ends at 49, 4 above the line at 53, so the baseline is higher, at about 44, and Thai vowels below it stay clear of the line.

```css
.reference-line { pointer-events: none; }
.reference-line line { stroke: var(--chart-axis); stroke-width: 2; stroke-linecap: round; stroke-dasharray: 4 4; }
.reference-line text { fill: var(--text-secondary); font-size: 0.75rem; }
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex.
- [ ] The line sits at its value on the chart's scale.
- [ ] The label is whole, at the smallest width and the largest value.
- [ ] A drag on the line reads the chart.
- [ ] It is hidden while the chart is empty or loading.
- [ ] A screen reader says the name and value once, in the chart's sentence.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-axis` | `Chart/chart-axis` | Navy/25A `#01172b40` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A value near the top or outside the data.** The design leaves the place to the screen. This draft makes the value part of the chart's range and keeps room above it for the label.
2. **A label wider than the plot.** The design says it never wraps and doesn't say what happens then. This draft asks the screen to write it shorter.
3. **A label over the data.** The design draws no background and asks the screen to move the line or shorten the label. A line at a real value can't move, so this draft puts the label at the other end.
