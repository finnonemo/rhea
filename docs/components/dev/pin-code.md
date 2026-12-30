# PIN code: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a PIN code, and what to write in it, is in its [usage page](../pin-code.md).
> The tables are generated from the design's own values.

A PIN code takes a short code of digits (a PIN of 4 or 6, a one-time code of 6), one digit to a cell. It looks like several boxes, and it is **one field**.

## Choose what it holds

| Code | Length | Typed digits | `autocomplete` |
|---|---|---|---|
| The app PIN or a transaction PIN, which the user set | 4 or 6 | masked, `●` | `off` |
| A one-time code, sent by SMS or email | 6 | shown | `one-time-code` |

For a password with letters, use a [Password field](password-field.md). For a long number read off a card or a statement, use a [Text field](text-field.md).

`off` for a PIN is this draft's: the design names no value for it. **Open question 1**

## Anatomy

```
Title row                    the title; the spinner while Loading
Cells                        4 or 6 in one row
  Cell                       an empty ring ○, a dot ●, a digit, or the caret
Line under the cells         helper text, or the state's icon and message
```

## Color

![Enabled, Pressed, Active, Error, Success and Disabled in Light and Dark, with the tokens of the cell fill, stroke, value and line under](pictures/pin-code-color.png)

Each cell has one of these looks:

| Cell state | Fill | Stroke | Empty `○` | Typed `●` or digit |
| --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-placeholder` | `--text-primary` |
| **Pressed** | `--field-hover` | none | `--text-placeholder` | `--text-primary` |
| **Focus** | `--field` | `--focus`, 3 | `--text-placeholder` | the current cell is empty |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-placeholder` | the current cell is empty |
| **Error** | `--background-primary` | `--support-error`, 3 | `--text-placeholder` | `--text-primary` |
| **Success** | `--background-primary` | `--support-success`, 3 | `--text-placeholder` | `--text-primary` |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` |

What a whole field shows in each state, with the example of 6 digits:

| State | Cells | Title | Line under the cells | Icon |
| --- | --- | --- | --- | --- |
| **Enabled** | all empty | `--text-secondary` | `--text-helper` | none |
| **Pressed** | all empty | `--text-secondary` | `--text-helper` | none |
| **Focus** | 1 is the current cell, the rest empty | `--text-secondary` | `--text-helper` | none |
| **Active** | 1 and 2 typed, 3 is the current cell, the rest empty | `--text-secondary` | `--text-helper` | none |
| **Error** | all typed | `--text-secondary` | `--text-negative` | `--icon-negative` |
| **Success** | all typed | `--text-secondary` | `--text-positive` | `--icon-positive` |
| **Loading** | all typed | `--text-secondary` | `--text-helper` | spinner, at the end of the title row |
| **Disabled** | all empty | `--text-disabled` | `--text-disabled` | none |

- Draw a stroke inside the cell, so that nothing moves when it shows.
- **Icons** are Font Awesome Sharp Solid, 15: `circle-exclamation` for Error, `circle-check` for Success.
- **Caret**: `--miscellaneous-interactive`, 2 wide, 24 high, in the middle of the current cell.
- **Skeleton**, while the screen first loads: the cells in `--skeleton-element` with nothing in them, and a 120 × 16 bar of the same colour, radius 4, for the Title. No line under.
- **Spinner**, 20: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | All | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Digit, `●`, `○`** | All | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Line under the cells** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A 6-digit field twice: 8 between the title, the cells and the helper text, with cells 48 high, and 4 between cells](pictures/pin-code-structure.png)

![The two lengths: a row of 6 cells, 308 wide, and a row of 4, 204 wide](pictures/pin-code-size.png)

| Length | Cell | Gap between cells | Row width | Cell radius |
| --- | --- | --- | --- | --- |
| **6** | 48 × 48 | 4 `--spacing-02` | 308 | 8 `--radius-sm` |
| **4** | 48 × 48 | 4 `--spacing-02` | 204 | 8 `--radius-sm` |

- In px, with the token's name in code where it has one.
- 8 between the Title, the cells and the line under; 4 between a message and its icon.
- The Title and the message are as wide as the row of cells, and wrap inside it.
- The row never wraps. When it is wider than the space, make all cells narrower by the same amount. The design's cell has a minimum width of 48, so how narrow is not settled. **Open question 2**
- A cell grows taller when the user enlarges text.
- The whole field is one touch target. A tap on any cell, or between cells, focuses it.

## Masked and shown

![A masked PIN with six dots, and a one-time code with its digits shown](pictures/pin-code-shown.png)

- A PIN shows `●` for each digit at once. The digit is never drawn, not even for a moment. There is no eye button.
- A one-time code shows its digits, so the user can check them against the message.
- An empty cell shows `○` in both.

## States

![The nine states in Light and Dark](pictures/pin-code-states.png)

| State | On the web | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` on the field | while the pointer or finger is down |
| Focus | focus reached from the keyboard | the current cell has the focus stroke |
| Active | focus reached by a click or a tap | the current cell has a stroke and the caret |
| Error | `aria-invalid="true"` | the code is wrong or out of date |
| Success | your own class | the code is right, just before the next screen |
| Loading | `aria-busy="true"`, the input `readonly` | the code is being checked |
| Disabled | `disabled` | the user can't type |
| Skeleton | your own class | while the screen first loads |

- **Error and Success** are on every cell at once, never on one digit.
- There is no Read-only and no Warning.
- **The current cell** is the first empty one. When the code is full, it is the last cell.
- **Keyboard focus** also draws one ring round the whole row: 2 thick in `--focus`, a 2 gap, radius 12. The design shows this ring as a sample beside the component, not in the Focus state itself. **Open question 9**
- **Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches an input however it was reached. Remember the last input in script, as for a [Text field](text-field.md).

## Build it as one input

Use **one** real `<input>` over the row, and draw the cells from its value. Don't make one input for each cell: it breaks autofill, paste and Backspace, and a screen reader meets six fields.

- Make the input's own text and caret invisible, but don't hide the input itself. It must still take focus, taps, paste and autofill.
- Hide the drawn cells from screen readers with `aria-hidden="true"`.
- Keep the input's caret at the end. A tap on an earlier cell doesn't move it.
- On the web, set `type="password"` for a PIN and `type="text"` for a one-time code, with `inputmode="numeric"` on both.

## Typing, deleting and pasting

| The user | The field does |
|---|---|
| types a digit | fills the current cell and moves on |
| types anything else | ignores it |
| types a Thai digit, ๐ to ๙ | takes it as 0 to 9 |
| presses Backspace | empties the last filled cell, which becomes the current cell |
| selects all, then types | replaces the whole code |
| pastes | see below |

- **Paste:** remove spaces and hyphens. If only digits are left, and no more than the length, they fill the cells from the first and replace what was there. Otherwise nothing changes. Never cut a longer number to fit.
- Don't rely on `maxlength` for a paste: the browser cuts `123 456` to `123 45` before your code sees it. Handle the paste event yourself, then limit the length.
- **Autofill:** a one-time code fills every cell at once. iOS `textContentType = .oneTimeCode`; Android the SMS Retriever or the `smsOTPCode` autofill hint; web `autocomplete="one-time-code"`.
- A PIN is never filled in by the app. The field is empty when the screen opens.

The rules for Thai digits and for what a paste may hold are this draft's. **Open question 3**

## Sending and errors

- The code is sent as soon as its last cell is filled, whether it was typed, pasted or autofilled. There is no button.
- Send it once. While it is checked, show Loading and ignore more typing.
- A wrong code shows Error on all cells, with a message that says what happened and what is left, such as the tries left.
- **Clearing:** the design leaves this to the sign-in flow. This draft keeps the filled cells with the message, then clears the whole code on the next key: a digit starts a new code, and Backspace empties all. The message and the Error look go away, and focus stays. **Open question 4**
- When the request fails, not the code, say so in the message, clear the field and let the user type it again. **Open question 5**
- The server counts the tries, locks the account or the code, and ends an old one-time code. The screen never does this alone.

### Keep the code secret

- Never write the code to a log, an analytics event, a session recording, a crash report or a URL.
- Send it in the body of a `POST` request over HTTPS. Don't save it on the device.
- Clear it from the field and from memory when the code is right, when the request fails, when the screen closes and when the app goes to the background. After a wrong code, the cells stay until the next key, as above. **Open question 6**
- Tell session recording tools to skip the field, for a one-time code too.

## Behaviour

- The number pad opens on focus. Don't draw your own keypad.
- A cell's stroke and fill change in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.
- There is no shake on a wrong code.
- A link to send a new code belongs to the screen, not to this component.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | one `<input>` with a `<label for>` | one text field, number pad; secure for a PIN | one `EditText`, `numberPassword` for a PIN, `number` for a code |
| Name | the Title | the same | the same |
| Value | a PIN's digits are never read | "3 of 6 entered" | the same |
| Line under | `aria-describedby` | hint | error text for an Error |
| Error | `aria-invalid="true"` | read when it appears | the same |
| Keyboard | one Tab stop. Arrows don't move between cells | | |
| Loading | `aria-busy="true"` | busy | the same |
| Disabled | out of the Tab order | found, announced as dimmed | found, announced as disabled |

- Put the message in an element that is already on the page with `aria-live="polite"`, so that an Error is read.
- Don't announce each digit yourself, and don't move focus from cell to cell.
- The web has no setting that says "3 of 6 entered". This draft relies on what the browser reads for the input, and puts the length in the helper text. **Open question 7**

## Example

One way to write it, not the only one. A one-time code:

```html
<label for="code">รหัส OTP</label>
<div class="pin">
  <input id="code" type="text" inputmode="numeric" autocomplete="one-time-code"
         autocapitalize="none" spellcheck="false" aria-describedby="code-message">
  <div class="cells" aria-hidden="true">
    <span></span><span></span><span></span><span></span><span></span><span></span>
  </div>
</div>
<p id="code-message" aria-live="polite">กรอกรหัส 6 หลักที่ส่งให้คุณ</p>
```

For a PIN, use `type="password"` and `autocomplete="off"`.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Tab reaches the field once, and a screen reader meets one input.
- [ ] Autofill and paste fill every cell, `123 456` too.
- [ ] Backspace removes one digit at a time.
- [ ] The code is sent once, however it was filled.
- [ ] A PIN digit is never visible or read aloud.
- [ ] The code is in no log, URL, analytics event or recording.
- [ ] A wrong code turns every cell red and reads the message.
- [ ] The row stays on one line on a narrow screen.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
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

1. **`autocomplete` for a PIN.** The design names none. This draft uses `off`, so that a browser doesn't offer to save or fill it.
2. **A narrow row.** The design says cells shrink to fit, and also gives each cell a minimum width of 48. Six cells need 308. How narrow may a cell go?
3. **Thai digits and paste.** The design says paste fills the cells. It doesn't say what text is allowed. See the rules above.
4. **Clearing after an error.** The design leaves it to the flow. This draft clears on the next key.
5. **A failed request.** The design has no rule.
6. **When to forget the code.** The design has no rule.
7. **The count for a screen reader.** The design asks for "3 of 6 entered", with no way to do it on the web.
8. **Hover.** The design has no hover look, so this draft shows no change on hover.
9. **The ring for keyboard focus.** The Focus state draws a stroke on the current cell only. A sample beside it adds a ring round the row. This page draws both.
