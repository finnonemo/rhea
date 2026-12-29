# Link: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Link, and what to write in it, is in its [usage page](../link.md).
> The tables are generated from the design's own values.

## Link or Button

A Link goes somewhere and does nothing else. A tap that saves, sends, buys, cancels or opens a sheet is a [Button](button.md); a quiet one is Tertiary.

## Two kinds

| | Standalone | Inline |
|---|---|---|
| Where | on its own line, after the content it concerns | the words that end a sentence |
| Underline | no | always, so it doesn't rely on colour |
| Arrow | when it opens another page | never |
| Size | Medium, or the screen's body size | the sentence's size |
| Touch target | 48 × 48 | the text itself |

**Style:** Primary for a standalone link among neutral text. Highlight for a link that must read as a link in body copy.

## Color

![Primary and Highlight when enabled, hovered, active and visited, in Light and Dark, with the tokens of the label and the fill](pictures/link-color.png)

| Style | State | Label | Icon | Fill | Focus ring |
| --- | --- | --- | --- | --- | --- |
| **Highlight** | Enabled | `--link-primary` | `--link-primary` | none | none |
| **Highlight** | Hover | `--link-primary-hover` | `--link-primary-hover` | none | none |
| **Highlight** | Focus | `--link-primary` | `--link-primary` | none | `--focus` |
| **Highlight** | Active | `--link-primary-hover` | `--link-primary-hover` | `--layer-active-01` | none |
| **Highlight** | Visited | `--link-visited` | `--link-visited` | none | none |
| **Highlight** | Disabled | `--text-disabled` | `--icon-disabled` | none | none |
| **Primary** | Enabled | `--text-primary` | `--icon-primary` | none | none |
| **Primary** | Hover | `--text-primary` | `--icon-primary` | `--layer-hover-01` | none |
| **Primary** | Focus | `--text-primary` | `--icon-primary` | none | `--focus` |
| **Primary** | Active | `--text-primary` | `--icon-primary` | `--layer-active-01` | none |
| **Primary** | Visited | `--link-visited` | `--link-visited` | none | none |
| **Primary** | Disabled | `--text-disabled` | `--icon-disabled` | none | none |

- The focus ring is a 2 stroke on the box's own edge, radius 8, on keyboard focus only.
- Show Visited only where knowing what was opened helps, such as documents to read before investing. Elsewhere, give `:visited` the Enabled colour.
- On a tinted fill where Highlight falls under 4.5:1, use Primary and underline it.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Label** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Small | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- An inline link takes the style of the sentence it is in.

## Structure and size

![Large, Medium and Small, with the height, the padding, the gap and the text style of each](pictures/link-size.png)

![The three sizes, each in a touch target 48 high](pictures/link-touch.png)

| Size | Min height | Padding left, right | Padding top, bottom | Gap | Radius | Icon |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | 36 | 2 `--spacing-01` | 6 | 8 `--spacing-03` | 8 `--radius-sm` | 17 |
| **Medium** | 32 | 2 `--spacing-01` | 4 `--spacing-02` | 8 `--spacing-03` | 8 `--radius-sm` | 15 |
| **Small** | 28 | 2 `--spacing-01` | 4 `--spacing-02` | 8 `--spacing-03` | 8 `--radius-sm` | 13 |

- In px, with the token's name in code where it has one. The arrow is `arrow-right` in Font Awesome Sharp Solid, after the label.
- The label is one line and never cut, so keep it to a few words.
- These boxes are for a standalone Link. An inline link is text: no padding, no box.

## States

![Primary and Highlight in each state, in Light and Dark](pictures/link-states.png)

| State | On the web |
|---|---|
| Hover | `:hover` |
| Keyboard focus | `:focus-visible` |
| Active | `:active` |
| Visited | `:visited`, off by default |
| Disabled | no `href`, with `role="link"` and `aria-disabled="true"`. **Open question 1** |

The colour and fill change in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it.

## Accessibility

- Use `<a href>` on the web, and the link role on iOS and Android. One stop in the focus order: Tab reaches it, Enter opens it.
- Its name is its label, and must make sense read alone: "ดูหนังสือชี้ชวน", not "คลิกที่นี่".
- Two links with the same words go to the same place.
- Hide the arrow from a screen reader.

## Example

One way to write it, not the only one.

```html
<a class="link link--primary" href="/funds">ดูกองทุนทั้งหมด <i aria-hidden="true" class="icon-arrow-right"></i></a>

<p>ถือว่าคุณได้อ่านและยอมรับ <a class="link-inline" href="/terms">ข้อกำหนดและเงื่อนไขการใช้บริการ</a></p>
```

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] It is an `<a href>`, and opening it in a new tab works.
- [ ] An inline link is underlined.
- [ ] A standalone link takes a tap anywhere in 48 × 48.
- [ ] The Tab key shows the ring; a mouse click doesn't.
- [ ] With text at 200%, the label isn't cut and the box grows with it.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--link-primary` | `Link/link-primary` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--link-primary-hover` | `Link/link-primary-hover` | Indigo/115 `#1414c4` | Indigo/20 `#d1d1fa` | Indigo/20 `#d1d1fa` | Indigo/20 `#d1d1fa` |
| `--link-visited` | `Link/link-visited` | Violet/100 `#6b46c3` | Purple/40 `#ddb5e7` | Purple/65 `#c887d8` | Purple/70 `#c47ed5` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Disabled on the web.** HTML has no disabled link, and the design doesn't say how to build one. The attributes above are this draft's proposal.
2. **Height.** The design fixes the box's height, and at the largest text sizes the label runs outside it. This draft makes the height a minimum, so the box grows.
