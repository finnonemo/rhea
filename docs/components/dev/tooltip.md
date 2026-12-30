# Tooltip: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. A Tooltip is for the web and Mac only, in px. When to use a Tooltip, and what to write in it, is in its [usage page](../tooltip.md).
> The tables are generated from the design's own values.

## Tooltip or Toggletip

| | Tooltip | [Toggletip](toggletip.md) |
|---|---|---|
| Opens | on hover or keyboard focus | on a click, a tap, Enter or Space |
| Closes | when the pointer or focus leaves, or Escape | a press outside, the trigger again, Escape, or its button |
| Holds | a few words, **nothing to press** | a title, a description, a link and a button |
| Trigger | an icon-only button, or a term | an ⓘ or another icon button, or a term |
| Where | web and Mac | every platform, touch included |

- A Tooltip **never** holds a link, a button or a field. It takes no focus, so nobody can reach them. Use a Toggletip.
- What the user needs to finish the task, such as a minimum amount or a format, stays on the page as helper text.
- Feedback after an action is a [Snackbar](snackbar.md). An error is the field's own message.

## Choose a Type

| Need | Type |
|---|---|
| Name an icon-only button, in one or two words | Icon |
| Define a term in text, a label or a table header, in a few words | Definition |

## Anatomy

```
Trigger            Icon: a Tertiary Small icon button. Definition: the term, with a dotted underline
Tip                over the page, never part of its layout
  Caret            a triangle that points at the trigger's centre
  Surface          dark in Light, light in the dark themes; a shadow
    Text           wraps, never cut
```

## Color

![An open tip on an icon button and on a term, in Light and Dark, with the tokens of its fill and text](pictures/tooltip-color.png)

| Part | Token |
| --- | --- |
| **Surface** and caret | `--background-inverse` |
| **Text** | `--text-inverse` |

- The shadow is y 8, blur 24, black at 12%.
- The icon button keeps its own colours: see [Icon button](icon-button.md).

![The term when enabled and with keyboard focus, in Light and Dark](pictures/tooltip-states.png)

| State | Term | Underline | Focus ring |
| --- | --- | --- | --- |
| **Enabled** | `--text-secondary` | `--border-strong` | none |
| **Focus** | `--text-secondary` | `--miscellaneous-interactive` | `--focus` |

- The underline is 1, dotted. The focus ring is 2, round the term.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Tip text** | both Types | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Term** | Definition | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The tip for an icon button and for a term: the padding, the height, the caret and the text style](pictures/tooltip-size.png)

| Type | Padding top, bottom | Padding left, right | Height, one line | Text max width | Radius | Caret | Space beside the caret at Start and End |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Icon** | 2 `--spacing-01` | 16 `--spacing-05` | 28 | 176 | 8 | 8 × 4 | 20 |
| **Definition** | 16 `--spacing-05` | 16 `--spacing-05` | 56 | 256 | 8 | 16 × 8 | 16 `--spacing-05` |

- In px, with the token's name in code where it has one.
- The tip is as wide as its words, up to the text max width, and grows downward when they wrap.
- The trigger is at least 48 × 48, though the icon button looks 36 and the term 24 high.

## Placement

![An icon button and a term with the tip on each side and at each alignment, the trigger's box outlined](pictures/tooltip-place.png)

| | Values | Rule |
|---|---|---|
| Position | **Top** (default), Bottom, Left, Right | the opposite side when the tip would leave the screen |
| Alignment | **Center** (default), Start, End | Start near the left edge and End near the right, so the tip opens toward the room. Top and Bottom only |

- The tip stays 16 or more from the screen's edges. Try the Alignment first, then the other side.
- The caret always points at the trigger's centre. At Start and End, its centre is 24 from that side of the tip.
- The tip meets the trigger's 48 box, with no space between. A term at Left or Right has 4 more.
- A term in running text opens Top or Bottom, so the words beside it stay in view.
- **Stacking:** the tip is over everything on the page, bars included, and never cut by a scrolling or clipping parent. On the web, draw it in the top layer, for example with `popover="manual"`. **Open question 4**

## Behaviour

| Input | What happens | Delay |
|---|---|---|
| The pointer rests on the trigger | opens | 100 ms |
| Keyboard focus reaches the trigger (`:focus-visible`) | opens | at once |
| The pointer leaves both the trigger and the tip | closes | 300 ms |
| Focus leaves the trigger | closes | at once |
| Escape | closes; the pointer and the focus stay where they are | at once |
| Press on the icon button | the button does its action, and the tip closes. **Open question 1** | at once |
| Press on the term | nothing more: hover or focus has opened it | |
| Press outside | nothing of its own: the pointer or the focus has left | |
| Touch | no tip. **Open question 2** | |
| The page scrolls | closes. **Open question 3** | at once |

- **Hover stays** (WCAG 1.4.13). The tip is *dismissible* (Escape, without moving the pointer), *hoverable* (the pointer can move onto it) and *persistent* (no timer closes it).
- While a tip is open, Escape closes the tip only, not the sheet or dialog behind it. **Open question 4**
- One tip at a time: opening one closes the other.
- It never opens by itself, and it has no Close button.

**On a phone**, nothing hovers. Show a [Button](button.md) with a visible label, or use a Toggletip to explain.

**Motion**

| Change | Web | Reduced motion |
|---|---|---|
| Opens: fades in | 110 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | the same: it only fades |
| Closes: fades out | 70 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | the same |

It gives no haptic. On an iPad with a pointer, use the system's tooltip (`.help` in SwiftUI).

## Accessibility

| The trigger | Tie the tip to it with |
|---|---|
| has no words of its own (an icon-only button) | `aria-labelledby`: the tip **is** its name |
| already has a name (a term) | `aria-describedby`: the tip **adds** to it |

| | Web |
|---|---|
| Trigger | a `<button type="button">`, the term too |
| Tip | `role="tooltip"` |
| States | none: no `aria-expanded`, no live region |
| Focus | stays on the trigger; the tip is not a Tab stop |

- Keep the tip in the page while it is closed, only hidden, so that the name or description is always there.
- **Keyboard:** Tab reaches the trigger and leaves it. Enter or Space presses an icon button. Escape closes the tip.
- A screen reader reads the name and then the description, without any hover.

## Example

One way to write it, not the only one.

```html
<button type="button" class="icon-button" aria-labelledby="filter-tip">
  <span class="icon" aria-hidden="true"></span>
</button>
<div id="filter-tip" class="tooltip" role="tooltip" popover="manual">กรองกองทุน</div>

<button type="button" class="term" aria-describedby="nav-tip">NAV</button>
<div id="nav-tip" class="tooltip" role="tooltip" popover="manual">มูลค่าทรัพย์สินสุทธิต่อหน่วย</div>
```

Your code opens and closes it, and places it next to its trigger.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It holds text only.
- [ ] Tab opens it at once, and Escape closes it without moving focus.
- [ ] The pointer can move from the trigger onto the tip, and the tip stays.
- [ ] A click with a mouse doesn't leave the tip open after the pointer has gone.
- [ ] At each edge of the screen, the tip is whole and its caret points at the trigger.
- [ ] A screen reader names every icon-only button with no tip showing.
- [ ] On a touch screen, every button still makes sense without the tip.
- [ ] With text at 200%, a long Thai definition wraps and nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-inverse` | `Background/background-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A press on the icon button.** The design doesn't say. This draft closes the tip, and keeps it closed until the pointer or the focus leaves and comes back.
2. **Touch screens on the web.** The design says phones have no Tooltip, and no more. In this draft a touch screen shows none, not even on a long press; an icon whose meaning isn't clear gets a visible label there, and a term becomes a Toggletip.
3. **Scrolling.** The design doesn't say what happens when the page scrolls. This draft closes the tip.
4. **Stacking order.** The design says only that the tip is never behind other content. In this draft it is above the sheet or dialog that holds its trigger, and closes when a new one opens, and Escape closes the tip before the surface behind it.
