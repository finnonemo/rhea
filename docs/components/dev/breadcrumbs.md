# Breadcrumbs: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. For the web only, in px. When to use Breadcrumbs, and what to write in them, is in the [usage page](../breadcrumbs.md).
> The tables are generated from the design's own values.

Breadcrumbs are the path from the top of the product down to this page. They show where the page sits, not where the user has been. In an app, use the back button of the top bar instead.

## Anatomy

```
nav                      named, one per page
  List                   one line, never wraps
    Link item            a link and its "/"
    ⋯ item               optional: a button for the hidden links, and its "/"
    Current page         last, plain text, no "/"
```

![A collapsed trail: Home, a ⋯ button, Equity funds, Global, then the current page Sample Global Fund, with a slash between items](pictures/breadcrumbs-collapsed.png)

## Color

![A link, the ⋯ button, the current page, a link when hovered, pressed and focused, and the skeleton, in Light and Dark, with their tokens](pictures/breadcrumbs-color.png)

| State | Fill behind a link or ⋯ | Link text, underlined | ⋯ icon | Focus ring |
| --- | --- | --- | --- | --- |
| **Enabled** | none | `--text-primary` | `--icon-primary` | none |
| **Hover** | `--layer-hover-01` | `--text-primary` | `--icon-primary` | none |
| **Focus** | none | `--text-primary` | `--icon-primary` | `--focus` |
| **Active** | `--layer-active-01` | `--text-primary` | `--icon-primary` | none |

| Part | Colour |
| --- | --- |
| Current page, no underline | `--text-primary` |
| Separator | `--text-primary` |
| Skeleton bar | `--skeleton-background` |

- **none** is no fill or no ring. The page shows through.
- A link has the same text colour as the current page. **The underline is what says it is a link**, so never remove it.
- There is no Visited colour. Give `:visited` the same colour as a link.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Link** | one size | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Current page** | one size | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Separator** | one size | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The separator is the character "/". The ⋯ icon is `ellipsis` from Font Awesome Sharp Solid, 15.

## Structure and size

![A link, its gap to the separator, the ⋯ button and the current page, with heights, padding and text styles](pictures/breadcrumbs-size.png)

![A link, the ⋯ button and a short link, each in its touch target at least 48 by 48](pictures/breadcrumbs-touch.png)

| Part | Min height | Padding top, bottom | Padding left, right | Radius |
| --- | --- | --- | --- | --- |
| **Link text** | 32 | 4 `--spacing-02` | 2 `--spacing-01` | 8 `--radius-sm` |
| **⋯ box** | 32 | 4 `--spacing-02` | 8 `--spacing-03` | 8 `--radius-sm` |

- In px, with the token's name in code where it has one. Heights are minimums: the box grows with the text.
- Every item is at least 48 wide and 48 high, so the whole bar is 48 high. Its content is centred.
- The whole item box, the "/" included, is the tap area of its link or button: stretch the control's hit area over it, for example with a positioned `::after`. **Open question 3**
- Inside an item, the box and the "/" are 8 `--spacing-03` apart. Between items the gap is 8 `--spacing-03`.
- The focus ring is 2 thick, inside the edge of the box, so it doesn't move anything.
- Skeleton is one bar of 80 × 8 in place of each link and the current page, with its "/". Turn the last "/" off.
- Place the trail at the top left of the page, under the top bar and above the page title.

## States

![A link and the ⋯ button when enabled, hovered, focused and pressed, with the current page and the skeleton, in Light and Dark](pictures/breadcrumbs-states.png)

| State | On the web | What happens |
|---|---|---|
| Hover | `:hover` | the box gets a fill |
| Keyboard focus | `:focus-visible` | the ring, round the box |
| Active | `:active` | the fill changes |
| Current | `aria-current="page"` | plain text: no hover, no focus, no tap |
| Skeleton | no links | bars hold the place while the page loads |

The fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it. There is no haptic and no Disabled state.

## Behaviour

### A long path

The trail is always one line. When the whole path doesn't fit, hide levels behind ⋯:

| Width | What shows | Example |
|---|---|---|
| 600 and wider | first link, ⋯, the last two links, the current page | `Home / ⋯ / Equity funds / Global / Sample Global Fund` |
| Under 600 | ⋯, the level above, the current page | `⋯ / Global / Sample Global Fund` |

- Show the whole path when it fits, at 600 and wider. **Open question 1** is about narrow screens.
- Only after collapsing, if the line is still too long, cut the current page's name with "…". Never cut a link's label. Keep the full name in the text, so a screen reader reads it all.
- Collapse again when the width or the text size changes. A link is either in the trail or in the menu, never both.

### What ⋯ opens

⋯ opens a [Menu](menu.md) with the hidden links, **in path order**, top level first. Each row goes to its page, so build the rows as links. **Open question 2**

- A tap on a row goes to that page and closes the menu.
- Escape or a tap outside closes it, and focus goes back to ⋯.
- Keys, motion and focus inside the menu are the Menu's.

### Links

A tap on a link opens that level. It becomes the current page, and the levels under it drop off. The current page is never a link.

## Accessibility

| Part | On the web |
|---|---|
| Landmark | `<nav aria-label="เส้นทาง">` |
| List | `<ol>`, one `<li>` for each item, so a screen reader says how many there are |
| Link | `<a href>` |
| Current page | text with `aria-current="page"`, not a link |
| ⋯ | `<button type="button" aria-haspopup="menu" aria-expanded="false">`, named "แสดงเส้นทางเพิ่ม" (show more path) |
| Separator | `aria-hidden="true"`, or drawn with CSS |
| ⋯ icon | `aria-hidden="true"` |
| Skeleton | the bars are hidden from a screen reader. Put `aria-busy="true"` on the `nav` |

**Keyboard**

| Key | What happens |
|---|---|
| Tab, Shift + Tab | the next or the previous link or ⋯, in path order |
| Enter | opens the link |
| Enter, Space on ⋯ | opens the menu |

The current page and the separators take no focus.

## Example

One way to write it, not the only one. Make each `li` at least 48 × 48, and stretch its link or button's hit area over it.

```html
<nav class="breadcrumbs" aria-label="เส้นทาง">
  <ol>
    <li><a href="/">หน้าแรก</a><span aria-hidden="true">/</span></li>
    <li>
      <button type="button" aria-haspopup="menu" aria-expanded="false" aria-label="แสดงเส้นทางเพิ่ม"><span aria-hidden="true">⋯</span></button>
      <span aria-hidden="true">/</span>
    </li>
    <li><a href="/funds/equity">กองทุนหุ้น</a><span aria-hidden="true">/</span></li>
    <li><a href="/funds/equity/global">หุ้นโลก</a><span aria-hidden="true">/</span></li>
    <li><span aria-current="page">กองทุนตัวอย่าง</span></li>
  </ol>
</nav>
```

## Check your build

- [ ] A screen reader finds one navigation landmark with its name, and a list with the right number of items.
- [ ] The current page is read as "current page" and is not a link.
- [ ] No "/" is read out.
- [ ] Every link is underlined, and takes a tap anywhere in its 48 high box.
- [ ] At 320 wide the trail is one line: ⋯, the level above, this page.
- [ ] ⋯ opens with Enter and Space, and Escape brings focus back to it.
- [ ] A long Thai page name is cut only after the trail has collapsed.
- [ ] With text at 200%, links are not cut and the boxes grow.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **A short path on a narrow screen.** The design gives ⋯, the level above and the current page under 600. It doesn't say what to do when the whole path fits there. This draft still uses the narrow form for three or more links, and shows the whole path for one or two.
2. **Rows in the ⋯ menu.** A menu's rows are actions, and these rows are links. This draft uses `<a role="menuitem" href>`, so that a row can also be opened in a new tab.
3. **The "/" and the touch target.** The design calls the separator not interactive, but the item's 48 box holds it, and without it the ⋯ button and a short link are narrower than 48. This draft gives the whole box to the link or button, and the "/" is only decoration.
4. **Names in Thai.** "เส้นทาง" for the landmark and "แสดงเส้นทางเพิ่ม" for ⋯ are placeholders for the product's own words.
