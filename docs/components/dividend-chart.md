# Dividend chart

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- **Heatmap**: to see which months pay, which pay most, and whether the pattern repeats each year. The first choice. Uber puts a heatmap where data is about distribution, over time or not (Base).
- **Year rows**: to compare the shape of each year, where the height of a bar matters more than spotting a month.
- **Focus year**: to compare the latest year with the range and the average of the four years before it.
- **Bar chart** (`Dividend bar chart`): to read a month in baht and as a percentage of the invested amount at once. Only where the invested amount is the same in all five years, since both axes read the same bar.

## When not to use

- For gains and losses: Bar chart, `Type=Gain/loss`. A dividend is income, not a change in price.
- For one year, or values per category: Bar chart.
- For a value over time, such as a portfolio's value or a fund's NAV: Line chart or [Area chart](area-chart.md).
- To show each fund's share of the dividends: [Allocation bar](allocation-bar.md) or Donut.
- To forecast dividends. The chart shows what was received, and past dividends don't say what will be paid.

## Placement

- In the content, at the column's width, inside the 16 inset on a phone, as the Line chart. Never in the Button dock or a Toolbar.
- One type at a time for the same data. Keep the same type and colours for it on every screen (HIG, Charting data).
- The latest year is the top row in Heatmap and Year rows. In the Bar chart it is the last bar of each month.
- **Select a month** to read it: the readout and each year's amount change from the year's total to that month's. For a month that paid nothing, the readout's value is `ไม่จ่ายปันผล` and each year's amount is 0.
- On a phone use `Size=Small`. Every type and the Bar chart scroll their months sideways, and the years, the amounts and the axes stay still. Month labels never overlap: they scroll with their columns rather than shrink (Base).
- From about 690 wide use `Size=Large`: all twelve months show, so the pattern over the year reads at a glance. Small shows about five.
- A customer-facing screen also shows "การลงทุนมีความเสี่ยง ผู้ลงทุนควรศึกษาข้อมูลก่อนตัดสินใจลงทุน", and Compliance reviews it before use.

## Levels

A month's level comes from the largest month on the chart, over all its years: `level = ceil(amount ÷ largest month × 5)`. With a largest month of 4,800 baht:

| Level | Share of the largest month | Amount |
| --- | --- | --- |
| `None` | nothing paid | 0 |
| 1 | up to 20% | up to 960 |
| 2 | over 20% to 40% | over 960 to 1,920 |
| 3 | over 40% to 60% | over 1,920 to 2,880 |
| 4 | over 60% to 80% | over 2,880 to 3,840 |
| 5 | over 80% | over 3,840 |

The shades compare months on one chart only: the same shade on another chart is another amount. One very large month pushes the rest into the low levels.

## Months without a payout

| The month | Heatmap | Year rows, Focus year and Bar chart |
| --- | --- | --- |
| Paid | `Level` 1 (smallest) to 5 (largest) | a bar |
| Passed and paid nothing | `Level=None`, grey | a grey dot above the base line |
| Hasn't come yet, is before the first investment, or isn't known | `Level=No data`, an outline and no fill | no bar and no dot |

Never colour a month grey before it has passed: the reader takes it as "paid nothing". In the Heatmap, turn on `Show No data key` when any cell is `No data`. Focus year's dot is for the latest year only.

## Fewer than five years

- Draw only the years there are, latest first. Don't fill up to five with empty rows.
- **Heatmap**: works from one year. Turn off `Show Year 2`…`5` for the years without data; the chart gets shorter.
- **Year rows**: from two years.
- **Focus year**: from three years, since a range needs at least two earlier ones. Below that, use the Heatmap.
- An unfinished latest year keeps its twelve months, and its amount is the total so far.

## Empty and loading

- **Empty** (`State=Empty`): no dividend data at all. Gridlines, the month labels and `Empty text`; no readout, amounts or legend. When the months are known and none paid, it isn't Empty: draw the Heatmap with every passed month grey and `0.00 ฿`.
- **Loading** (`State=Skeleton`): one block in the drawing's place, at the height of the five-year chart, so what is below doesn't move when five years arrive.
- A failed load is the screen's to say, with its way to try again. The chart has no error state.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Readout label | What the figure covers: the year at rest, the month once one is selected | `เงินปันผลที่ได้รับ ปี 2569` | `เงินปันผล` | The same row shows a year's total and a month's |
| Readout value | Two decimals and ฿ after the figure, as the other charts | `18,200.00 ฿` | `18.2K` | The figure is read and acted on |
| Year | Buddhist era, four digits | `2569` | `2026` | Numbers and dates |
| Year amount | Whole baht, no unit: the readout above carries it | `18,200` | `18.2K` | The column is narrow |
| No payout | Say that nothing was paid | `ไม่จ่ายปันผล` | `ไม่มีข้อมูล` | Paid nothing and unknown are different |
| No data | A month outside what is known, in the Heatmap's legend | `ยังไม่มีข้อมูล` | `ไม่จ่าย` | It may still pay |
| Empty text | What is missing, one line | `ยังไม่มีข้อมูลเงินปันผล` | `ไม่มีปันผล` | The fund may have paid; we have nothing to draw |
| Legend of the Heatmap | From less to more, ending with the largest month's amount, then the grey key on its own. Whole baht: the largest month on the chart, over all its years | `น้อย` · `มาก 4,800 ฿`, `ไม่จ่าย` | `แย่` · `ดี` | The shade is an amount, not a judgement, and grey is not a small payout |
| Right axis of the Bar chart | Name what the percentage is of | `% ของเงินลงทุน 500,000 บาท` | `%` | A percentage alone can read as a return |
