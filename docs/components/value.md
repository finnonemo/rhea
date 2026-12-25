# Value

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Value is one formatted figure: an amount in baht, a number of fund units or a percent. The designer types the digits; the Value draws the sign, the colour and the unit, so the three always agree. It is read, never typed into or tapped. Patterns and other components place it: a [List item](list-item.md)'s trailing figure, a header total, a [Tile](tile.md)'s Slot, a [Table](table.md)'s `Type=Number` cell.

## When to use

- **A figure the user reads, not types**: baht, fund units or a percent, such as a balance, a cost or a return.
- **A gain or a loss**, which needs its sign and its colour (Gains and losses).
- **A figure that can be missing or still loading**: the Value has a look for each (Zero, missing and loading).

## When not to use

**Value, Amount field, Text field, Badge or plain text.** All five can show a number; they differ in who writes it and what it counts:

|  | The number is | Use for |
| --- | --- | --- |
| **Value** | shown: baht, units or percent | a balance, a cost, a return, an order's amount on its review step |
| **[Amount field](amount-field.md)** | typed, large | the one amount a flow is for |
| **[Text field](text-field.md) with `Unit`** | typed, in a box | an amount among other fields in a form |
| **[Badge](badge.md)** | a count on a tab or an icon | how many new things wait there |
| **Plain text** | a count, a date, a ratio, or a figure in a sentence | `5 กองทุน`, `17 มี.ค. 69`, "ขั้นต่ำ 1,000 บาท" |

- **An amount being typed**: an Amount field, or a Text field with `Unit` in a form. Both draw their unit with `_Unit suffix`, the same part a Value nests; the suffix is never placed on its own (Unit suffix).

- **Do**: The user types the amount: an Amount field, large, with a caret.
- **Do**: The same amount on the review step: a Value, which nobody types into.

- **A count, a date or a ratio**: the host's own text, such as a List item's `Trailing=Label`. A Value has three units, `฿`, `หน่วย` and `%`, and `หน่วย` means fund units.

- **Do**: A count and a date are the row’s own text. Only the money is a Value.
- **Don't**: Five funds as a Value: the nearest unit it has is “หน่วย”, so it reads as five fund units.

- **A count on a tab or an icon**: a [Badge](badge.md).
- **A figure inside a sentence**: plain text, with `บาท` in words.
- **A list with no data at all**: an [Empty state](empty-state.md) that says why and what to do next, not a column of `--` (Carbon, Empty states).

## Anatomy

1. **Sign**: `+` or `-`, drawn by `Change`. Never typed.
2. **Digits**: the number, typed with no sign and no unit.
3. **Unit**: `฿`, `หน่วย` or `%`, drawn by `Unit` after the digits, in the figure's colour.
4. **Percent**: optional, after a baht or units figure, in brackets, in the figure's colour with no sign of its own.

## Placement

Carbon, Base and HIG give no placement for a figure, so these are ours.

- **Always with its label**: beside it in a row (`มูลค่าเงินลงทุน` · `250,000.00 ฿`), or over it in a header (`มูลค่าพอร์ตทั้งหมด` over `325,169.00 ฿`). A figure alone doesn't say what it counts (HIG, Charts: a value needs context, such as its date or place).
- **At the end of a row, right-aligned**, so figures line up down a list. In a header it follows its label's alignment.
- **A second figure goes under the first**, smaller: the units held (`1,234.5678 หน่วย`) or the change (`+28,166.81 ฿ (12.70%)`), as a List item's `Second value`.

## Text styles

| `Text style` | Use for |
| --- | --- |
| Large Title | the screen's one total, in its header |
| Title 1 | that total where room is tight, such as a sheet |
| Body | a row's figure, the size of the row's text |
| Subheadline | a figure beside Subheadline text |
| Footnote | a second line under a row's figure |

- **One large figure per screen** (HIG, Typography: size, weight and colour show what matters).
- **Set the `Text style` on every Value you place.**

- **Do**: The screen’s total is the largest figure. A row’s figure is the size of its text, and a second line is smaller.
- **Don't**: Every figure as large as the total: nothing says which one matters.

## Gains and losses

These restate Numbers and dates.

- **Only a change takes a sign and a colour**: a profit, a return, a NAV move. `Change=Positive` draws `+` in green, `Change=Negative` draws `-` in red. A balance, a cost, a NAV, an order amount and a fee are `Change=None`: no sign, `text-primary`.
- **The sign always shows with the colour**, so a user who can't tell green from red still reads the direction (HIG, Charts: don't rely on colour alone).

- **Do**: The balance stays plain. The gain or loss under it has its sign and its colour.
- **Don't**: Balances in green and red: they read as money gained and lost.

- **Money in or out is not a change**: a dividend or a withdrawal is `Change=None` in `text-primary`, and the row's label says which way.

- **Do**: The label says money came in or went out; the amount is plain.
- **Don't**: Green and red on a dividend and a withdrawal: they read as a gain and a loss.

## Zero, missing and loading

Three cases that look alike in the data and mean different things:

- **Zero is a figure**: `0.00`. A change of zero is `Change=Zero`, grey with no sign: `0.00 ฿ (0.00%)`. Zero that isn't a change, such as a waived fee, is `Change=None`, `0.00 ฿` in `text-primary`, never "ฟรี" (Base, Money: "$0, not free").

- **Do**: Nothing moved today: 0.00 in grey, with no sign.
- **Don't**: A plus and green on zero: it reads as a gain.

- **No figure is `--`**: not out yet, not applicable, or failed. `State=Empty` keeps the unit: `-- ฿`, `-- หน่วย` (a processing order's units), `--%`.

- **Do**: A fund younger than three years has no three-year return: two dashes, with the unit.
- **Don't**: 0.00% says the fund earned nothing in three years, which isn’t true.

- **Still loading is `State=Skeleton`**: the row keeps its height, so nothing jumps when the figure arrives.

- **Do**: While the figures load, a grey bar holds their place.
- **Don't**: Dashes while loading: the user thinks there is no figure.

- **`State=Disabled` only inside a disabled host**, such as a List item at `State=Disabled`.

## Long figures

- **The figure always shows whole**, on one line, never cut or shortened; the label beside it wraps (Carbon, Overflow content: what may be cut is a long item name or a description).

- **Do**: A long name wraps to a second line, and the whole figure shows.
- **Don't**: A shortened figure: the user can’t see the exact amount.

## Content

What the two typed parts say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Value text | Baht always has two decimals | 325,169.00 | 325,169 | The decimals line up down a list and say the amount is exact (Base, Money: itemized lists) |
| Value text | Units have four decimals | 1,234.5678 | 1,234.57 | A rounded number of units doesn't match the user's statement |
| Value text | In full, with commas | 1,250,000.00 | 1.25M | Nobody can check a shortened amount (Base, Numbers: no K, M or B, even when space is tight) |
| Value text | Digits only, with no sign: the Value draws it | 28,166.81 | +28,166.81 | A typed sign shows twice, or disagrees with the colour |
| Percent text | Two decimals and no sign: the figure before it has the sign | 12.70 | +12.70 | One sign per figure is enough |

- The unit is picked, never typed: `฿` and `หน่วย` after a space, `%` with none.
