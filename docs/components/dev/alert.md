# Alert: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). On iOS, use the system's own alert. When to use an Alert, and what to write in it, is in its [usage page](../alert.md).
> The colours and text styles are generated from the design's own values; the sizes are read from the design file.

## Choose what to build

An Alert is a small window over a dimmed screen. It asks one question and waits for the answer.

| Need | Use |
|---|---|
| One question or one critical message, with two or three answers | an Alert |
| Two short answers | Side by side: Dismiss, then Preferred |
| A label that doesn't fit, a third answer or large text | Stacked: Other, Preferred, then Dismiss |
| A message the user can only acknowledge | an Alert with one button, "ตกลง", and no Dismiss |
| More than three choices, or choices about something the user just did | an Action Sheet |
| A form, long content or several steps | a [Sheet](sheet.md) |
| News that needs no answer | a [Snackbar](snackbar.md) |

| Platform | Build it with |
|---|---|
| Web | your own element with `role="alertdialog"`. Not `window.confirm()` |
| Android | a Compose `Dialog` holding this look, or `AlertDialog` styled to match it |
| iOS | the system alert: `.alert` in SwiftUI, `UIAlertController` in UIKit. It draws its own glass, buttons and motion. **Open question 1** |

## Anatomy

```
Scrim                    the whole screen, dimmed
Alert                    300 wide, radius 16, with a shadow
  Title                  wraps, never cut
  Message                optional; wraps, never cut
  Text fields            optional: one or two, only when the answer is typed
  Actions                one to three buttons
```

There is no close button (X), no icon and no picture.

## Color

![Three Alerts in Light and Dark: two answers, one that deletes something, and three actions, with the tokens of the surface, the texts and each button](pictures/alert-color.png)

| Part | Token |
| --- | --- |
| **Surface** | `--layer-01` |
| **Title** and **Message** | `--text-primary` |
| **Scrim**, over the whole screen | `--miscellaneous-overlay` |

- The shadow is y 8, blur 24, black at 12%.

| Action | For | Button | Fill | Label |
| --- | --- | --- | --- | --- |
| **Preferred** | the answer the Alert asks for | Primary Default | `--button-primary` | `--text-on-color` |
| **Preferred, destructive** | the step that deletes data | Primary Danger | `--button-danger` | `--text-on-color` |
| **Other** | a third, related action | Secondary Default | `--button-secondary` | `--text-primary` |
| **Other, destructive** | a third action that discards, such as "Don't save" | Secondary Danger | `--button-secondary` | `--text-negative` |
| **Dismiss** | the way out: cancel, keep it | Tertiary Default | none | `--text-primary` |

- These are Medium [Buttons](button.md). Their hover, pressed and focus looks are on that page.
- Red is only for a step that deletes or discards something. Logging out isn't one.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every Alert | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Message** | every Alert | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Button label** | every action | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The Title and the Message are aligned to the start.

## Structure and size

![An Alert's outer padding and height, its text padding and styles, its buttons side by side and stacked, and its two text fields](pictures/alert-size.png)

| Part | Width | Padding | Gap inside |
| --- | --- | --- | --- |
| **Surface** | 300, on every screen | 16 `--spacing-05` on all sides | none |
| **Title and Message** | fills, 268 | 8 `--spacing-03` at the top and sides, 24 `--spacing-06` at the bottom | 10 |
| **Text fields**, one or two | fill | 24 `--spacing-06` at the bottom | 8 `--spacing-03` |
| **Actions**, side by side | two halves, 130 each, 82 for a label | none | 8 `--spacing-03` |
| **Actions**, stacked | fill, 268 | none | 8 `--spacing-03` |

- In px, with the token's name in code where it has one.
- The height fits the content.
- The buttons are 48 high, Medium, and so are the [Text fields](text-field.md). Nothing here needs a larger touch target.
- **Stack the buttons when a label is wider than 82.** Measure it with the text size the user has set.
- The fields fill the same width as the buttons. **Open question 2**
- With no Message, the 24 stays under the Title.
- There is no Skeleton.

**Where it goes:** in the middle of the screen, at every width, on a phone too. Never at the bottom.

**What is over what**, from the bottom:

1. The screen, with its navigation bars.
2. A [Sheet](sheet.md) and its scrim, if one is open.
3. The Alert's scrim, which covers everything below.
4. The Alert.
5. The [System banner](system-banner.md), if one is showing: it stays in view above the Alert and isn't dimmed. **Open question 3**

## States

![An Alert with keyboard focus on Dismiss, with its action running, and with a wrong entry in its field, in Light and Dark](pictures/alert-states.png)

| State | On the web | What happens |
|---|---|---|
| The action is running | `aria-busy="true"` on Preferred | Preferred shows Button's Loading and the Alert stays open. It closes when the action is done. **Open question 4** |
| An entry is wrong | `aria-invalid="true"` on the field | the Alert stays open, and the field shows Error with a message under it |

The Alert itself has no hover, pressed or focus look. Only its buttons and fields have states.

## Behaviour

**What closes it**

| The user | What happens |
|---|---|
| Taps Preferred or Other | the action runs, then the Alert closes |
| Taps Dismiss | it closes and nothing changes |
| Presses Escape, goes Back on Android, or makes the two-finger scrub in VoiceOver | the same as Dismiss |
| Taps the scrim | **nothing**: an Alert needs an answer |

- With one button, Escape and Back do what that button does.
- It never closes on a timer.
- It opens after something the user did, not when the app opens.
- **One at a time.** Never open an Alert from an Alert: close the first one, then open the next.
- **Over a Sheet:** the Sheet stays open and dimmed. Escape or Back closes only the Alert, and the next press is for the Sheet. Make the Sheet inert too while the Alert is open. **Open question 5**
- **The page behind doesn't scroll** and can't be used. On the web, set `overflow: hidden` on the page, and keep the scrollbar's space with `scrollbar-gutter: stable`, so the page doesn't jump.
- **Text fields:** check the entry when the user taps Preferred. If it is wrong, show the Error in the field and move focus to it. Never open a second Alert to say so.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The Alert enters: fades in and grows from 96% | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only, 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |
| The scrim fades in | 700 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | the same short fade |
| The Alert leaves: fades out and shrinks to 96%, and the scrim fades with it | 150 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | the same short fade |

- The buttons work from the first moment: don't wait for the motion to end.
- iOS uses the system's own motion. The Alert gives no haptic.

**Large text and small screens**

- Every text wraps and the Alert grows. Stack the buttons at large text sizes, since a Thai label breaks in the middle of a word in a narrow column.
- When the Alert is taller than the screen, or the keyboard is open, see **Open question 6**.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="alertdialog"` with `aria-modal="true"` | the system alert | a dialog window |
| Name | the Title, with `aria-labelledby` | the Title | the Title, as `paneTitle` |
| Message | `aria-describedby` | read after the Title | read after the Title |
| Actions | `<button>` | the system's buttons | `Role.Button` |
| Text field | a `<label>` that only a screen reader reads, or `aria-label` | an accessibility label | a content description |
| Scrim | no role and no Tab stop | the system's | hidden from TalkBack |

- **What is read when it opens:** the Title, the Message, then the item that has focus. Don't add a live region.
- **Where focus starts:**

| The Alert has | Focus starts on |
|---|---|
| a text field | the first field |
| a destructive Preferred | Dismiss, so that Enter never deletes by accident |
| neither | Preferred |

- **Focus trap:** Tab and Shift+Tab go round the fields and the buttons and never leave the Alert. Make the page behind inert (`inert` on the web), so that a screen reader can't reach it either.
- **Order:** Title, Message, fields, then the buttons in the order they are seen.
- **Enter:** in a text field, it presses Preferred, unless that is destructive. On a button, it presses that button.
- **When it closes,** focus goes back to the element that opened it. If that is gone, for example a deleted row, move it to the nearest heading or the next row.
- **The field's name:** the design shows no title over the field. Give it a name in code, since a placeholder isn't one. Tie the Error message to the field with `aria-describedby`.
- **A destructive action** is named by its words, never by red alone.

**On iOS,** give the system alert the same roles: `.cancel` for Dismiss, `.destructive` for one that deletes, and the default action for Preferred, never for a destructive one.

## Example

One way to write it, not the only one.

```html
<div id="app" inert>…</div>

<div class="scrim">
  <div class="alert" role="alertdialog" aria-modal="true"
       aria-labelledby="remove-title" aria-describedby="remove-message">
    <h2 id="remove-title">ลบบัญชีธนาคารนี้?</h2>
    <p id="remove-message">ข้อมูลบัญชีที่บันทึกไว้จะถูกลบ</p>
    <div class="alert__actions">
      <button type="button" class="button button--tertiary">เก็บไว้</button>
      <button type="button" class="button button--primary button--danger">ลบบัญชี</button>
    </div>
  </div>
</div>
```

- The Alert sits outside the part that is `inert`. Take `inert` away when it closes.
- **Over a Sheet,** the page is already `inert`. Set `inert` on the Sheet when the Alert opens, and take it from the Sheet alone when the Alert closes. The page stays `inert` until the Sheet closes.
- When a script opens the Alert, call `focus()` on the button or field where focus starts.
- A `<dialog>` opened with `showModal()` traps focus and handles Escape for you, but it covers a System banner. Give it `role="alertdialog"` if you use it.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It is in the middle of the screen, 300 wide, on a phone and on a desktop.
- [ ] A tap on the scrim does nothing.
- [ ] Escape and Back do the same as Dismiss.
- [ ] In a destructive Alert, focus starts on Dismiss, and Enter doesn't delete.
- [ ] Tab never leaves the Alert, and focus goes back to where it was.
- [ ] The page behind doesn't scroll or jump.
- [ ] A screen reader reads the Title and the Message once, and can't reach the page behind.
- [ ] Over a Sheet, Tab and a screen reader can't reach the Sheet. Escape closes the Alert and leaves the Sheet open, with the page behind it still inert.
- [ ] With text at 200%, a long Thai label stacks the buttons and nothing is cut.
- [ ] With reduced motion, it fades and doesn't grow.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-danger` | `Button/button-danger` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--miscellaneous-overlay` | `Miscellaneous/overlay` | Black/20A `#00000033` | Black/50A `#00000080` | Black/50A `#00000080` | Black/50A `#00000080` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **iOS, when the Alert must stay open.** The design asks for Loading and for an Error in the field, but the system alert closes on every tap and can show neither. This draft uses the system alert for a plain question. With a field, keep Preferred off until the entry can be used. When the app must check it with a server, or the action takes time, use a Sheet.
2. **The fields' width.** The design file draws the fields 272 wide and the buttons 268, so the fields stand out by 4 at one side. This looks like a mistake. This draft makes both 268.
3. **The System banner over an Alert.** The design wants the bar in view above the Alert, on iOS and Android. A system alert, an Android dialog window and a web `showModal()` all draw over the app, so put the bar in a layer above them, or draw the Alert inside the app's own window. On the web this draft does the same and leaves the bar out of the inert part, so that it is still announced and a pointer can close it. Tab stays in the Alert.
4. **While the action runs.** The design doesn't say what Dismiss does. This draft turns it off, and Escape and Back do nothing, since closing would hide how the action ended. If the action fails, the Alert closes and an Error Snackbar offers to try again.
5. **The scrim over a Sheet.** The design doesn't say whether the Alert brings a second one. This draft does, so that the Sheet is dimmed too.
6. **An Alert taller than the screen.** The design lets the Alert grow and gives no limit, and at the largest text size it can be taller than a phone. This draft keeps it 16 from the top and bottom of the safe area, and 16 above the keyboard, centres it in the space that is left, scrolls the texts and the fields, and keeps the buttons in view.
