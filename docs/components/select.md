# Select

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Select is a field whose tap opens a list to choose one value from: Menu on iOS, Dropdown menu on Android and web (Carbon; Base, Input & forms). Its Title always shows above it, the prompt or the chosen value sits in the Field before a chevron, and its Helper text, or the state's message, sits under it. Choosing is quicker than typing, so offer a Select wherever the answers are known (Base, Input & forms: "Offer alternatives").

## When to use

- One choice from a known list of three or more options, in a form the user submits (Carbon).
- A list short enough to read through: the screen shows it under the field when tapped.

## When not to use

- Two options: a [Radio](radio.md) group, which shows both at once (Carbon: fewer than three options).

- **Do**: two options as a Radio group.
- **Don't**: a Select for two options: the user has to open it to see the other.

- **Do**: a Search field over List items, so the user types to find.
- **Don't**: a Select for 77 provinces: the list runs past the screen and can't be searched.

- Several choices at once: Checkboxes (Carbon's multiselect is a Dropdown we don't have).
- An action or a place to go, not a value: a [Menu](menu.md) from a button (Base, Menu: navigational lists and lists of actions).
- A value the user types: a [Text field](text-field.md). A date: a Date field.

## Anatomy

A Select is a Title, a Field and a Detail line (Carbon: label, field, helper text; Base).

1. **Title**: required, and always shown (Title and prompt).
2. **Field**: the whole field opens the list; its fill, and its stroke on Focus, Active and Error, pass 3:1.
3. **Loading indicator**: only while the options are fetched.
4. **Chevron**: down, and up while the list is open (Active). Hidden on Read-only.
5. **Helper text**, or the state's message: under the field. `Show Detail` hides the line.

## Placement

- **A column of full-width rows**: one Select per row in the form's column, the Title above it, full width inside the 16 inset on a phone (HIG).
- **A grid only at Regular width**, 16 apart, each field about as wide as what it holds (Text field; Carbon, Placement: flush to the grid columns).
- **The list opens under the field**: a Menu on iOS, a Dropdown menu elsewhere, upward only where there is no room below (HIG's picker; Carbon, Direction). The screen places it; the set doesn't draw it.

- **Do**: one Select per row, full width inside the 16 inset.
- **Don't**: two Selects across on a phone: the values cut short at large type.

## Sizes

Three Sizes, by the Field's min height. A Select takes the Size of the form it sits in, the same as the Text fields and Buttons around it (Carbon, Sizing).

| `Size` | Field | Use for |
| --- | --- | --- |
| Large | 56 | the default; a short form, or a Select on its own on the screen, as a filter (Carbon's large) |
| Medium | 48 | a long form, where the column runs past a screen |
| Small | 36 | a dense form or a tool, where space is tight; with `Show Title` and `Show Detail` off, inline in a 48 or 56 bar |

- **Do**: the Select takes the form's Size: here Medium 48, as the Text field above it.
- **Don't**: a Small Select under a Medium Text field.

## Title and prompt

- **The Title** always shows, above the field: it says what the value is once one is chosen (Carbon, Dropdown: don't remove the label in favour of the placeholder). `Show Title` off is for a Select inside a bar whose own label names it.
- **The prompt** fills the field until the user chooses: "เลือก" and what to choose. Nothing the user needs goes only there: it is gone once a value is chosen (Carbon, Field placeholder text). It is never the accessible name, which is the Title, or the bar's own label when `Show Title` is off.
- **A preset value** in place of the prompt only where most users keep it, such as the account they used last (Carbon, Default option).

- **Do**: the Title always shows above; the prompt inside says what to do.
- **Don't**: the label in the prompt: once a value is chosen, nothing says what it is.

## The list

What the Select opens is a Menu's or a Dropdown menu's, not this set's: the rules here are what a screen puts in it.

- **Order**: by what the options are (amounts and dates increasing, names alphabetical in Thai order), else the most chosen first (Carbon, List order).
- **Options**: short, one line each, with no decorative icon; the chosen one carries the check (Carbon, Option text). A long option ends in "…" in the field (Content).
- **Length**: short enough to read without scrolling far (Carbon starts a scroll at the sixth option); past that, give a search instead (When not to use).

## Required and optional

As [Text field](text-field.md): mark only the less common kind, spelled out in the Title: "(ไม่บังคับ)" or "(จำเป็น)". No asterisk, and never in the Helper text (Base; Carbon, Dropdown: Optional versus required).

- **Do**: mark only the less common kind: here the one optional Select.
- **Don't**: an asterisk on every required Title: it needs a legend, and a word is read by everyone.

## States

Ten `State`s; a Select passes through only a few in one task. Which to use when:

- **Error** when a required Select is left on its prompt and the user tries to go on, or the system rejects the choice (Carbon, States and Validation). The message is under its field and says what to choose. Don't show it before the user has had the chance to choose, and keep the set's red stroke, glyph and message: they are what makes the state accessible (Base, Text field: Timely validation). The form's Button stays enabled, so the user finds out what is missing (Base, Input & forms: avoid disabled buttons).

- **Do**: after the user tries to go on: Error on the one left empty, saying what to choose.
- **Don't**: every Select in Error before the user has chosen anything.

- **Read-only** for a value the user can't change but that is sent with the form: it stays in the focus order, so a keyboard reaches it, and it passes contrast; its chevron goes, since it opens nothing. **Disabled** leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and its value isn't sent: use it only while the form is being sent (Base, Text field).

- **Do**: Read-only for a value the user can't change but that is sent with the form.
- **Don't**: Disabled for it: the value leaves the Tab order and isn't sent.

- **Loading** while the options are fetched, such as a bank's branches after the bank is chosen. **Skeleton** while the screen first loads (Carbon). **Active** is the list open, chevron up; **Focus** is focused with the list closed.

## Content

What a Title, a prompt, an option, a Helper text and an Error message say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | One to three words: what is chosen, with no colon | บัญชีรับเงิน | บัญชีที่คุณต้องการใช้รับเงิน: | Labels are scanned down the column; helper text holds the rest (Carbon) |
| Value text, prompt | "เลือก" and what to choose | เลือกบัญชีธนาคาร | ตัวเลือก | The prompt is in the value's colour, so it must say it is an instruction and what it asks for (Carbon: clear and concise) |
| Helper Text | What helps the user choose, in one short line | เงินเข้าภายใน 1 วันทำการ | เลือกบัญชีธนาคารจากรายการ | A line that repeats the prompt helps no one choose (Carbon) |
| Error message | What to choose to go on | เลือกบัญชีที่จะรับเงิน | ข้อมูลไม่ถูกต้อง | The user fixes the field from the message alone (Carbon; Base) |

- Carbon's sentence case rules are English only: Thai has no case.
