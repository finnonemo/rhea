# Button dock: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android); the iOS glass look isn't here. When to use a Button dock, and what its buttons say, is in its [usage page](../button-dock.md).
> The tables are generated from the design's own values; the dock's heights are read from the design file.

## Choose a Layout

A Button dock is the bar of actions pinned to the bottom of a screen. The content scrolls under it.

| The actions | Use |
|---|---|
| Two or more, on a phone: the safe choice | Stacked |
| Two, and each label fits on one line in half the width, in every language | Two |
| Three equal actions, such as buy, sell and switch, and each label fits in a third | Three |
| One | One |
| Wider than 600 | Split |

- Four buttons at most. All are Large [Buttons](button.md).
- A screen with a dock has no tab bar under it.
- A [Sheet](sheet.md) and an [Alert](alert.md) have their own dock. Never leave the screen's dock showing under them.

## Anatomy

```
Dock                     full width, at the bottom edge
  Line                   on top; only while content is under the dock
  Space                  16, optional
  Accessory              optional: a Checkbox, such as accepting terms
  Buttons
    Other actions        0 to 2, above the Primary (Split: at the leading end)
    Primary              the main action
    Cancel               optional: the way out
  System inset           the gesture bar's space
```

This is the order of a stack. In a row, Cancel comes first and the Primary last.

## Color

![A stacked dock in Light and Dark, with and without its top line, with the tokens of the surface, the line and the buttons](pictures/button-dock-color.png)

| Part | Fill | Label |
| --- | --- | --- |
| **Surface** | `--layer-01` | none |
| **Line** on top, 1 high | `--border-subtle` | none |
| **Primary** | `--button-primary` | `--text-on-color` |
| **Cancel**, the bottom button | none | `--text-primary` |
| **Other actions**, and all three of Three | `--button-secondary` | `--text-primary` |
| **A delete** above the Primary | `--button-secondary` | `--text-negative` |

- **none** is no fill: the surface shows through. The other states of each button are on [Button](button.md).
- The line is decoration. Don't rely on it to show where the dock starts.
- The dock has no shadow.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Button label** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Checkbox label** | Accessory | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Docks 375 wide, Stacked, Two and Three: 16 above the buttons, 16 at the sides and bottom, 8 between buttons, each button 56 high](pictures/button-dock-size.png)

![A Split dock 720 wide: 24 at the sides, one button at the leading end, Cancel and the Primary at the trailing end, 16 apart](pictures/button-dock-split.png)

| Layout | Padding left, right | Space above the content | Padding bottom | Gap between buttons | Dock height, one line per label |
| --- | --- | --- | --- | --- | --- |
| **Stacked, two buttons** | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` | 152 |
| **Two, Three** | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` | 88 |
| **One** | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` | 88 |
| **Split** | 24 `--spacing-06` | 16 `--spacing-05` | 16 `--spacing-05` | 16 `--spacing-05` | 88 |

- In px, with the token's name in code where it has one.
- Buttons are 56 high. Heights are minimums: the dock grows when a label wraps or the user enlarges text.
- Stacked, Two, Three and One fill the width. In Two and Three the buttons share it equally.
- In Split, each button is as wide as its label.
- The space above the content can be turned off in any Layout, when the content already leaves room.
- The Accessory sits above the buttons, with 8 `--spacing-03` under it.

## Order of the buttons

![A stacked dock with a checkbox and four buttons, read from top to bottom, and a row with Cancel first and the Primary second](pictures/button-dock-order.png)

| Layout | What the user sees | Order in the code, for reading and focus |
|---|---|---|
| Stacked | top to bottom: the other actions, the Primary, Cancel | the same |
| Two | left to right: Cancel, Primary | the same |
| Three | left to right: the three actions | the same |
| Split | left to right: the other actions, then Cancel, Primary at the trailing end | the same |

- The Accessory always comes before the buttons.
- **A delete** that isn't the main action goes at the top of the other actions, with Type Danger.
- **Write the buttons in the order they show.** Don't move them with CSS `order`, `column-reverse` or `row-reverse`: Tab and a screen reader would follow the code, not the screen.
- In a right-to-left language a row mirrors, and the code order stays.

## When a row becomes a stack

Stack the **whole** dock when any label doesn't fit on one line in its column. This depends on the words, the language and the text size, not only on the screen's width. Never cut a label.

- On a phone 375 wide, a third leaves little room for a label, so a Three often stacks.
- **A Two that stacks changes order:** the row is Cancel, Primary; the stack is Primary, Cancel. Change the order in the code too, and keep focus on the button that had it.
- A Three that stacks keeps its order, top to bottom, all three Secondary. **Open question 1**
- A Split that no longer fits on one line becomes Stacked: the other actions, the Primary, Cancel, in the code too. **Open question 2**

## Behaviour

**Pinned, with content under it**

- The dock stays at the bottom while the content scrolls. It has no motion of its own.
- The last item of the content must scroll clear of the dock. The simplest way: put the scrolling area and the dock one under the other, so that they never overlap.
- If the dock floats over the content, give the content an end padding equal to the dock's height, and set `scroll-padding-bottom` to the same, so that a field in focus is never hidden. Read the height again when it changes.
- Show the line only while there is content under the dock.

**Safe area**

- The surface goes down to the edge of the screen, behind the system's gesture bar. The buttons stay above it: add the system's inset under the padding. **Open question 3**
- On the web that is `calc(16px + env(safe-area-inset-bottom))`, with `viewport-fit=cover` in the viewport tag. On Android, use the navigation bar insets.

**Keyboard**

- When the keyboard opens, the dock moves up and sits on top of it. The field in use scrolls into view above the dock.
- Don't add the gesture bar's inset on top of the keyboard's height.
- On Android, use the keyboard insets (`Modifier.imePadding()`). On the web, `interactive-widget=resizes-content` in the viewport tag does it in browsers that support it; elsewhere, follow `window.visualViewport`.

**Actions**

- A tap on the Primary with a required box empty keeps the screen and shows the [Checkbox](checkbox.md)'s message. Don't turn the Primary off.
- While it works, the Primary shows Loading, as on [Button](button.md).

**Large text**

- Labels wrap and the dock grows. Stack a row first.
- A tall dock can cover the whole screen. When it would take more than half of the screen's height, stop pinning it: put it at the end of the content, so it scrolls with the page. **Open question 4**

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Dock | no role; `role="region"` with a name only when a screen has two | no role | no role |
| Buttons | `<button>`; `type="submit"` for the Primary of a form | `Button` | `Role.Button` |
| Name | the button's label | the same | the same |
| Checkbox | as on [Checkbox](checkbox.md) | the same | the same |
| Keyboard | Tab goes through the content, then the Accessory, then the buttons | | |

- **What is read:** each label, then "button". The words around it are the screen reader's own.
- The dock comes after the content in the code, so it is read after it.
- When the dock sits outside its `<form>`, give the Primary `form="…"` with the form's `id`.
- Each button keeps its own focus ring. The padding leaves room for it: don't clip it.

## Example

One way to write it, not the only one. A row:

```html
<main class="screen__content">
  <form id="order">…</form>
</main>
<div class="button-dock button-dock--two">
  <button type="button" class="button button--tertiary button--large">ยกเลิก</button>
  <button type="submit" form="order" class="button button--primary button--large">ยืนยันคำสั่งซื้อ</button>
</div>
```

Stacked, the Primary comes first in the code:

```html
<div class="button-dock button-dock--stacked">
  <button type="submit" form="order" class="button button--primary button--large">ยืนยันคำสั่งซื้อ</button>
  <button type="button" class="button button--tertiary button--large">ยกเลิก</button>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Tab moves through the buttons in the order they show, in a row and in a stack.
- [ ] A label too long for its column stacks the whole dock, in Thai and in English.
- [ ] The last line of the content, and a field in focus, can be seen above the dock.
- [ ] On a phone with a gesture bar, the last button is above it.
- [ ] With the keyboard open, the dock sits on it and the field in use shows.
- [ ] With text at 200% on a small phone, the content can still be read and no button is out of reach.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **A Three that stacks.** The design says it becomes Stacked, but Stacked has one Primary and a Three has none. This draft keeps all three Secondary, in the row's order from the top.
2. **Split when the text is large.** The design file wraps Cancel and the Primary to a second line, 8 apart, which puts Cancel above the Primary, while a stack has the Primary on top. It doesn't say what happens to the other actions. This draft stacks the whole dock instead, so that there is one order for a stack.
3. **The bottom safe area.** The design gives it for iOS only. This draft adds the system's own inset under the padding on Android and the web.
4. **A dock taller than the screen allows.** With four buttons and very large text it can be taller than a phone. The design doesn't say. This draft stops pinning it past half of the screen's height.
