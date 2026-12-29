# Stepper

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Stepper sets a small whole number: a figure in a field, with a minus and a plus at the field's trailing edge that step it down and up by a fixed amount (Base; Carbon). The figure can also be typed, and the number pad opens on focus. Its Title always shows above it, and its Helper text, or the state's message, sits under it, as on a [Text field](text-field.md). It is not [Progress steps](progress-steps.md), which shows where the user is in a flow.

## When to use

- A small whole number with a known step, a minimum and a maximum: units of a fund, the number of instalments, a quantity, the number of travellers (Base: passenger count, order item count).
- A value the user changes from where it stands, a step or a few at a time, rather than one they know exactly (Carbon).
- Up to about three digits, reached in a few taps from the default (Base, Wrapping; Carbon).

- **Do**: a small count, a few taps from its default.
- **Don't**: a range of 1 to 100: it takes too many taps. Use a Slider.

## When not to use

- A wide range, where reaching the value would take many taps, or where the position in the range matters more than the exact figure: a [Slider](slider.md) (Carbon: 1 to 30 is already too many; Base, Related components). A Slider with a wide range can pair with a field (HIG).
- An amount of money, a price, or another figure the user knows exactly in a wide range: a [Text field](text-field.md) with `Unit` in a form, and the hero amount of a flow an [Amount field](amount-field.md) (Carbon: a text input for continuous values).

- **Do**: an amount of money is typed: a Text field with its unit.
- **Don't**: an amount stepped one baht at a time.

- A figure with decimals: a [Text field](text-field.md) (Whole numbers).
- A choice from a few named values: a [Segmented control](segmented-control.md) or a [Select](select.md) (Base, Related components).
- Where the user is in a flow: [Progress steps](progress-steps.md), never a Stepper.

## Anatomy

A Stepper is a Title, a Field and a Detail line, with the step buttons at the Field's trailing edge (Carbon: label, field, numeric value, subtract and add icons, helper text).

1. **Title**: required. It names what is counted (Content).
2. **Field**: the box. Its fill and its stroke on Focus, Active and Error pass 3:1.
3. **Value**: the figure, typed or stepped. It is never cut.
4. **Unit**: optional, after the figure, shown by `Unit` (Units).
5. **Minus** (`Decrement`): steps the figure down. Each button is a 48 target, minus then plus.
6. **Plus** (`Increment`): steps it up. The state's Status glyph, or the Loading indicator, sits before the two.
7. **Helper text**, or the state's message: under the field.

## Placement

- **A column of full-width rows**: one Stepper per row in the form's column, the Title above it, full width inside the 16 inset on a phone; the grid only at Regular width.
- **The buttons at the field's trailing edge**: the field shows the value and the buttons sit beside it (HIG: a stepper sits next to the field that shows its value; Uber: whole numbers with a minimum and a maximum).
- **Helper and Error text** under the field, nearest it.

- **Do**: one per row, full width, in the form's column.
- **Don't**: two across on a phone: the Titles and figures run out of room.

## Sizes

Three Sizes, by the Field's min height. The Steppers in one form take one Size, the same as the Text fields around them (Carbon, Sizing).

| `Size` | Field | Use for |
| --- | --- | --- |
| Large | 56 | the default; a short form, or a Stepper on its own on the screen (Carbon's large) |
| Medium | 48 | a long form, where the column runs past a screen |
| Small | 36 | a dense form or a tool, where space is tight (Carbon's small); each button keeps its 48 target |

- **Do**: one Size down the form.
- **Don't**: Sizes mixed in one form.

## Limits and the default

- **Always a minimum and a maximum** (Base). Say the range in the Helper text, so the user knows it before reaching it, not from an Error (Carbon, Accessibility: cue the range). Thai copy: "1–9 คน", "ขั้นต่ำ 1 หน่วย".
- **At a limit, its button is off**: at the minimum set Decrement to `State=Disabled`, at the maximum Increment. The platform announces it, so the dimming isn't the only cue.

- **Do**: the range in the Helper text; at the minimum, minus is off.
- **Don't**: no range shown, and minus still on at the minimum.

- **The default is the value most people pick**, never an empty field: usually 1, sometimes 0, as adults 1 and children 0 (Base; Carbon, Default values).

- **Do**: start at the value most people pick.
- **Don't**: an empty field: there is nothing to step from.

## Whole numbers and the step

Whole numbers only, and the same step on every tap (Base). A figure with decimals, such as fund units to four places, is typed in a [Text field](text-field.md).

- **Do**: whole numbers, the same step each tap.
- **Don't**: a decimal figure: type it in a Text field.

## States

Eleven `State`s, as Text field's; a Stepper passes through only a few in one task. Which to use when:

- **Error**: a figure typed past the limit is an Error with a message that says the limit ("ต้องไม่เกิน 9 คน"); it isn't clamped silently. So is a required Stepper left empty, once the user tries to go on, or a value the system rejects (Carbon, States and Validation). Keep the set's red stroke, glyph and message.

- **Do**: a typed figure past the limit: an Error that says the limit.
- **Don't**: a message that doesn't say what is allowed.

- **Read-only** for a value the user can't change in this form but that is sent with it: the buttons hide, and it stays in the focus order, so a keyboard reaches it and the value can be selected and copied. **Disabled** only for "can't interact", such as every field while the form is being sent: it leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and its value isn't sent (as [Text field](text-field.md)).

- **Do**: Read-only for a value the user can't change but that is sent.
- **Don't**: Disabled for it: the value leaves the Tab order and isn't sent.

- **Loading** while the value is checked, such as the units left to sell; the buttons stay on. **Warning** for a value that can go through but may cause a problem the user should check. **Skeleton** while the screen first loads (Carbon, States). **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard.

## Units

A count with a unit: the figure in the value and the unit in `Unit`, after it.

- **Do**: the unit in its own Unit part, after the figure.
- **Don't**: the unit typed into the value.

## Content

What a Title, the figure, a Helper text and an Error message say. Base's Stepper page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Short: what is counted, with no colon | จำนวนผู้เดินทาง | จำนวนผู้เดินทางทั้งหมดในการจองครั้งนี้: | A Title is scanned down the column; the Helper text holds the rest (Carbon: short and concise) |
| Helper Text | The range, in the unit counted | 1–9 คน | ระบุจำนวนผู้เดินทาง | The user learns the limit before reaching it, not from an Error (Carbon) |
| Input text | A whole number: the default most people pick | 1 | 1.0 | A Stepper counts whole things; a decimal reads as a measurement (Base) |
| Error message | The limit that was passed, in the unit counted | ต้องไม่เกิน 9 คน | ข้อมูลไม่ถูกต้อง | The user fixes the figure from the message alone (Carbon; Base) |

- Carbon's sentence case rules are English only: Thai has no case.
