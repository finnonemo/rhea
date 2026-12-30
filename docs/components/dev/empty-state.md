# Empty state: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp); on iOS the button takes the system's glass. When to use an Empty state, and what to write in it, is in its [usage page](../empty-state.md).
> The tables are generated from the design's own values; the artwork's glyph sizes are read from the design file.

## Choose a Size

An Empty state takes the place of content when there is none to show. Show it only after loading has ended: while it loads, show Skeleton.

| The empty region | Size | Holds |
|---|---|---|
| A whole page | Large | Artwork, Title, Description, Button |
| A section of a page, or a sheet | Medium | the same |
| A single row | Small | Artwork and Title |

The Size follows the region, not the screen's width.

## Anatomy

```
Empty state              fills its region's width; as high as its content
  Artwork                optional: one icon, decoration
  Title                  always: why it is empty
  Description            Large and Medium
  Button                 optional, Large and Medium: the one next step
```

## Color

![A Medium Empty state for a search that found nothing, in Light and Dark, with the tokens of the text, the artwork and the button](pictures/empty-state-color.png)

| Part | Token |
| --- | --- |
| **Title** and **Description** | `--text-primary` |
| **Artwork** | `--icon-primary` |
| **Button**: fill, label | `--button-secondary`, `--text-primary` |
| **Background** | none: the surface behind shows through |

- The artwork has the same colour in every case, errors too. The words say what happened.
- The button is a Secondary Small [Button](button.md), with its states.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Large | Title 3 | 20 / 1.25 | 28 / 1.75 | 700 |
| **Title** | Medium, Small | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Description** | Large | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Description** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Button label** | Large, Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Large, Medium and Small, 343 wide: the padding, the gaps, the artwork's height and the text styles](pictures/empty-state-size.png)

| Size | Use for | Laid out | Padding | Gap between parts | Title to Description | Artwork glyph, size / line |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | a whole page | in a column, centred | 36 | 12 `--spacing-04` | 12 `--spacing-04` | 60 / 80 |
| **Medium** | a section of a page, or a sheet | in a column, centred | 24 `--spacing-06` | 12 `--spacing-04` | 8 `--spacing-03` | 48 / 64 |
| **Small** | a single row | in a row, text at the leading side | 16 `--spacing-05` | 12 `--spacing-04` | no Description | 34 / 40 |

- In px, with the token's name in code where it has one.
- Padding is the same on all four sides.
- The button's pill is 36 high in a 48 high touch box. The gap above it is to the box.
- The artwork is one icon from Font Awesome Sharp Solid.
- Every part but Small's is centred. The Empty state doesn't centre itself from top to bottom: the screen does that.
- Title and Description wrap with no limit. Don't set a fixed height.
- On a wide web page, give it a maximum width and centre it: the screen sets the number. **Open question 4**

## Artwork

| Case | Icon |
|---|---|
| First use | `circle-question` |
| Nothing yet | `folder-open` |
| Nothing found | `magnifying-glass` |
| No access | `lock` |
| Something failed | `circle-exclamation` |
| Maintenance | `screwdriver-wrench` |

- It is decoration: the Title carries the meaning. Hide it from a screen reader, so that an icon font's name is never read.
- If it says something the words don't, give it a label. Better: put that in the words.
- When several empty regions show on one screen, leave the artwork out of each.

## Behaviour

**When it shows**

- Loading, then either content or the Empty state. Never the Empty state before the answer is back.
- It replaces the whole of what would have shown, with its section heading, column labels and footer.
- It has no motion of its own.

**The action**

- One Button at most. It does the one thing that helps: start, clear the search, try again.
- When nothing the user can do helps, leave the Button out and say in the Description what to expect.
- When the Button brings the content back, the Button goes away. Move focus to the search field or to the first result, not to the top of the page. **Open question 1**

**Nothing found by a search or a filter**

The user's focus stays where it is, so a screen reader needs to be told. **Open question 2**

- Keep a status region on the page before the search runs, empty and out of sight: `<p role="status">`.
- When the results settle and there are none, write the Title into it. Once, not at each key press.
- Empty it when results come back, so that the next empty result is read again.
- Don't move focus to the Empty state.
- Don't announce an Empty state that is there when the page opens.
- On Android use a polite live region; on iOS post an announcement.

**Large text**

- The text wraps and the Empty state grows. The screen scrolls when it doesn't fit.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Title | a heading, at the page's next level | a header | `heading()` |
| Description | text | text | text |
| Artwork | `aria-hidden="true"` | hidden | no content description |
| Button | `<button>`, or `<a>` when it opens a page | `Button` | `Role.Button` |
| Keyboard | Tab reaches the Button only | | |

- **What is read,** in order: the Title, the Description, the Button.
- **The heading level** follows the page. Where the Empty state is all the page has and there is no other heading, it can be the `<h1>`. A Small one in a row needs no heading. **Open question 3**

## Example

One way to write it, not the only one.

```html
<p role="status" class="visually-hidden"></p>

<div class="empty-state empty-state--medium">
  <span class="empty-state__artwork" aria-hidden="true">magnifying-glass</span>
  <h2>ไม่พบกองทุน</h2>
  <p>ลองคำค้นอื่น หรือล้างตัวกรอง</p>
  <button type="button" class="button button--secondary button--small">ล้างตัวกรอง</button>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] On a slow network, Skeleton shows first and the Empty state never flashes before the content.
- [ ] A search with no results is read once, and focus stays in the search field.
- [ ] A screen reader doesn't read the artwork, and finds the Title in its list of headings.
- [ ] After the Button brings content back, focus is on something that is there.
- [ ] With text at 200%, a long Thai Title wraps and the screen scrolls.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Focus after the Button.** The design doesn't say where it goes when the content comes back. This draft moves it to the search field or the first result.
2. **Announcing no results.** The design doesn't say. This draft reads the Title from a status region.
3. **The heading level and a Small one.** The design asks for a heading at the page's next level. It doesn't say what a Small row in a list should be, or what to use when the Empty state is all the page has. This draft makes a Small one plain text, and allows `<h1>` on a page with no other heading.
4. **Width on a wide page.** The design leaves the maximum width to each screen, with no one value. This draft does the same.
