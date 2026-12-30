# Pagination: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. For the web only, in px. When to use Pagination, and what to write in it, is in its [usage page](../pagination.md).
> The tables are generated from the design's own values.

## Choose a Type

| Need | Use |
|---|---|
| A list or a gallery of up to nine pages, such as search results | Numbered |
| Under a table with a total, or a choice of rows per page | Overflow |
| Ten pages or more | Overflow. With no choice of rows, leave that group out |

It sits at the foot of its list or table, never above it, and touches a table with no gap. A feed that grows as the user scrolls has no Pagination.

## Anatomy

```
Numbered                      nav
  Previous                    icon button, chevron-left
  Pages                       a list of page buttons; "…" stands for hidden pages
  Next                        icon button, chevron-right

Overflow                      nav, groups parted by lines
  Rows per page               label and select, optional
  Range                       "1–10 of 100 items"
  Page                        select of page numbers and "of 10 pages"
  Previous, Next              icon buttons
```

## Color

![A Numbered bar, an Overflow bar and a Skeleton bar in Light and Dark, with their tokens](pictures/pagination-color.png)

**The bar**

| Part | Colour |
| --- | --- |
| Bar fill | `--layer-01` |
| Line on the bar's top edge, 1 | `--border-subtle` |
| "Rows per page" and total pages | `--text-primary` |
| Range | `--text-secondary` |
| Lines between groups, 1 × 24 | `--border-subtle` |
| Skeleton bars | `--skeleton-background` |

**A page button**

| State | Fill, other pages | Fill, current page | Number | … icon | Focus ring |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | none | `--button-secondary` | `--text-primary` | `--icon-primary` | none |
| **Hover** | `--layer-hover-01` | `--button-secondary-hover` | `--text-primary` | `--icon-primary` | none |
| **Pressed** | `--layer-active-01` | `--button-secondary-active` | `--text-primary` | `--icon-primary` | none |
| **Focus** | none | `--button-secondary` | `--text-primary` | `--icon-primary` | `--focus` |
| **Disabled** | none | `--layer-active-01` | `--text-disabled` | `--icon-disabled` | none |

- **none** is no fill or no ring.
- Previous and Next are Tertiary [Icon buttons](icon-button.md), and the selects are [Selects](select.md) with no title. Their colours and states are on those pages.
- The current page is told apart by its fill **and** its bold number. Keep both.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Page number** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Current page number** | Medium | Callout | 16 / 1 | 24 / 1.5 | 700 |
| **"Rows per page", total pages** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Range** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Page number** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Current page number** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **"Rows per page", total pages** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Range** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- A page number is never cut and stays on one line.
- The "…" is `ellipsis` from Font Awesome Sharp Solid, 15 at Medium and 13 at Small.

## Structure and size

![The Numbered bar at Medium and Small, with its height, padding and gaps](pictures/pagination-numbered.png)

![The Overflow bar at Medium, with its height, padding, gaps and the text style of the range](pictures/pagination-overflow.png)

![A page, the current page and the "…" at Medium and Small: a 36 box in a 48 touch target](pictures/pagination-item.png)

**The bar**

| Size | Bar min height | Padding left, right | Gap between parts |
| --- | --- | --- | --- |
| **Medium** | 56 `--sizing-control-large` | 16 `--spacing-05` | 16 `--spacing-05` |
| **Small** | 48 `--sizing-control-medium` | 16 `--spacing-05` | 8 `--spacing-03` |

**A page button**

| Size | Touch target, at least | Box, at least | Radius |
| --- | --- | --- | --- |
| **Medium** | 48 × 48 | 36 `--sizing-control-small` each way | 8 `--radius-sm` |
| **Small** | 48 × 48 | 36 `--sizing-control-small` each way | 8 `--radius-sm` |

- In px, with the token's name in code where it has one.
- Choose the Size by the rows above: Medium under Medium or Large rows, Small under Small rows.
- The bar fills the width of its container. Numbered is centred. Overflow spreads its groups from edge to edge.
- Page buttons sit side by side with no gap, so their 48 targets touch and don't overlap.
- The focus ring is 2 thick, just outside the box, inside the 48 target.

## States

![A page, the current page and the "…" when enabled, hovered, pressed, focused and disabled, in Light and Dark](pictures/pagination-states.png)

| State | On the web | What happens |
|---|---|---|
| Hover | `:hover` | the box gets a fill |
| Keyboard focus | `:focus-visible` | the ring |
| Pressed | `:active` | the fill changes |
| Current page | `aria-current="page"` | fill and bold number |
| First or last page | `disabled` on Previous or Next | it stays in place, dimmed, and leaves the Tab order |
| Skeleton | no controls | bars stand in while the table first loads |

Changes are instant: there is no motion and no haptic.

## Behaviour

### Which pages show

- The first and the last page always show. "…" sits between pages, never first or last.
- The design's example on a wide screen is seven places: `1 2 3 4 5 … 30`.
- As the user moves on, keep seven places, so that the bar doesn't jump. **Open question 1**

| Current page, of 30 | Draft: what shows |
|---|---|
| 1 to 4 | `1 2 3 4 5 … 30` |
| 5 to 26 | `1 … 9 10 11 … 30` (here on page 10) |
| 27 to 30 | `1 … 26 27 28 29 30` |

- Up to seven pages, show them all, with no "…".
- "…" opens a [Menu](menu.md) of the pages it hides, in order. A tap on one goes to that page.

### Previous and Next

One page back or on. On the first page Previous is disabled, and on the last page Next is. Never hide them. There are no separate "first" and "last" buttons: page 1 and the last page are in the Numbered bar, and in the Overflow bar's page select.

### Narrow screens

| Type | What changes |
|---|---|
| Numbered, 375 wide | four items: `1 2 … 30` between the two arrows. Five items need 400 |
| Overflow | the groups wrap to a second line. Do the same with large text. Nothing is cut |

For a middle page on a narrow screen, see **Open question 2**.

### Overflow

- Choosing rows per page or a page applies at once. After a new rows-per-page, go back to page 1. **Open question 3**
- Write the range and the total in words, as "1–10 จาก 100 รายการ" and "จาก 10 หน้า", not with a slash.

### After a page change

The design says the list draws again with no motion. The rest is this draft's answer. **Open question 4**

1. Keep focus on the control the user used.
2. If that control is now gone or disabled, move focus to the current page (Numbered) or to the other arrow (Overflow).
3. Say the change once, in a polite live region: "หน้า 3 จาก 10".
4. If the top of the list is out of view, scroll to it. Don't move focus there.
5. While the rows load, set `aria-busy="true"` on the list or table and ignore a second tap. If loading fails, stay on the old page and say so.

## Accessibility

| Part | On the web |
|---|---|
| Bar | `<nav aria-label="หน้า">`. With two on a screen, give each its own name |
| Pages | `<ul>`, one `<li>` for each |
| Page | `<button type="button">`, named "หน้า 3". Where each page has its own address, use `<a href>` |
| Current page | `aria-current="page"` |
| "…" | a button with `aria-haspopup="menu"` and `aria-expanded`, named "หน้าเพิ่มเติม". **Open question 5** |
| Previous, Next | named "หน้าก่อนหน้า" and "หน้าถัดไป". `disabled` at the ends |
| Selects | named by the text beside them: "แถวต่อหน้า", "หน้า" |
| Total | plain text, read in place |
| Icons, lines, skeleton bars | hidden from a screen reader |

**Keyboard**

| Key | What happens |
|---|---|
| Tab, Shift + Tab | Numbered: Previous, the pages in order, Next. Overflow: rows per page, page, Previous, Next |
| Enter, Space | presses a button or opens a select or the menu |
| Arrows, Escape | inside an open select or menu, as on its own page |

## Example

One way to write it, not the only one.

```html
<nav class="pagination" aria-label="หน้า">
  <button type="button" aria-label="หน้าก่อนหน้า" disabled><span aria-hidden="true">‹</span></button>
  <ul>
    <li><button type="button" aria-label="หน้า 1" aria-current="page">1</button></li>
    <li><button type="button" aria-label="หน้า 2">2</button></li>
    <li><button type="button" aria-label="หน้า 3">3</button></li>
  </ul>
  <button type="button" aria-label="หน้าถัดไป"><span aria-hidden="true">›</span></button>
</nav>
<p class="visually-hidden" role="status"></p>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A screen reader says which page is current.
- [ ] On page 1 Previous is in place, dimmed and skipped by Tab.
- [ ] After a page change the focus isn't lost, and the new page is said once.
- [ ] Every page button takes a tap anywhere in 48 × 48.
- [ ] "…" opens with Enter and lists only the hidden pages.
- [ ] At 375 the Numbered bar fits, and the Overflow groups wrap with nothing cut.
- [ ] With text at 200%, no number is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--button-secondary-active` | `Button/button-secondary-active` | Navy/15A `#01172b26` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--button-secondary-hover` | `Button/button-secondary-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Which pages show in the middle.** The design shows the first state only. This draft keeps seven places with one page each side of the current one.
2. **A narrow screen, past the first pages.** Four items can't hold the first, the current and the last page with two "…". This draft keeps four at the first and last pages (`1 2 … 30`, `1 … 29 30`) and uses the Overflow bar, without rows per page, on narrow screens when the current page is in between.
3. **Rows per page.** The design doesn't say which page follows a new choice.
4. **Focus and announcement.** The design doesn't say where focus goes or what is read after a page change.
5. **Names.** The design gives names for the bar, the pages and the arrows, not for "…". "หน้าเพิ่มเติม" is a placeholder.
6. **Numbered and long lists.** Numbered is for nine pages at most, yet its example runs to 30. This draft treats 30 as sample data and keeps the nine-page advice.
7. **Large text in the Overflow bar.** At the very largest sizes the rows-per-page group is wider than the bar. This draft lets the label wrap above its select.
