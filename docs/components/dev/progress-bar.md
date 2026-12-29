# Progress bar: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Progress bar, and what to write in it, is in its [usage page](../progress-bar.md).
> The tables are generated from the design's own values.

## Choose Progress, Alignment and Size

| Need | Use |
|---|---|
| The amount is known | Progress 0% to 100% |
| The length isn't known yet, and the wait is over about 5 s | Progress=Indeterminate |
| It finished, or failed | Status=Success or Error, at 100% |
| On a page, in a card or a sheet | Alignment=Default |
| In a dense row, such as a table's | Alignment=Inline |
| In a container whose edges the bar meets | Alignment=Indent |

Size is Medium unless the place calls for a thinner (Small) or a heavier (Large) bar.

## Anatomy

```
Label row              optional
  Label                says what the task is; wraps
  Value                the amount, at the end; one line; hidden when Indeterminate
  Glyph                Success and Error only
Track                  the whole amount
  Indicator            the share done, from the leading edge
  Segment              Indeterminate only, in place of the Indicator
Message                optional; not on Inline: helper, success or error text
```

## Color

![A Progress bar when active, finished, failed and indeterminate, in Light and Dark, with the tokens of the track, the indicator, the glyph and the texts](pictures/progress-bar-color.png)

| Part | Token |
| --- | --- |
| **Track** | `--layer-03` |
| **Label** | `--text-primary` |
| **Value** | `--text-secondary` |

| Status | Indicator | Glyph | Line under the track |
| --- | --- | --- | --- |
| **Active** | `--support-info` | none | Helper text in `--text-helper` |
| **Success** | `--support-success` | `circle-check` in `--icon-positive` | Success text in `--text-helper` |
| **Error** | `--support-error` | `circle-exclamation` in `--icon-negative` | Error text in `--text-negative` |

- The track is faint by design. The indicator and the Value carry the amount.
- The Segment is a gradient along the track: clear, the Active indicator's colour in the middle, clear.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Value** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Helper text** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Success text** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Error text** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Progress bars in three sizes, and with Inline and Indent alignment, with the track height, the gaps, the padding and the text style](pictures/progress-bar-size.png)

| Size | Track and indicator height | Label row to track, track to message | Label to Value | Label row to track, Inline | Indent padding, left |
| --- | --- | --- | --- | --- | --- |
| **Small** | 2 `--spacing-01` | 8 `--spacing-03` | 8 `--spacing-03` | 16 `--spacing-05` | 16 `--spacing-05` |
| **Medium** | 4 `--spacing-02` | 8 `--spacing-03` | 8 `--spacing-03` | 16 `--spacing-05` | 16 `--spacing-05` |
| **Large** | 8 `--spacing-03` | 8 `--spacing-03` | 8 `--spacing-03` | 16 `--spacing-05` | 16 `--spacing-05` |

- In px, with the token's name in code where it has one.
- The track and the indicator have square ends.
- The bar fills the width of its container. On a phone it sits 16 in from the screen's edges; on a wide screen it stays within the content column.
- A bar along a screen's, sheet's or card's edge has no label row and no message.
- The glyph is 15, on the label row's 24 line.
- The Segment is 72% of the track wide, in the middle when it holds still.
- Indicator width = the value's share of the track. 0% shows the track alone.
- In a right-to-left language the indicator fills from the right.
- It is not tapped, so it needs no touch target. There is no Skeleton: the screen around it draws its own.

## States

| State | What shows |
|---|---|
| Active | the indicator at its share, or the moving Segment; the helper text |
| Success | a full indicator, the check glyph and the success text |
| Error | a full indicator, the exclamation glyph and the error text |

There is no Hover, Pressed, Focus or Disabled look: the bar is not interactive.

## Behaviour

- **How long it stays:** as long as the task runs. It has no timer. When the task ends, it may stay as a record, or give its place to the content, a message or the error. **Open question 1**
- The amount never goes down or starts again. Clamp a value under 0% to 0% and over 100% to 100%.
- A task that must first work out its size starts Indeterminate and becomes the same bar once the amount is known. The Label stays.
- When it fails, turn it to Error and say what to do. Never leave it at its last amount.
- The Label doesn't change while the task runs. What changes goes in the helper text.
- Write a count in words, "2 จาก 4", never with a slash.
- The rest of the screen stays usable. Only what the task affects waits.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The indicator moves to a new value | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once |
| The Segment sweeps along the track, again and again | 400 ms a sweep, the same curve | it holds still in the middle |

On iOS, use the `.smooth` spring. The bar gives no haptic, at the end either. **Open question 2**

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="progressbar"` | `ProgressView`, updates frequently | `progressSemantics` |
| Name | the Label, by `aria-labelledby`; with no label row, `aria-label` | the same | the same |
| Value | `aria-valuemin="0"`, `aria-valuemax="100"`, `aria-valuenow` | the value | the range |
| Value in words, such as a count or money | `aria-valuetext` | `accessibilityValue` | the state description |
| Indeterminate | no `aria-valuenow` | `ProgressView()` with no value | `LinearProgressIndicator()` with no progress |
| Glyph | `aria-hidden="true"` | hidden | not important for accessibility |

- **While it runs, don't announce each change.** A screen reader reads the value when the user reaches the bar. Don't put the bar, its Value or a helper text that changes often in a live region.
- **When it ends, announce it once:** the success text with `role="status"`, the error text with `role="alert"`. Keep these elements in the page before the text arrives. On iOS post an announcement; on Android use a polite live region. A bar with no message needs a hidden one.
- **A failed task must not be read as 100%.** The indicator is full on Error, so set `aria-valuetext` to words that say it failed. **Open question 4**
- Tie the helper or error text to the bar with `aria-describedby`.
- When the bar stands for a part of the screen that is loading, set `aria-busy="true"` on that part until it is ready.
- **Focus:** the bar takes no focus and never moves it. A Cancel or retry button beside it is a [Button](button.md) with its own focus. If that button goes while it has focus, move focus to what replaced it. **Open question 3**

## Example

One way to write it, not the only one.

```html
<div class="progress-bar">
  <span id="upload-label">อัปโหลดรายงาน</span> <span aria-hidden="true">50%</span>
  <div class="track" role="progressbar" aria-labelledby="upload-label"
       aria-valuemin="0" aria-valuemax="100" aria-valuenow="50">
    <div class="indicator" style="inline-size: 50%"></div>
  </div>
  <p role="status"></p>
  <p role="alert"></p>
</div>
```

The two elements with a role are empty until the task ends.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] While the task runs, the indicator's width matches the Value text.
- [ ] Indeterminate has no `aria-valuenow`.
- [ ] A screen reader doesn't speak on every step, and says once that it finished or failed.
- [ ] Success and Error show a glyph and words, not only a colour.
- [ ] With text at 200%, the Label wraps, the Value stays whole and nothing is cut.
- [ ] With reduced motion, nothing sweeps or slides.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--layer-03` | `Layer/layer-03` | Navy/10 `#e6e8ea` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--support-info` | `Support/support-info` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--support-success` | `Support/support-success` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **After it ends.** The design lets the bar stay or go, but not when. This draft keeps a finished bar until the user leaves the screen, unless the content it was loading replaces it, and keeps a failed one until the user tries again.
2. **The sweep.** The design gives its time and curve but not where it starts and ends. This draft moves the Segment from just before the track's leading edge to just past its trailing edge, clipped by the track.
3. **Focus after Cancel goes.** The design leaves a Cancel button to the screen. This draft moves focus to the retry button, else to the control that started the task.
4. **The value on Error.** The design fills the bar and doesn't say what the Value shows. This draft keeps `aria-valuenow="100"` to match the bar, and gives `aria-valuetext` the error, such as "อัปโหลดไม่สำเร็จ". On screen, don't write "100%" for a failed task: show the amount it reached, in words, or nothing.
