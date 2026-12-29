# Checkbox

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Checkbox lets the user choose any number of options in a list, none included, or turn a single option on or off (Base; Carbon). Each check is independent of the others: checking one never unchecks another, unless they are a parent and its children (Parent and children) (Base, Behavior; Carbon, Overview). Its look is its `Type` (Types and alignment); what it shows is its `Selection`.

## When to use

- For an option saved by a final button, in a form or a settings sheet with Save (Base; Carbon, Checkbox versus toggle switch).
- Forms on a full screen, in a Sheet or in a dialog; filters, in a filter sheet with a button that applies them; terms and consent, a single check before the button that goes on; lists with sub-selections, under a parent (Carbon, When to use). A selectable row of a Table is [Table row](table.md)'s `Selection=Checkbox`.
- Settings and preferences, forms, surveys, terms and conditions (Base, Usage).

- **Do**: a check for an option saved by a final button.
- **Don't**: a Toggle with a Save button: a Toggle takes effect at once.

## When not to use

- A setting that takes effect at once: a [Toggle](toggle.md) (Base; Carbon).
- One choice among options: [Radio](radio.md), or a button group for 2–3 short options (Base; Carbon, When not to use; HIG).
- A single action that submits ("ยอมรับ" that goes on): a [Button](button.md).
- A row that needs a leading part, a Chevron or a Detail beside its box: a [List item](list-item.md) `Trailing=Checkbox`; a choice drawn as a card: a Selection tile `Trailing content=Checkbox` ([Tile](tile.md)).

- **Do**: Radio when only one option can be chosen.
- **Don't**: checkboxes for a choice of one.

## Anatomy

A Checkbox is a box and its value; a group adds a group label above it (Carbon, Anatomy; Base, Anatomy).

1. **Group label**: Inset's `Label`, optional; it says what the options below are for (Content).
2. **Box**: the glyph, empty, checked or a minus (States).
3. **Value**: what the user is choosing; required in code even where it is hidden (Carbon, Content).
4. **Subtitle**: Full-bleed's `Description`, a second line for more detail.
5. **Row**: the box and its text together, the touch target (Touch target).

## Types and alignment

| `Type` | Use for |
| --- | --- |
| Full-bleed | a row on `layer-01` with a Divider: a list or a settings sheet, with an optional Subtitle |
| Inset | the bare control in a form's column, under its group label; children `Indented` under their parent |
| Icon only | the box alone in a 48 × 48 target, nested in a List item, a Selection tile or a Table row that owns the tap and the accessible name |

- **Alignment**: `Left`, the box at the leading end and the value after it, as Carbon and Base place them, in a form and a settings sheet. Inset and Icon only are Left only.

## Placement

- **Where**: in a list row (Full-bleed) or an Inset group in the form's column, the box at the leading end, the label after it (Base; Carbon, Alignment). Apple's HIG has the checkbox on macOS only; Core keeps it on iOS because consent has no HIG iOS component.
- **Space below a group**: 32 (`spacing-07`) before the next component in a form; 24 (`spacing-06`) or 16 (`spacing-05`) where the form is tight or complex (Carbon, Placement).

- **Do**: a group stacked in the form's column, one option a row.
- **Don't**: options side by side in one row.

## Parent and children

Checks can be nested under a parent (Base, Parent-child relationships; Carbon, Nesting):
- Checking the parent checks every child; unchecking it unchecks them all.
- While some children are checked and some are not, the parent is `Indeterminate` ("mixed"); a tap on it checks all.
- Children sit `Indented` under their parent, on Inset. Indeterminate is set by the app, never by a tap.

- **Do**: some children checked: the parent is Indeterminate.
- **Don't**: the parent Checked while a child is not.

## States

- **Selection**: Unchecked, Checked and Indeterminate. A new group starts with nothing checked (Carbon, States); a preselected option is left out.
- **Focus**: rings the row on Full-bleed and the box on Inset and Icon only. Tab moves between checkboxes and Space toggles the one in focus (Carbon, Keyboard).
- **Disabled**: dims the box and the text; the user can't change it.
- **Skeleton**: while loading, the box keeps its place and an 80 bar stands for the value.
- **Active**: the row's pressed fill, Full-bleed only.
- **Required and left empty**, as a consent the user must give: the box keeps its look, and a message shows under the group, never under one row. It is [Text field](text-field.md)'s Error message: `text-negative` at Subheadline with `circle-exclamation` in `icon-negative`, 8 under the last row. It shows after the user tries to go on, and goes once the box is checked.
- **Read-only**: there is no such look. Show the choice as text, as "รับข่าวสาร: เปิด", never as a Disabled box.

## Content

- **Introduce a list** with a group label or a header; it may be left out where the checkboxes sit in a larger group that already has one (Carbon, Group labels). Text under the group label is fine for context, and so is "เลือกได้มากกว่า 1 ข้อ" where it helps (Base, Introductory labels).
- **A single check**, as consent, may be a sentence, a phrase or a noun, as long as it is clear, with no end punctuation (Base).
- **Wrap, don't truncate**: a long value wraps beneath, the box top-aligned with the first line; reword it shorter before it wraps, and never cut it with an ellipsis (Base, Wrapping; Carbon, Overflow content).

- **Do**: a long value wraps beneath, the box on its first line.
- **Don't**: a value cut short with an ellipsis.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label, group | A group label that reads on its own: a noun phrase, a short sentence or a question | เลือกสินทรัพย์ที่สนใจ | ลงทุนใน | A label the options must finish reads as half a sentence, and breaks in translation (Base) |
| Label, group | No end punctuation, unless it is a question | สินทรัพย์ที่สนใจ | สินทรัพย์ที่สนใจ: | The label introduces the list; it isn't a sentence (Base) |
| Value | Short: under three words where it can be | หุ้นไทย | กองทุนรวมที่ลงทุนในหุ้นไทยขนาดใหญ่ | A value is scanned, not read; a long one wraps (Base, Carbon) |
| Value | Options parallel: the same kind of words in one list | หุ้นไทย · หุ้นต่างประเทศ · ทองคำ | หุ้นไทย · อยากลงทุนต่างประเทศ · ทองคำ | A noun beside a sentence slows scanning (Base) |
| Value | What the user wants, not what they don't | รับข่าวสารทางอีเมล | ไม่ต้องส่งข่าวสารทางอีเมล | A check on a negation reads as a double negative (Base) |
| Value | No end punctuation | ฉันยอมรับข้อกำหนดและเงื่อนไข | ฉันยอมรับข้อกำหนดและเงื่อนไข. | A value is an option, not a sentence (Base) |

- Base's and Carbon's sentence case is English only: Thai has no case.

## Touch target

The whole row, label included, is the touch target: a tap anywhere on it toggles the box (Base, Touch targets; Carbon, Mouse). The set keeps it: a Full-bleed or Inset row is at least 48 tall, and Icon only is a 48 × 48 target inside the part that nests it. Never pair an Icon only box with a separate text: its row or Tile owns the tap and the name.

- **Do**: the whole row, label included, is the touch target.
- **Don't**: only the box taps; its text beside it is a plain label.
