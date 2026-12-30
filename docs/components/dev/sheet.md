# Sheet: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). On iOS, use the system's own sheet. When to use a Sheet, and what to put in it, is in its [usage page](../sheet.md).
> The colours, the text styles and the footer are generated from the design's own values; the other sizes are read from the design file.

## Choose the sheet

A Sheet is a surface over the screen for one task that belongs to what is behind it: filters, a quick edit, a short form.

| Need | Use |
|---|---|
| A phone, or a web page less than 988 wide | a bottom sheet |
| A tablet, or a web page 988 wide or more | a centred sheet |
| A few rows, with the screen still in view | Medium |
| A form, long content or something to write | Large |
| Each change shows on the screen behind, such as a chart's period | non-modal: no scrim, and the screen behind still works |
| Everything else | modal: with a scrim |

For one question with two or three answers, use an [Alert](alert.md). For a list of actions, use an Action Sheet.

| Platform | Build it with |
|---|---|
| Web | your own element with `role="dialog"` |
| Android | `ModalBottomSheet`; `BottomSheetScaffold` when it is non-modal; a `Dialog` on a tablet |
| iOS | the system sheet: `.sheet` with `.presentationDetents([.medium, .large])` in SwiftUI, `UISheetPresentationController` in UIKit. It draws its own glass, corners, grabber, motion and iPad size. On iOS only, a Large sheet opened from a full-screen task shows that task as a card behind it |

## Anatomy

```
Scrim                    modal only: the whole screen, dimmed
Sheet                    the surface, with a shadow
  Grabber                only when there are two heights to move between
  Header                 stays in place
    Title                always
    Subtitle             optional
    Close                an icon button, xmark, at the trailing end
  Content                yours; the only part that scrolls
  Footer                 optional: the buttons; stays in place
```

## Color

![A Medium sheet over a dimmed screen in Light and Dark, with the tokens of the scrim, the surface, the grabber, the title and the grey header button](pictures/sheet-color.png)

| Part | Token |
| --- | --- |
| **Surface**, and the footer's | `--layer-01` |
| **Title** | `--text-primary` |
| **Subtitle** | `--text-secondary` |
| **Close**: circle, icon | `--button-secondary`, `--icon-primary` |
| **Grabber**'s bar | `--border-subtle` |
| **Line** over the footer, 1 high | `--border-subtle` |
| **Scrim**, over the whole screen | `--miscellaneous-overlay` |

- **In every picture on this page, the two header buttons are stand-ins.** Yours has Close at the trailing end, in the grey of the left button, and nothing at the leading end unless a step goes back. **Open question 1**
- Close is the Secondary Medium [Icon button](icon-button.md). Its hover, pressed and focus looks are on that page.
- One Primary button in a sheet at most, in the Footer.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | bottom sheet, up to 2 lines, then "…" | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Title** | centred sheet, 1 line, then "…" | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Subtitle** | centred sheet, 1 line, optional | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Button label** | footer | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The Title is centred, and heavier than its text style.

## Structure and size

![A Medium and a Large sheet on an Android screen 412 × 915: 487 high, and 863 high with 52 above it](pictures/sheet-detents.png)

| Sheet | When | Width | Height | Corners | Shadow |
| --- | --- | --- | --- | --- | --- |
| **Bottom, Medium** | phones, and web below 988 | the full width | 465 × the screen's height ÷ 874, about 53% | 16 `--radius-lg`, top only | y −4, blur 16, black at 12% |
| **Bottom, Large** | the same | the full width | the screen less 52 at the top | 16 `--radius-lg`, top only | y −4, blur 16, black at 12% |
| **Centred** | tablets, and web from 988 | 600 `--breakpoint-modal-medium-width` | 852, or the screen less 96 when that is smaller | 16 `--radius-lg`, all four | y 8, blur 24, black at 12% |

![The top of a sheet: 16 above the header, the header 64 high, the grabber's bar 48 × 4 and its touch target 96 × 48](pictures/sheet-size.png)

![The header: 64 high, 8 above and below, 16 at each side, and the title's text style](pictures/sheet-header.png)

![A centred sheet, 600 × 852, with 16 above its header and the text styles of its title and subtitle](pictures/sheet-centred.png)

| Part | Height | Padding or place |
| --- | --- | --- |
| **Sheet** | above | 16 `--spacing-05` at the top, over the Header; 0 at the sides |
| **Grabber** | bar 48 × 4, fully round, in a 96 × 48 target | centred; the target at the top edge, the bar 8 `--spacing-03` below it |
| **Header** | 64, more with large text | 8 `--spacing-03` top and bottom, 16 `--spacing-05` at the sides |
| **Close** | a 48 circle, icon 17 | in the Header, at the trailing end |
| **Content** | the space that is left | none of its own: rows and fields bring theirs |

| Footer | Padding top, bottom | Padding left, right | Gap between buttons |
| --- | --- | --- | --- |
| **Bottom sheet, stacked** | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` |
| **Centred sheet, in a row** | 16 `--spacing-05` | 24 `--spacing-06` | 16 `--spacing-05` |

- In px, with the token's name in code where it has one.
- The 52 above a Large sheet is Android's status bar in the design file. Use the real height of the status bar there, and 52 on the web.
- The footer's buttons are Large [Buttons](button.md), 56 high. Stacked: Primary, then Cancel under it. In a row: at the trailing end, Primary last.
- The line over the footer shows only while content scrolls under it.
- The centred sheet has a scrim too, and no Grabber. **Open question 2**
- There is no Skeleton. The content brings its own.

**Safe area and keyboard**

- The surface goes down to the edge of the screen, behind the system's gesture bar. The Footer's buttons, or the end of the Content, stay above it. **Open question 3**
- When the keyboard opens, the Footer sits on top of it, and the field in use scrolls into view.

**What is over what**, from the bottom:

1. The screen, with its navigation bars.
2. The scrim, which covers all of it.
3. The Sheet. **One at a time:** to open another, close this one first.
4. An [Alert](alert.md) with its own scrim, over the Sheet.
5. The [System banner](system-banner.md), if one is showing: it stays in view above them all and isn't dimmed. **Open question 4**

## Behaviour

**What closes it.** Every sheet has Close, or Cancel in the Footer. The rest are extras.

| The user | Modal | Non-modal |
|---|---|---|
| Taps Close or Cancel | closes, saves nothing | the same |
| Taps the Primary | checks, saves, then closes | the same |
| Swipes a bottom sheet down | closes, saves nothing | the same |
| Presses Escape, goes Back on Android, or makes the two-finger scrub in VoiceOver | closes, saves nothing | the same |
| Taps outside | closes, saves nothing | uses the screen behind; the sheet stays |

- **With changes that aren't saved**, ask first with an Action Sheet, and don't close yet. **Open question 5**
- **With an Alert open over it**, Escape or Back closes only the Alert, and focus goes back into the Sheet. Make the Sheet inert too while the Alert is open.

**The two heights (detents)**

- Drag the Grabber or the Header to move the sheet. Let go, and it goes to a height or closes. **Open question 6**
- **Without dragging:** the Grabber is a button. A tap, Enter or Space moves the sheet to the other height, and Close closes it. So nobody has to drag.
- With one height only, leave the Grabber out.

**Scrolling**

- Only the Content scrolls, and never sideways. Put the sheet's actions in the Footer, not at the end of the Content.
- **Modal: the page behind doesn't scroll.** On the web, set `overflow: hidden` on the page, keep the scrollbar's space with `scrollbar-gutter: stable`, and set `overscroll-behavior: contain` on the Content.
- Non-modal: the page behind scrolls and works as before.

**Checking and waiting**

- When an entry is wrong, the sheet stays open and the [field](text-field.md) shows its Error. Check a field when the user leaves it, never before they type. A problem that isn't in one field goes in an In-line banner at the top of the Content.
- For a short wait, show Loading on the Primary. For a long one, cover the Content with a loading state and turn the Primary off. **Open question 9** covers closing the sheet while it waits.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The sheet enters: slides up by its own height, from below the screen | 400 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only, 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |
| The scrim fades in | 700 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | the same short fade |
| It moves between Medium and Large | 400 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The sheet leaves: slides down, and the scrim fades with it | 240 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | the same short fade |

- While the user drags, the sheet follows the finger with no easing.
- The sheet works from the first moment: don't wait for the motion to end.
- iOS uses the system's own motion. The Sheet gives no haptic.

**Large text**

- The Header grows with its Title, and the Content scrolls. Nothing is cut except a Title past its last line, so put the words that matter first.
- When little room is left for the Content, see **Open question 7**.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="dialog"`; modal: `aria-modal="true"` | the system sheet | `ModalBottomSheet` |
| Name | the Title, with `aria-labelledby` | the Title | the Title, as `paneTitle` |
| Title | a heading, `<h2>` | a header | a heading |
| Close | a `<button>` named "Close" in the language of the page | named "Close" | named "Close" |
| Grabber | a `<button>` named "Sheet height", with `aria-expanded` | the system's | named "Drag handle", with Expand, Collapse and Dismiss actions |
| Scrim | no role and no Tab stop | the system's | the system's |

- **What is read when it opens:** the Title, then the item that has focus. After a change of height: "Expanded" or "Collapsed", from the Grabber's own state. Don't add a live region.
- **Where focus starts:** on the first control in the sheet. **Open question 8**
- **Focus trap, modal:** Tab and Shift+Tab go round the sheet and never leave it. Make the page behind inert (`inert` on the web), so that a screen reader can't reach it either.
- **Non-modal:** no trap, no `inert` and no `aria-modal`. Tab can leave the sheet.
- **Order:** the Header, the Content, the Footer.
- **When it closes,** focus goes back to the element that opened it. If that is gone, move it to the nearest heading.
- A Title that ends in "…" keeps its full words for a screen reader.

**On iOS,** Close is at the leading end and Done at the trailing end. Always give Done with Close, so that the user can leave without saving. To ask before a swipe loses changes, use `isModalInPresentation` or `.interactiveDismissDisabled()`. For a non-modal sheet, use `.presentationBackgroundInteraction(.enabled)`.

## Example

One way to write it, not the only one.

```html
<div id="app" inert>…</div>

<div class="scrim"></div>
<div class="sheet sheet--medium" role="dialog" aria-modal="true" aria-labelledby="filter-title">
  <header class="sheet__header">
    <h2 id="filter-title">ตัวกรองกองทุน</h2>
    <button type="button" class="icon-button" aria-label="ปิด"></button>
  </header>
  <button type="button" class="sheet__grabber" aria-label="ความสูงของแผ่น" aria-expanded="false"></button>
  <div class="sheet__content">…</div>
  <footer class="sheet__footer">
    <button type="button" class="button button--primary button--large">ดูผลลัพธ์</button>
  </footer>
</div>
```

- The Sheet sits outside the part that is `inert`. Take `inert` away when it closes. When an Alert opens over the Sheet, set `inert` on the Sheet too, and take it from the Sheet alone when the Alert closes. A non-modal sheet has no scrim, no `inert` and no `aria-modal`.
- `aria-expanded` is `true` at Large. The Grabber comes after Close in the code and is drawn at the top.
- A `<dialog>` opened with `showModal()` traps focus and handles Escape for you, but it covers a System banner.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It rises from the bottom below 988, and is centred and 600 wide from 988.
- [ ] Close or Cancel is always in view, and there is one Primary at most.
- [ ] Enter on the Grabber changes the height, and a screen reader says so.
- [ ] A tap on the scrim, Escape and Back close it; with unsaved changes, they ask first.
- [ ] Tab never leaves a modal sheet, and focus goes back to where it was.
- [ ] The page behind a modal sheet doesn't scroll; behind a non-modal one, it does.
- [ ] Only the Content scrolls. The Header and the Footer stay.
- [ ] The last button is above the gesture bar and above the keyboard.
- [ ] With an Alert over it, Tab can't reach the Sheet. Escape closes the Alert and leaves the Sheet open, with the page behind it still inert.
- [ ] With text at 200%, a long Thai Title wraps and the Content still scrolls.
- [ ] With reduced motion, it fades and doesn't slide.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--miscellaneous-overlay` | `Miscellaneous/overlay` | Black/20A `#00000033` | Black/50A `#00000080` | Black/50A `#00000080` | Black/50A `#00000080` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Close's colour.** The design's words ask for a white Close, but its header now draws grey buttons, and the sheet it ships has a back arrow and a navy plus in place of Close. This draft uses the grey one.
2. **The Grabber on a centred sheet.** The design file shows one, but a centred sheet has one height. This draft leaves it out.
3. **The bottom safe area.** The design doesn't give it for Android and the web. This draft adds the system's own inset (`env(safe-area-inset-bottom)` on the web) under the Footer's 16.
4. **The System banner over a Sheet.** The design wants the bar in view above the Sheet, on iOS and Android. A system sheet, an Android dialog window and a web `showModal()` all draw over the app, so put the bar in a layer above them, or draw the Sheet inside the app's own window. On the web this draft does the same and leaves the bar out of the inert part. Tab stays in the Sheet. The design doesn't say how high a Large sheet is then: this draft puts its top at the bar's bottom edge.
5. **Changes that aren't saved.** The design asks first only for a swipe on iOS, and says that Close leaves without saving. This draft differs: it asks on every platform, and for Close, Cancel, Escape, Back and a tap on the scrim too.
6. **Where a drag ends.** The design gives no distance. This draft goes to the nearest height, and closes when the sheet is dragged below half of Medium or thrown down fast. On Android, keep the platform's own rule.
7. **Medium with little room.** The design doesn't say what happens on a short screen or with the largest text. This draft opens at Large when Medium can't show the Header, the Footer and one row of the Content.
8. **Focus at the start, and on the Grabber.** The design says the first control or the Primary (Cancel when the action is destructive), but not when to use which, nor what the Grabber looks like in focus. This draft starts on Close, or on the first field when the sheet is a form, and puts the Grabber after Close in the Tab order. Its ring is 2 thick with a 2 gap round the bar, in `--focus`. A non-modal sheet takes focus only when the user opened it.
9. **Closing while it waits.** The design doesn't say. While the Primary is Loading, this draft turns Close and Cancel off, and a swipe, Escape, Back and a tap on the scrim do nothing, as in an Alert. While content loads, all of them work.
