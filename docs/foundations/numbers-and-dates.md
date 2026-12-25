# Numbers and dates

How to write an amount, a percent, a change and a date.

- **Units follow the number**: `250,000.00 ฿`, `1,234.5678 หน่วย` (no-break space), `2.43%` (no space). Not th-TH currency style (`฿1,234.56`).
- **Decimals**: baht 2, always (`325,169.00 ฿`); NAV per unit 4 (in baht); units 4; percent 2. Whole baht only outside Value (quick-pick chips, copy). Rounding is the back end's.
- **Separators**: comma for thousands, period for decimals, in every unit. No `K` / `M` / `ล้าน` in Value.
- **Sign**: a Change figure shows `+` above zero, `-` (hyphen-minus) below, nothing at zero; on the figure only: the bracketed percent takes the figure's colour but no sign, `+28,166.81 ฿ (2.43%)`. A figure that isn't a change never shows `+`. Parentheses never mean negative.
- **`--`** is an Empty value: no figure (unavailable, not applicable, failed), with no sign or percent, in `text-secondary`; its unit stays after it (`-- ฿`, `-- หน่วย`, `--%`), so a column of `--` still says what it counts. Zero is `0.00`; loading in place is Skeleton.
- **Dates** in a Thai UI are Buddhist era: short `17 มี.ค. 69` (rows), long `17 มีนาคม 2569` (confirmations, documents). Time is 24-hour `11.30 น.`, joined `17 มี.ค. 69, 11.30 น.`.
- **Sign colour**: only a Change figure is coloured: `text-positive` above zero, `text-negative` below (green up, red down, as on SET), `text-secondary` at zero (not `text-disabled`). Everything else is `text-primary` whatever its sign: balance, cost, NAV, units, order amounts, dividends, fees, weight %. A Change figure always shows its sign, so colour is never the only cue.
