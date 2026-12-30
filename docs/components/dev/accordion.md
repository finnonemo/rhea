# Accordion: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use an Accordion, and what to write in it, is in its [usage page](../accordion.md).
> The tables are generated from the design's own values.

## Anatomy

One Accordion is one header and one panel. A group of them is a plain stack, one under another.

```
Accordion
  Header                 the whole row is one button
    Leading              optional: a glyph, or a picture
    Title                wraps, never cut
    Subtitle             optional, Large only; wraps
    Value                optional: a few words that sum up the panel, one line
      Value icon         optional, before the Value
    Chevron              at the end: angle-down closed, angle-up open
  Panel                  shown only when open, always under the header
Line                     optional, under the whole Accordion
```

![An open Accordion: the header, the panel under it, and the line at the bottom](pictures/accordion-structure.png)

- The panel has no padding of its own. By default it holds Small [List items](list-item.md), each with a term and its value. The last one has no line.
- The line is 1 high in `--border-subtle`. When the Accordion is open, it is under the panel.
- In a stack, turn the line off on the last Accordion.
- Accordions in a stack touch, with no gap. They are as wide as the page's content.

## Color

![A closed header when enabled, pressed, focused, disabled and loading, in Light and Dark, with the tokens of each](pictures/accordion-color.png)

| State | Row fill | Ring, inside the row | Title, Value | Subtitle | Chevron, Value icon | Leading glyph |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | none | none | `--text-primary` | `--text-secondary` | `--icon-secondary` | `--icon-primary` |
| **Active** | `--layer-active-01` | none | `--text-primary` | `--text-secondary` | `--icon-secondary` | `--icon-primary` |
| **Focus** | none | `--focus` | `--text-primary` | `--text-secondary` | `--icon-secondary` | `--icon-primary` |
| **Disabled** | none | none | `--text-disabled` | `--text-disabled` | `--icon-disabled` | `--icon-disabled` |

- The header and the panel have no fill of their own: the page shows through.
- While loading, the bar is in `--skeleton-background`.
- The line has the same colour in every state.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every size | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Subtitle** | Large | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Value** | every size | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large header with a glyph and a Subtitle, and the text of Large, Medium and Small headers, with the height, the padding, the gaps and the text styles](pictures/accordion-size.png)

| Size | Header min height | Text padding top, bottom | Subtitle |
| --- | --- | --- | --- |
| **Small** | 48 `--sizing-hit-target` | 12 `--spacing-04` | none |
| **Medium** | 56 | 14 | none |
| **Large** | 72 | 14 | optional |

| Part | Size |
| --- | --- |
| **Space outside the row**, left and right | 8 `--spacing-03` |
| **Row padding**, left and right | 8 `--spacing-03` |
| **Gap** between the leading part, the texts, the Value and the chevron | 8 `--spacing-03` |
| **Gap** between the Value icon and the Value | 4 `--spacing-02` |
| **Title to Subtitle** | 0 |
| **Row radius** | 12 `--radius-md` |
| **Focus ring** | 2 `--sizing-focus-ring` |
| **Chevron and Value icon** | 17, each in a box 24 × 24 |
| **Line** under the Accordion | 1 high, 16 in from each side |
| **Skeleton bar** | 80 × 8, square corners |

- In px, with the token's name in code where it has one. Icons are Font Awesome Sharp Solid.
- **The height is a minimum:** the header grows when the Title or the Subtitle wraps, or the user enlarges text. All its parts stay centred on the height.
- The Title takes the width that is left. The Value and the chevron are as wide as their content.
- The chevron's box is always 24 × 24, so nothing moves when the glyph changes.
- The Value stays on one line. Keep it short, and never cut a date or an amount. **Open question 1**
- **At the largest text sizes**, put the Value under the Title, where it may wrap. Nothing is cut. **Open question 4**

### The start of the header

| Leading | What it holds | Size | The title starts at |
| --- | --- | --- | --- |
| **None** | nothing | none | 16 |
| **Small** | a glyph | 13, in a box 20 × 20 | 44 |
| **Medium** | a glyph | 17, in a box 24 × 24 | 48 |
| **Large** | a glyph | 28, in a box 36 × 36 | 60 |
| **Custom** | a picture, an avatar or a brand mark | 36 × 36 | 60 |

- The title starts at this distance from the edge of the Accordion, in px.
- Use one Leading for a whole stack, so that the titles line up.
- The glyph is for decoration: the Title says what the panel holds.

## States

![Closed and open Accordions when enabled, pressed, focused, disabled and loading, in Light and Dark](pictures/accordion-states.png)

| State | On the web | What happens |
|---|---|---|
| Closed, open | `aria-expanded="false"` or `"true"` on the button | the chevron points down or up, and the panel is hidden or shown |
| Active | `:active` | the header's row gets a fill. The panel doesn't |
| Focus | `:focus-visible` on the button | a 2 ring just inside the row, following its radius |
| Disabled | `aria-disabled="true"` on the button | the texts and icons of the header dim, and a press does nothing. It stays closed or open as it was. **Open question 5** |
| Skeleton | no button | one bar stands for the texts. The Value and the chevron are hidden, and a leading part is hidden and keeps its space |

- There is no Hover look.
- While an open Accordion loads, the rows in its panel show their own Skeleton, as [List item](list-item.md) says.
- `aria-disabled` keeps the button in the tab order, so your code must ignore the press.

## Behaviour

- A press anywhere on the header opens or closes its panel. The chevron is not a button of its own.
- **Several can be open at once.** Opening one leaves the others as they are. A product that must keep only one open says so for that screen.
- Every Accordion starts closed. Where one matters most, only the first of a stack may start open. Never open all of them.
- The panel opens under its header, never above it. The page scrolls; the panel has no scroll of its own.
- Don't hide in a panel what the user must see, such as an error that stops them. Put that on the page, for example in a [Banner](banner.md).
- Don't put an Accordion in a panel.
- **Closed content is really hidden.** It can't be reached with Tab or by a screen reader. Keep the panel in the page with `hidden` (or `display: none`). A height of 0 alone leaves its links in the tab order.

**Motion**

| Change | Web and Android | iOS | Reduced motion |
|---|---|---|---|
| The panel opens: height 0 to its content, with opacity. The chevron turns from down to up | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | `.smooth` spring | the panel appears at once, and the chevron swaps |
| The panel closes: the same in reverse | 150 ms, the same curve. **Open question 2** | `.smooth` spring | the panel goes at once, and the chevron swaps |
| The header is pressed or let go | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | `.snappy` spring | the same: it is colour only |

When closing, add `hidden` after the motion ends. When opening, take it away before the motion starts. There is no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Header | a `<button>` inside a heading | button trait | `Role.Button` |
| Name | the Title, then the Value | the Title; the Value as its value | the Title, then the Value |
| Subtitle | `aria-describedby` **Open question 3** | hint | read after the Title |
| Open or closed | `aria-expanded` | "expanded" or "collapsed" | state description "expanded" or "collapsed" |
| Panel | `role="region"`, named by the Title; the button points to it with `aria-controls` | the content after the header | the content after the header |
| Disabled | `aria-disabled="true"` | dimmed | disabled |

- **With a Subtitle**, set the button's name with `aria-labelledby`, pointing to the Title and the Value, and its description with `aria-describedby`, pointing to the Subtitle. Without this, the Subtitle is in the name too, and is read twice.
- **The heading holds only the button.** The panel comes after the heading, not inside it. You choose the level (`<h2>` to `<h6>`) from the page's outline.
- **Keyboard:** Tab reaches each header. Enter or Space opens or closes it. When it is open, the next Tab goes into the panel, then on to the next header. Arrow keys do nothing special.
- Focus stays on the header after a press. The screen reader says the new state.
- The chevron is hidden from the screen reader: `aria-expanded` says the same thing.
- A Value icon that only repeats the Value's words is hidden too. If it says more, give it a name.
- A row in the panel that does nothing is text, not a button.

## Example

One way to write it, not the only one.

```html
<div class="accordion">
  <h3>
    <button type="button" id="status-header" aria-expanded="false" aria-controls="status-panel">
      <span class="title" id="status-title">สถานะคำสั่ง</span>
      <span class="value">รอส่งคำสั่ง</span>
      <span class="chevron" aria-hidden="true"></span>
    </button>
  </h3>
  <div id="status-panel" role="region" aria-labelledby="status-title" hidden>
    <p>ประเภทคำสั่ง: ซื้อ</p>
  </div>
</div>
```

```js
const button = document.getElementById('status-header');
button.addEventListener('click', () => {
  if (button.getAttribute('aria-disabled') === 'true') return;
  const open = button.getAttribute('aria-expanded') !== 'true';
  button.setAttribute('aria-expanded', String(open));
  document.getElementById('status-panel').hidden = !open;
});
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A press on the Title, the Value or the chevron opens the panel.
- [ ] Enter and Space open and close it, and the ring shows for the keyboard only.
- [ ] With the panel closed, Tab skips everything in it, and a screen reader doesn't read it.
- [ ] A screen reader says "collapsed" or "expanded", and finds the header in its list of headings.
- [ ] Two panels of a stack can be open at once.
- [ ] With reduced motion, nothing slides or turns.
- [ ] A long Thai title wraps. With text at 200%, the Value moves under the Title if it needs to, and nothing is cut.
- [ ] A screen reader says the Subtitle once.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

The proposals are this draft's. Each needs the design owner's word.

1. **A long Value.** The design means to cut it with "…", but gives it no largest width, so a long one squeezes the Title. Proposed: the Value takes at most half of the row, then ends in "…". A date or an amount is never cut: the Title wraps instead.
2. **Closing time and curve.** Proposed, as above: the same as opening. The design system's general rule would make a close shorter, 110 ms with `cubic-bezier(0.2, 0, 1, 0.9)`.
3. **The Subtitle's words for a screen reader.** Proposed: a description, not part of the name.
4. **Very large text.** The design doesn't draw it. Proposed, as above: the Value goes under the Title.
5. **A disabled Accordion that is open.** The design draws it, but doesn't say how it gets there or whether it can close. Proposed: it stays as it was.
