# Text area

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Text area takes free text that runs past one line: a message to an adviser, a reason, a description (Carbon, Variants). Its Title always shows above it, an optional character count sits beside the Title, and its Helper text, or the state's message, sits under it. The field starts 3 lines tall and grows as the text wraps. For a short value on one line, use a [Text field](text-field.md).

## When to use

- An open question, whose answer is more than a few words and can run to several lines: "อยากให้ที่ปรึกษาช่วยเรื่องอะไร" (Carbon, Variants; Base, Input & forms).
- Free text with a limit the user should see while typing: turn `Character count` on (Character count).

- **Do**: a Text area for an open question, whose answer runs past a line.
- **Don't**: a Text area for a one-line value: use a Text field.

## When not to use

- One line of text, such as a name, an email or a number: a [Text field](text-field.md). Uber's Text field may wrap, but not for long-form input (Base, Vertical overflow vs Text area).
- A choice from a known list: a [Select](select.md), Radio or Checkbox group (Carbon; Base, Input & forms).
- A password or another secret: a [Password field](password-field.md). An amount: a Text field with `Unit`, or an [Amount field](amount-field.md).
- Answers the user only reviews: List items ([Text field, States](text-field.md), Review).

## Anatomy

A Text area is a label row, a Field and a Detail line (Carbon; Base).

1. **Title**: required. It names what goes in (Content).
2. **Character count**: optional, at the end of the label row, shown by `Character count` (Character count).
3. **Field**: the box the user types in, at least 3 lines tall, growing with the text. Its fill and its stroke on Focus, Active and Error pass 3:1.
4. **Value**, or the **Placeholder** while the field is empty. On Warning the glyph sits at the end of its first line.
5. **Helper text**, or the state's message: under the field. `Helper` hides the helper line; a state's message always shows.

## Placement

- **A column of full-width rows**: one Text area per row in the form's column, the Title above it, full width inside the 16 inset on a phone (HIG). Never two across: a narrow column wraps both the Titles and the text.
- **Height**: 3 lines when empty, growing as the text wraps (HIG: any height). No resize handle.

- **Do**: one Text area per row, full width inside the 16 inset.
- **Don't**: two across on a phone: the Titles and the text wrap in a narrow column.

## Sizes

Three Sizes; they change the Title's and the value's text styles (17 · 16 · 15) and the glyph step, not the Field's 3-line minimum. A Text area takes the Size of the fields in its form, so its Title and text match theirs (Carbon, Sizing). Which Size a form takes: [Text field, Sizes](text-field.md).

- **Do**: the Text area takes the Size of the fields in its form: here Medium.
- **Don't**: a Text area in another Size from the fields above it.

## Character count

Turn `Character count` on only where the text should stay short, and write it `<count>/<limit>`: "0/150" (Base; Carbon, Character counter).

- Never limit an address or a person's name: a limit cuts off what the user needs to write (Base).
- A message, a reason or a review takes a generous limit, or none: a short one stops the user saying what happened (Base, Caution).

- **Do**: a count where the text should stay short: a portfolio's description.
- **Don't**: a limit on an address: it cuts off what the user needs to write.

**Over the limit**, the user can go on typing, and the field shows `State=Error` with a message that says by how much: "เกินมา 17 ตัวอักษร" (Base: "17 over"). The count stays grey; the Error stroke, glyph and message carry it (Component variables and Theme tokens).

- **Do**: over the limit, the field turns Error and the message says by how much.
- **Don't**: only the count shows it: a number in grey is easy to miss.

**The count holds the count only**: any other note, such as the language to write in, goes in the Helper text (Base).

- **Do**: the count shows the count only; anything else goes in the Helper text.
- **Don't**: other text in the count's place: it reads as the limit.

## Placeholder and Helper text

- **The Placeholder** shows an example of the text and shows whenever the field is empty (Base, Placeholder always visible). Nothing the user needs goes only there, since it disappears at the first keystroke (Base; Carbon). It is never the field's accessible name, which is the Title.
- **The Helper text** holds the limit's reason, what to leave out, or the format, and stays while the user types. An Error or Warning message takes its place (Carbon).

- **Do**: the Placeholder shows an example; the rule is in the Helper text, which stays.
- **Don't**: the rule in the Placeholder: it disappears as soon as the user types.

## Required and optional

As [Text field's](text-field.md): mark only the less common kind, spelled out in the Title, "(ไม่บังคับ)" or "(จำเป็น)"; no asterisk, and never in the Helper text (Base; Carbon).

## States

Ten `State`s, Text field's without Loading. Which to use when, as [Text field's States](text-field.md):

- **Error and Success** check the text when the user leaves the field or tries to send: a required Text area left empty, or text over the limit. The message is under its field and says how to fix it. Don't show several at once, and don't check a field the user hasn't reached (Base, Timely validation; Carbon, Validation).

- **Do**: after the user tries to send: one message, under its field, saying how to fix it.
- **Don't**: every field in Error before the user has typed anything.

- **Read-only** for text the user can't change but that is sent with the form, such as the question a reply answers: it stays in the focus order, so a keyboard reaches it and the text can be selected and copied. **Disabled** leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and its value isn't sent: use it on every field while the form is being sent (Base). On a review step, show the answers as [List items](list-item.md), not as Read-only fields (Base).

- **Do**: Read-only for text the user can't change but that is sent with the reply.
- **Don't**: Disabled for it: the text leaves the Tab order and isn't sent.

- **Warning** for text that can go through but that the user should check first, such as a phone number or an account number typed into a message (Carbon, States). **Skeleton** while the screen first loads (Carbon). **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard.

## Content

What a Title, a Placeholder, a count, a Helper text and a message say. Base has no Content tab for its Textarea.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Short: it names what goes in, with no colon | ข้อความถึงที่ปรึกษา | ข้อความที่คุณอยากส่งถึงที่ปรึกษาของคุณ: | A Title is scanned down the column; the field itself shows where to type (Carbon) |
| Placeholder text | An example of the text, starting "เช่น" | เช่น อยากเริ่มลงทุนเพื่อเกษียณ | พิมพ์ข้อความของคุณที่นี่ | An instruction repeats the Title; an example shows what kind of answer is wanted |
| Count | The count and the limit, `<count>/<limit>`, figures only | 0/150 | ไม่เกิน 150 ตัว | The figures update as the user types; a sentence there reads as a hint, which it isn't (Base) |
| Helper Text | What to leave out, or the format, in one short line | ไม่ต้องใส่เลขบัญชีหรือรหัสผ่าน | จำเป็นต้องกรอก | The line is for the format and the messages, not for marking a required field (Base) |
| Error message | By how much it is over, or how to fix it | เกินมา 17 ตัวอักษร | ข้อความยาวเกินไป | The user fixes the text from the message alone: how many characters to cut (Base: "17 over"; Carbon) |

- Carbon's sentence case and punctuation rules are English only: Thai has no case.
