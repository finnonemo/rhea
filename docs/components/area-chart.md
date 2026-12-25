# Area chart

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- **Basic**: one value that builds up over time, where the filled area under it says "how much" (a balance, a volume, a cumulative total). The fill is a series' own colour, no meaning of gain or loss.
- **Stacked**: parts of a total over time, where the reader reads both the total and each part (a portfolio's value by asset class).
- **Positive and negative**: a value above and below a baseline that matters, usually zero (a net flow), or the start value of the period (a return against the cost).

## When not to use

- For a price or fund NAV with a period selector, or to compare funds: Line chart. A line with a faint fill is its `Style`'s area, not this chart.
- For a range of outcomes as bands with a median and a target: [Range area chart](range-area-chart.md).
- For values per category and not over time: Bar chart. For a split of a whole at one moment: [Allocation bar](allocation-bar.md) or Donut.
- For more than three stacked series that must be told apart: the colours of the fourth and later series fail the pair check against their neighbours; split into small multiples.

## Placement

- Content, at the column's width, in the page component's scrolling content inside the 16 inset on a phone, as the Line chart. Never in the Button dock or a Toolbar. It is designed at 375 and fills a wider host; there is no desktop variant.
- A title above it is host content. The chart's own readout carries the value and the date.
- Keep it simple and let a finger reveal the detail: the readout and the rule appear only while scrubbing, and a chart past three stacked series is split, not crowded (HIG, Charting data: "Keep a chart simple"). A short headline above it that says what to read (`ยอดสะสมของพอร์ต`) is host text and never replaces the accessible name (HIG: descriptive text "doesn't take the place of accessibility labels"). Use the same chart type and colours for one dataset across screens (HIG: "Maintain continuity").

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Readout date | The date the finger is on, as Numbers and dates writes a short date | `17 มี.ค. 69` | `2026-03-17` | Buddhist era in a Thai UI |
| Readout value | A baht figure with its unit after it; in Positive and negative a change from the baseline shows its sign (`+` above, `-` below) | `+12,450.00 ฿` | `12.45K` | The figure is read and acted on; `K` and `ล้าน` are kept out of figures. The sign is the second cue beside colour |
| Stacked readout | The total of the stack at that date, nothing per series | `1,250,000.00 ฿` | `หุ้น 600,000 / ตราสารหนี้ 400,000` | The Bar chart's Stacked reads the total; the legend names the parts |
| Legend | One entry per series, its name | `หุ้น` · `ตราสารหนี้` · `เงินสด` | `Series 1` | The colour alone names nothing |
| Baseline label | Name the baseline and its value | `ต้นทุน 100,000.00 ฿` | `เส้นฐาน` | [Reference line](reference-line.md) |
