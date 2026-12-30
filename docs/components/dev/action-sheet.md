# Action Sheet: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). On iOS, use the system's own action sheet. When to use an Action Sheet, and what to write in it, is in its [usage page](../action-sheet.md).
> The colours and text styles are generated from the design's own values; the sizes are read from the design file.

## Choose what to build

| You need | Build |
|---|---|
| Two to four choices and a Cancel, about something the user just did | an **Action Sheet** |
| Actions or a view setting that the user opens from a button, such as ⋮ | a [Menu](menu.md) |
| One question or a critical message, with up to three answers | an [Alert](alert.md) |
| A form, a long list, more than four choices or several steps | a [Sheet](sheet.md) |
| A few related controls beside their button, on a wide screen | a [Popover](popover.md); on a phone, a Sheet |
| An explanation of one thing, at any width | a [Toggletip](toggletip.md) |

One choice and a Cancel is also an Action Sheet when it asks before unsaved changes are lost: "discard" or stay.

| Platform | Build it with |
|---|---|
| iPhone | the system's action sheet: `.confirmationDialog` with `titleVisibility: .visible` in SwiftUI, so that the Title shows, or `UIAlertController` with `.actionSheet` in UIKit. It draws its own glass, buttons and motion. Don't copy the look on this page |
| iPad | the same system call, which shows a popover at the control. Give it no Cancel |
| Android | your own bottom-aligned dialog with this look. A standard `ModalBottomSheet` is full width and sits on the bottom edge, which isn't this design |
| Web, at every width | your own element with `role="dialog"`: this look, with its scrim and Cancel. **Open question 1** |

The rest of this page is the Android and web look. The order of the buttons and the words are the same on iOS.

## Anatomy

```
Scrim                    the whole screen, dimmed
Sheet                    300 wide, radius 16, with a shadow, near the bottom
  Title                  what the choice is about; wraps, never cut
  Message                optional; wraps, never cut
  Choices                one button each, full width
  Cancel                 always last
```

There is no close button (X), no grabber and no icon on the sheet itself. A choice may have a leading icon; then all have one.

**Order, from the top**

1. The choices, as equals. Most likely first. **Open question 5**
2. The choice that deletes data, if there is one. One at most.
3. **Cancel**, always at the bottom. Its words may say what the user goes back to, such as "แก้ไขต่อ".

The destructive choice sits next to Cancel, not at the top. Keep this order on every platform.

## Color

![Two Action Sheets in Light and Dark, one with a choice that deletes and one with equal choices, with the tokens of the surface, the texts and each button](pictures/action-sheet-color.png)

| Part | Token |
| --- | --- |
| **Surface** | `--layer-01` |
| **Title** and **Message** | `--text-primary` |
| **Scrim**, over the whole screen | `--miscellaneous-overlay` |

- The shadow is y 8, blur 24, black at 12%.

| Button | Look | Fill | Label |
| --- | --- | --- | --- |
| **A choice** | Secondary Default | `--button-secondary` | `--text-primary` |
| **A choice that deletes data** | Primary Danger | `--button-danger` | `--text-on-color` |
| **Cancel** | Tertiary Default | none | `--text-primary` |

- These are Medium [Buttons](button.md). Their hover, pressed and focus looks are on that page.
- A sheet where nothing is deleted has no Primary button.
- Red is only for a choice that removes data. Stopping or leaving without losing anything isn't one.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every sheet | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Message** | every sheet | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Button label** | every button | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The Title and the Message are aligned to the start.

## Structure and size

![An Action Sheet's outer padding and width, its text padding and styles, and its buttons with 8 between them](pictures/action-sheet-size.png)

| Part | Width | Padding | Gap inside |
| --- | --- | --- | --- |
| **Surface** | 300 | 14 on all sides | none |
| **Title and Message** | fills, 272 | 8 `--spacing-03` at the top and sides, 24 `--spacing-06` at the bottom | 10 |
| **Choices** | fill, 272 | none | 8 `--spacing-03` |
| **Cancel** | fills, 272 | none | 8 `--spacing-03` above it |

- In px, with the token's name in code where it has one.
- The radius is 16 `--radius-lg`. The height fits the content.
- The buttons are 48 high, so nothing needs a larger touch target.
- With no Message, the 24 stays under the Title.
- There is no Skeleton.

**Where it goes**

- On a phone, and on wider web and Android screens too: the same 300 wide sheet, centred left to right, its bottom 16 above the safe area. Never in the middle of a phone screen like an Alert. **Open questions 1 and 2**
- On a screen narrower than 332, keep 16 at each side and let the sheet be narrower.
- On the web, the safe area is `env(safe-area-inset-bottom)`; on Android, the navigation bar's inset.

**What is over what**, from the bottom:

1. The screen, with its navigation bars.
2. A [Sheet](sheet.md) and its scrim, if one is open.
3. The Action Sheet's scrim, which covers everything below.
4. The Action Sheet.
5. The [System banner](system-banner.md), if one is showing: it stays in view above the Action Sheet and isn't dimmed. **Open question 6**

## States

![An Action Sheet with keyboard focus on its first choice and on Cancel, in Light and Dark](pictures/action-sheet-states.png)

- The sheet itself has no states. Only its buttons do.
- A tap on a choice closes the sheet at once, so no button here shows Loading. If the work takes time, show that on the screen behind.
- Don't show a choice that can't be used. Leave it out.

## Behaviour

**What opens it.** Something the user just did: a tap on Back, on Close or on a button. Never a timer, the app starting or a screen loading.

**What closes it**

| The user | What happens |
|---|---|
| Taps a choice | it closes and the action runs |
| Taps Cancel | it closes and nothing changes |
| Taps the scrim | the same as Cancel |
| Swipes it down | the same as Cancel |
| Presses Escape, goes Back on Android, or makes the two-finger scrub in VoiceOver | the same as Cancel |

- This differs from an Alert, where a tap on the scrim does nothing.
- **One at a time.** If a choice needs a second question, close the sheet first.
- **Over a Sheet:** the Sheet stays open and dimmed. Escape or Back closes only the Action Sheet. Make the Sheet inert too while the Action Sheet is open.
- **The page behind doesn't scroll** and can't be used. On the web, set `overflow: hidden` on the page, and keep the scrollbar's space with `scrollbar-gutter: stable`.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Enters: slides up from below the screen | 400 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only, 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |
| The scrim fades in | 700 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | the same short fade |
| Leaves: slides down, and the scrim fades with it | 240 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | the same short fade |

- The buttons work from the first moment: don't wait for the motion to end.
- iOS uses the system's own motion. The sheet gives no haptic.

**Many choices and large text**

- Keep to four choices, so that all are in view without scrolling. For more, use a [Sheet](sheet.md) with [List items](list-item.md).
- Every text wraps, button labels too, and the sheet and its buttons grow.
- With large text the sheet can be taller than the screen. Then keep it 16 below the top safe area, scroll the Title, the Message and the choices, and keep Cancel in view. **Open question 3**

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="dialog"` with `aria-modal="true"` | the system's action sheet | a dialog window |
| Name | the Title, with `aria-labelledby` | the Title | the Title, as `paneTitle` |
| Message | `aria-describedby` | read after the Title | read after the Title |
| Choices and Cancel | `<button>` | the system's buttons, with the `.destructive` and `.cancel` roles | `Role.Button` |
| Scrim | no role and no Tab stop | the system's | hidden from TalkBack |

- **What is read when it opens:** the Title, the Message, then the button that has focus. Don't add a live region.
- **Where focus starts:** on the first choice. If a choice deletes data, on Cancel, so that Enter never deletes by accident.
- **Focus trap:** Tab and Shift+Tab go round the buttons and never leave the sheet. Make the page behind inert (`inert` on the web).
- **Order:** Title, Message, the choices from the top, then Cancel.
- **Keys:** Tab moves, Enter and Space press the button, Escape is Cancel.
- **When it closes,** focus goes back to the element that opened it. If that is gone, move it to the nearest heading.
- **Over a Sheet:** after Cancel, focus goes back to the control in the Sheet. After a choice that closes the Sheet too, such as "discard", it goes to whatever opened the Sheet.
- A destructive choice is named by its words, never by red alone.

## Example

One way to write it, not the only one.

```html
<div id="app" inert>…</div>

<div class="scrim"></div>
<div class="action-sheet" role="dialog" aria-modal="true"
     aria-labelledby="leave-title" aria-describedby="leave-message">
  <h2 id="leave-title">ออกจากคำสั่งซื้อนี้?</h2>
  <p id="leave-message">บันทึกไว้แล้วกลับมาทำต่อภายหลังได้</p>
  <button type="button" class="button button--secondary">บันทึกเป็นแบบร่าง</button>
  <button type="button" class="button button--primary button--danger">ทิ้งคำสั่งซื้อ</button>
  <button type="button" class="button button--tertiary">แก้ไขต่อ</button>
</div>
```

- The sheet sits outside the part that is `inert`. Take `inert` away when it closes.
- **Over a Sheet,** the page is already `inert`. Set `inert` on the Sheet when the Action Sheet opens, and take it from the Sheet alone when the Action Sheet closes. The page stays `inert` until the Sheet closes.
- Call `focus()` on the button where focus starts: here, the last one.

## Check your build

- [ ] On iOS, it is the system's own action sheet.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It sits at the bottom, 300 wide, above the safe area.
- [ ] Cancel is last, and the choice that deletes is just above it.
- [ ] A tap on the scrim, a swipe down, Escape and Back all do what Cancel does.
- [ ] With a destructive choice, focus starts on Cancel.
- [ ] Tab never leaves the sheet, and focus goes back to where it was.
- [ ] The page behind doesn't scroll or jump.
- [ ] Over a Sheet, Tab and a screen reader can't reach the Sheet, and Cancel leaves it open.
- [ ] With text at 200% and long Thai labels, nothing is cut and Cancel is in view.
- [ ] With reduced motion, it fades and doesn't slide.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-danger` | `Button/button-danger` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` | Red/125 `#d60808` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--miscellaneous-overlay` | `Miscellaneous/overlay` | Black/20A `#00000033` | Black/50A `#00000080` | Black/50A `#00000080` | Black/50A `#00000080` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Place on a wide screen.** The design uses the same sheet on wider web and Android screens. It places it at the bottom on a phone, and one note in the design puts it in the middle from 600 wide. This draft keeps it at the bottom at every width.
2. **Width and place.** The design draws the sheet 300 wide on every phone, 16 from the bottom. A wider sheet, 16 from each side, was also considered. This draft keeps 300, and adds the safe area under the 16.
3. **Taller than the screen.** The design says an Action Sheet never scrolls, but with the largest text it can be taller than a phone. This draft scrolls everything above Cancel.
4. **One choice.** The design asks for two to four choices, yet asking before changes are lost can need only "discard" and stay. This draft allows it.
5. **Order of equal choices.** The design doesn't say. This draft puts the most likely first.
6. **The System banner over an Action Sheet.** As for an [Alert](alert.md), this draft keeps the bar in view above it, in a layer above the sheet and outside the inert part.
