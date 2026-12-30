# Message card: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp); on iOS the two buttons take the system's glass. When to use a Message card, and what to write in it, is in its [usage page](../message-card.md).
> The tables are generated from the design's own values.

## Choose the parts

A Message card is a short preview of a campaign or an offer. The user taps it to see more, or closes it.

| Choice | Values |
|---|---|
| Artwork | at the trailing side, or on top |
| Text | Heading, with or without a Paragraph |
| Button | Tertiary, Secondary or none |
| Style | White: the default. Light: a gentle nudge. Dark: a promotion |
| Dismiss | optional, for a card the user can turn down |

A message about the user's account or task isn't a Message card: use a [Banner](banner.md).

## Anatomy

```
Card                     one press target: a link or a button
  Artwork                an image, on top or at the trailing side
  Heading                wraps, never cut
  Paragraph              optional, wraps, never cut
  Button                 optional: drawn as a label, not a second button
Dismiss                  optional: its own button, over the artwork
```

## One press target

- **The whole card does one thing.** A tap anywhere on it, the button included, opens the same place.
- **The button is a picture of a button.** It isn't focusable, has no press state of its own, and a screen reader skips it.
- **Dismiss is the only other target.** Put it beside the link in the code, never inside it. A tap on it doesn't open the card.
- A card with no button is still pressable.

## Color

![White, Light and Dark cards with a Secondary button and Dismiss, in Light and Dark mode, with the tokens of each fill, border and text](pictures/message-card-color.png)

| Style | Fill | Over the fill, pressed | Border, 2 inside | Heading and paragraph | Tertiary button | Secondary button |
| --- | --- | --- | --- | --- | --- | --- |
| **White** | `--layer-01` | `--layer-active-01` | `--border-subtle` | `--text-primary` | Tertiary Default: no fill, label `--text-primary` | Secondary Default: `--button-secondary`, label `--text-primary` |
| **Light** | `--accent-yellow-25` | `--layer-active-01` | `--border-subtle` | `--text-primary` | Tertiary Default: no fill, label `--text-primary` | Secondary Inverse: `--button-secondary-inverse`, label `--text-primary` |
| **Dark** | `--accent-navy-100` | `--button-tertiary-inverse-active` | none | `--text-on-color` | Tertiary Inverse: no fill, label `--text-inverse` | Secondary Inverse: `--button-secondary-inverse`, label `--text-primary` |

- **Light and Dark cards don't change in a dark theme.** Draw them with the Light theme's values, their buttons and Dismiss too. A White card follows the theme.
- **none** is no border.
- Dismiss is `--button-secondary` with a `--icon-primary` icon. **Open question 2**
- The focus ring is `--focus`. It takes the page's theme, not the card's.
- No text sits on the artwork.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Heading** | all | Title 3 | 20 / 1.25 | 28 / 1.75 | 700 |
| **Paragraph** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Button label** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A card with artwork at the side and one with artwork on top, 343 wide: the artwork's size, the paddings, the gap and the text styles](pictures/message-card-size.png)

![A card with a dashed box round its press target and a solid box of 48 × 48 round Dismiss](pictures/message-card-dismiss.png)

| Part | Size or space |
| --- | --- |
| **Card** | the width of its column, at least 48 high; radius 16 `--radius-lg` |
| **Text** | 16 `--spacing-05` at the leading side; 16 `--spacing-05` above and below |
| **Text to the trailing edge**, artwork on top | 16 `--spacing-05` |
| **Artwork at the side** | 112 wide, as high as the card; 8 `--spacing-03` from the text |
| **Artwork on top** | the card's width, 132 high |
| **Tertiary button** | 4 `--spacing-02` above its box; box at the card's leading edge |
| **Secondary button** | 12 `--spacing-04` above its box; 16 `--spacing-05` from the edge |
| **Button** | Small: a 36 high pill in a 48 high box |
| **Dismiss** | a 36 `--sizing-control-small` circle in a 48 × 48 target, at the top trailing corner |
| **Focus ring** | 2 thick, 4 outside the card, radius 20 |

- In px, with the token's name in code where it has one.
- Heights are minimums: the card grows with its text. At the side, the artwork grows with it.
- The border takes no room in the layout.
- On a phone the card is 16 from each edge of the screen. Several cards go side by side in a row the user scrolls, 16 apart, all with the artwork in the same place.

## Artwork

- The image fills its frame and is cropped, never stretched (`object-fit: cover`). Its corners follow the card's.
- **Alt text:** the artwork is decoration, so use `alt=""`. Put every word and fact in the Heading or the Paragraph, not in the image. **Open question 1**
- The card must make sense when the image doesn't load.

## States

![A card Enabled, Active, Focus and Skeleton, and an Active Dark one, in Light and Dark mode](pictures/message-card-states.png)

| State | On the web | What happens |
|---|---|---|
| Active | `:active` on the link | a layer is drawn over the fill |
| Focus | `:focus-visible` | the ring round the whole card |
| Skeleton | no link, no text | a bar of 160 × 8 stands for the Heading and a full one for the Paragraph, in `--skeleton-background`. Artwork, button and Dismiss are Skeleton too. Every Style looks White |

- There is no Hover look. Show the pointer cursor on a pointer device.
- Dismiss has the states of an [Icon button](icon-button.md). Pressing it doesn't press the card.

## Behaviour

**Dismiss**

- It takes the card off the screen: the card fades in 110 ms, `cubic-bezier(0.2, 0, 1, 0.9)`, then the list closes the gap in 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`.
- With reduced motion, keep the fade and close the gap at once.
- Then move focus to the next card, or to the heading above the list when none is left. **Open question 3**

**Other motion**

- The pressed layer comes and goes in 70 ms, and Skeleton gives way to content in 110 ms, both with `cubic-bezier(0.2, 0, 0.38, 0.9)`.

**Large text**

- The text wraps and the card grows. Nothing in the text is cut.
- Keep the button's label to a word or two. A long one runs over artwork at the side.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Card | `<a>` when it opens a page, else `<button>` | a button | `Role.Button` |
| Name | the Heading | the Heading | the Heading |
| Description | the Paragraph, with `aria-describedby` | the Paragraph, as the hint | the Paragraph |
| Button in the card | `aria-hidden="true"`, a `<span>` | hidden | hidden |
| Dismiss | a `<button>` named "Close" and the Heading | the same | the same |
| Keyboard | Tab reaches the card, then Dismiss. Enter opens a link; Enter or Space presses a button | | |

- **What is read:** the Heading, "link" or "button", then the Paragraph. The words around them are the screen reader's own.
- When the button's label says more than the Heading does, add it to the description. **Open question 4**
- Make the Heading a real heading, at the level that fits the page. **Open question 5**
- Name Dismiss with the Heading, so that two cards' buttons don't sound the same.
- A Skeleton card is hidden from a screen reader. Set `aria-busy="true"` on the area that is loading.

## Example

One way to write it, not the only one. The link covers the whole card, and Dismiss sits above it.

```html
<article class="message-card">
  <img class="message-card__artwork" src="goal.png" alt="">
  <h3><a class="message-card__link" href="/goals" aria-describedby="goal-text">ตั้งเป้าหมายการลงทุน</a></h3>
  <p id="goal-text">วางแผนเพื่อสิ่งที่สำคัญกับคุณ</p>
  <span class="button button--tertiary button--small" aria-hidden="true">เริ่มต้น</span>
  <button type="button" class="icon-button message-card__dismiss" aria-label="ปิด ตั้งเป้าหมายการลงทุน"></button>
</article>
```

```css
.message-card { position: relative; }
.message-card__link::after { content: ""; position: absolute; inset: 0; }
.message-card__link:focus-visible { outline: none; }
.message-card__dismiss { position: absolute; inset-block-start: 0; inset-inline-end: 0; z-index: 1; }
.message-card:has(.message-card__link:focus-visible) { outline: 2px solid var(--focus); outline-offset: 2px; }
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap on the image, the text or the button opens the same place.
- [ ] Tab stops twice at most: the card, then Dismiss.
- [ ] A tap on Dismiss closes the card and opens nothing, and focus moves to something that is there.
- [ ] A screen reader reads the Heading once, and doesn't read the image.
- [ ] Light and Dark cards look the same in a dark theme.
- [ ] Dismiss can be seen on your artwork, in Light and in dark themes.
- [ ] With text at 200%, a long Thai Heading wraps and nothing is cut.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--accent-navy-100` | `Accent/Navy/100` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` |
| `--accent-yellow-25` | `Accent/Yellow/25` | Yellow/25 `#fcfece` | Yellow/25 `#fcfece` | Yellow/25 `#fcfece` | Yellow/25 `#fcfece` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--button-secondary-inverse` | `Button/button-secondary-inverse` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/75 `#333335` | Grey/75 `#333335` |
| `--button-tertiary-inverse-active` | `Button/button-tertiary-inverse-active` | White/15A `#ffffff26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` | Navy/15A `#01172b26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Alt text.** The design doesn't give one for the artwork. This draft treats every artwork as decoration.
2. **Dismiss over the image.** Its circle is see-through, and the design sets no contrast rule for the artwork. On a Light or Dark card it uses the Light theme, so a light, plain corner of the image keeps it visible. On a White card it follows the theme: in a dark theme its icon is white, and it is lost on a light corner. No one corner works for a White card in both themes. This draft keeps the design's colours and leaves the answer to the design.
3. **After Dismiss.** The design doesn't say where focus goes, whether the card comes back on the next visit, or whether there is an undo. This draft moves focus as above and leaves the other two to the product.
4. **The button's words and the card's name.** The design names the card by its Heading alone, so a user of voice control can't say the words on the button. This draft keeps the Heading as the name.
5. **Heading or plain text.** The design names the card by its Heading, but doesn't say that it is a heading in the page's outline. This draft makes it one.
