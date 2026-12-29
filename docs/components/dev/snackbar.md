# Snackbar: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android); the iOS glass look isn't here. When to use a Snackbar, and what to write in it, is in its [usage page](../snackbar.md).
> The tables are generated from the design's own values.

## Choose the leading part and the action

A Snackbar is a short message at the top of the screen about something the user just did. It is often called a toast.

| Need | Use |
|---|---|
| Say what happened | Leading=Icon, with the Status of the message |
| The words are clear without a glyph | Leading=None |
| A task is still running | Leading=Loading; its outcome replaces it |
| Undo, retry, cancel or open what changed | Action=Button: one button, and Close |
| It failed | Status=Error, always with Action=Button |

A message that stays true, or one the user must act on, is not a Snackbar: use an In-line banner or an Alert.

## Anatomy

```
Snackbar               the surface, radius 16, with a shadow
  Leading              optional: a glyph or spinner in a 24 × 24 box, by the first line
  Message              one; wraps, never cut. Only this is in the live region
  Action               optional: one text button
  Close                always with Action: an icon button, xmark
```

## Color

![A Snackbar with an action and one with a spinner, in Light and Dark, with the tokens of the surface, the message, the glyph, the button and the spinner](pictures/snackbar-color.png)

| Part | Token |
| --- | --- |
| **Surface** | `--background-inverse` |
| **Message** | `--text-inverse` |
| **Status glyph**, every Status | `--icon-inverse` |
| **Spinner**: ring, arc | `--border-on-color`, `--miscellaneous-interactive` |

- The surface is dark in Light and light in the dark themes.
- Every Status has the same colours. The glyph and the words tell them apart, never colour.
- The shadow is y 8, blur 24, black at 12%.

**Action and Close** are the Tertiary Inverse Medium [Button](button.md) and the icon button that matches it:

| State | Fill | Label and Close icon | Focus ring |
| --- | --- | --- | --- |
| **Enabled** | none | `--text-inverse` | none |
| **Hover** | `--button-tertiary-inverse-hover` | `--text-inverse` | none |
| **Keyboard focus** | `--button-tertiary-inverse-hover` | `--text-inverse` | `--focus-inverse` |
| **Pressed** | `--button-tertiary-inverse-active` | `--text-inverse` | none |

- The focus ring is 2 thick with a 2 gap, on keyboard focus only (`:focus-visible`).

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Message** | every Snackbar | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Action label** | with an action | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Three Snackbars: without an action, with one, and with a message on two lines, with the height, the padding, the gaps, the icon box and the buttons](pictures/snackbar-size.png)

| Action | Min height | Padding left | Padding right | Gap between parts | Radius |
| --- | --- | --- | --- | --- | --- |
| **None** | 56 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` | 16 |
| **Button** | 56 | 16 `--spacing-05` | 4 `--spacing-02` | 8 `--spacing-03` | 16 |

| Part | Padding top, bottom | Padding right | Size | Glyph size |
| --- | --- | --- | --- | --- |
| **Leading** | 16 `--spacing-05` | 8 `--spacing-03` | box 24 × 24 | 15 |
| **Text** | 16 `--spacing-05` | 0 | fills the row | none |
| **Close** | centred | none | 48 × 48 | 17 |

- In px, with the token's name in code where it has one. Icons are Font Awesome Sharp Solid.
- The glyph sits 16 from the message: the Leading part's 8 and the gap of 8.
- The spinner is a quarter arc on a ring, 20 across and 3 thick, one turn a second, in the middle of the box.
- The height is a minimum: each extra line of the message adds 24. The glyph stays by the first line, and the buttons stay centred.
- Action and Close are already 48 high, so they need no larger touch target. A tap on the rest of the Snackbar does nothing.
- There is no Skeleton: a Snackbar only appears after something happens.

**Where it goes**, always at the top:

| Screen width | Position and width |
|---|---|
| Up to 600 | top centre, right under the status bar, 8 from each side, over the navigation bar |
| Over 600 | top centre, 16 below the navigation bar (16 from the top edge without one), 320 to 540 wide |

With a [System banner](system-banner.md) on screen, the Snackbar shows under it.

A desktop web app may use the bottom centre or a corner instead, 16 from the edge, the same place on every screen. On a phone, never put it at the bottom.

## States

![One Snackbar for each Status, one with no leading part and one loading, in Light and Dark](pictures/snackbar-states.png)

| Status | Icon | Live region on the web |
| --- | --- | --- |
| **Info** | `circle-info` | `status` |
| **Success** | `circle-check` | `status` |
| **Warning** | `triangle-exclamation` | `status` |
| **Error** | `circle-exclamation` | `alert` |

- The Snackbar itself has no hover, pressed or focus look. Only its buttons have states.
- A designer may swap the glyph, for a trash can after a deletion for example. The Status stays.
- Leading=None and Leading=Loading use Status=Info.

## Behaviour

**How long it stays**

| Snackbar | It leaves |
|---|---|
| No action, message on one line | after 3 s |
| No action, two lines | after 5 s |
| No action, three lines or more | after 7 s |
| With an action | never by itself: on the action, on Close or on a swipe |
| Loading | when the task ends: the outcome takes its place at once |

- Count the lines as they are drawn, so enlarged text gets more time.
- Hover stops the timer. A swipe closes a Snackbar on a phone. **Open question 1**
- While a screen reader is on, a Snackbar with no action stays as long as the platform asks: `getRecommendedTimeoutMillis` on Android and 10 s on iOS. The web keeps 3, 5 and 7 s. **Open question 2**
- Show one at a time. The next waits until this one has left; only an outcome replaces its own Loading Snackbar without waiting.
- It follows the user to the next screen.
- The screen still offers another way to do what the action does.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Enters: slides down by its own height, and fades in | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only |
| Leaves: slides up, and fades out | 150 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |

On iOS, use the `.smooth` spring. The Snackbar gives no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Announcement | `role="status"`; Error: `role="alert"` | post an announcement | a polite live region |
| Name | the Status word, then the message | the same | the same |
| Glyph and spinner | `aria-hidden="true"` | hidden | not important for accessibility |
| Action | a `<button>` named by its label | the same | the same |
| Close | a `<button>` named "Close" in the language of the page | named "Dismiss" | named "Dismiss" |

- **When it is read:** once, when the message appears, and again for the outcome of a Loading Snackbar. Keep the live region in the page all the time and put the message into it: a region added together with its text is often not read.
- Keep one region with `role="status"` and one with `role="alert"`, and put an Error's words in the second. Don't change the role of a region.
- Put only the Status word and the message in the live region. The buttons sit beside it, so they aren't read as part of the announcement.
- **Status word:** a hidden word before the message where the glyph adds meaning, such as "ข้อผิดพลาด" for Error. **Open question 3**
- **Focus:** showing a Snackbar never moves focus. The user keeps typing or reading where they were.
- **Keyboard:** a Snackbar with an action is reached with Tab or F6, and Escape closes it while focus is in it. On a phone screen reader it is the last stop on the screen.
- **When it closes with focus inside**, put focus back where it came from. **Open question 4**

## Example

One way to write it, not the only one.

```html
<div class="snackbar">
  <span class="icon" aria-hidden="true"></span>
  <div class="snackbar__message">
    <p role="status">ยกเลิกคำสั่งซื้อแล้ว</p>
    <p role="alert"></p>
  </div>
  <button type="button" class="button button--tertiary button--inverse">เลิกทำ</button>
  <button type="button" class="icon-button icon-button--inverse" aria-label="ปิด"></button>
</div>
```

The two elements with a role must already be there when a message arrives. So keep them in the page, empty and unseen between messages but without `display: none` or `hidden`, and change only their text. Add the icon and the buttons with the message and remove them with it, so that Tab never reaches a button nobody can see.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It shows at the top, and only one at a time.
- [ ] A Snackbar with an action is still there after a minute.
- [ ] Pointing at a Snackbar stops its timer.
- [ ] A screen reader reads the message once, and focus doesn't move.
- [ ] Tab reaches the action and Close, and the ring shows on them.
- [ ] With text at 200%, a long Thai message wraps and nothing is cut.
- [ ] With reduced motion, it fades and doesn't slide.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-inverse` | `Background/background-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--button-tertiary-inverse-active` | `Button/button-tertiary-inverse-active` | White/15A `#ffffff26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` |
| `--button-tertiary-inverse-hover` | `Button/button-tertiary-inverse-hover` | White/12A `#ffffff1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` |
| `--focus-inverse` | `Focus/focus-inverse` | White/100 `#ffffff` | Black/100 `#000000` | Black/100 `#000000` | Black/100 `#000000` |
| `--icon-inverse` | `Icon/icon-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |

## Open questions

1. **Swipe and the timer.** The design doesn't give the swipe's direction, or what else stops the timer. This draft swipes up, back to where it came from, and stops the timer on hover only, since only a Snackbar with no button has a timer.
2. **Screen reader on the web.** The design asks for 10 s on the web while a screen reader is on, but a web page can't tell that one is. This draft uses 3, 5 and 7 s on the web, and relies on the announcement, which has the whole message.
3. **Status words.** The design doesn't list them. This draft adds "ข้อผิดพลาด" (Error), "คำเตือน" (Warning) and "สำเร็จ" (Success), and none for Info. Skip the word when the message already says it.
4. **Focus after it closes.** The design doesn't say. This draft returns focus to the element that had it before the user moved into the Snackbar. When an outcome replaces a Loading Snackbar that had focus, focus goes to the new action, or back if there is none.
