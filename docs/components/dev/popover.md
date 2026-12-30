# Popover: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). On iPad, use the system's own popover. When to use a Popover, and what to put in it, is in its [usage page](../popover.md).
> The colours are generated from the design's own values; the sizes are read from the design file.

## Choose what to build

| You need | Build |
|---|---|
| Two to four choices and a Cancel, about something the user just did | an [Action Sheet](action-sheet.md) |
| Actions or a view setting that the user opens from a button, such as ⋮ | a [Menu](menu.md) |
| One question or a critical message, with up to three answers | an [Alert](alert.md) |
| A form, a long list, more than four choices or several steps | a [Sheet](sheet.md) |
| A few related controls beside their button, on a wide screen | a **Popover**; on a phone, a Sheet |
| An explanation of one thing, at any width | a [Toggletip](toggletip.md) |

## Where it is used

A Popover is for **wide screens only**. In the design file it is named "iPad Only", after the iOS component it was copied from, but it is also the web's popover.

| Screen | Show the view as |
|---|---|
| iPad, full width | the system's popover: `.popover` in SwiftUI, `UIPopoverPresentationController` in UIKit. It draws its own glass, corners, arrow and motion |
| Web, wide | this page's Popover |
| Android tablet | this page's Popover |
| iPhone, or iPad in a narrow window | a [Sheet](sheet.md), the system's on iOS |
| Android phone, or web, narrow | a bottom [Sheet](sheet.md), Medium for a short view and Large for a tall one |

- "Wide" starts where your layout shows a side bar. If it has none, use 988, as the Sheet does. **Open question 1**
- If the window gets narrow while the popover is open, show the same view in a Sheet and keep what the user changed.

## Anatomy

```
Control                  yours: the button that opens it
Popover
  Arrow                  points at the centre of the control
  Surface                352 wide, radius 12, with a border and a shadow
    Content              the slot: your view
```

There is no scrim, no close button (X) and no title of its own.

**What goes in the slot**

1. A heading that names the task, such as "ตัวกรองกองทุน".
2. A few related controls, such as [Radios](radio.md) or a [Select](select.md).
3. Optional, at the end: a [Link](link.md) for a second action ("ล้างค่า") and **one** Primary [Button](button.md) ("ใช้ตัวกรอง"), which applies and closes.

- Not in it: a list of actions (use a Menu), a warning (use an Alert), a long form or several steps (use a Sheet), and another popover.
- The padding is 16. For a list whose rows go from side to side, set it to 0.
- Don't write "popover" in the words the user reads.

## Color

![A popover that opens below its control, in Light and Dark, with the tokens of its surface, arrow and border](pictures/popover-color.png)

| Part | Fill | Border, 1 |
| --- | --- | --- |
| **Surface** | `--layer-01` | `--border-subtle`, inside |
| **Arrow** | `--layer-01` | `--border-subtle`, on its two sides only, not across its base |

- The shadow is y 8, blur 24, black at 12%. The surface's edge comes from the border and the shadow.
- The texts and controls inside bring their own colours.

## Structure and size

![An empty popover: 352 wide, 200 high, the arrow 56 by 13, and the content slot with 16 of padding](pictures/popover-size.png)

The slot is empty in this picture, so its box is shorter than the 200 minimum. With content, the surface grows around it.

| Part | Size |
| --- | --- |
| **Surface** width | 352 |
| **Surface** height | fits the content, 200 at least |
| **Radius** | 12 `--radius-md` |
| **Content** padding | 16 `--spacing-05` on all sides |
| **Arrow** | 56 wide at its base, 13 long |
| **Control to the arrow's tip** | 8 `--spacing-03` |
| **Control to the Surface** | 21 (8 and the arrow's 13) |
| **Screen edge to the Surface** | 16 `--spacing-05` at least |

- In px, with the token's name in code where it has one.
- The design draws the surface 200 high at least, with less content too. **Open question 2**
- On a screen narrower than 384, the width is the screen less 32.

## Where the arrow goes

![The twelve places of the arrow, three on each side of the surface](pictures/popover-edges.png)

| The popover opens | `Edge`, which is the side with the arrow | Arrow's centre |
| --- | --- | --- |
| **Below** its control | `Top (Leading)`, `Top (Center)`, `Top (Trailing)` | 148, 176 or 204 from the left side |
| **Above** it | `Bottom (Leading)`, `Bottom (Center)`, `Bottom (Trailing)` | the same |
| To its **left** | `Trailing (Top)`, `Trailing (Middle)`, `Trailing (Bottom)` | 28 above the middle, the middle, or 28 below it |
| To its **right** | `Leading (Top)`, `Leading (Middle)`, `Leading (Bottom)` | the same |

- `Leading` is the left side and `Trailing` the right side in left-to-right text.
- The arrow sits at the middle of its side, or 28 before or after it. That stays so at every size.

**Choosing a side**

1. Below the control, if there is room.
2. Else above it.
3. Else to its left or right.

- Pick the place that points the arrow at the control's centre and keeps the surface 16 inside the screen.
- **Below or above** needs the control's centre to be 164 or more from the left and the right of the screen. Closer to an edge, open to the side.
- A popover never covers its control.
- At the side, a tall popover's arrow is far from its top, so a control in a top bar may have no place that fits. **Open question 3**

## Behaviour

**Modal or not.** It is **not modal**: no scrim, the page stays in view and works, and focus isn't trapped.

**What opens it.** A tap or a click on its control, or Enter or Space. Never a hover, and never by itself.

**What closes it**

| The user | What happens |
|---|---|
| Presses the Primary | applies, then closes |
| Presses Escape, goes Back on Android, or makes the two-finger scrub in VoiceOver | closes |
| Taps the control again | closes |
| Taps outside | closes, and the tap also does its own work on the page |
| Tabs out of the last control | closes |

- It never closes on a timer.
- **Closing without the Primary doesn't apply** what the user changed. Keep it, and show it again when the popover opens again. Only a "cancel" or "clear" control throws it away. **Open question 4**
- With no Primary, each change takes effect at once, so closing loses nothing. **Open question 4**
- **One at a time.** A tap on another control that opens a popover closes this one and opens that one, in one tap.
- Only an [Alert](alert.md) may open over it. Escape then closes the Alert alone.

**Size and scrolling**

- The height fits the content. When the view grows, resize it; don't close and open again.
- At most about half the screen's height. Past that, the middle scrolls up and down, and the heading and the Primary stay. Never scroll sideways.
- It also stays 16 inside the screen at the top or bottom. Scroll the content when there is less room.
- When the page scrolls or the window changes size, the popover stays with its control. **Open question 5**

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Opens: fades in and grows from 96%, from the side with the arrow | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only, 110 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` |
| Closes: the same, backwards | 150 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | the same short fade |
| Its height changes | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. **Open question 6** | at once |

iOS uses the system's own motion. It gives no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Control | `<button>` with `aria-haspopup="dialog"`, `aria-expanded` and `aria-controls` | a button | a button, read as expanded or collapsed |
| Popover | `role="dialog"`, with no `aria-modal` | the system's popover | a `Popup` that can take focus |
| Name | its heading, with `aria-labelledby`; with no heading, the control's name | the heading | the heading, as `paneTitle` |
| Arrow | hidden | the system's | hidden |

- **When it opens,** focus moves to the first control inside. A screen reader reads the name, then that control.
- **Order:** as seen. On the web, put the popover right after its control in the code, or move focus yourself.
- **Keys:** Enter or Space on the control opens and closes it. Tab and Shift+Tab move through the controls inside. Escape closes it.
- **Where focus goes when it closes:**

| It closed by | Focus |
|---|---|
| Escape, Back, the control or the Primary | the control |
| Tab past the last control | the next item after the control |
| Shift+Tab before the first control | the control |
| A tap outside | where the user tapped; don't pull it back |

- Each control inside keeps its own focus ring and touch target.

## Example

One way to write it, not the only one.

```html
<button type="button" id="filter" aria-haspopup="dialog"
        aria-expanded="true" aria-controls="filter-popover">ตัวกรอง</button>

<div id="filter-popover" class="popover popover--top-leading" role="dialog" aria-labelledby="filter-title">
  <h2 id="filter-title">ตัวกรองกองทุน</h2>
  <fieldset>
    <legend>ประเภทกองทุน</legend>
    <label><input type="radio" name="type" checked> ทั้งหมด</label>
    <label><input type="radio" name="type"> ตราสารหนี้</label>
  </fieldset>
  <button type="button" class="link">ล้างค่า</button>
  <button type="button" class="button button--primary">ใช้ตัวกรอง</button>
</div>
```

- Draw the arrow with CSS. It is decoration, so give it no text.
- If you use the `popover` attribute, it closes on Escape and on a tap outside. You still move focus and set `aria-expanded`.

## Check your build

- [ ] It shows on wide screens only; narrow ones show a Sheet.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The arrow points at the centre of the control, its tip 8 away.
- [ ] Near each edge of the screen, it stays 16 inside and doesn't cover its control.
- [ ] There is no scrim, and the page behind still works.
- [ ] Escape, the control, a tap outside and Tab past the end all close it, and focus goes where the table says.
- [ ] Changes that weren't applied are still there when it opens again.
- [ ] Only one popover is open.
- [ ] With text at 200%, nothing is cut, and the content scrolls.
- [ ] With reduced motion, it fades and doesn't grow.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |

## Open questions

1. **Where wide starts on the web.** The design leaves it to each layout. This draft starts where a side bar shows, or at 988.
2. **The 200 minimum.** The design file draws the surface at least 200 high, but also says the height is the content's. This draft follows the file.
3. **A control near a corner.** The design has fixed arrow places only. On the web and Android, this draft suggests letting the arrow slide along its side to meet the control, 12 or more from a corner.
4. **A tap outside.** The design says both that the work is kept and that closing doesn't apply it. This draft keeps it, unapplied. A view with no Primary isn't described either: this draft applies each change at once.
5. **Scrolling while open.** The design doesn't say. This draft moves the popover with its control, and closes it when the control leaves the screen.
6. **The time of a height change.** The design asks for a smooth change and gives no time. This draft uses 150 ms.
