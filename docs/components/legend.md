# Legend

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- **Naming the series of a chart that shows two or more**, by colour or shape: what a mark's position doesn't say (HIG, Charts: Anatomy). The label stays, since colour alone must not tell series apart (HIG, Charts: Color).
- **A layout for what each series carries**: `Layout=Inline`, names in a wrapping row; `Layout=Column`, one per line, for beside a chart or for long names; `Layout=List`, List item rows with an amount each.
- **A mark for what it names**: `Mark=Line` for lines on one plot, `Mark=Square`, the default, otherwise; `Mark=Pill` is offered, with no rule for when.
- **A tappable legend**: the tapped series takes `State=Selected` and the others `State=Dimmed`. The host sets the row gap to 24 so the 48 targets don't overlap.
- **A value while scrubbing**: `Show value` on, set from the scrubbed point. It is extra detail: nothing a reader must know waits for a touch (HIG, Charts: Best practices); amounts that matter go in `Layout=List`.
- **Loading and Focus**: no Skeleton, the host hides the legend while its chart loads.

## When not to use

- **One series**: the chart's title or header names it.
- **A row that opens a detail**: a [List item](list-item.md) with its `Chevron`.
- **Parts the host already names**, as a label on or beside each one.

## Placement

- **Under the chart** by default, `Layout=Column` beside it. It starts at the leading edge, in line with the chart (HIG, Charts: Best practices, "Align a chart with surrounding interface elements").
- The [Allocation bar](allocation-bar.md) and the Bar chart hold their own. Beside a Donut, the host places it.
- At the content column's width, inside the screen's 16 inset.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| `Label` | Name what the series is, not how it looks | หุ้นต่างประเทศ | เส้นสีม่วง | HIG, Charts: "Describe what the chart's details represent, not what they look like" |
| `Label` | One name for one series on every chart of the same data | หุ้น | ตราสารทุน, where another chart says หุ้น | HIG, Charting data: "Maintain continuity among multiple charts that use the same data" |
