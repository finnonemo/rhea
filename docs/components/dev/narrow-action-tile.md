# Narrow action tile: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The tile looks the same on web, iOS and Android, in px (pt, dp). When to use it, and what to write in it, is in its [usage page](../narrow-action-tile.md).
> The tables are generated from the design's own values.

A Narrow action tile is one place to go, in a grid: a picture over a centred name. For a tile with its texts at the left, or for a choice, see [Tile](tile.md).

## Anatomy

```
Tile                   the whole tile is one target
  Background           the fill; it fills the whole tile
  Cover image          only with a cover, across the top
  Content              centred
    Icon or image      optional; none with a cover
    Title              wraps, never cut
    Description        optional; wraps
    Highlight          optional: a short offer, in green; wraps
    Slot               optional: something to read, such as a figure
  Dot or tag           optional, at the top right, over the content
```

![Narrow action tiles with no picture, an image, a highlight, a dot, a tag on a cover and a long title](pictures/narrow-action-tile-parts.png)

| Leading | What it is |
|---|---|
| None | the texts only |
| Medium or large icon | a 24 or 36 icon |
| Image | a 48 image |
| Cover | an image as wide as the tile, at 4 : 3 unless the design gives another ratio |

- Use the same Leading through a grid, so that the names line up.
- A dot ([Badge](badge.md)) goes on a tile with an icon. A [Display tag](display-tag.md) of one short word goes over a cover or an image, never on a tile with no picture.
- The dot and the tag take no room: nothing moves when they appear.

## Color

![A Narrow action tile at rest and pressed, in Light and Dark, with the token of each part](pictures/narrow-action-tile-color.png)

| State | Fill | Icon | Title | Description | Highlight |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-02` | `--icon-primary` | `--text-primary` | `--text-secondary` | `--text-positive` |
| **Active** | `--layer-active-02` | `--icon-primary` | `--text-primary` | `--text-secondary` | `--text-positive` |
| **Focus** | `--layer-02` | `--icon-primary` | `--text-primary` | `--text-secondary` | `--text-positive` |

- The focus ring is `--focus`.
- Tiles stand on `--background-primary`. They have no line round them.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every tile | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Description** | every tile | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Highlight** | every tile | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- All texts are centred. The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Tiles with a medium icon, a large icon and a cover image, with the height, the padding, the gap and the text styles](pictures/narrow-action-tile-size.png)

| Part | Size |
| --- | --- |
| **Tile**, min height and width | 80 `--spacing-11` |
| **Padding** round the content | 16 `--spacing-05` |
| **Leading to Title** | 16 `--spacing-05` |
| **Radius** | 12 |
| **Icon**, medium | 24 × 24 |
| **Icon**, large | 36 × 36 |
| **Image** | 48 × 48, radius 8 |
| **Cover image** | the width of the tile, 4 : 3 |
| **Dot or tag** | 16 from the top and the right edge |
| **Focus ring** | 2, outside the tile after a 2 gap, radius 16 |

- In px, with the token's name in code where it has one.
- **The height is a minimum.** The tile grows with its texts and its Slot. Never set a fixed height.
- A tile is as wide as its column.

### In a grid

- On a phone, put 2 or 3 tiles across, with 8 between them and 16 round the group. Never put more than 3 across. On the web, put 16 between them.
- **Tiles in a row have one height**, that of the tallest. The fill and the focus ring go to the bottom of each. The content stays at the top, so icons and names line up.
- One tile may have a Highlight or a longer name. Give all the tiles of a row a Description, or none.
- In a row that scrolls sideways, show at least 24 of the next tile. On a small screen, keep each tile at least 152 wide.

```css
.tiles { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; }
.tiles > li { display: grid; } /* the tile fills its cell */
.tile-narrow { display: flex; flex-direction: column; justify-content: flex-start; align-items: center; text-align: center; }
```

## States

![A Narrow action tile when enabled, pressed, focused and loading, in Light and Dark](pictures/narrow-action-tile-states.png)

| State | On the web | What happens |
|---|---|---|
| Active | `:active` | the fill changes |
| Focus | `:focus-visible` | a ring outside the tile |
| Skeleton | no text | a bar of 80 × 8 in `--skeleton-background` stands for the texts; an icon box or an image becomes a block in the same colour; the dot or tag is hidden |

- There is no Hover look, and no Disabled: leave out a place that the user can't go to.
- While the grid loads, show the same number of tiles, each with its Leading, so that little moves when they fill.
- In the dark themes a loading tile shows no bar. **Open question 1**

## Behaviour

- A tap anywhere on the tile opens one place. Don't put a button, a link or a control inside it, the Slot included.

**Motion:** the fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. It is colour only, so reduced motion keeps it. The focus ring shows at once. There is no haptic.

## Accessibility

The tile is **one stop with one name**.

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<a href>`, or `<button type="button">` when it opens no page | button trait | `Role.Button` |
| Name | the Title, from `aria-labelledby` | the Title, then the tag's text | the Title |
| Description | the Description, the Highlight, the tag and the Slot, from `aria-describedby` | hint | read after the name |

- **What is read:** the name, the role, then the description. The words and their order are the screen reader's own.
- **A tile with a dot** has "ใหม่" at the end of its name. The dot itself is hidden. On the web, put "ใหม่" in visually hidden text inside the Title element, so that `aria-labelledby` picks it up.
- **An image** is hidden, unless it says something that the Title doesn't. Then give it alt text and add it to the description. Icons are always hidden.
- **Keyboard:** Tab reaches each tile in reading order, row by row. Enter opens it; on a `<button>`, Space presses it too.
- **The grid** is a `<ul>`, named by its heading where it has one.

## Example

One way to write it, not the only one.

```html
<ul class="tiles">
  <li>
    <a class="tile-narrow" href="/buy" aria-labelledby="buy-title" aria-describedby="buy-detail">
      <span class="tile-narrow__icon" aria-hidden="true"></span>
      <span class="tile-narrow__title" id="buy-title">ซื้อกองทุน</span>
      <span class="tile-narrow__description" id="buy-detail">ครั้งเดียว</span>
    </a>
  </li>
</ul>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap anywhere on a tile works, the empty space included.
- [ ] Each tile is one Tab stop, and a screen reader says the Title as its name.
- [ ] In a row, a long Thai name makes every tile taller, and every fill reaches the bottom.
- [ ] A dot or a tag moves nothing, and its meaning is read.
- [ ] With text at 200%, nothing is cut. Check that the tag doesn't hide the icon.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-02` | `Layer/layer-02` | Navy/5 `#f2f3f4` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--layer-active-02` | `Layer/layer-active-02` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A loading tile in the dark themes.** Its bars and its fill have the same value there, so the bars don't show, as in the picture under States. The design doesn't say what to do. This draft keeps the tokens.
2. **A long tag at large text sizes.** The tag sits over the content and can cover the icon. The design keeps it so, for one short word. This draft asks you to check your longest tag.
