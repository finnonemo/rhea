# Tile: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The tile looks the same on web, iOS and Android, in px (pt, dp), but for the Toggle inside it. When to use a tile, and what to write in it, is in its [usage page](../tile.md).
> The tables are generated from the design's own values.

## Which one do I need

There are two tiles. Choose by what a tap does, and use one kind in a group.

| A tap | Use | It looks |
|---|---|---|
| picks an option, or turns it on and off | Selection tile | white, with a line round it |
| opens a place, or starts an action | Action tile | grey, with no line |

Use something else for:

- a grid of places, each with a picture over a centred name: [Narrow action tile](narrow-action-tile.md)
- options or places of one line each: [List item](list-item.md), with a [Radio](radio.md), [Checkbox](checkbox.md) or [Toggle](toggle.md) when the user chooses

## Anatomy

```
Tile                   the whole tile is one target
  Background           the fill and the line; it fills the whole tile
  Content
    Leading            optional: an icon, an image or a short label
    Trailing           optional: see the lists below
    Title              wraps, never cut
      Title tag        Selection tile only, Stacked only, optional
    Description        optional; wraps
    Slot               optional: something of your own, under the texts
```

| Trailing | Selection tile | Action tile |
|---|---|---|
| Radio, Checkbox or Toggle | yes | no |
| Chevron | no | yes: the tile opens a place |
| Thumbnail, a small picture of a document | no | yes |
| Label, with an optional second line | yes | yes |
| [Badge](badge.md), a dot: something new inside | yes | yes |
| [Display tag](display-tag.md), one short word | yes | yes |

![Action tiles with a large icon, an image and a dot, two labels, a thumbnail and a tag](pictures/tile-parts.png)

- **Leading** is a 24 or 36 icon, a 48 image or a label. Use the same kind through a group, so that the titles line up.
- **Title tag:** a [Display tag](display-tag.md), Small, 8 `--spacing-03` after the Title. A Title that fits one line is only as wide as its words, so the tag sits right after it. A long Title wraps, and the tag stays beside its first line. There is no Title tag on Inline, or where the Title sits on the top row: with no Leading, beside a Display tag or a disabled tile's `ban` icon.

## Color

**Selection tile**

![A Selection tile not selected, selected, pressed and disabled, in Light and Dark, with the token of each part](pictures/tile-color.png)

| State | Fill | Line, not selected | Line, selected | Title | Description | Leading icon |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-01` | `--border-subtle` | `--border-subtle-selected` | `--text-primary` | `--text-secondary` | `--icon-primary` |
| **Active** | `--layer-active-01` | `--border-subtle` | `--border-subtle-selected` | `--text-primary` | `--text-secondary` | `--icon-primary` |
| **Focus** | `--layer-01` | `--border-subtle` | `--border-subtle-selected` | `--text-primary` | `--text-secondary` | `--icon-primary` |
| **Disabled** | `--layer-01` | `--border-subtle` | `--border-subtle` | `--text-disabled` | `--text-disabled` | `--icon-disabled` |

**Action tile**

![An Action tile at rest and pressed, in Light and Dark, with the token of each part](pictures/tile-action-color.png)

| State | Fill | Title | Description | Leading icon | Chevron |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-02` | `--text-primary` | `--text-secondary` | `--icon-primary` | `--icon-secondary` |
| **Active** | `--layer-active-02` | `--text-primary` | `--text-secondary` | `--icon-primary` | `--icon-secondary` |
| **Focus** | `--layer-02` | `--text-primary` | `--text-secondary` | `--icon-primary` | `--icon-secondary` |

- A leading or trailing label has the Title's colour. A trailing label's second line has the Description's.
- The disabled mark, a `ban` icon, is `--icon-disabled`.
- The focus ring is `--focus`.
- Put Selection tiles on `--background-secondary` and Action tiles on `--background-primary`.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every tile | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Leading label** | Stacked | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Trailing label** | Stacked | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Description** | every tile | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Trailing description** | Stacked | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![An Action tile, Stacked and Inline, with the height, the padding, the gaps and the text styles](pictures/tile-action-size.png)

![A Selection tile, Stacked, Inline and with a long title beside its tag, with the height, the padding and the gaps](pictures/tile-selection-size.png)

| Layout | Min height | Min width | Padding top, bottom | Padding left, right | Between leading and trailing | Radius |
| --- | --- | --- | --- | --- | --- | --- |
| **Stacked** | 80 `--spacing-11` | 80 `--spacing-11` | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--spacing-03` | 12 |
| **Inline** | 48 `--spacing-09` | 80 `--spacing-11` | 12 `--spacing-04` | 16 `--spacing-05` | 16 `--spacing-05` | 12 |

| Part | Size | Radius |
| --- | --- | --- |
| **Leading icon**, medium | 24 × 24 | none |
| **Leading icon**, large | 36 × 36 | none |
| **Leading image** | 48 × 48 | 8 |
| **Thumbnail**, Action tile | 48 × 48, with a 1 line inside in `--border-subtle` | 8 |
| **Chevron, Badge, Radio, Checkbox**: their box | 24 × 24 | none |
| **Toggle**, web and Android | 48 × 28 | its own |
| **Toggle**, iOS | 64 × 28 | its own |
| **Skeleton bar** | 80 × 8 | none |

| Line | Weight | Where |
| --- | --- | --- |
| At rest, Selection tile | 2 | inside the edge |
| Selected, Selection tile | 3 | inside the edge |
| Focus ring | 2 | outside the tile after a 2 gap, radius 16 |

- In px, with the token's name in code where it has one.
- **The height is a minimum.** The tile grows with its texts and its Slot. Never set a fixed height.
- Draw the lines so that they take no room: the content must not move when a tile becomes selected.
- A tile is as wide as its column.

| Layout | Use it for | How it is laid out |
|---|---|---|
| **Stacked** | a grid, or a choice with a description | Leading and trailing on one row, top-aligned; 16 under them the Title, then the Description |
| **Inline** | a column of actions or settings | one row, centred on the height: Leading, the texts, Trailing |

- With no Leading, the Trailing part sits at the right. With neither, there is no top row.
- Inline has no leading label, and no trailing label, Checkbox or Radio.
- With no Leading, a Display tag sits on the Title's line.

### In a group

- On a phone, put 2 or 3 tiles across with 8 between them. Never put more than 3 across.
- In a column of Inline tiles, put 8 between them. In a wide grid, or one column of Stacked tiles, put 16.
- **Tiles in a row have one height**, that of the tallest. The fill, the line and the focus ring go to the bottom of each. In a taller tile, Stacked content stays at the top and Inline content stays centred.
- Give all the tiles of a row a Description, or none.
- In a row that scrolls sideways, show at least 24 of the next tile. On a small screen, keep each tile at least 152 wide.

```css
.tiles { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
.tiles > * { display: grid; } /* the tile fills its cell */
.tile { display: flex; flex-direction: column; justify-content: flex-start; text-align: start; } /* Stacked: a button would centre it */
```

## States

**Selection tile**

![A Selection tile in each state, selected and not, and the loading look, in Light and Dark](pictures/tile-states.png)

**Action tile**

![An Action tile when enabled, pressed, focused and loading, in Light and Dark](pictures/tile-action-states.png)

| State | On the web | What happens |
|---|---|---|
| Active | `:active` | the fill changes |
| Focus | `:focus-visible` on the tile, or `:has(:focus-visible)` when the input inside has the focus | a ring outside the tile |
| Selected | `:checked`, or `aria-checked="true"` | Selection tile: a heavier, darker line, and the control is on |
| Disabled | `disabled` | Selection tile only: see below |
| Skeleton | no text | a bar of 80 × 8 in `--skeleton-background` stands for the texts |

- There is no Hover look.
- In the dark themes a loading Action tile shows no bar. **Open question 4**
- **Skeleton:** an icon box or an image becomes a block in the same colour, a leading or trailing label becomes a bar, a control shows its own loading look, and a Badge or a Chevron is hidden. The Slot's content shows its own loading look.

### Disabled

Use it only when the user should know that the option exists but can't take it now. Otherwise leave the option out. **Say why in text next to the group**, and tie that text to the input with `aria-describedby`. A disabled input takes no focus, so tie it to the `<fieldset>` too.

| Trailing | When disabled |
|---|---|
| None or Badge | the `ban` icon takes the trailing place |
| None, with no Leading either | the `ban` icon sits on the Title's line, so the height doesn't change |
| Radio or Checkbox, not selected | the `ban` icon takes its place |
| Radio or Checkbox, selected | the control stays, in its own disabled look |
| Toggle, on or off | the Toggle stays, in its own disabled look |
| Label or Display tag | it stays, dimmed |

- The texts and icons dim, and the Title tag too. An image keeps its colours.
- The line is the resting one, even when the tile is selected. With no control, a selected disabled tile looks like one that isn't selected. **Open question 1**
- An Action tile has no Disabled. Leave the action out.

## Behaviour

**Action tile**

- A tap anywhere on the tile does one thing. Don't put a button, a link or a control inside it.
- **A tile with a Button** in its Slot is different: only the [Button](button.md) takes the tap. The tile has no Chevron, no Active and no Focus. The Button is Secondary and as wide as the content.

**Selection tile**

- A tap anywhere on the tile changes the choice. The control is only drawn: it is not a second target.

| Choice | Control | A tap |
|---|---|---|
| one of several | Radio | selects the tile and clears the others |
| several | Checkbox | turns this tile on or off |
| a setting that changes at once | Toggle | turns this tile on or off |

- A tile may show no control. Then say in the group's heading whether the user picks one or several, and how many. It is still a radio or a checkbox in code.
- Never put a control of your own in a Selection tile's Slot.
- **A limit**, such as "no more than 2": see **Open question 2**.

**Motion**

| Change | Time and curve | Reduced motion |
|---|---|---|
| The fill, when pressed and let go | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | the same: it is colour only |
| The selected line | 70 ms, the same curve | the same |
| The focus ring | shown at once | the same |

There is no haptic. A Radio, Checkbox or Toggle moves as its own page says.

## Accessibility

A tile is **one stop with one name**. The name is the Title, not all the words in the tile.

| The tile | Web | iOS | Android |
|---|---|---|---|
| Action, opens a page | `<a href>` | button trait | `Role.Button` |
| Action, does something | `<button type="button">` | button trait | `Role.Button` |
| Selection, one of several | `<input type="radio">` | a button with the selected trait | `Role.RadioButton` |
| Selection, several | `<input type="checkbox">` | a button with the toggle trait | `Role.Checkbox` |
| Selection, with a Toggle | `<button type="button" role="switch">` | the switch's own | `Role.Switch` |

| What | Web | iOS and Android |
|---|---|---|
| Name | the Title, from `aria-labelledby` | the Title; a leading or trailing label is read after it |
| Description | the Description, the labels and the tag, from `aria-describedby` | iOS: hint. Android: read after the name |
| State | `checked` or `aria-checked`; `disabled` | selected, checked, on or off; dimmed or disabled |

- **What is read:** the name, the role and the state, then the description. The words and their order are the screen reader's own.
- **A tile with a Badge** has "ใหม่" at the end of its name. The dot itself is hidden. On the web, put "ใหม่" in visually hidden text inside the Title element, so that `aria-labelledby` picks it up.
- **Hide** the icons, the Chevron, the `ban` icon and the drawn control. An image or a thumbnail is hidden too, unless it says something that the Title doesn't.
- **A group of Selection tiles** is a `<fieldset>` with a `<legend>`. Put the limit, such as "เลือกได้ไม่เกิน 2 อย่าง", in the legend.
- **While tiles load**, set `aria-busy="true"` on the group and hide the Skeleton tiles from a screen reader.

### Keyboard

| The tile | Keys |
|---|---|
| Action | Tab reaches each tile. Enter opens it; on a `<button>`, Space presses it too |
| Checkbox | Tab reaches each tile. Space turns it on or off |
| Toggle | Tab reaches each tile. Space or Enter turns it on or off |
| Radio | the group is one Tab stop. The arrow keys move to the next tile and select it, as on [Radio](radio.md). Space selects the tile in focus |

## Example

One way to write it, not the only one.

```html
<fieldset>
  <legend>เลือกแผนการลงทุน</legend>
  <div class="tiles">
    <label class="tile tile--selection">
      <input type="radio" name="plan" value="monthly" aria-labelledby="monthly-title" aria-describedby="monthly-detail">
      <span class="tile__title" id="monthly-title">รายเดือน</span>
      <span class="tile__description" id="monthly-detail">ตัดเงินทุกวันที่ 25</span>
    </label>
    <label class="tile tile--selection">
      <input type="radio" name="plan" value="once" aria-labelledby="once-title" aria-describedby="once-detail">
      <span class="tile__title" id="once-title">ครั้งเดียว</span>
      <span class="tile__description" id="once-detail">เลือกวันได้เอง</span>
    </label>
  </div>
</fieldset>

<a class="tile tile--action" href="/open-account" aria-labelledby="open-title" aria-describedby="open-detail">
  <span class="tile__title" id="open-title">เปิดบัญชี</span>
  <span class="tile__description" id="open-detail">ใช้เวลาไม่กี่นาที</span>
</a>
```

With no control to show, hide the input visually but keep it in the page, and draw the focus ring on the tile.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap anywhere on a tile works, the empty space included.
- [ ] Each tile is one Tab stop, and a screen reader says the Title as its name.
- [ ] A group of Radio tiles is one Tab stop, and the arrow keys move and select.
- [ ] Selecting a tile moves nothing inside it.
- [ ] In a row, a long Thai Title makes every tile taller, and every fill and line reaches the bottom.
- [ ] With text at 200%, nothing is cut and nothing overlaps.
- [ ] A disabled tile takes no tap, and its reason is in text.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--background-secondary` | `Background/background-secondary` | Grey/5 `#f2f2f7` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--border-subtle-selected` | `Border/border-subtle-selected` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-02` | `Layer/layer-02` | Navy/5 `#f2f3f4` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-active-02` | `Layer/layer-active-02` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A selected tile that is disabled, with no control.** The design draws it like one that isn't selected, so the user can't see the current choice. This draft asks you to show a Radio or a Checkbox on every tile of a group where a selected tile can be disabled.
2. **A tap past the limit.** The design says that the heading tells how many the user can choose, but not what a tap does after that. This draft keeps the tile as it is, and shows a message under the group that is read out, as [Checkbox](checkbox.md) does for a required box.
3. **The largest text sizes in a grid.** The design doesn't say when the columns change. This draft uses one column when a word of a Title would break.
4. **A loading Action tile in the dark themes.** Its bars and its fill have the same value there, so the bars don't show, as in the picture under States. The design doesn't say what to do. This draft keeps the tokens.
