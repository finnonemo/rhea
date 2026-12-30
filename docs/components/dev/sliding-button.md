# Sliding button: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. For iOS and Android apps, with one look on both, in pt and dp. It is not for the web. When to use a Sliding button, and what to write in it, is in its [usage page](../sliding-button.md).
> The tables are generated from the design's own values.

## Choose it

| What the user is doing | Use |
|---|---|
| The last step of a flow that moves money or places an order, which can't be taken back | a Sliding button, where the screen's Primary button would be |
| Moving a flow on, or anything easy to undo | a Primary [Button](button.md) |
| Removing something | a confirmation with a Primary Danger [Button](button.md) |
| On the web | a [Button](button.md) |

The screen above it says what the slide does: the amount, who gets it and the fee. A slide is not a check of who the user is. Where your flow needs one, ask for it after the slide.

## Anatomy

```
Track                  the whole control, full width, at least 56 high
  Fill                 from the leading edge to the Handle's trailing edge
    Handle             what the user drags; one arrow
  Label                centred on the whole track
  Spinner              Loading only, centred
```

## Color

![A sliding button at rest, being dragged, complete, loading and disabled, in Light and Dark, with the tokens of the track, the fill, the label and the arrow](pictures/sliding-button-color.png)

| State | Track | Fill and Handle | Label | Arrow |
| --- | --- | --- | --- | --- |
| **Enabled** | `--button-secondary` | `--button-primary` | `--text-primary` | `--icon-on-color` |
| **On drag** | `--button-secondary` | `--button-primary` | hidden | `--icon-on-color` |
| **Complete** | `--button-secondary` | `--button-primary` | `--text-on-color` | `--icon-on-color` |
| **Loading** | `--button-secondary` | `--button-primary` | hidden | spinner |
| **Disabled** | `--button-secondary` | `--button-disabled` | `--text-disabled` | `--icon-disabled` |

- The spinner is a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, 20 across and 3 thick. **Open question 5**
- The Label sits above the fill. While it is hidden it still takes its space, so the height doesn't change.
- In Dark, the Handle against the track is under 3:1. The arrow and the Label carry the meaning. **Open question 6**

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | one size | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use the platform's scaled units, so that text follows the reader's own size.

## Structure and size

![A sliding button at rest: its height, the Handle, the padding round the Label and the text style](pictures/sliding-button-size.png)

| Part | Value |
| --- | --- |
| Height, at least | 56 `--sizing-control-large` |
| Width | fills its place |
| Corner radius, track, fill and Handle | 16 `--radius-lg` |
| Handle | 56 wide, as high as the track |
| Arrow | `arrow-right`, Solid, 17 |
| Label padding left, right | 72 |
| Label padding top, bottom | 16 `--spacing-05` |
| Fill, at rest | the Handle only |

- In px, with the token's name in code where it has one.
- One size. The track has no padding of its own, so the Handle meets its edges.
- The Label wraps and is never cut. The track grows with it, and the Handle grows to the same height.
- The Handle is 56 wide and as high as the track, so it needs no larger touch target.

## States

![The five states, in Light and Dark](pictures/sliding-button-states.png)

| State | When | What shows |
|---|---|---|
| Enabled | at rest | the Handle at the leading end |
| On drag | the Handle is held and short of the threshold | the fill follows the Handle; the Label fades out |
| Complete | the threshold is passed | the fill is full, the arrow at its end, the Label on the fill |
| Loading | the app is sending | the fill is full with a spinner; nothing can be pressed or dragged |
| Disabled | the action can't go ahead yet | the fill, arrow and Label dim. Say why next to it |

- **Focus**, from a keyboard or a switch: a 2 ring in `--focus` outside the track, round the whole control. It is not one of the states above.
- There is no Hover look and no Skeleton. Show it together with the amount it confirms.

## Behaviour

### The slide

- The drag starts on the Handle. The fill and Handle follow the finger, between the leading end and the trailing end.
- **The threshold** is how far the Handle must go. It is measured along the Handle's own travel, which is the track's width less the Handle's 56. **Open question 1**

| Threshold | Passed at | Use |
|---|---|---|
| High, the default | 80% of the travel | most users |
| Low | 20% of the travel | users who may find a long, exact slide hard, such as older users or people with a motor disability |

- **The action starts as soon as the Handle passes the threshold**, without waiting for the finger to lift. The fill runs to full. **Open question 2**

### Cancel

- Lift the finger before the threshold, or drag back and lift: the Handle returns to the start and nothing is sent.
- If the system takes the touch away, such as for a call or a system gesture, do the same.
- Ignore a second finger.
- Up and down movement doesn't move the Handle. A screen that scrolls must not take over a sideways drag that started on the Handle.
- After the threshold there is no cancel on this control.

### Without a slide

A user who can't drag must still be able to confirm. There are two ways, and both are needed.

| Who | How |
|---|---|
| Screen reader, switch, voice control or keyboard | the control is a plain button: its activate action confirms at once, with no slide and no threshold |
| Touch, but no drag | a tap on the Handle opens an [Alert](alert.md) that says what will happen, with a Primary button to confirm and a Tertiary "ยกเลิก" |

Wire the accessibility activate action apart from the touch tap handler, so that a tap on the Handle opens the Alert and an activate confirms. **Open question 7**

A tap never starts the action by itself. A tap on the track beside the Handle does nothing. **Open question 3**

### Send it once

- Leave the Enabled state the moment the threshold is passed or the action is confirmed. From then on, ignore drags, taps and activate actions, the Alert's button included.
- Create one request ID for the attempt before sending, and send the same ID on every retry. The server must treat a repeat of that ID as the same order. The look alone can't stop a double send.
- Stay in Loading until you know the outcome. There is no timer back to Enabled.

### Success and failure

The screen shows the outcome. This control draws no success or error look.

| Outcome | What happens |
|---|---|
| Sent | go to the result, or to the next check of the flow |
| Refused, and nothing was sent | return to Enabled and say why, with what to do next |
| Unknown, such as a timeout | don't return to Enabled. Say that the result isn't known yet, and where to check it |

**Open question 4**

### Motion and haptics

| Change | Time and curve | Reduced motion | Haptic |
|---|---|---|---|
| Fill follows the finger | none | the same | none |
| Threshold passed: the fill runs to full | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | at once | one light impact |
| Released short: the Handle returns | 150 ms, the same curve | at once | none |
| Arrow and Label give way to the spinner | 110 ms, the same curve | at once | none |
| Spinner | turns until the outcome | keeps turning | none |

The success or error haptic belongs to the screen that shows the outcome.

## Accessibility

| | iOS | Android |
|---|---|---|
| Element | a button | `Button`, with a click action |
| Name | the action alone, such as "ยืนยันการโอน" | the same |
| Disabled | announced as dimmed | announced as disabled |
| Loading | "กำลังดำเนินการ", and marked busy | the same, as the state description |

- **Leave "slide" out of the name.** With a screen reader on, a swipe does something else.
- **One stop** takes the whole control. The Handle, fill and Label are not read on their own.
- When Loading starts, announce "กำลังดำเนินการ" once. The screen announces the outcome. Keep focus on the control until then, so don't remove it or mark it disabled.
- After a refusal, move focus to the message.
- Hardware keyboard and switch: Enter or Space activates it.
- In a right-to-left language it is mirrored: the Handle starts on the right and the arrow points left.

## Example

One way to write it, not the only one.

```ts
// state: 'enabled' | 'loading' | 'disabled'. A plain variable or a ref that changes at once,
// not screen state that updates on the next render.
async function confirm() {
  if (state !== 'enabled') return;          // a second slide, tap or activate does nothing
  setState('loading');
  const requestId = newRequestId();         // the same id for every retry of this attempt
  let result;
  try { result = await send(order, requestId); }   // 'sent' or 'refused'
  catch { result = 'unknown'; }                   // lost connection or timeout
  if (result === 'refused') { setState('enabled'); showReason(); }
  else showOutcome(result);                 // 'sent' or 'unknown': never back to enabled
}

// The slide: travel = trackWidth - 56
// onDrag:    share = clamp(dx / travel, 0, 1); if (share > threshold) confirm();
// onRelease: if (state === 'enabled') returnToStart();
// onActivate (screen reader, switch, keyboard): confirm();
// onTapHandle: openConfirmAlert({ onConfirm: confirm });
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A release short of the threshold sends nothing.
- [ ] A tap on the Handle opens the Alert and sends nothing.
- [ ] With VoiceOver, TalkBack and switch control, one activate confirms, and the name has no "slide".
- [ ] Two quick activations, or a slide and then a tap, send one order.
- [ ] A retry after a lost connection doesn't make a second order.
- [ ] A refusal returns to Enabled with a reason; an unknown result doesn't.
- [ ] With reduced motion, the fill jumps.
- [ ] With the largest text size, a long Thai label wraps and nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--button-disabled` | `Button/button-disabled` | Navy/10A `#01172b1a` | Black/18A `#0000002e` | White/10A `#ffffff1a` | White/10A `#ffffff1a` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-on-color` | `Icon/icon-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **What the threshold measures.** The design gives 80% and 20% without saying of what. This draft measures the Handle's travel, because the Handle alone already covers about 16% of a phone's track.
2. **Release or cross.** The design starts the action when the threshold is passed. That leaves no way to drag back after it, most of all with the Low threshold. This draft follows the design. Starting on release past the threshold would allow a change of mind.
3. **A tap beside the Handle.** The design names a tap on the Handle only. This draft ignores a tap elsewhere.
4. **Failure.** The design leaves the outcome to the screen and draws no failure. This draft returns to Enabled only when nothing was sent.
5. **The spinner's colour.** The design draws the arc in the interactive colour, not in the Label's colour as on a Button. This draft follows the drawing. The faint ring is hardly visible on the fill.
6. **The Handle in Dark.** It is under 3:1 against the track. It is a known gap in the design.
7. **A screen reader's activate and a tap.** Activate confirms at once and a touch tap opens the Alert. Where a platform can't tell the two apart, this draft opens the Alert for both.
