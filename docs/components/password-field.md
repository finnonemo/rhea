# Password field

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Password field takes a secret the user types on the full keyboard: the value shows as dots, and the eye at the field's trailing edge shows it while the user checks it (Carbon, Password input; HIG, secure text fields). Its Title always shows above it, and its Helper text, or the state's message, sits under it, as on a [Text field](text-field.md).

## When to use

- A secret the user makes up and types on the full keyboard, letters, digits and symbols, of any length: the account password at sign-in, a new password, a password change (HIG: always a secure field for a password).

- **Do**: a password goes in a Password field: it shows as dots.
- **Don't**: a password in a Text field: anyone nearby can read it.

## When not to use

- A PIN of a fixed length, 4 or 6 digits, entered on the number pad, or a one-time code: a [PIN code](pin-code.md). It shows one cell per digit and has no eye.

- **Do**: a 6-digit PIN: a PIN code, one cell for each digit.
- **Don't**: a PIN in a Password field: the user can't see how many digits are left.

- A value that isn't secret, such as an email or an account number the user checks: a [Text field](text-field.md).
- An amount: a Text field with `Unit` on, or an [Amount field](amount-field.md). A secret has no unit, so the set has none.

## Anatomy

A Password field is a Title, a Field and a Detail line, with the eye at the Field's trailing edge (Carbon: label, field, masked value, view icon, helper text).

1. **Title**: required. It says which secret goes in (Content).
2. **Field**: the box. Its fill and its stroke on Focus, Active and Error pass 3:1.
3. **Value**: dots while masked, the typed value while shown; the Placeholder while the field is empty.
4. **Status glyph**: Warning's glyph, or the Loading indicator, before the eye.
5. **Eye**: shows the value (`eye`), or hides it again (`eye-slash`), through `Show text`. It has no target of its own: the whole field is the target (Hit target).
6. **Helper text**, or the state's message: under the field.

## Placement

- **A column of full-width rows**: one per row in the form's column, the Title above it, full width inside the 16 inset on a phone; the grid only at Regular width. A new password and its confirmation are two rows, one under the other.
- **Helper and Error text** under the field, nearest it.

- **Do**: one per row, full width, in the form's column.
- **Don't**: two across on a phone: the Titles and the hints run out of room.

## Sizes

Three Sizes, by the Field's min height, as Text field's: Large 56 the default, Medium 48 for a long form, Small 36 for a dense form or a tool. A Password field takes the Size of the Text fields around it (Carbon: the password input takes the text input's heights).

- **Do**: one Size down the form: here Large, as the email above it.
- **Don't**: Sizes mixed in one form.

## Showing the password

- **Masked until the user asks**: the field opens with `Show text=False`. The eye switches it to `Show text=True`, and the eye-slash follows; a second tap hides it again (Carbon: the user toggles the view icon; HIG).

- **Do**: masked when the screen opens; the eye shows it when the user wants to check.
- **Don't**: shown when the screen opens: anyone nearby can read it.

- **Empty when the screen opens**: the app never stores a password or fills it in itself. The phone's own password AutoFill may fill it, at the user's choice (Base, Input & forms: never autofill a password; HIG; "never prefilled").

- **Do**: empty when the screen opens; the phone's password AutoFill can fill it.
- **Don't**: filled in by the app: the app never stores or fills a password.

## A new password

- **The rules before typing**: the Helper text lists them, the length and what the password must hold, so the user reads them before typing, not first in an Error (Carbon: detailed helper text listing the requirements; Base, Inclusive content: the rule comes before the input). Check the rules as the user types, before they leave the field (HIG).

- **Do**: the rules in the Helper text, before the user types.
- **Don't**: a vague hint: the user learns the rules only from an Error.

- **Confirming it**: when a second field repeats the new password, a mismatch is an Error on the second field only, with a message that says so: "รหัสผ่านไม่ตรงกัน" (Base, Messages; as Text field's one message under its field).

- **Do**: the message under the field that's wrong, saying what's wrong.
- **Don't**: both fields in Error, with a message that doesn't say what's wrong.

- **Weak but allowed**: a password that meets the rules but is easy to guess is a Warning, and the user can go on. Error is for one that can't go through (Carbon, States: Warning for a value that may cause a problem).

- **Do**: allowed but easy to guess: a Warning, and the user can go on.
- **Don't**: an Error for a password that's allowed: the user thinks they can't go on.

## States

Eleven `State`s, as [Text field's](text-field.md): Error and Success check the value as it is typed, a required password left empty is an Error once the user tries to go on, Loading while the value is checked, Skeleton while the screen first loads, and Disabled on every field while the form is being sent: out of the Tab order on the web, still found and announced as unavailable by a mobile screen reader, its value not sent. **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard; A wrong password at sign-in is the sign-in Pattern's outcome: its message names the pair, "อีเมลหรือรหัสผ่านไม่ถูกต้อง", not which of the two was wrong.

## Content

What a Title, a Placeholder, a Helper text and an Error message say. The Placeholder is never the accessible name, and nothing the user needs is only there. The value itself has no row: typing into it would show the password.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Short: "รหัสผ่าน", with no colon | รหัสผ่าน | รหัส: | "รหัส" alone could be a PIN or a one-time code; the user needs to know which secret (HIG: don't call a sign-in secret a passcode) |
| Placeholder text | A short prompt, never an example password | กรอกรหัสผ่าน | เช่น Abc12345 | An example password invites people to use it; the rules go in the Helper text (Carbon) |
| Helper Text | The rules: the length and what it must hold | อย่างน้อย 8 ตัว มีทั้งตัวอักษรและตัวเลข | ตั้งรหัสผ่านที่ปลอดภัย | The user meets the rules before typing, not first in an Error (Carbon; Base, Inclusive content) |
| Error message | The rule that was missed | รหัสผ่านต้องมีอย่างน้อย 8 ตัว | รหัสผ่านไม่ถูกต้อง | "Invalid password" doesn't say what to fix (Base, Messages) |

- Carbon's sentence case rules are English only: Thai has no case.
