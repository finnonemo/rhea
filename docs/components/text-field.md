# Text field

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Text field takes a short value the user types on a keyboard: a name, an email, a phone number, an amount (Base; Carbon). Its Title always shows above it, and its Helper text, or the state's message, sits under it. For a value longer than a line, use a [Text area](text-area.md) (Carbon, Variants).

## When to use

- A value the user can't pick from a preset list, or one that is quicker to type than to pick (Carbon).
- One line of text, under a Title that always shows.
- An amount inside a form: turn `Unit` on and pick `฿`, `หน่วย` or `%` on `_Unit suffix`; see Amounts.

## When not to use

- A choice from a known list: a [Select](select.md), Radio or Checkbox group (Carbon).
- A password or another secret: a [Password field](password-field.md) (Base's Secure property).
- A search: a [Search field](search-field.md). A PIN or a one-time code: a [Pin code](pin-code.md). The hero amount of a flow: an [Amount field](amount-field.md).
- More than a few words, or text that wraps: a [Text area](text-area.md), which also holds the character count (Base; Carbon).
- Answers the user only reviews: List items (States, Review).

## Anatomy

A Text field is a Title, a Field and a Detail line (Base: label, input, hint; Carbon).

1. **Title**: required. It names what goes in (Content).
2. **Field**: the box the user types in. Its fill and its stroke on Focus, Active and Error pass 3:1.
3. **Value**, or the **Placeholder** while the field is empty.
4. **Unit**: optional, after the value, shown by `Unit` and picked, not typed (Amounts).
5. **Status glyph**: Warning's glyph, or the Loading indicator.
6. **Helper text**, or the state's message: under the field. `Helper` hides the helper line; a state's message always shows.

## Placement

- **A column of full-width rows**: one field per row in the form's column, the Title above it, full width inside the 16 inset on a phone, one width down the column (HIG).
- **A grid only at Regular width**: 16 apart (Base's Compact layouts), a short value (a postal code) spanning fewer columns rather than stretched across the page (Carbon, Placement). At Regular width this replaces one width down the column.
- **Helper and Error text** under the field, nearest it (Base).
- **The keyboard** follows the content: number for digits, email, URL. A PIN or an amount has its own component ([Pin code](pin-code.md), [Amount field](amount-field.md)).

- **Do**: one field per row, full width inside the 16 inset.
- **Don't**: two fields across on a phone: the Titles run out of room at large type.

## Sizes

Three Sizes, by the Field's min height. Fields in one form take one Size (Carbon, Sizing).

| `Size` | Field | Use for |
| --- | --- | --- |
| Large | 56 | the default; a short form, or a field on its own on the screen (Carbon's large) |
| Medium | 48 | a long form, where the column runs past a screen |
| Small | 36 | a dense form or a tool, where space is tight (Carbon's small) |

- **Do**: one Size down the form: Large 56, Medium 48 or Small 36.
- **Don't**: Sizes mixed in one form.

## Placeholder and Helper text

- **The Placeholder** shows an example of the value, and shows whenever the field is empty: it marks where to type (Base, Placeholder always visible). Nothing the user needs goes only there, since it disappears at the first keystroke (Base; Carbon). It is never the field's accessible name, which is the Title: some screen readers read a Placeholder and some don't, so code relies on neither.
- **The Helper text** holds the format or the limit, and stays while the user types. An Error or Warning message takes its place (Carbon).

- **Do**: the Placeholder shows an example; the rule is in the Helper text, which stays.
- **Don't**: the rule in the Placeholder: it disappears as soon as the user types.

## Required and optional

Mark only the less common kind: where most fields are required, add "(ไม่บังคับ)" to the optional Titles; where most are optional, add "(จำเป็น)" to the required ones (Base; Carbon). Spell it out in the Title. No asterisk, and never in the Helper text, which is for the format and the messages (Base).

- **Do**: mark only the less common kind: here the one optional field.
- **Don't**: "Required" in the Helper text: that line is for the format and the messages.

## States

Eleven `State`s; a field passes through only a few in one task (Base). Which to use when:

- **Error and Success** check the value as it is typed, or when the user leaves the field: input validation (Base; Carbon, Validation). The message is under its field and says how to fix it. While the user types, show one at a time, and don't check a field the user hasn't reached. Keep the set's red stroke, glyph and message: they are what makes the state accessible (Base).

- **Do**: check the value as it is typed, and say how to fix it under the field.
- **Don't**: every field in Error at once, before the user has typed anything.

- **A required field left empty** is an Error once the user tries to go on, on each one left empty, with its own message ("กรอกอีเมล"). A filled field shows nothing; Success is for a value that was checked, not for one that is only filled. No State marks a field as filled or not.

- **Do**: after the user tries to go on: an Error on each field left empty, saying what to fill in.
- **Don't**: an Error on a field the user hasn't reached yet.

- **Read-only** for a value the user can't change but that is sent with the form: it stays in the focus order, so a keyboard reaches it and the value can be selected and copied. **Disabled** leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and its value isn't sent: use it on every field while the form is being sent, so nothing changes under the user (Base).

- **Do**: Read-only for a value the user can't change but that is sent with the form.
- **Don't**: Disabled for it: the value leaves the Tab order and isn't sent.

- **Review**: once every required field is filled and the user is checking the answers, show them as [List items](list-item.md), term and value, not as Read-only fields (Base, Read only versus Plaintext). An amount among them is a figure, `Trailing=Value`.

- **Do**: on the review step, the answers are List items.
- **Don't**: Read-only fields on a review screen.

- **Loading** while the value is checked, such as a referral code. **Warning** for a value that can go through but may cause a problem the user should check (Carbon, States). **Skeleton** while the screen first loads (Carbon). **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard, and the Focus ring means the same.

## Amounts

An amount in a form: the figure in the value and the unit in `Unit`, after it. The hero amount of a flow is an [Amount field](amount-field.md).

- **Pick the unit**: `฿`, `หน่วย` or `%`, on the nested `_Unit suffix`. Only a count's own word (`งวด`, `คน`) is typed into the part, after the figure, with a space before it (Unit suffix).
- **Money beside a figure is `฿`**, never `บาท`. In a sentence, such as the Helper text "ขั้นต่ำ 1,000 บาท", it is `บาท`.

- **Do**: the unit in its own Unit part, after the figure.
- **Don't**: the unit typed into the value.

## Content

What a Title, a Placeholder, a Helper text and a message say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Short: it names what goes in, with no colon | ชื่อเล่น | ชื่อเล่นที่ต้องการให้เราเรียก: | A Title is scanned down the column; the field itself shows where to type (Carbon) |
| Title, optional | "(ไม่บังคับ)" after the Title, on the less common kind only | ชื่อเล่น (ไม่บังคับ) | ชื่อเล่น* | An asterisk needs a legend; a word is read by everyone (Base) |
| Placeholder text | An example of the value, starting "เช่น" | เช่น somchai@example.com | กรอกอีเมลของคุณ | An instruction repeats the Title; an example shows the format. "เช่น" keeps it from reading as a value already typed |
| Helper Text | The format or the limit, in one short line | อย่างน้อย 6 ตัว ไม่มีช่องว่าง | จำเป็นต้องกรอก | The line is for the format and the messages, not for marking a required field (Base) |
| Error message | What is wrong and how to fix it | เบอร์โทรศัพท์ต้องมี 10 หลัก | ข้อมูลไม่ถูกต้อง | The user fixes the value from the message alone (Carbon; Base) |

- Carbon's sentence case and punctuation rules are English only: Thai has no case.
