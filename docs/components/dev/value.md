# Value: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Value is in its [usage page](../value.md).
> The tables are generated from the design's own values.

A Value is one formatted figure that the user reads: an amount in baht, a number of fund units or a percent. It is never tapped or typed into.

Use something else for:

- an amount that the user types: an [Amount field](amount-field.md), or a [Text field](text-field.md) with a unit
- a count, a date or a ratio, and a figure inside a sentence: plain text
- a count of new things on a tab or an icon: a [Badge](badge.md)

## Anatomy

```
Value                  as wide as its text, one line
  Sign                 + or -, only on a gain or a loss
  Digits               the number, or -- when there is none
  Unit                 ฿, หน่วย or %
  Percent              optional, after baht or units, in brackets
```

![The parts of a gain with its percent: sign, digits, unit and percent](pictures/value-anatomy.png)

## Format

The design draws the sign, the colour and the unit. Your code formats the number.

| Kind | Decimals | Shown as |
|---|---|---|
| Baht | 2, always | `12,500.00 ฿` |
| Units | 4 | `1,234.5678 หน่วย` |
| NAV per unit, in baht | 4 | `12.3456 ฿` |
| Percent | 2 | `1.25%` |
| A gain or a loss | as its kind | `+320.50 ฿ (1.25%)` or `-320.50 ฿ (1.25%)` |
| A gain or a loss in percent only | 2 | `+1.25%` or `-1.25%` |

- Use a comma for thousands and a period for decimals. Never shorten a figure with K, M or ล้าน.
- The unit goes after the number, with a no-break space (U+00A0). `%` has no space. Don't use the currency style of the `th-TH` locale, which puts `฿` first.
- The bracketed percent has a no-break space before it. It takes the figure's colour, and no sign of its own.
- **Sign:** `+` above zero, `-` (a hyphen-minus) below zero, nothing at zero. Only a gain or a loss has a sign or a colour: a profit, a return, a move of a price. Don't use brackets to mean negative.
- A balance, a cost, a price, a fee or an order's amount is not a change. Nor is money that comes in or goes out, such as a dividend: the row's label says which way.
- Show the figure as the service rounded it. Choose the sign and the colour from the rounded figure, so that `-0.00` never shows. **Open question 1**

## Zero, missing and loading

| The data | Show | Colour |
|---|---|---|
| A change of zero | `0.00 ฿ (0.00%)`, no sign | the No change row below |
| Zero that is not a change, such as a waived fee | `0.00 ฿` | the Not a change row |
| No figure: not out yet, not applicable, or failed | `-- ฿`, `-- หน่วย` or `--%` | the Empty row |
| Still loading | a Skeleton bar | `--skeleton-background` |

Never turn a missing figure into `0.00`. An empty figure has no sign and no percent.

## Color

![A figure that is not a change, a gain, a loss, no change, disabled and empty, in Light and Dark, with the token of each](pictures/value-color.png)

| Figure | Sign, digits and bracket | Unit |
| --- | --- | --- |
| **Not a change** | `--text-primary` | `--text-primary` |
| **Gain** | `--text-positive` | `--text-positive` |
| **Loss** | `--text-negative` | `--text-negative` |
| **No change** | `--text-secondary` | `--text-secondary` |
| **Disabled** | `--text-disabled` | `--text-disabled` |
| **Empty** | `--text-secondary` | `--text-secondary` |

- **Colour is never the only cue.** A gain or a loss always shows its sign. There is no arrow.
- Disabled is only for a figure inside a disabled row or control. Never disable a figure that the user must read.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Every text of the figure** | Large Title | Large Title | 34 / 2.125 | 48 / 3 | 400 |
| **Every text of the figure** | Title 1 | Title 1 | 28 / 1.75 | 40 / 2.5 | 400 |
| **Every text of the figure** | Body | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Every text of the figure** | Subheadline | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Every text of the figure** | Footnote | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Set `font-variant-numeric: tabular-nums` on the web and `.monospacedDigit()` in SwiftUI. The typeface has no tabular figures yet, so also align figures to the right.

## Structure and size

![A figure in each of the five text styles, with its height](pictures/value-size.png)

| Text style | Use it for | Min height | Skeleton bar |
| --- | --- | --- | --- |
| **Large Title** | the one total of a screen, in its header | 48 | 80 × 16 |
| **Title 1** | that total where room is tight, such as a sheet | 40 | 80 × 16 |
| **Body** | the figure of a row | 24 | 80 × 8 |
| **Subheadline** | a figure beside Subheadline text | 24 | 80 × 8 |
| **Footnote** | a second line under the figure of a row | 20 | 80 × 8 |

- In px. A Value has no padding and no fill. The height is a minimum: it grows when the user enlarges text.
- Use one Large Title figure on a screen at most.
- **A figure is always shown whole.** It is never cut and never breaks inside. The label beside it wraps.
- When a total with its percent is wider than the screen, the percent goes to a second line.
- At the end of a row, align figures to the right. A second figure goes under the first, smaller.
- Always show a figure with its label, beside it or over it.

```css
.value { display: inline-flex; flex-wrap: wrap; justify-content: flex-end; font-variant-numeric: tabular-nums; }
.value > span { white-space: nowrap; } /* the figure, and the percent */
```

## States

![Baht, units and percent, their empty looks and two loading bars, in Light and Dark](pictures/value-states.png)

- **Empty** keeps the unit, so that a column of `--` still says what it counts.
- **Skeleton** keeps the line's height, so that nothing jumps when the figure arrives.
- For a list with no data at all, show an [Empty state](empty-state.md), not a column of `--`.
- A figure that updates swaps its text at once, with no counting or rolling motion.

## Accessibility

A Value is text, not a control: it takes no focus and no tap. It is read with its row or its label, as **one string**, with the sign and the unit in words.

| Shown | Read |
|---|---|
| `12,500.00 ฿` | 12,500.00 บาท |
| `+320.50 ฿ (1.25%)` | บวก 320.50 บาท, 1.25 เปอร์เซ็นต์ |
| `-320.50 ฿ (1.25%)` | ลบ 320.50 บาท, 1.25 เปอร์เซ็นต์. **Open question 2** |
| `+1.25%` | บวก 1.25 เปอร์เซ็นต์ |
| `0.00 ฿ (0.00%)` | 0.00 บาท, 0.00 เปอร์เซ็นต์ |
| `1,234.5678 หน่วย` | 1,234.5678 หน่วย |
| `-- ฿`, `-- หน่วย` or `--%` | ไม่มีข้อมูล |
| `-- ฿` | ไม่มีข้อมูล |

| | Web | iOS | Android |
|---|---|---|---|
| Element | text in one `<span>` | static text, one element | one text node |
| Name | the shown text hidden with `aria-hidden`, and the string above in visually hidden text | `accessibilityLabel` | `contentDescription` |

- On the web, don't put `aria-label` on a plain `<span>`: screen readers may ignore it.
- A Skeleton bar is hidden from a screen reader. The loading area says that it is busy, with `aria-busy="true"` on the web.
- Don't announce every update of a live figure. **Open question 3**

## Example

One way to write it, not the only one.

```html
<dl>
  <dt>มูลค่าพอร์ต</dt>
  <dd>
    <span class="value">
      <span aria-hidden="true">12,500.00&nbsp;฿</span>
      <span class="visually-hidden">12,500.00 บาท</span>
    </span>
  </dd>
  <dt>เปลี่ยนแปลงจากเมื่อวาน</dt>
  <dd>
    <span class="value value--negative">
      <span aria-hidden="true">-320.50&nbsp;฿</span>
      <span aria-hidden="true">&nbsp;(1.25%)</span>
      <span class="visually-hidden">ลบ 320.50 บาท, 1.25 เปอร์เซ็นต์</span>
    </span>
  </dd>
</dl>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A gain and a loss can be told apart with no colour.
- [ ] Zero has no sign, a figure that rounds to zero too.
- [ ] A missing figure shows `--` with its unit, and is read as "ไม่มีข้อมูล".
- [ ] A screen reader says "บวก" or "ลบ" and the unit's word.
- [ ] Figures in a list line up on the right.
- [ ] With text at 200%, no figure is cut or broken.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A figure that rounds to zero.** The design doesn't say what a very small gain or loss shows. This draft shows it as no change: `0.00`, no sign, no colour of a gain or loss.
2. **The word for a loss, and for direction.** The design gives "บวก" for a plus and no word for a minus. This draft says "ลบ". It doesn't say "up" or "down" in place of the sign, because not every gain or loss is a move from one time to another: the label says what changed.
3. **A live figure.** The design doesn't say whether a screen reader hears an update. This draft stays silent, and announces a figure once only when the user's own action changed it.
