# System banner: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a System banner, and what to write in it, is in its [usage page](../system-banner.md).
> The tables are generated from the design's own values.

## Choose a Status and an Action

A System banner is one message about the whole app, in a solid bar at the top edge of every screen.

| Need | Status | Action |
|---|---|---|
| No connection, or an unstable one | Error | None |
| The connection is back | Success | Close |
| Planned maintenance of the whole app | Warning | Close |
| The app must be updated | Warning | Chevron: the whole bar is a button |

For one account or one page, use a Contextual or an In-line banner. For feedback on what the user just did, use a [Snackbar](snackbar.md).

## Anatomy

```
Bar                    full width, square corners, at least 48 high
  Status icon          24 wide, by the first line
  Message              one; wraps, never cut
  Chevron              only when the whole bar is a button
  Close                optional: an icon button, xmark
```

## Color

![Four System banners, one for each Status, in Light and Dark, with the token of each fill, the message and the icons](pictures/system-banner-color.png)

| Status | Fill | Message | Icon colour | Glyph | Live region on the web |
| --- | --- | --- | --- | --- | --- |
| **Info** | `--system-banner-info-background` | `--text-inverse` | `--icon-inverse` | `circle-info` | `status` |
| **Success** | `--system-banner-success-background` | `--text-inverse` | `--icon-inverse` | `circle-check` | `status` |
| **Warning** | `--system-banner-warning-background` | `--text-inverse` | `--icon-inverse` | `triangle-exclamation` | `status` |
| **Error** | `--system-banner-error-background` | `--text-inverse` | `--icon-inverse` | `circle-exclamation` | `alert` |

- The fill is deep with white text in Light, and lighter with black text in the dark themes.
- No border and no shadow.

**Close** has the states of the Tertiary Inverse [Button](button.md):

| State | Fill, over the bar | Close icon | Focus ring |
| --- | --- | --- | --- |
| **Enabled** | none | `--text-inverse` | none |
| **Hover** | `--button-tertiary-inverse-hover` | `--text-inverse` | none |
| **Keyboard focus** | `--button-tertiary-inverse-hover` | `--text-inverse` | `--focus-inverse` |
| **Pressed** | `--button-tertiary-inverse-active` | `--text-inverse` | none |

- **The focus ring is 2 thick and goes inside the bar's edge**, for Close and for a bar that is a button. A ring outside would fall on the page, where it can't be seen.
- **A bar that is a button** has the same hover and pressed fills as Close, laid over its own fill. **Open question 1**

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Message** | every bar | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Three System banners: with no action, with Close, and with a Chevron and a message on two lines, with the height, the padding, the gaps, the icon and the text style](pictures/system-banner-size.png)

| Action | Min height | Padding left | Padding right | Gap between parts |
| --- | --- | --- | --- | --- |
| **None** | 48 | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` |
| **Chevron** | 48 | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` |
| **Close** | 48 | 16 `--spacing-05` | 4 `--spacing-02` | 16 `--spacing-05` |

| Part | Padding top, bottom | Width | Glyph size |
| --- | --- | --- | --- |
| **Leading**, the Status icon | 12 `--spacing-04` | 24 | 15 |
| **Text**, the Message | 12 `--spacing-04` | fills the bar | none |
| **Chevron** | centred | 24 | 15 |
| **Close** | centred | 48 | 17 |

- In px, with the token's name in code where it has one. Icons are Font Awesome Sharp Solid.
- The message starts 56 from the edge: 16, the 24 icon and 16.
- The height is a minimum: 48 on one line, 72 on two, 96 on three. Write for two lines, three at most, and never cut the message.
- Close is 48 × 48, so it needs no larger touch target.
- On a wide screen the padding stays 16.
- There is no Skeleton.

**Where it goes**

- At the top edge, edge to edge, above the navigation bar, on every screen.
- It pushes the screen down and the screen gets shorter, so a bottom bar stays in view. It never covers content.
- On a phone, paint the same fill behind the status bar. The status bar's clock and icons are light in Light and dark in the dark themes, the reverse of the page's.
- A Snackbar shows under it.
- A [Sheet](sheet.md) and an [Alert](alert.md) open under it too: the bar stays in view above them and above the dimmed screen, on iOS and Android. **Open question 2** covers the web, and a system sheet or dialog.

## States

- Status is the fill and the glyph in the Color table. The bar has no Disabled or Loading state.
- A designer may swap the glyph, for a wrench during maintenance for example. The Status stays.

## Behaviour

**How long it stays**

| Case | It leaves |
|---|---|
| Action=None | by itself, when the condition ends |
| Action=Close | when the user closes it, or the condition ends |
| Action=Chevron | when the condition ends, such as the app being updated |

- It never leaves on a timer.
- It stays in place while the user moves between screens.
- Show one at a time, the most serious first: Error before Warning.
- When the condition changes, for example from no connection to back online, change the fill and the words at once, in the same bar.
- After Close, don't show the same message again. **Open question 3**
- A tap on the bar does something only with Action=Chevron: it opens the details.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Enters: slides down from the top edge, and the screen moves with it | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only |
| Leaves: slides up, and the screen moves back | 150 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |
| The condition changes | at once | the same |

On iOS, use the `.smooth` spring. The bar gives no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Announcement | `role="status"`; Error: `role="alert"` | post an announcement | a polite live region |
| Name | the message | the message | the message |
| Icon and Chevron | `aria-hidden="true"` | hidden | not important for accessibility |
| Bar with a Chevron | a `<button>` holding the message, inside the live region | a button | `Role.Button` |
| Close | a `<button>` named "Close" in the language of the page | named "Close" | named "Close" |

- **When it is read:** when it appears, and again when its message changes. Not when the user moves to another screen with the same bar on it.
- On the web, keep the live region in the page all the time and put the message into it. Keep one region for `status` and one for `alert`.
- **Order:** the bar comes first on the screen: the bar or its message, then Close.
- **Focus:** showing the bar never moves focus.
- **Keyboard:** Tab reaches Close or the bar button; Enter or Space presses it. A bar with no action has no Tab stop.
- **When it leaves with focus inside**, don't let focus fall to the top of the document. **Open question 4**

## Example

One way to write it, not the only one.

```html
<div class="system-banner system-banner--warning">
  <span class="icon" aria-hidden="true"></span>
  <div class="system-banner__message">
    <p role="status">แอปจะปิดปรับปรุงวันที่ 12 ม.ค. เวลา 00:00–04:00 น.</p>
    <p role="alert"></p>
  </div>
  <button type="button" class="icon-button icon-button--inverse" aria-label="ปิด"></button>
</div>
```

The two elements with a role must already be there when a message arrives. So keep them in the page, empty and unseen between messages but without `display: none` or `hidden`, and change only their text. Add the icon and the buttons with the message and remove them with it, so that Tab never reaches a button nobody can see.

For a bar that is a button, put the button inside the element with the role. A role on or inside the button itself is lost:

```html
<div class="system-banner__message" role="status">
  <button type="button">อัปเดตแอปเป็นเวอร์ชันล่าสุดเพื่อใช้งานต่อ</button>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It is edge to edge, pushes the screen down and covers nothing.
- [ ] It stays through a change of screen and isn't read again.
- [ ] A screen reader reads it when it appears and when its message changes, and focus doesn't move.
- [ ] The focus ring is visible on all four sides, inside the bar.
- [ ] With text at 200%, a long Thai message wraps, the bar grows and nothing is cut.
- [ ] With reduced motion, it fades and doesn't slide.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-tertiary-inverse-active` | `Button/button-tertiary-inverse-active` | White/15A `#ffffff26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` |
| `--button-tertiary-inverse-hover` | `Button/button-tertiary-inverse-hover` | White/12A `#ffffff1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` | Navy/12A `#01172b1f` |
| `--focus-inverse` | `Focus/focus-inverse` | White/100 `#ffffff` | Black/100 `#000000` | Black/100 `#000000` | Black/100 `#000000` |
| `--icon-inverse` | `Icon/icon-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--system-banner-error-background` | `System banner/Error/background` | Red/125 `#d60808` | Red/90 `#f84747` | Red/90 `#f84747` | Red/90 `#f84747` |
| `--system-banner-info-background` | `System banner/Info/background` | Indigo/100 `#1817e7` | Indigo/50 `#8c8bf3` | Indigo/50 `#8c8bf3` | Indigo/50 `#8c8bf3` |
| `--system-banner-success-background` | `System banner/Success/background` | Green/145 `#007f3b` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--system-banner-warning-background` | `System banner/Warning/background` | Orange/125 `#ba4a0a` | Orange/90 `#f3742b` | Orange/90 `#f3742b` | Orange/90 `#f3742b` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |

## Open questions

1. **Hover and press on a bar that is a button.** The design leaves them to code and gives no colour. This draft lays Close's hover and pressed fills over the bar.
2. **Sheets and dialogs.** The design says how they stack on iOS and Android, and not on the web. This draft does the same on the web. A system sheet, an Android dialog window and a web `showModal()` draw over the app, so put the bar in a layer above them, or draw the sheet inside the app's own window.
3. **A closed message.** The design doesn't say whether it comes back. This draft keeps it closed for that event, across launches, and shows a new event again.
4. **Focus after it leaves.** The design doesn't say. This draft moves focus back to the element that had it before, or else to the start of the main content.
