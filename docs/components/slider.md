# Slider

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A slider picks one value, or a range, between a minimum and a maximum by moving a thumb along a track (Base: "a single numeric value or a range"; Carbon, Overview; HIG). The track fills from the minimum to the thumb, and the user sees the whole range and the result at once, as they drag (Base, Immediate feedback; HIG). One set carries it, `Slider`, with the axes `Layout` (Single · Range), `Type` (Inset · Full-bleed), `Ends` (Icon · Text), `State` and `iOS`.

## When to use

- **A value where the place in the range matters more than the exact figure**, and the user gains from seeing the result as they drag: a level judged by eye (ความสว่าง, ขนาดตัวอักษร), a preference on a scale (Base, Usage; Carbon, When to use).
- **A few set numeric steps**, up to 10: `Ticks` on, the thumb snapping to each, as a risk score 1–5 (Base, Discrete).
- **A range of numbers**, as a filter's lower and upper bound: `Layout=Range` (Base; Carbon, Range slider).
- **A wide range that also needs an exact figure**: `Number input` on, so the user drags close, then types (HIG: "a corresponding text field"; Carbon's default slider).

A level judged by eye is continuous: steps there stand for values that mean nothing (Base).

- **Do**: A level the user judges by eye: a continuous slider, its ends named.
- **Don't**: Steps on a level judged by eye: the dots stand for values that mean nothing.

- **Do**: A wide range: the number input beside the track, so the user can drag close, then type the figure.
- **Don't**: A wide range with no way to type: the user can't reach a round figure by dragging.

## When not to use

**Slider, Stepper, Amount field or Text field** for a number (kept in step with [Stepper](stepper.md)):

- **An amount of money**: typed, never dragged: a [Text field](text-field.md) with `Unit` in a form, or the [Amount field](amount-field.md) as a flow's hero amount.
- **A small whole count changed one step or a few at a time** (units, instalments, travellers): a [Stepper](stepper.md). A count that would take many taps to reach is a slider's (Carbon, Number input: "1 to 30").
- **Any other exact figure**, or one in a wide range (an age, a year, a rate the user knows): a [Text field](text-field.md) with the number pad, `Unit` on where it has one (Carbon, Number input: "text input when the exact value matters"). A slider only where seeing the range helps too; then with `Number input` on (HIG).
- **A range of dates**: a [Date field](date-field.md), which shows the calendar (Carbon: "do not use as a date selector").
- **Audio volume on iOS**: the system's volume view (HIG).

- **Do**: The amount a flow is for: the Amount field, where the user types the exact figure.
- **Don't**: A slider for an exact amount: each point of the track is thousands of baht, so the user can't land on ฿12,500.

- **Do**: A count of a few, one at a time: a Stepper, where each tap is one step.
- **Don't**: A slider for a range this small: a few positions on a long track are hard to hit.

- **Do**: A few named options: a Segmented control, one tap each.
- **Don't**: A slider for named options: the user drags to a word, and the steps between them say nothing.

- **Do**: A range of numbers: Range, with both ends typed in the inputs.
- **Don't**: A range of dates on a slider: date fields show the calendar.

## Anatomy

A slider is at least a track and a thumb; Range has two thumbs (Base, Anatomy; Carbon, Formatting).

1. **Title** (`Header`, on; `Title text`): names what it sets, above the rail (Carbon: above, so the thumb never hides it).
2. **Value** (`Value text`, Range's `Range value text`): the figure, at the Header's end, updated as the thumb moves.
3. **Ends** (`Min`, `Max`, off): the minimum and the maximum as glyphs (`Ends=Icon`) or figures (`Ends=Text`).
4. **Track** and **Indicator**: the track fills from the minimum to the thumb; Range fills between its thumbs.
5. **Thumb**: what the user drags. `Ticks` (off) draws the step dots under the track.
6. **Number input** (`Number input`, off): the figure, typed; Range has one at each end.
7. **Value pin** (`Value pin`, off): the figure over the thumb while it is dragged, on `iOS=False`.

## Placement

- **In its row at the column's full width**, the Title above it, inside the 16 inset on a phone (Base; Carbon, Labels).
- **The minimum at the leading end, the maximum at the trailing end**, flipped in right-to-left, as icons or figures (Base, Placement of leading and trailing values; HIG, "Use familiar slider directions").
- **In a form**: `Type=Inset`, one per row. **In a settings list**: `Type=Full-bleed` rows stacked in one group on `background-secondary`, the group `layer-01` with radius 12 and clipping, the last row's `Bottom border` off ([List item](list-item.md)).
- **A wide range** pairs it with a field or a [Stepper](stepper.md) (HIG): Core's is `Number input`.

- **Do**: The title above the slider, the minimum at the leading end and the maximum at the trailing end.
- **Don't**: The maximum at the leading end: people expect the minimum there in every app.

- **Do**: In a form: Inset, at the column's full width, its title above it.
- **Do**: In a settings list: Full-bleed rows in one group, the last without a border.

## Types

- **Continuous** (`Ticks` off): any value on the track. For a level judged by eye (Base, Continuous).
- **Stepped** (`Ticks` on): up to 10 set steps, the thumb snapping to each, an `Impact` haptic on each step crossed (Base, Discrete). Steps are a developer setting, not an axis; the five dots mark a stepped slider whatever its count.
- **Range** (`Layout=Range`): two thumbs that never cross; each is its own focus stop and slider ("ต่ำสุด", "สูงสุด"). A tap on the track moves the nearer thumb (Carbon, Interactions).

## Number input and value pin

- **Number input** (`Number input`, on): the figure in a field beside the track, kept in step both ways: a drag updates the field, a typed figure moves the thumb (Carbon, Default slider).
- **A typed figure outside the range** is an error with a message, as [Stepper](stepper.md)'s; it isn't moved to the nearest end silently. A drag or a key never leaves the range.
- **Value pin** (`Value pin`, on): with the Header off, the figure shows over the thumb while it is dragged, on `iOS=False` Pressed only (Base's `Knob / Active + value`).

## States

- **Pressed**: while dragged, the `iOS=False` thumb and fill take `interactive`; The Value text updates live (Base, Immediate feedback; HIG).
- **Focus**: a 2 `Focus/focus` ring around the thumb, the part keys move. Arrows move one step; Page Up and Page Down a tenth of the range; Home and End to the ends (Carbon, Keyboard).
- **Disabled**: dims the Title, the figures and the thumb while the value can't change.
- **Skeleton**: `State=Skeleton` holds its place while the screen loads: bars for the Title and ends, the track in `skeleton-element`.

- **Do**: A title that names what it sets, the value beside it, and the ends as icons.
- **Don't**: A bare track: the user can't tell what it sets, or where it stands.

## Content

What the Title and the figures say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Two or three words that name what it sets, a noun, on one line | ความเสี่ยงที่รับได้ | เลื่อนเพื่อเลือกระดับความเสี่ยง | Base: three words or less, longer ones wrap; Carbon: one line. An instruction to drag says nothing the track doesn't |
| Value | The figure as the user reads it, with its unit and digit grouping | ฿50,000 | 50000 | It updates as the thumb moves: the unit says what moves (Base, Immediate feedback) |
| Min text | The range's real ends, in the Value's unit, short enough for the fixed end | ฿0 | ต่ำสุด | Carbon: the min and max reflect the range; a word for an end says nothing about it |
| Range value text | The lower figure first, an en dash, then the upper | ฿2,000–฿8,000 | ฿8,000–฿2,000 | The minimum reads first, as it sits at the leading end (Base; HIG) |

- Base's sentence case and HIG's colon after a label are English only: Thai has no case, and the Title takes no colon.
- An en dash joins a range, never a slash: a screen reader doesn't read "2,000/8,000" as a range ([Progress bar](progress-bar.md)'s rule).
