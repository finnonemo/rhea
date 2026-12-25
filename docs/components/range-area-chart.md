# Range area chart

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- To show how a value may turn out over the years as ranges, with the middle estimate: a wealth path to a plan's end date.

## When not to use

- For one series over time with a period selector: Line chart.
- For parts of a total stacked over time: the bands overlap no total.
- For a split of a whole at one moment: [Allocation bar](allocation-bar.md) or Donut.
- For a few values the reader only looks up: a list or a table (HIG: not every dataset needs a chart).

## Placement

- Content, at the column's width, in the page component's scrolling content inside the 16 inset on a phone, as Line chart. Never in the Button dock or a Toolbar. It is designed at 375 and fills a wider host; there is no desktop variant.
- A title above it is host content. The chart's own readout carries the estimate and the time period.
- Keep it simple: one chart answers one question, and a longer series or more detail is a screen the reader opens, not more on the chart (HIG, Charting data).
- **Skeleton**: `State=Skeleton` while the data loads. It hides the legend and the X axis, so content below moves when the data arrives; reserve the room on a screen that cannot move.
- **Focus ring**: the `Plot` is one focus stop, drawn by the host's screen, not by the set.
- **Accessibility**: a chart always has an accessible name and a table of values; a headline above it does not replace them (HIG, Charting data).

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Readout value | A baht figure as Numbers and dates writes it | `12,450,000.00 ฿` | `12.45 ล้าน` | The readout is a figure the reader acts on, and `ล้าน` is kept out of figures |
| Legend | The band's name and its share, from the plan's data | `ปกติ 60%` | `P20–P80` | A percentile is not the reader's word |
| Target label | Name the target and the amount | `เป้าหมาย 10,000,000 บาท` | `เส้นเป้าหมาย` | [Reference line](reference-line.md) |
