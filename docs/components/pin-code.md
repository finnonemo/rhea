# PIN code

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A PIN code takes a short code of digits, one digit to a cell: 4 or 6 cells in one row, with its Title above and its Helper text, or the state's message, below, as on a [Text field](text-field.md) (Base: a PIN code is a text field with one container per character). It is one field: the cells show the digits as they are typed, and the code is read, checked and filled as one string (Base).

## When to use

- A fixed-length numeric code, 4 or 6 digits, typed digit by digit on the number pad: the app PIN, a transaction PIN, a one-time code (Base: access to accounts and data, and authorising sensitive actions). Thai copy: `รหัส PIN`, `รหัส OTP`.
- The system number keyboard enters the digits.

- **Do**: An app PIN: six digits on the number pad.
- **Don't**: A password in cells: it has letters and no set length. Use a Password field.

## When not to use

- A secret the user makes up and types on the full keyboard, letters, digits and symbols, of any length: the account password at sign-in, a new password, a password change. That is a [Password field](password-field.md), with its eye to show it (worded as Password field's Guidelines). `รหัสผ่าน` is a password, `รหัส PIN` a PIN and `รหัส OTP` a one-time code: never swap the words (HIG avoids "passcode" for an account sign-in).
- A long number the user reads off a card or a statement, such as an account, phone or ID number: a [Text field](text-field.md) on the number pad. Cells stop at six, and the number no longer reads as one (Carbon: a text input for a single line of free-form data).

- **Do**: An account number: a Text field on the number pad.
- **Don't**: A long number in cells: they stop at six, and it no longer reads as one number.

## Anatomy

A PIN code is a Title, a row of cells and a Detail line (Base: Text field's anatomy, with one container per character; Carbon: label, field, helper text).

1. **Title**: required. It names the code (Content).
2. **Cell**: one per digit, 48 square. The whole row is one field and one focus stop.
3. **A typed digit**: a dot `●` in a masked code, the digit in a one-time code (Masked or shown).
4. **The current cell**: its stroke and the cursor show where the next digit goes.
5. **Helper text**, or the state's message: under the row.

## Placement

- **Shrink, never wrap**: 4 to 6 cells in one row; when the row is narrower than the cells, the cells shrink to fill it (Base, Component width), never a second row.
- **Where it sits**: centred, or start-aligned with the screen's column, under the screen's heading; its Pattern decides which.
- **The keyboard**: the system number keyboard opens on focus; no keypad is drawn.
- **The error**: on the whole field only (Base; States).

- **Do**: One row of cells, centred under the heading.
- **Don't**: A code over two rows: it reads as two codes.

## Masked or shown

Masked by default; a one-time code shows its digits (Base, Masked vs Unmasked).

- **An app PIN or a transaction PIN is masked**: each typed digit is a `●` (`Content=Dot`), never shown, with no eye to show it. HIG: a secure field shows a small filled circle for each character.

- **Do**: An app PIN: each digit is a dot.
- **Don't**: An app PIN with its digits shown: anyone nearby can read it.

- **A one-time code shows its digits** (`Content=Digit` on each typed cell): the user copies it by hand from a message and checks it against that message (Base: unmasked where the code is typed by hand).

- **Do**: A one-time code: its digits show, so the user can check them against the message.
- **Don't**: A one-time code hidden behind dots: the user can't check what they typed.

## Length

As many cells as the code has digits: `Length=4` for a 4-digit PIN, `Length=6` for a 6-digit PIN or a one-time code (Base, Slot ranges). The code goes as soon as its last cell is filled, so a spare cell would leave the user waiting.

- **Do**: A 4-digit PIN: four cells, all filled.
- **Don't**: A 4-digit PIN in six cells: the user waits for two digits that never come.

## States

Nine `State`s; a PIN code passes through only a few in one task.

- **Error on the whole code**: the code is one string, so an error, and a success, shows on the whole field once it is filled, never on one cell (Base, Error and Success handling). The message says what went wrong and what is left, such as the tries left. What follows a wrong PIN is the sign-in Pattern's: clearing the cells, the `Error` haptic, a lockout message; Core has no shake.

- **Do**: A wrong PIN: every cell turns red, and the message says what to do.
- **Don't**: One cell marked wrong: the code is checked as a whole, never digit by digit.

- **Loading** while the code is checked; **Success** when it is right, just before the next screen; **Skeleton** while the screen first loads. **Disabled** only when the user can't type, such as once the code is on its way: it leaves the Tab order on the web, but a mobile screen reader still finds it and announces it as unavailable, and a value still in a Disabled field isn't sent. **Active** is editing after a tap or a click; **Focus** is the field reached from the keyboard.

## Autofill and paste

One field, not six:

- **A one-time code fills itself**: the field is one input marked as a one-time code, so the system offers the code from the message and fills every cell at once: iOS `textContentType = .oneTimeCode`, Android the SMS Retriever or the `smsOTPCode` autofill hint, the web `autocomplete="one-time-code"` (Apple, Authentication Services; Android, SMS Retriever).
- **Pasting fills every cell**, from the first (HIG, Entering data: let people paste).
- **Never prefilled**: a PIN is always typed, or replaced by Face ID or a fingerprint where the Pattern offers it (HIG, Entering data: never prepopulate a password field).

## Content

What a Title, a Helper text and an Error message say. Base's PIN code page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Names the code: รหัส PIN or รหัส OTP, with no colon | รหัส PIN | รหัสผ่าน | The user knows which secret to type; a password is a Password field's (Carbon: short, no colon) |
| Helper Text | For a one-time code, where it was sent; for a PIN, how many digits | ส่งรหัสไปที่ 08x-xxx-5678 แล้ว | กรอกรหัส | The user knows where to find the code before they look for it (HIG: be clear about the data you need) |
| Error message | What went wrong, and the tries left | รหัส PIN ไม่ถูกต้อง เหลืออีก 2 ครั้ง | เกิดข้อผิดพลาด | The user knows whether to try again before they are locked out (Carbon: an error message says how to fix it) |

- Carbon's sentence case rules are English only: Thai has no case.
- Mask a phone number or an email in the Helper text, as `08x-xxx-5678`.
