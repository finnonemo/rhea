# Reference line

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- To mark one value the data is compared with, such as a price target, a goal or a limit, on the Line chart or the Bar chart.
- One line per chart, with a label that names the line and its value.

## When not to use

- For the chart's own gridlines or zero line: they are part of the chart and stay in `chart-gridline` and `chart-axis`.
- For a vertical line at a date or category (a vertical `dataX` line in CDS): left out.
- For a marker on a progress amount: that is [Progress bar](progress-bar.md).

## Placement

- Inside a chart's `Plot`, switched on by the chart's `Reference line` boolean. A host never places it on its own.
- The line spans the plot, and its label sits above its right end, or its left end with `Label position=Left` (the [Range area chart](range-area-chart.md), whose Y labels are on the right). The instance fills the plot, and the host places the line by overriding the nested `Container`'s `Padding top`: the line's distance from the plot's top is the nested `Container`'s `Padding top` + 22 (the label row 18 + the gap 4; with `Show label` off, + 0). In code the host draws the line from the value. The Line chart has no Y labels, so the label is also how the reader gets the number.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | Name the line and give its value, in one short line | `เป้าหมาย 12.50 ฿` | `เส้นอ้างอิง` | A chart with no Y labels (the Line chart) shows the value only here, and "reference line" names the drawing, not what it marks |
| Label | The value as the rest of the screen writes it, with its unit after | `เป้าหมาย 15,000 บาท` | `Target = 15000` | One way to write a figure |
| Label | Keep it to a few words: it never wraps | `เป้าหมาย 15,000 ฿` | `ราคาเป้าหมายที่นักวิเคราะห์ส่วนใหญ่คาดว่าจะถึงในปีหน้า` | A line of twelve-point text over the plot cannot hold a sentence; put the reason in the host's text |
