# Radio

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Radio lets the user choose exactly one option from a set of two or more (Base; Carbon). The options are mutually exclusive: choosing one deselects the one chosen before (Base, Behavior; Carbon, Overview). Its look is its `Type` (Types and alignment); what it shows is its `Selection`.

## When to use

- One choice from 2 to 5 options; more is a [Select](select.md) (Base, Not too many options).
- Forms on a full screen, in a Sheet or in a dialog; Tiles and Table rows; settings, where one choice changes from another, often as a filter (Carbon, When to use).
- Choosing never navigates anywhere: it only marks the option; a button after it goes on (Base, Behavior).

- **Do**: a radio group of five options or fewer.
- **Don't**: more than five options in radios: use a Select.

## When not to use

- Several options can be chosen: [Checkbox](checkbox.md) (Base, One selection only; Carbon, When not to use).
- A setting that is on or off and takes effect at once: a [Toggle](toggle.md) (Carbon, Radio button versus toggle switch).
- An option that needs more to choose by, a price or a link: a Selection tile `Trailing content=Radio` ([Tile](tile.md)) (Carbon, Radio button versus selectable tile).
- A row that needs a leading part or a Detail beside its radio: a [List item](list-item.md) `Trailing=Radio`.

- **Do**: checkboxes when more than one option can be chosen.
- **Don't**: radios for a choice of more than one.

- **Do**: a Toggle for a setting that is on or off, with no Save.
- **Don't**: two radios for on and off, and a Save button.

## Anatomy

A Radio is a round input and its value; a group adds a group label above it (Carbon, Anatomy; Base, Anatomy).

1. **Radio**: the input, a ring when Unselected and a thick ring round a dot when Selected (States).
2. **Value**: what the user is choosing; required in code even where it is hidden.
3. **Subtitle**: Full-bleed's `Description`, a second line for more detail.
4. **Row**: the radio and its text together, the touch target (Touch target).

## Types and alignment

| `Type` | Use for |
| --- | --- |
| Full-bleed | a row on `layer-01` with a Divider: a list or a settings sheet, with an optional Subtitle |
| Inset | the bare control in a form's column, under its group label; an option `Indented` under another |
| Icon only | the radio alone in a 48 × 48 target, nested in a List item, a Selection tile or a Table row that owns the tap and the accessible name |

- **Alignment**: `Left`, the radio at the leading end and the value after it, as Carbon and Base place them, in a form and a settings sheet. Inset and Icon only are Left only.
- Inset wraps its value under a width the layout gives it: place it at Fill. An instance still set to Hug stays 48 wide.

## Placement

- **Where**: in a list row (Full-bleed) or an Inset group in the form's column, the radio at the leading end, the label after it (Base; Carbon, Alignment). Apple's HIG has no radio on iOS; Core keeps it.
- **A group is stacked**, one option a row, never side by side: a label between two radios reads as either one's (Base, Layout).
- **Space below a group**: 32 (`spacing-07`) before the next component in a form; 24 (`spacing-06`) or 16 (`spacing-05`) where the form is tight or complex (Carbon, Placement).

- **Do**: a group stacked in the form's column, one option a row.
- **Don't**: options side by side in one row.

## States

- **Selection**: Unselected and Selected, never more than one selected in a group (Base 2.0; Carbon).
- **How a group opens**: it may open with nothing selected. Preselect an option only where a sensible default helps the user (Base 2.0, Selection behavior; Carbon preselects nothing).
- **An answer the user must give for themselves always opens empty**: a risk or suitability question, or a consent asked as a choice between options. A preselected answer can bias the result.
- **No answer as an answer**: a selected radio can't be cleared, only changed. Where "none" is a real answer, add an option for it, "ไม่ระบุ" or "อื่น ๆ" (Carbon, States). It doesn't stand in for an empty group.
- **Left unanswered**: the radios keep their look, and a message shows under the group, never under one row, as [Checkbox](checkbox.md)'s. It is [Text field](text-field.md)'s Error message: `text-negative` at Subheadline with `circle-exclamation` in `icon-negative`, 8 under the last row. It names the question: "กรุณาเลือกระดับขาดทุนที่รับได้". The button that goes on stays enabled ([rule 6](../hierarchy.md)): the message shows after the user taps it, and goes once an option is selected. A form's [Banner](banner.md) adds to it and never replaces it.
- **Focus**: rings the row on Full-bleed and the radio on Inset and Icon only. Tab enters the group at the selected radio; the arrow keys move and select; Space selects the radio in focus (Carbon, Keyboard).
- **Focus in an empty group**: Tab enters at the first radio and selects nothing. Space selects it; an arrow key moves to the next radio and selects that one (Base 2.0, Keyboard navigation; Carbon, Keyboard).
- **Disabled**: dims the radio and the text; the user can't change it.
- **Skeleton**: while loading, the radio keeps its place and an 80 bar stands for the value.
- **Active**: the row's pressed fill, Full-bleed only.

- **Do**: one option selected at a time; a new choice clears the last.
- **Don't**: two options selected in one group.

- **Do**: a risk question opens with nothing selected.
- **Don't**: a risk question that opens with an answer already selected.

## Content

- **Introduce a group** with a short label or a header: a noun phrase, a short sentence or a question, with no end punctuation unless it is a question (Base, Introductory labels). Body text under it is fine for context, in full sentences (Base). It may be left out where the radios sit in a larger group that already has a label (Carbon, Group labels).
- **Don't write "เลือกได้ 1 ข้อ"**: the control already says it (Base).
- **Wrap, don't truncate**: a long value wraps beneath, the radio top-aligned with the first line; reword it shorter before it wraps, and never cut it with an ellipsis (Base, Wrapping; Carbon, Overflow content).

- **Do**: a long value wraps beneath, the radio on its first line.
- **Don't**: a value cut short with an ellipsis.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Value | Short: under three words where it can be | รายเดือน | ตัดเงินลงทุนทุกเดือนตามวันที่เลือก | A value is scanned, not read; a long one wraps (Base, Carbon) |
| Value | Options parallel: the same kind of words in one group | รับเป็นเงินสด · เติมเข้ายอดเงิน | เงินสด · เอาเงินทอนเข้ายอดเงิน | A noun beside a sentence slows scanning (Base) |
| Value | What the user wants, not what they don't | ส่งเอกสารทางอีเมล | ไม่ต้องส่งเอกสารทางไปรษณีย์ | A choice on a negation reads as a double negative (Base) |
| Value | No end punctuation | ลงทุนทุกเดือน | ลงทุนทุกเดือน. | A value is an option, not a sentence (Base) |

- Base's and Carbon's sentence case is English only: Thai has no case.

## Touch target

The whole row, label included, is the touch target: a tap anywhere on it selects the radio (Base, Touch target; Carbon, Mouse). The set keeps it: a Full-bleed or Inset row is at least 48 tall, and Icon only is a 48 × 48 target inside the part that nests it. Never pair an Icon only radio with a separate text: its row or Tile owns the tap and the name.

- **Do**: the whole row, label included, is the touch target.
- **Don't**: only the radio taps; the text beside it is a plain label.
