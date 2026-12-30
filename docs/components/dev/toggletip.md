# Toggletip: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Toggletip, and what to write in it, is in its [usage page](../toggletip.md).
> The tables are generated from the design's own values.

## Tooltip or Toggletip

| | [Tooltip](tooltip.md) | Toggletip |
|---|---|---|
| Opens | on hover or keyboard focus | on a click, a tap, Enter or Space |
| Closes | when the pointer or focus leaves, or Escape | a press outside, the trigger again, Escape, or its button |
| Holds | a few words, **nothing to press** | a title, a description, a link and a button |
| Trigger | an icon-only button, or a term | an ⓘ or another icon button, or a term |
| Where | web and Mac | every platform, touch included |

- What the user needs to finish the task, such as a minimum amount or a format, stays on the page as helper text, not in a tip.
- A form, a list of choices or navigation goes in a [Menu](menu.md), a [Select](select.md) or a [Sheet](sheet.md). Long content goes in a Sheet, opened by the tip's link.
- Feedback after an action is a [Snackbar](snackbar.md). A message about the page is an [In-line banner](banner.md) or a [Contextual banner](contextual-banner.md).

## Choose a Type

| The thing to explain | Type |
|---|---|
| a label, a row or a value | Standard: an ⓘ icon button (`circle-info`) beside it |
| what another glyph means | Icon: an icon button with that glyph |
| a word in running text | Definition: the word, with a dotted underline |

## Anatomy

```
Trigger              Standard or Icon: a Tertiary Small icon button. Definition: the term
Tip                  over the page, never part of its layout
  Caret              a triangle that points at the trigger's centre
  Surface            a border and a shadow
    Title            optional, a few words
    Description      wraps, never cut
    Footer           optional: a link and a button, or one of them
```

Your product may put other short content in place of the Title and the Description, such as a list of progress steps.

## Color

![A tip in Light and Dark, with the tokens of its fill, border and texts](pictures/toggletip-color.png)

| Part | Token |
| --- | --- |
| **Surface** and caret, fill | `--layer-01` |
| **Border** of the surface and the caret | `--border-subtle` |
| **Title** | `--text-primary` |
| **Description** | `--text-secondary` |

- The shadow is y 8, blur 24, black at 12%. Nothing dims the page behind the tip.
- The link and the button keep their own colours: see [Link](link.md) and [Button](button.md). So does an icon button trigger: see [Icon button](icon-button.md).

![The three triggers with their touch targets, and the term when enabled, active and focused, in Light and Dark](pictures/toggletip-states.png)

| State | When | Term | Underline | Focus ring |
| --- | --- | --- | --- | --- |
| **Enabled** | closed | `--text-secondary` | `--border-strong` | none |
| **Active** | while pressed, and while its tip is open | `--text-secondary` | `--miscellaneous-interactive` | none |
| **Focus** | keyboard focus | `--text-secondary` | `--miscellaneous-interactive` | `--focus` |

- The underline is 1, dotted. The focus ring is 2, round the term.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every tip | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Description** | every tip | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Term** | Definition | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Link** | with a footer | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Button label** | with a footer | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The tip with its width, padding, gaps, caret and text styles](pictures/toggletip-size.png)

| Part | Size |
| --- | --- |
| **Width** of the tip | 288 |
| **Padding** top, bottom | 16 `--spacing-05` |
| **Padding** left, right, of the text and of the footer | 16 `--spacing-05` |
| **Title to Description** | 4 `--spacing-02` |
| **Text to the footer** | 16 `--spacing-05` |
| **Between the link and the button** | 16 `--spacing-05` |
| **Radius** | 12 |
| **Border**, inside the edge | 1 `--sizing-stroke-default` |
| **Caret** | 16 × 8 |
| **Space beside the caret**, at Start and End | 16 `--spacing-05` |
| **Trigger** | at least 48 × 48 |

![The footer with a link and a button, a button alone and a link alone, each with its touch target](pictures/toggletip-actions.png)

| Part | What it is |
| --- | --- |
| **Link**, at the start | a Highlight Large [Link](link.md) |
| **Button**, at the end | a Primary Medium [Button](button.md), half the footer wide |

- In px, with the token's name in code where it has one.
- The caret sits 1 over the surface's edge, so that no border line crosses it.
- The height follows the content. There is no minimum and no Skeleton.
- The link and the button take half the footer each. One alone stays in the first half, at the start.
- Your product may widen the tip, to 343 at most.

## Placement

![The tip below and above its trigger, at Start, Center and End, the trigger's box outlined](pictures/toggletip-place.png)

| | Values | Rule |
|---|---|---|
| Position | **Bottom** (default), Top | Top when there is no room below. No Left or Right |
| Alignment | **Center** (default), Start, End | Start for a trigger near the left edge, End near the right |

- The tip stays 16 or more from the screen's edges. **Open question 1** covers a tip that fits neither above nor below.
- The caret always points at the trigger's centre. At Start and End, its centre is 24 from that side of the tip.
- The tip meets the trigger's 48 box. It never covers its trigger, nor the words beside a term.
- **Stacking:** the tip is over everything on the page, bars included, never pushes content down and is never cut by a scrolling or clipping parent. On the web, `popover="auto"` draws it in the top layer. **Open question 2**

## Behaviour

| Input | What happens | Focus |
|---|---|---|
| Click or tap on the trigger | opens; again closes | stays on the trigger |
| Enter or Space on the trigger | opens; again closes | stays on the trigger |
| Hover, or focus alone | nothing | |
| Escape | closes | back to the trigger |
| Press outside | closes, and the press also does what it would do. **Open question 3** | where the user pressed |
| The page scrolls | stays with its trigger, and closes when the trigger leaves the screen. **Open question 2** | stays |
| Press inside the tip, not on a link or button | nothing | |
| Tab from the trigger | into the tip's link, then its button | |
| Tab out of the tip, or from the trigger when the tip has neither | closes | the next element after the trigger |
| The footer's button | does what it says, such as "เข้าใจแล้ว", and closes | back to the trigger. **Open question 4** |
| The footer's link | goes where it says, and the tip closes. **Open question 4** | to the new page or sheet |

- There are no delays and no timeout: it stays until the user closes it.
- It never opens by itself.
- One tip at a time: opening one closes the other.
- A tip that only explains needs no footer and no Close button.
- Leave the trigger out when there is nothing to explain. It has no Disabled state.

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Opens: fades in and grows from 96% to full size, from its trigger | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only |
| Closes: the same, backwards | 110 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |

It gives no haptic.

## Accessibility

It is a **disclosure**: a button that shows and hides what follows it. It is not a `tooltip`, not a `dialog` and not a live region.

| | Web | iOS | Android |
|---|---|---|---|
| Trigger | a `<button>` with `aria-expanded` and `aria-controls` | a button, read as expanded or collapsed | a button, read as expanded or collapsed |
| Tip | a plain element with the id that `aria-controls` names | a group | a popup that stays open |
| On opening | focus stays; the tip is next in reading order | VoiceOver moves to the tip's first element | focus goes to the popup's content. **Open question 5** |
| Closing | Escape | the scrub gesture | Back |

- **The name** says what is explained, such as "ข้อมูลราคา NAV", never "info" alone. A term's name is the term.
- The screen reader reads the Title, then the Description.
- Don't put the tip, with its link and button, in `role="status"` or `role="alert"`, and don't tie it with `aria-describedby`: both read it as plain words, and the controls are lost.
- **Order:** put the tip right after its trigger in the page, so that Tab and reading go trigger, link, button, then on. There is no focus trap.

## Example

One way to write it, not the only one.

```html
<span>ราคา NAV</span>
<button type="button" class="icon-button" aria-label="ข้อมูลราคา NAV"
        aria-expanded="false" aria-controls="nav-tip" popovertarget="nav-tip">
  <span class="icon" aria-hidden="true"></span>
</button>
<div id="nav-tip" class="toggletip" popover="auto">
  <p class="toggletip__title">ราคา NAV คืออะไร</p>
  <p>มูลค่าทรัพย์สินสุทธิต่อหน่วย คำนวณทุกสิ้นวันทำการ</p>
  <a class="link link--highlight" href="/learn/nav">ดูเพิ่มเติม</a>
  <button type="button" class="button button--primary" popovertarget="nav-tip" popovertargetaction="hide">เข้าใจแล้ว</button>
</div>
```

`popover="auto"` gives the top layer, Escape, the press outside and one tip at a time. Your code keeps `aria-expanded` true to what shows, places the tip and its caret, and closes it when Tab leaves.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It opens on a tap on a phone, and never on hover.
- [ ] It is still open after a minute.
- [ ] Enter opens it, Tab reaches the link and the button, and Escape closes it with focus on the trigger.
- [ ] Tab past the last control closes it.
- [ ] At each edge of the screen, the tip is whole and its caret points at the trigger.
- [ ] A screen reader says what the trigger explains and whether it is open.
- [ ] With text at 200%, a long Thai Title and Description wrap and nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A tall tip.** The design gives no longest height. When the tip fits neither above nor below, at large text for example, this draft takes the side with more room, limits the height to that room and lets the content scroll.
2. **Stacking order and scrolling.** The design says only that the tip is over the screen. In this draft it is above the sheet or dialog that holds its trigger, moves with its trigger on scroll, and closes when the trigger leaves the screen.
3. **The press that closes it.** The design says a press outside closes the tip, and no more. The tip doesn't block the page, so in this draft that press also does what it would do, such as following a link.
4. **After the footer.** The design says where focus goes for Escape only. This draft returns it to the trigger for the button too, and closes the tip when its link is used.
5. **Screen readers and system gestures.** The design leaves the Android focus to be settled, and on the web an opened tip is not announced. This draft moves focus into the popup on Android, and on the web relies on "expanded" and the tip coming next. It also closes the tip with Back on Android and the scrub gesture on iOS.
