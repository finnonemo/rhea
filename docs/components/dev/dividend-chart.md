# Dividend chart: specifications

> **Draft, for review.** Build it with any chart library or with plain SVG: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Dividend chart, and what to write in it, is in its [usage page](../dividend-chart.md). Rules it shares with the other charts are on the [Line chart's page](line-chart.md).
> The colour and type tables are generated from the design's own values.

It shows the dividends received in each month, January to December, for up to five years. **It shows the past.** A month that paid before says nothing about what will be paid.

## Choose a chart, a Type and a Size

| Need | Use |
|---|---|
| Which months paid, and which paid most | Dividend chart, Type=Heatmap (the first choice) |
| The shape of each year, by bar height | Type=Year rows, from two years |
| The latest year beside the earlier ones | Type=Focus year, from three years |
| Baht and percentage of the invested amount at once | Dividend bar chart. **Interim:** it is to be replaced by the Heatmap |
| Under about 690 wide | Size=Small: the months scroll sideways |
| From about 690 wide | Size=Large: all twelve months |

Use one type for the same data on every screen. With one year of data, use the Heatmap.

## Anatomy

```
Readout                 the year's total; with a month selected, that month's
  Label, Value
Year rows               latest year on top (Heatmap, Year rows)
  Year, 12 months, Amount
  Month labels          under the rows
Legend                  Heatmap: Less, five steps, More with the largest amount, paid nothing, no data (optional)
No payout key           Year rows, Focus year
```

Focus year is one plot with a Y axis, one column a month and a legend: the latest year, the earlier years' range and their average. With a month selected, the legend becomes each year and its amount.

The Dividend bar chart has a readout, two axis titles, a baht axis on the left, a percent axis on the right, five bars a month, one a year, and a key with each year's amount and percentage.

## Color

![Heatmap, a selected month, Year rows and Focus year in Light and Dark, with the tokens of their parts](pictures/dividend-chart-color.png)

### Heatmap levels

A month's level comes from the largest month on the chart, over all the years shown: `level = ceil(amount ÷ largest month × 5)`.

| Level | Share of the largest month | With a largest month of 4,800 ฿ | Fill |
| --- | --- | --- | --- |
| **Paid nothing** | 0 | 0 | `--dividend-payout-none` |
| **1** | over 0, up to 20% | up to 960 | `--dividend-payout-01` |
| **2** | over 20%, up to 40% | over 960, up to 1,920 | `--dividend-payout-02` |
| **3** | over 40%, up to 60% | over 1,920, up to 2,880 | `--dividend-payout-03` |
| **4** | over 60%, up to 80% | over 2,880, up to 3,840 | `--dividend-payout-04` |
| **5** | over 80% | over 3,840 | `--dividend-payout-05` |
| **No data** | not known | not known | none, with a 1 line in `--chart-gridline` |

- **A shade compares months on one chart only.** The same shade on another chart is another amount.
- One very large month pushes the others into the low levels. Don't change the rule to hide this.
- The ramp runs from pale to deep **in Light and in Dark**. Don't turn it round in Dark: there, the smallest payouts are the brightest cells.
- The shade says how much, never which year.

### Other parts

| Part | Token |
| --- | --- |
| **Latest year**: its label and amount; **readout value**; **Focus year legend** | `--text-primary` |
| **Every other label and amount**, readout label, keys, Empty text | `--text-secondary` |
| **Selected month label**, every type and the bar chart | `--text-primary` |
| **Selected month**, Heatmap: a 2 outline round its column | `--text-primary` |
| **Selected month**, other types: a band behind its column | `--chart-gridline-subtle` |
| **Latest year bar**, Year rows and Focus year | `--chart-line-08` |
| **Earlier years bars**, Year rows | `--chart-neutral` |
| **Earlier years range**, Focus year | `--chart-not-classified` |
| **Earlier years average**, Focus year: a line 2 high | `--text-primary` |
| **No payout dot** | `--chart-neutral` |
| **Gridlines**, **No data outline** | `--chart-gridline` |
| **Base line**, axis lines of the bar chart | `--chart-axis` |
| **Skeleton** | `--skeleton-background` |
| **Focus ring** | `--focus` |

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Readout label** | both | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Readout value** | both | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Year, months, axis labels, keys** | both | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Year amount, Focus year legend** | both | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Empty text** | both | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The three types at Size=Large and the Heatmap at Size=Small, with row heights, cell size and gaps](pictures/dividend-chart-size.png)

| Part | Heatmap | Year rows | Focus year |
| --- | --- | --- | --- |
| **Plot height** | 28 a year | 36 a year | 160 |
| **Between years**; in Focus year, plot to months | 2 | 12 | 4 |
| **Between months** | 2 | 2 | 4 |
| **Year, months and amount apart** | 8 | 8 | Y axis to plot 8 |
| **Month width**, Size=Small | 48 | 48 | 48 |
| **Year column, amount column** | 32, 56 | 32, 56 | Y axis 28 |
| **Corner radius** | 4, all corners | 4, top corners | 4: bar top, range all corners |

- In px. The readout row is at least 40 high, with 12 under it and above the legend.
- **Size=Large** shares the width between twelve months. **Size=Small** keeps each month 48 wide and scrolls them. The years, the amounts and the Y axis stay still.
- Small opens at January. Keep a selected month in view. Month labels scroll with their columns: never shrink them.
- The amount column takes the width of the widest amount on the chart, at least 56.
- Legend steps are 20 × 8, 2 apart, radius 2. The no payout dot is 4 across. The base line is 1 high. Gridlines are 2 wide, dash `4 4`, round caps.
- Year rows: a bar stops 2 short of its column at each side, so neighbouring bars are 6 apart.
- Focus year: the latest year's bar is 9 wide, in the middle of its column. The range fills the column but 1 at each side.
- In a right-to-left language, mirror the order of the months and swap the year and amount columns.

## From data to drawing

### Paid, paid nothing, no data

![A Heatmap with months that paid, months that paid nothing, and three months with no data](pictures/dividend-chart-missing.png)

| The month | Data | Heatmap | Year rows, Focus year, bar chart | Words |
|---|---|---|---|---|
| Paid | an amount over 0 | a level, 1 to 5 | a bar | the amount |
| Passed and paid nothing | 0 | grey fill | a grey dot above the base line | "ไม่จ่ายปันผล" |
| Not yet come, before the first investment, or not known | no value | an outline, no fill | nothing | "ยังไม่มีข้อมูล" |

- **Your data must send these apart.** Never turn a missing month into 0. **Never colour a month grey before it has passed:** it reads as "paid nothing".
- Turn the no data key on when any cell has no data.
- The Focus year dot is for the latest year only.
- A bar is at least 1 high for an amount over 0. **Open question 1**

### Scales

- **Year rows:** all years share one scale. A full row is the largest month on the chart.
- **Focus year:** the Y axis starts at 0 and ends at a round number at or above the largest month, with a label at the top, middle and base.
- **Range and average:** the lowest, highest and mean of the earlier years for that month. A year that paid nothing counts as 0. A year with no data is left out. **Open question 2**
- **Bar chart:** one scale from 0 for both axes. The percentage is the amount ÷ the invested amount. Draw the percent axis only when the invested amount is the same in all the years shown, and name that amount in its title.

### Order, years and amounts

- Months run January to December. Years run with the latest on top; in the bar chart, the oldest bar is on the left.
- Draw only the years you have. Don't add empty rows to make five.
- An unfinished year keeps its twelve months, and its amount is the total so far.
- The readout has two decimals and ฿ after the figure: "18,200.00 ฿". A year's amount is in whole baht, "18,200". In Thai, years use the Buddhist era: "2569".
- Work out levels and totals from the full values. Round only the words.

## Dividend bar chart (interim)

![The Dividend bar chart in Light and Dark, with data and with a selected month](pictures/dividend-chart-bar.png)

Its readout is the total of **all the years shown**, and with a month selected, that month in all of them. The key under the chart has each year's amount and percentage.

Its colours say **which year**, not how much. Don't copy this use of the colours to another chart.

| Bar, from the left | Fill |
| --- | --- |
| **Oldest year** | `--dividend-payout-01` |
| **2nd** | `--dividend-payout-02` |
| **3rd** | `--dividend-payout-03` |
| **4th** | `--dividend-payout-04` |
| **Latest year** | `--dividend-payout-05` |

- Size=Large is 54 a month, with bars 8 wide, on a plot 200 high. Size=Small is 44 a month, bars 6 wide, plot 160 high. Bars are 1 apart, with a top radius of 2.
- The bars' order is the second cue beside colour, and the key lists the years in the same order.

## States

![The Heatmap with data, with a selected month, empty and loading, and Year rows and Focus year with a selected month, in Light and Dark](pictures/dividend-chart-states.png)

| State | What shows |
|---|---|
| Data | the latest year's total in the readout, each year's total on its row |
| Month selected | the month's label turns to the primary text colour, at the same weight; the month in the readout and each year's amount for it. Heatmap: the column is outlined and nothing dims. Other types: the column is banded and the other months' bars drop to 40% |
| Empty | gridlines, the labels Jan, Jul and Dec, and "ยังไม่มีข้อมูลเงินปันผล". No readout, amounts or legend |
| Skeleton (loading) | one block in place of the rows or plot: 148 high (Heatmap), 236 (Year rows), 160 (Focus year), 208 or 168 (bar chart, Large or Small). No words, labels or legend |

- While loading, keep the whole height of the five-year chart, so that nothing below it moves: 250 (Heatmap), 340 (Year rows), 296 (Focus year), and 421 or 381 (bar chart).
- When the months are known and none paid, it is not Empty: draw them grey, with 0.
- A failed load has no look of its own. The screen says so and offers to try again.
- For a selected month with no data, the readout says "ยังไม่มีข้อมูล" and that year's amount is "–", never 0. **Open question 3**

## Behaviour

| Input | What happens |
|---|---|
| Tap anywhere in a month's column | selects the month; it stays selected |
| Tap the same month again | clears it. **Open question 4** |
| Swipe sideways, Size=Small | scrolls the months; it doesn't select |
| Swipe up or down | the page scrolls |
| Pointer | a click selects, as a tap |
| Tab, then Left and Right arrows | moves a month; a month out of view scrolls in |
| Home, End | January, December |
| Escape | clears the month |

- The touch target is the whole column, never one cell or bar. In the Dividend chart it is at least 48 wide. The Dividend bar chart at Size=Small draws a month 44 wide, under 48. **Open question 7**

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Bars grow from the base line when data arrives | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| Heatmap cells fade in, all together | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | at once |
| A month is selected or cleared: outline or band, and figures | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`, opacity | at once |
| Skeleton to data | 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |

Give one selection haptic when a month is selected or cleared.

## Accessibility

### Reading a cell without telling the shades apart

In Light, the fills for paid nothing, level 1 and level 2 are under 3:1 against the surface. In Dark, the fill for paid nothing is. So **the shade is never the only way to an amount**:

- Each year's total is written on its row.
- Selecting a month writes its amount for every year, and "ไม่จ่ายปันผล" or "ยังไม่มีข้อมูล" in words.
- The arrow keys and a screen reader reach every month the same way.
- A table of every month and year is always there.
- The legend ends with the largest month's amount.

The grey fill and the faint outline can be hard to tell apart. Selecting the month says which it is. **Open question 5**

| | Web | iOS | Android |
|---|---|---|---|
| The picture | `role="img"` | image | image |
| Name | `aria-label`: one sentence | the same | content description |
| Month picker | a separate `role="slider"` over the plot | adjustable, by month | actions for the earlier and the later month |
| What is read | `aria-valuetext`: the month, then each year's amount or words | the same | the same |
| Table of the data | a `<table>`, visually hidden or behind a "ดูตาราง" control | the same data as a list | the same |

- Write the name from the data, in the past tense: the period, the latest year's total and the month that paid most.
- In the table, write "ไม่จ่ายปันผล" and "ยังไม่มีข้อมูล" in the cells, never a blank or 0 for both.
- Hide cells, bars, gridlines, axis labels and legend marks from the screen reader.
- The plot is one focus stop, with a 2 ring around it.
- **Large text:** text grows and nothing is cut. The value moves under the readout label when both don't fit. A row grows with its text, the year and amount columns widen, and a month's column widens to its label, so fewer months show and the rest scroll, at Size=Large too.
- **Forced colours or high contrast:** the shades may be lost. Show the table. **Open question 6**

## Past payouts

- Show only what was received. Don't draw a forecast, an expected month or a next payout, and don't fill a coming month from earlier years.
- In Focus year, call the grey bar the earlier years' range, never an expected range.
- Write in the past tense: "ได้รับ", not "จ่ายทุกเดือนพฤษภาคม".
- A customer's screen also shows the risk warning. Compliance gives its wording and reviews the screen.

## Example

One way to write it, not the only one: three months of one row, with each state.

```html
<figure class="dividend-chart">
  <p>เงินปันผลที่ได้รับ ปี 2569 <strong>4,800.00 ฿</strong></p>
  <div role="img" aria-label="ปี 2569 ถึงเดือน ก.พ. ได้รับเงินปันผล 4,800 บาท จากเดือน ก.พ.">
    <span class="cell none"></span><span class="cell level-5"></span><span class="cell no-data"></span>
  </div>
  <table class="visually-hidden">
    <caption>เงินปันผลรายเดือน ปี 2569</caption>
    <tr><th>ม.ค.</th><td>ไม่จ่ายปันผล</td></tr>
    <tr><th>ก.พ.</th><td>4,800 บาท</td></tr>
    <tr><th>มี.ค.</th><td>ยังไม่มีข้อมูล</td></tr>
  </table>
  <p class="risk-warning">การลงทุนมีความเสี่ยง ผู้ลงทุนควรศึกษาข้อมูลก่อนตัดสินใจลงทุน</p>
</figure>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A month that paid nothing, one with no data and one not yet come are told apart: paid nothing is grey or a dot and reads "ไม่จ่ายปันผล"; the other two have no fill and read "ยังไม่มีข้อมูล".
- [ ] Every amount can be read in words, without seeing a shade.
- [ ] The level rule uses the largest month over all the years shown.
- [ ] No coming month has a fill, a bar or a dot.
- [ ] At Size=Small the months scroll, and the years, amounts and axes stay still.
- [ ] A swipe scrolls and a tap selects.
- [ ] With large text, no amount breaks in the middle.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--chart-axis` | `Chart/chart-axis` | Navy/25A `#01172b40` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--chart-gridline` | `Chart/chart-gridline` | Navy/12A `#01172b1f` | White/15A `#ffffff26` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--chart-gridline-subtle` | `Chart/chart-gridline-subtle` | Navy/5A `#01172b0d` | White/8A `#ffffff14` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--chart-line-08` | `Chart/chart-line-08` | Indigo/130 `#1110a2` | Indigo/55 `#807ff2` | Indigo/70 `#5d5dee` | Indigo/70 `#5d5dee` |
| `--chart-neutral` | `Chart/chart-neutral` | Navy/55 `#737f8a` | Grey/40 `#99999e` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` |
| `--chart-not-classified` | `Chart/chart-not-classified` | Navy/25 `#c0c5ca` | Grey/50 `#7c7c80` | Grey/55 `#636366` | Grey/55 `#636366` |
| `--dividend-payout-01` | `Dividend/payout/01` | Indigo/25 `#c5c5f9` | Indigo/0 `#ffffff` | Indigo/3 `#f8f8fe` | Indigo/3 `#f8f8fe` |
| `--dividend-payout-02` | `Dividend/payout/02` | Indigo/40 `#a3a2f5` | Indigo/12 `#e3e3fc` | Indigo/18 `#d5d5fb` | Indigo/18 `#d5d5fb` |
| `--dividend-payout-03` | `Dividend/payout/03` | Indigo/60 `#7474f1` | Indigo/25 `#c5c5f9` | Indigo/35 `#aeaef7` | Indigo/35 `#aeaef7` |
| `--dividend-payout-04` | `Dividend/payout/04` | Indigo/85 `#3b3aeb` | Indigo/40 `#a3a2f5` | Indigo/50 `#8c8bf3` | Indigo/50 `#8c8bf3` |
| `--dividend-payout-05` | `Dividend/payout/05` | Indigo/130 `#1110a2` | Indigo/55 `#807ff2` | Indigo/65 `#6968ef` | Indigo/65 `#6968ef` |
| `--dividend-payout-none` | `Dividend/payout/none` | Navy/8 `#ebecee` | Grey/60 `#545456` | Grey/75 `#333335` | Grey/75 `#333335` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A tiny bar.** The design doesn't give a smallest height. This draft takes 1, as the Bar chart does.
2. **Range with missing years.** The design doesn't say how a year with no data counts. This draft leaves it out, and says in the legend the years it covers.
3. **A selected month with no data.** The design words only a month that paid nothing. This draft uses "ยังไม่มีข้อมูล" and "–".
4. **Clearing by touch.** The design clears with Escape and doesn't say what a finger does. This draft clears on a second tap.
5. **Grey and outline are both faint.** Telling them apart by sight may be hard, above all in Light. A stronger mark for no data would need a design.
6. **Forced colours.** The design doesn't cover it. This draft shows the table.
7. **A 44 wide month.** The interim bar chart falls short of the 48 touch target on a phone. This draft keeps the drawing as designed; widening each month to 48 in code would fix it, and fewer months would show.
