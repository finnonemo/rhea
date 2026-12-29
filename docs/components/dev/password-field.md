# Password field: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). When to use a Password field, and what to write in it, is in its [usage page](../password-field.md).
> The tables are generated from the design's own values.

It looks like a [Text field](text-field.md) with a masked value, no unit, and an eye button that shows the value. Everything you need to build it is on this page.

## Anatomy

```
Title                        always shown, above the field
Field                        the box
  Value or Placeholder       one line, dots until the user asks to see it
  Warning icon or spinner    only in those states
  Eye                        a button: shows the value, or hides it
Line under the field         helper text, or the state's message with its icon
```

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the value, the line under the field and the eye](pictures/password-field-color.png)

| State | Field fill | Field stroke | Title | Value | Placeholder | Line under the field | State icon | Eye |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none | `--icon-primary` |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none | `--icon-primary` |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none | `--icon-primary` |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none | `--icon-primary` |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-negative` | `--icon-negative`, in the message | `--icon-primary` |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-positive` | `--icon-positive`, in the message | `--icon-primary` |
| **Warning** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-primary` | `--icon-warning`, in the field | `--icon-primary` |
| **Read-only** | `--background-primary` | `--border-subtle`, 2 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | none | `--icon-primary` |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | spinner, in the field | `--icon-primary` |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | none | `--icon-disabled` |

- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- **Icons** are Font Awesome Sharp Solid: `eye` and `eye-slash` on the button, `circle-exclamation` for Error, `circle-check` for Success, `triangle-exclamation` for Warning.
- **Skeleton**, while the screen first loads: the field in `--skeleton-element` and a 120 × 16 bar of the same colour, radius 4, for the Title. No text and no eye button.
- **Spinner**: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second. At 24 the ring is 20 across and 3 thick; at 20 it is 15 and 2.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Title** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Title** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Value, dots, placeholder** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, dots, placeholder** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Value, dots, placeholder** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Line under the field** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field, 56 high with 16 at each side, 8 under its Title and 8 above its helper text, with the eye at its right end](pictures/password-field-structure.png)

![Large, Medium and Small: 56, 48 and 36 high, with 16 at each side and the eye at the right end](pictures/password-field-size.png)

| Size | Field min height | Padding left, right | Gap inside | Radius | Eye icon | Warning icon | Spinner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 | 17 | 24 |
| **Medium** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 15 | 20 |
| **Small** | 36 `--sizing-control-small` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 15 | 20 |

- In px, with the token's name in code where it has one.
- 8 between the Title, the Field and the line under it; 4 between a message and its icon, which is 15. The field fills its column's width.
- Order inside the field: value, then the Warning icon or spinner, then the eye.
- Heights are minimums. The field grows when the user enlarges text; never fix its height.
- Use the same size as the other fields of the form. Large is the default.
- The Title and the line under the field wrap. The value and the placeholder stay on one line. While the user edits, a long value scrolls; it never runs under the eye.
- The design draws the eye as an icon only, 24 high. Give the button a hit area 48 wide and 48 high round the icon, without changing the look. **Open question 1**

## States

![The eleven states in Light and Dark](pictures/password-field-states.png)

The box holds two controls, the input and the eye. So the state sits on the input, and the box takes its look from it: `.field:has(input:focus)`, `.field:has(input[aria-invalid="true"])` and so on. Don't use `:focus-within` or a plain `.field:active`: focusing or pressing the eye would then show the field as in use.

| State | On the input | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` | while the pointer or finger is down on the input |
| Active | `:focus`, reached by a click or a tap | while the user edits |
| Focus | `:focus`, reached from the keyboard | while the user edits, after moving to the field with the Tab key |
| Error | `aria-invalid="true"` | the value can't go through, or a required field is empty after the user tries to go on |
| Success | your own class | the value was checked and passed. Not for "filled in" |
| Warning | your own class | the value is allowed, but the user should look at it, such as a password that is easy to guess |
| Read-only | `readonly` | the user can't change it, and it is sent with the form |
| Loading | `aria-busy="true"` | the value is being checked |
| Disabled | `disabled`, on the input and the button | while the form is being sent |

**Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches an input however it was reached. Remember the last input in script: a Tab key press sets `data-input="keyboard"` on the page's root, a `pointerdown` sets `data-input="pointer"`. Active is the default, so a field still shows it is in use if the script doesn't run.

An Error, Success or Warning always comes with a message, which takes the helper text's place.

### When states combine

- **Error, Success or Read-only, in focus:** keep that state's fill and stroke, and add a ring outside the field: 2 thick in `--focus`, a 2 gap, radius 12. **Open question 2**
- **Disabled** wins over every other state.

## Behaviour

- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.

### Show and hide

![The same field twice: masked with the eye, and shown with the eye-slash](pictures/password-field-show.png)

| The value is | Input | Icon | Button's name |
|---|---|---|---|
| Masked, the start | `type="password"` | `eye` | "Show password" |
| Shown | `type="text"` | `eye-slash` | "Hide password" |

- The field always opens masked. Only the button changes it: not a tap on the field, and not a timer.
- Changing it keeps the value, the cursor's place and the state. A click or a tap on the button must not take focus, or close the keyboard, when the user is editing. **Open question 7** Pressed by keyboard, focus stays on the button.
- The button is there in every state except Skeleton, even when the field is empty. It does nothing when Disabled.
- Let the platform draw the dots, one for each character. The eight dots in the pictures only stand for a value.
- When the form is sent, mask the value again. **Open question 3**
- While shown, keep the keyboard from changing the value: `autocapitalize="none"`, `autocorrect="off"`, `spellcheck="false"`.

### Autocomplete

Say what each field holds, so that the phone or a password manager can fill it in or save it.

| Field | `autocomplete` | iOS `textContentType` | Android content type |
|---|---|---|---|
| Sign-in: the email or user name above it | `username` | `.username` | `Username` |
| Sign-in: the password | `current-password` | `.password` | `Password` |
| Change password: the old one | `current-password` | `.password` | `Password` |
| New password, and the field that repeats it | `new-password` | `.newPassword` | `NewPassword` |

- Put the user name and the password in one `<form>` with a submit button. Where the password is on a second step, keep the user name in that form too, so it can be matched.
- Never set `autocomplete="off"`.
- The app never stores a password and never fills one in itself. The field is empty when the screen opens; the phone or a password manager may fill it when the user chooses.
- A one-time code or a PIN is not a password: use a PIN code.

### Paste

- **Open question 8** covers these three rules.
- Allow paste, drop and autofill in every password field, the repeated one too. Blocking them stops password managers, and makes people pick weaker passwords.
- Don't set a `maxlength` that cuts a pasted password without telling the user. If there is a longest length, show an Error.
- Send the value as it is: don't trim it or change its case.

### Signing in and new passwords

- **Sign-in:** don't check the password's rules. For a wrong sign-in, say that the email or the password is wrong, never which of the two. Show it as this field's Error. **Open question 4**
- **New password:** list the rules in the helper text before the user types, and check them as they type.
- **Repeated password:** when the two don't match, only the second field is in Error, with a message that says they don't match.
- An allowed but weak password is a Warning, and the user can go on.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="password">` with a `<label for>` | `SecureField`, `TextField` while shown | `EditText` / `TextField`, password input type |
| Name | the Title, never the placeholder | the same | the same |
| Value | not read while masked | the same | the same |
| Eye | `<button type="button">` with an `aria-label` | a button with a label | a button with a content description |
| Line under the field | `aria-describedby` | hint | error text for an Error |
| Keyboard | Tab: field, then eye. Enter or Space on the eye shows or hides | | |
| Disabled | out of the Tab order | announced as dimmed | announced as disabled |
| Read-only | stays in the Tab order | not editable | not editable |

- The button's name says what a press will do, and changes with the icon. Don't add `aria-pressed` as well. Hide the icon itself from a screen reader.
- The eye and the field are two separate stops. Don't put the button inside the `<label>`.
- When the eye has keyboard focus, draw a 2 ring in `--focus` round its icon, with a 2 gap. **Open question 5**

## Example

One way to write it, not the only one. A sign-in form after a wrong password:

```html
<form>
  <label for="email">อีเมล</label>
  <input id="email" name="email" type="email" autocomplete="username">

  <label for="password">รหัสผ่าน</label>
  <div class="field">
    <input id="password" name="password" type="password" autocomplete="current-password"
           autocapitalize="none" autocorrect="off" spellcheck="false"
           aria-invalid="true" aria-describedby="password-message">
    <button type="button" aria-label="แสดงรหัสผ่าน" aria-controls="password">
      <span class="icon icon-eye" aria-hidden="true"></span>
    </button>
  </div>
  <p id="password-message">อีเมลหรือรหัสผ่านไม่ถูกต้อง</p>

  <button type="submit">เข้าสู่ระบบ</button>
</form>
```

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] The field opens masked and empty.
- [ ] The eye keeps the value and the cursor's place, and doesn't send the form.
- [ ] A screen reader says "Show password" or "Hide password", and never reads a masked value.
- [ ] A password manager offers to fill the sign-in form, and to save a new password.
- [ ] Paste works in every password field.
- [ ] A click or a tap shows Active; the Tab key shows Focus.
- [ ] With text at 200%, the eye is still there and nothing is cut except a long value or placeholder.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-warning` | `Icon/icon-warning` | Orange/115 `#d3540c` | Orange/85 `#f47b37` | Orange/90 `#f3742b` | Orange/90 `#f3742b` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--support-success` | `Support/support-success` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-placeholder` | `Text/text-placeholder` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **The eye's hit area.** The design gives the eye no target of its own: the whole field is the target, and the icon is 24 high. A button that works needs one. This draft gives it 48 × 48, which on Small reaches 6 above and below the field.
2. **Focus on Error, Success and Read-only.** The design doesn't say how these show focus. This draft adds a ring outside the field, as [Text field](text-field.md) does.
3. **Masking again.** The design doesn't say when a shown password is hidden again, other than by the eye. This draft masks it when the form is sent.
4. **Where a wrong sign-in message goes.** The design gives its words, not its place. This draft puts it under the Password field, as its Error.
5. **The eye's focus look.** The design has none. This draft adds a ring round the icon.
6. **Hover.** The design has no hover look, so this draft shows no change on hover, on the field or the eye.
7. **Focus on a click of the eye.** The design doesn't say. This draft leaves focus and the keyboard where they are.
8. **Paste.** The design doesn't say. This draft always allows it, sets no cutting `maxlength`, and sends the value unchanged.
