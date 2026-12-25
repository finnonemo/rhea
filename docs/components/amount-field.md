# Amount field

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Amount field is the amount a money flow is for, typed large at the top of its screen: a Label, the figure with its unit after it, a row of quick amounts and a helper line. It has no box: the figure stands on the screen, and a stroke shows only on Focus and Error. The number pad opens on focus, and the figure is typed, never stepped or dragged. Uber Base has no amount input, so its look comes from Base's Display type, and its rules from Carbon's Number input and text input guidance and Base's Text field, Money and Numbers pages.

## When to use

- One per screen, at its top, with the screen's Primary Button at the foot (Placement).
- An exact figure the user knows, in a wide range: Carbon keeps prices and other continuous values out of its number input and types them in a text input (Carbon, When not to use).

- **Do**: The amount an order is for: large, at the top of its screen.
- **Don't**: Two large amounts on one screen: neither reads as the one to fill.

## When not to use

- An amount among other fields in a form: a [Text field](text-field.md) with `Unit` (Amount entry: boxed entry is a Text field).

- **Do**: An amount among other fields in a form: a Text field with its unit.
- **Don't**: A large amount between form fields: it breaks the column and outweighs the rest.

- An amount the user can't change, such as on the review step: a [Value](value.md) at the same `Text style`, or a [List item](list-item.md) with `Trailing=Value` in the review list. There is no Read-only Amount field (Base, Read only versus Plaintext).

- **Do**: An amount the user can't change: a figure in the review list.
- **Don't**: A dimmed amount field for an amount that can't change: it looks broken, not settled.

- A small whole count changed a step at a time: a [Stepper](stepper.md). A value placed by eye in a range: a [Slider](slider.md). Money is typed, never stepped or dragged: a Text field with `Unit` in a form, the Amount field as a flow's hero (as [Stepper](stepper.md) and [Slider](slider.md) say).
- A suggestion with a sparkle or a Suggested look: not in Core. A suggested amount is a quick amount.

## Anatomy

An Amount field is a Label block, the Amount, a row of quick amounts and a Detail line (Carbon: label, numeric value, helper text, status icon; its −/+ are Stepper's).

1. **Label**: what the amount is for. Shown by default.
2. **Description**: optional, under the Label: the minimum (Placeholder and the minimum).
3. **Amount**: the figure, typed, or the placeholder `0`. It never wraps or is cut (Text styles).
4. **Unit**: after the figure, one step smaller, drawn by `_Unit suffix` (Units).
5. **Quick amounts**: the `Suggestion row`, pill Buttons by default (Quick amounts).
6. **Helper text**, or the Error glyph and message: the last line. `Helper` off hides the helper only, never the Error message.

## Placement

- **`Align=Start` in a sheet or under a choice**: where the user must choose baht or units, a [Segmented control](segmented-control.md) (`บาท` · `หน่วย`) sits above the amount, and the field starts at the leading edge.
- The field spans the screen's column, inside the 16 inset; the quick amounts scroll sideways when they outrun it.

- **Do**: Where the user picks baht or units, the choice sits above the amount.
- **Don't**: The choice under the amount: the user types before saying what the figure counts.

## Text styles

Three `Text style`s, the figure's size:

| `Text style` | Figure / unit | Use for |
| --- | --- | --- |
| Display 1 | 92 / 34 | the default: the amount an order screen is for |
| Large Title | 34 / 28 | a sheet, a screen with a unit choice above it, or a long amount |
| Title 1 | 28 / 22 | where room is tight; the smallest a long amount steps down to |

- **A long amount steps down a size**, one step at a time, until the whole figure fits; it never wraps and is never cut. On a 402-wide phone, Display 1 holds `10,000 ฿` (350 of 370); `1,250,000` needs Large Title.

- **Do**: A long amount steps down a size, so the whole figure shows.
- **Don't**: A long amount kept at the largest size runs off the screen.

## Placeholder and the minimum

- **The placeholder is `0` and only `0`**, shown whenever the field is empty, Focus and Active too. It never holds the minimum, the unit or an instruction (Base: never put important information in the placeholder), and it is never the accessible name, which is the Label.
- **Say the minimum before the user types**: in the Description, "ขั้นต่ำ 1,000 บาท", and a maximum there too where there is one; never only in an Error (Carbon, Accessibility: cue the limits in advance).
- **The field starts empty**, not at a default amount: no amount is the one most people pick, so the quick amounts offer the common ones (Carbon's default value is left out).

- **Do**: An empty amount shows 0; the minimum sits under the label.
- **Don't**: An instruction in place of the 0: it reads like a value and goes when the user types.

## Quick amounts

The `Suggestion row`:

- **Additive** (`+1,000`, `+10,000`) add to the figure and are never selected: the default pill Buttons.
- **Set-value** (`25%`, `50%`, `ทั้งหมด`) put their share in the field. A row that must show which one holds puts Selection tags in the Slot, `Selected` while the field holds its value.
- **Written in full**, with commas, never `1K` or `1M` (Base, Numbers and Money: don't abbreviate with K, M or B).
- Three or four, the common amounts; the row scrolls sideways past the screen's width. Each Button brings its own 48 target.

- **Do**: Quick amounts written in full, with commas.
- **Don't**: Shortened with K: easy to misread, and a screen reader says the letter.

- **Do**: “Sell all” fills in every unit held, and the field shows the figure.
- **Don't**: A word in the field in place of the figure: the user can’t see or check how much.

## Units

The unit follows the figure, one step smaller, drawn by `_Unit suffix`: the designer picks `Unit` (Baht, Units, Percent) and never types it.

- **Do**: The unit after the figure, one size smaller, drawn by the field.
- **Don't**: The baht sign typed before the figure.

## States

Six `State`s; a field passes through a few in one order.

- **Error**: an amount under the minimum, over the maximum or over the balance, or one the system rejects. The message names the limit and its unit, so the user knows what to type; the stroke, glyph and message are the set's and are never restyled, and the figure stays `text-primary` (Carbon, Validation; Base, Timely validation). Show it once the user stops typing or taps the Primary Button, never on a field they haven't reached.

- **Do**: The message says the limit, so the user knows what to type.
- **Don't**: A message that doesn’t say what is allowed.

- **Focus** is the keyboard's ring, 2 px round the amount; **Active** is the caret while the user types, with no stroke. **Disabled** while the order is being sent (Base: disable every field while submitting): out of the Tab order on the web, still found and announced as unavailable by a mobile screen reader, its value not sent. **Skeleton** while the screen first loads (Carbon, States).
- No Success: a valid amount shows nothing, and the Primary Button goes on. No Read-only: an amount that can't change is a Value. No Warning: Core's Amount field has none; a note about the amount is the helper line.

- **Required**: an order screen's only field is plainly required and carries no mark. Where a required amount sits among optional fields, its Label says so in words, "(จำเป็น)", never in the Description or the Helper; no asterisk (Base, Required and optional fields).

- **Do**: The only field on the screen carries no mark: it is plainly needed.
- **Don't**: An asterisk on the only field says nothing, and needs a legend.

## Content

What a Label, a Description, the figure, a Helper text and an Error message say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label text | What the amount is for, short, with no colon | จำนวนเงินที่ต้องการซื้อ | กรุณาระบุจำนวนเงินที่ต้องการลงทุน: | The Label is read before the figure; the Description holds the rest (Carbon: short and concise) |
| Description text | The minimum, in words, with its unit | ขั้นต่ำ 1,000 บาท | ระบุจำนวนเงิน | The user learns the limit before typing, not from an Error (Carbon) |
| Input text | The figure in full, with commas | 1,250,000 | 1.25M | A shortened figure is misread, and the user can't check it (Base, Numbers) |
| Helper text | An amount against another in words, never a slash | ใช้วงเงินไปแล้ว 20,000 บาท จาก 50,000 บาท | ใช้วงเงินไปแล้ว 20,000/50,000 บาท | A screen reader reads the slash, or skips it ([Progress bar](progress-bar.md)) |
| Helper text, on Error | The limit that was passed, with its unit | ขั้นต่ำ 1,000 บาท | จำนวนเงินไม่ถูกต้อง | The user fixes the figure from the message alone (Carbon, Validation) |

- In copy, an amount is the figure and `บาท` in words, or `฿` after the figure in a figure's place: never `฿` before it. A range takes an en dash with no spaces, "1,000–500,000 บาท" (Base, Numbers). Zero is `0`, never "ฟรี" (Base, Money).
- Carbon's sentence case is English only: Thai has no case.
