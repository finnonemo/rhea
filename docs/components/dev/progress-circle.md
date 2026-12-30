# Progress circle: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Progress circle, and what to write in it, is in its [usage page](../progress-circle.md).
> The tables are generated from the design's own values.

## Choose Progress, Layout and Size

| Need | Use |
|---|---|
| The length of the wait isn't known | Progress=Indeterminate |
| The amount is known, such as an upload | Progress 0% to 100%, Stacked only |
| A wait that stands for a screen, a sheet or an image | Layout=Stacked, centred in it |
| A short status line under a form or beside a row, which ends in success or error | Layout=Inline |
| More rows loading at the end of a list | Size=Small with no Label |
| A wait inside a button or a field | that component's own loading state, not this one |
| A bar fits, as wide as its row | a [Progress bar](progress-bar.md) |

On iOS, use the system spinner (`ProgressView()`), in the Indicator's colour. Android and web draw the ring on this page. For an amount on iOS, the system's circular style may show only a spinner; where it does, draw the ring on this page. **Open question 5**

## Anatomy

```
Container              Stacked: ring over Label, centred. Inline: ring then Label
  Ring                 while active
    Track              a full circle
    Indicator          a quarter arc that turns, or the share done
  Glyph                Inline only: success or error, in the ring's place
  Label                what is happening; optional
```

## Color

![Progress circles with an unknown length, a known amount, success and error, in Light and Dark, with their tokens](pictures/progress-circle-color.png)

| Part | Token |
| --- | --- |
| Track | `--layer-03` |
| Indicator | `--miscellaneous-interactive` |
| Label | `--text-primary` |
| Success glyph, `circle-check` | `--icon-positive` |
| Error glyph, `circle-exclamation` | `--icon-negative` |

- The track is faint by design. The arc and the Label carry the meaning.
- There is no look on a coloured fill. There, use the loading state of the control.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | XSmall, Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Label** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Label** | XLarge | Title 3 | 20 / 1.25 | 28 / 1.75 | 700 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The five sizes, Stacked and Inline, with the ring, the gap, the height and the text style](pictures/progress-circle-size.png)

| Size | Ring | Stroke | Glyph | Height, Inline | Height, Stacked |
| --- | --- | --- | --- | --- | --- |
| **XSmall** | 15 | 2 | 15 | 24 | 51 |
| **Small** | 24 `--spacing-06` | 3 | 20 | 24 | 60 |
| **Medium** | 36 `--sizing-control-small` | 4 | 34 | 36 | 72 |
| **Large** | 48 `--spacing-09` | 4 | 48 | 48 | 84 |
| **XLarge** | 64 `--spacing-10` | 4 | 60 | 64 | 104 |

- In px, with the token's name in code where it has one. Heights are for a one-line Label.
- The gap between ring and Label is 12 `--spacing-04` when Stacked and 8 `--spacing-03` when Inline.
- The success or error glyph is centred in a box the ring's size, so the Label doesn't move.
- The stroke is drawn inside the ring's box, with flat ends. The Indicator is as thick as the track.
- The component takes the width of its container. Stacked centres the ring and Label; Inline starts at the leading edge.
- The Label wraps and is never cut. On Inline, the ring stays centred on the Label's height.
- It is not tapped, so it needs no touch target. There is no Skeleton.

## States

![An unknown length, 0% to 100%, and the three Inline statuses, in Light and Dark](pictures/progress-circle-states.png)

| State | Layout | What shows |
|---|---|---|
| Indeterminate | both | a quarter arc that turns |
| Amount | Stacked | the arc fills from 12 o'clock, clockwise (**Open question 4**). 0% shows the track alone |
| Success | Inline | the check glyph and what happened |
| Error | Inline | the exclamation glyph, what happened and what to do |

There is no Hover, Pressed, Focus or Disabled look: it is not interactive. Stacked has no Success or Error: show the content, a message or the error in its place.

## Behaviour

### While it waits

- It shows as long as the work runs and goes when it ends. There is no shortest wait to show it for.
- Use one circle for one wait, not one in each card.
- **Never leave it turning after a failure.** Show the error.
- A wait that first has to work out its size starts Indeterminate and becomes the same ring, filling, once the amount is known.
- The amount never goes back. Keep a value between 0% and 100%. The arc can be any share, not only the quarters drawn here.
- A button that started the wait stays disabled until it ends. What the wait doesn't touch stays usable.
- A long wait changes its Label to say so, such as "ใช้เวลานานกว่าปกติ ขอบคุณที่รอ". **Open question 1**
- A success line may stay or go when the screen moves on. An error line stays until the user acts.

### Label

- Say what is happening, with an ellipsis: "กำลังบันทึก…".
- No number while the length is unknown. For an amount, use a percent or a count in words, such as "ส่งแล้ว 2 จาก 4 ไฟล์", never a slash.

### Motion

| Change | Android and web | Reduced motion |
|---|---|---|
| The arc turns | one turn a second, linear, without end | keeps turning |
| The arc grows to a new amount | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The glyph takes the ring's place | 110 ms, the same curve | at once |

The turning stays under reduced motion because it is the only sign that work is running. It is small and doesn't flash. There is no haptic; an outcome's haptic belongs to the screen. iOS uses the system spinner's motion.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="progressbar"` | `ProgressView()` | `CircularProgressIndicator` |
| Name | the Label, by `aria-labelledby`; with no Label, `aria-label` | the Label | the Label |
| Unknown length | no `aria-valuenow` | no value | no progress |
| Amount | `aria-valuemin="0"`, `aria-valuemax="100"`, `aria-valuenow` | `ProgressView(value:)` | the progress |
| Amount in words | `aria-valuetext` | `accessibilityValue` | the state description |
| Glyph | `aria-hidden="true"` | hidden | not important for accessibility |

### What is announced, and how often

| When | Announce |
|---|---|
| A wait that the user started begins | the Label, once (**Open question 3**) |
| The amount changes | nothing. A screen reader reads the value when the user reaches the circle |
| The Label says the wait is long | the new Label, once |
| Inline ends | the success or error text once, politely (`role="status"`) |
| Stacked ends | move focus to the content that replaced it, or say once that it is done, such as "โหลดเสร็จแล้ว". On failure, announce the error |

- Keep the `role="status"` element in the page before its text arrives. On iOS, post an announcement. On Android, use a polite live region.
- **Don't put a Label with a changing amount in a live region.** It would speak on every step.
- While a part of the screen loads, set `aria-busy="true"` on that part.
- A list's load-more, with no Label, needs a name, such as "กำลังโหลดรายการเพิ่ม".
- **Focus:** the circle takes none and never traps it. A Cancel [Button](button.md) beside it has its own. **Open question 2**

## Example

One way to write it, not the only one.

```html
<div class="progress-circle">
  <svg role="progressbar" aria-labelledby="save-label" viewBox="0 0 24 24">…</svg>
  <span id="save-label">กำลังบันทึก…</span>
</div>
<p class="visually-hidden" role="status"></p>
```

Write the start, success or error text into the `status` element. When it ends, remove the progressbar and show the glyph and the text.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] An unknown length has no `aria-valuenow`, and a known one does.
- [ ] A screen reader says the wait once, doesn't speak on each step, and says once that it ended.
- [ ] A failed wait stops turning and shows what to do.
- [ ] Success and error show a glyph and words, not only a colour.
- [ ] With reduced motion, the arc still turns and the other changes happen at once.
- [ ] With text at 200%, a long Thai Label wraps and nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--layer-03` | `Layer/layer-03` | Navy/10 `#e6e8ea` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **How long is long.** The design says to change the Label when a wait runs long, without a time. This draft leaves the time to each screen.
2. **Focus after Cancel.** The design leaves a Cancel button to the screen. This draft moves focus to the control that started the wait.
3. **Announcing the start and the amount.** The design says how the end is announced, not the start or the steps between. This draft announces the start of a wait the user began, and no steps.
4. **Right to left.** The design says clockwise and nothing about mirroring. This draft keeps it clockwise.
5. **An amount on iOS.** The design uses the system's view. This draft draws the ring where the system's circular style shows no amount.
