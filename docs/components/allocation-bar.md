# Allocation bar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Allocation bar shows one whole and how it splits: a bar of fixed length, cut into parts as long as their shares, with a legend that names each part (Carbon's proportional Meter; CDS: "part-to-whole"; HIG: bar marks help people "view the relative proportions of various parts in a whole"). It shows the split at one moment. It is static: a tap belongs to a legend row.

## When to use

- **One whole split into 2 to 9 parts**, seen at a glance: a portfolio by asset, an account by holdings and cash.
- **Each part is compared with the whole** (Uber: "compare each group's contribution to the whole instead of comparing groups to each other"): how much of the portfolio is หุ้น, not how หุ้น did against ทองคำ.
- **The split is the point.** Figures nobody needs to compare go in a list or a [Table](table.md) (HIG, Charting data: "Not every collection of data needs to be displayed in a chart").

- **Do**: One whole: the total on top, one bar split into its parts, each part named with its share.
- **Don't**: A progress bar for each part: each one reads as a task, and nothing shows the whole.

## When not to use

**Allocation bar, Donut, Bar chart, Line chart or Progress bar.** Ask what the user compares:

- **Allocation bar**: the parts of one whole, now, in a row as wide as the column.
- **Donut**: the parts of one whole where there is no such row: two splits side by side (now and after), or a small mark inside a labelled control (the วันนี้ chip). A bar reads lengths better, so one split with a row to itself takes the bar.
- **Bar chart**: values across categories or periods. A split that repeats, month by month, is its Stacked type, which also keeps each month's total.
- **Line chart**: one value over time. Values over time don't add up to a whole.
- **[Progress bar](progress-bar.md)**: one amount toward one goal, or one task. What is left isn't a part of anything the user holds.

- **Do**: One amount toward one goal: a Progress bar shows how far it has come.
- **Don't**: Saved and still to save as two parts: money the user doesn’t have yet reads as something they hold.

- **Do**: Now and after, side by side: two Donuts, each fund in the same colour in both.
- **Don't**: Two bars in half a screen each: the small parts shrink to dots and are hard to compare.

- **Do**: The same split over several months: one stacked Bar chart, on one scale.
- **Don't**: An Allocation bar for each month: every bar is as long as the next, so the totals are lost.

- **Do**: The portfolio’s value over time: a Line chart shows it rise and fall.
- **Don't**: Months as parts of one bar: values over time don’t add up to a whole.

## Anatomy

1. **Title and total**: the screen's own text, above the bar. The set has none.
2. **Bar**: the whole, always the same length. Where nothing fills it, its track shows.
3. **Part**: one colour, as long as its share, never under 4 wide, with a gap of 2 beside it (HIG: "adding separators between the marks can help people distinguish individual ones").
4. **Legend**: names each part in its colour, with its figure in the List layout.

## Placement

- **In the content**: part of the page component, in its scrolling content under the Toolbar - Top, with the 16 inset on a phone. Never in the Button dock, a Toolbar or pinned.
- **Under its title or value**, which is host content (HIG: descriptive text "as a headline"). The bar starts at the leading edge of what is around it (HIG: "Align a chart with surrounding interface elements").
- **As wide as its container**: the content column at Regular width, the Tile's inner width inside a Tile.
- **Its legend is inside it** (`Inline` or `List`), or the host labels each part (`None`, with `Size=Small`). The List legend's rows stay flat on the host surface.

- **Do**: In the content, as wide as the column, under its title and total.
- **Don't**: Pinned above the button: it takes room from every screenful and has no title or total.

## Parts

- **2 to 9 parts.** The palette has eight colours; a ninth and later part go together in อื่นๆ (`Series=Other`).

- **Do**: Eight parts and อื่นๆ: each part keeps a colour of its own.
- **Don't**: Twelve parts: the colours start again, and the smallest parts can’t be told apart.

- **Largest first, อื่นๆ last**, in the bar and the legend alike, unless the parts have an order of their own (Uber: "from largest to smallest unless there is an intrinsic order of levels").

- **Do**: Largest to smallest, อื่นๆ last, in the bar and in the legend.
- **Don't**: No order: the user has to read every figure to find the largest part.

- **A small part stays visible**: 4 wide at least, however small its share; the legend gives its figure (CDS, `barMinSize`).
- Each part is set by its share: re-weight by setting each segment's Fill share.

## Colour

- **A domain's own colours** where the parts are a set that has them (`Domain/Asset allocation/*`); otherwise `Series` 01 to 08 in order, อื่นๆ in `Chart/chart-other` (Carbon: the sequence is "applied in sequence strictly").
- **One part, one colour on every chart of the same data** (HIG, Charting data: "consistent colors" keep it clear the data is the same). The colour belongs to the part, not to its place: when the order changes, the part keeps it.

- **Do**: หุ้น is orange in the whole portfolio and in the plan.
- **Don't**: หุ้น turns blue in the plan: the user reads it as another asset.

- **Not the colours of gain and loss** (`chart-positive`, `chart-negative`): a green or red part would read as good or bad (Carbon keeps its alert palette for status; Uber keeps colours with a meaning out of charts).
- **Never colour alone**: each part has its name in the legend, or a label from the host.

## The legend

How a legend is laid out and worded is [Legend](legend.md)'s. Which one the bar takes:

- **`List`** (the default), where the user needs the figures: one row per part, with its share or its amount. Always in a Tile and with `unit-trust`, where some colours fall under 3:1 and the name and figure beside them carry the meaning.
- **`Inline`**, where the names are enough, as in an overview.
- **`None`**, only where the host labels each part.

- **Do**: The user needs the figures: one row per part, with its share or its amount.
- **Do**: The names are enough, as in an overview: one short legend under the bar.

## States

- **Nothing to show yet**: `State=Data` with the `Segments` slot emptied, so the bare track shows over the legend rows at `0.00 ฿`. `State=Empty` is the track alone, its legend hidden, for a host that labels it elsewhere.
- **A part at zero** takes no segment, as in the Donut; its List row may stay, at 0.00 (CDS draws nothing at zero).
- **The figures failed to load**: the bare track, and each row's value reads `-- ฿`.
- **Loading**: `State=Skeleton`, the track in the skeleton colour with no legend, at Data's height.
- No Focus ring: the bar takes no focus.

- **Do**: Nothing invested yet: the empty track, and each part at 0.00 ฿.
- **Don't**: Two equal parts for an empty account: the bar shows a split that isn’t there.

## Content

None: the bar has no text of its own. Its names are the legend's ([Legend](legend.md)), and its title and total are the host's. For those figures:

- **The title says what the whole is** (มูลค่าพอร์ต, สัดส่วนสินทรัพย์), and the total follows it where the whole is an amount (HIG, Charting data: titles "highlight actionable takeaways"; Carbon's Meter writes the total beside its title).
- **One unit for every row**: all shares (`40.00%`) or all amounts (`250,000.00 ฿`). Shares add up to 100.00, amounts to the total above the bar.
