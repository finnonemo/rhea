# List item: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The row looks the same on web, iOS and Android, in px (pt, dp). The Toggle and the buttons inside it are the web and Android ones; their iOS look isn't here. When to use a List item, and what to write in it, is in its [usage page](../list-item.md).
> The tables are generated from the design's own values.

## Which one do I need

There are three kinds of row. They share one look, and differ in what sits at the end.

| The row | Use |
|---|---|
| shows something, or opens a page, a menu or an explanation | List item |
| has a Toggle, a Checkbox, a Radio or a Stepper | List item control |
| can be moved up and down by the user | Draggable list |

Any of them can have an **edit control** at the start, to remove, add or choose rows while a list is being edited. Any of them can hold a **picture** of 36 × 36 at the start.

Use something else for:

- a plain list of checkboxes: [Checkbox](checkbox.md), Full-bleed. Don't mix its rows with these in one list, because their labels have different weights
- a form's options under a group label: [Checkbox](checkbox.md) or [Radio](radio.md), Inset
- figures compared across columns: a table

## Anatomy

```
Row                    at least 48 high
  Edit control         optional: remove, add, or chosen or not
  Leading              optional: a glyph, or a picture
  Text
    Label              wraps, never cut
      Title icon       optional, List item only: angle-down, the row opens a menu
    Subtitle           optional, Medium only; wraps
      Subtitle button  optional, List item only: copies the Subtitle
    Subtitle value     optional, Medium only: a figure in place of the Subtitle
  End                  what the row shows, does or opens
  Grabber              Draggable list only, in place of the End
Divider                under the row, none under the last one
```

## What sits at the end

![Sixteen List items, one for each thing that can sit at the end of a row or beside its texts](pictures/list-item-trailing.png)

**List item**

| Trailing | What it shows | Use it for |
|---|---|---|
| None | nothing | a row with no detail |
| Label | a Detail in grey, with a glyph before it if needed | the row's current value |
| Value | an amount, with a Second value or a Change beside it if needed | a figure |
| Disclosure | a Detail and `angle-right` | the iOS cell with a detail and a chevron |
| Pop-up | the chosen option and `angles-up-down` | a choice made in place |
| Button | a [Link](link.md), Primary Large | one thing to do about what the row shows |
| Picker | one or two Secondary Small [Buttons](button.md) with a date, a time or both | setting a date or a time |

With None, Label or Value, the row can also have **one** of these:

| Mark | Icon | It says |
|---|---|---|
| Chevron | `angle-right` | the row opens a list or a page of more things |
| Info | `circle-info`, Regular | a tap explains the row |
| Checkmark | `check` | this is the chosen row, in a choice of one |
| Symbol | `star`, Regular | something about the row, such as a favourite |
| Unread | a dot, no icon | what the row opens has something new. Only this one may sit beside a Chevron |

**List item control**

![Four rows, with a Toggle, a Checkbox, a Radio and a Stepper at the end, with the size of each](pictures/list-item-control.png)

| Trailing | What it is |
|---|---|
| Toggle | a [Toggle](toggle.md), Toggle only: a setting that changes at once |
| Checkbox | a [Checkbox](checkbox.md), Icon only: a choice of several |
| Radio | a [Radio](radio.md), Icon only: a choice of one |
| Stepper | two Tertiary Small [Icon buttons](icon-button.md), `minus` and `plus`, with a line 1 × 24 between them |

The looks and states of each control are on its own page. In a disabled row, the control is disabled too.

## Color

![A row when enabled, pressed, focused, disabled and loading, in Light and Dark, with the token of each part](pictures/list-item-color.png)

| State | Row fill | Ring, inside the row | Divider |
| --- | --- | --- | --- |
| **Enabled** | none | none | shown |
| **Active** | `--layer-active-01` | none | hidden |
| **Focus** | none | `--focus` | hidden |
| **Disabled** | none | none | shown |
| **Skeleton** | none | none | shown |

- The row has no fill of its own: the page shows through.
- The Divider is 1 high in `--border-subtle`, 16 in from each side.
- A chosen row shows its control or its Checkmark, and never a fill.

| Part | Enabled, Active and Focus | Disabled |
| --- | --- | --- |
| **Label** | `--text-primary` | `--text-disabled` |
| **Subtitle, Detail** | `--text-secondary` | `--text-disabled` |
| **Pop-up option** | `--text-secondary` | `--text-disabled` |
| **Leading glyph, Title icon** | `--icon-primary` | `--icon-disabled` |
| **Chevron, Disclosure** | `--icon-secondary` | `--icon-disabled` |
| **Pop-up glyph, Detail icon** | `--icon-secondary` | `--icon-disabled` |
| **Symbol, Info** | `--link-primary` | `--icon-disabled` |
| **Checkmark** | `--link-primary` | `--icon-disabled` |
| **Grip** | `--icon-secondary` | `--icon-disabled` |
| **Unread dot** | `--miscellaneous-interactive` | the same |
| **Button**, a Link | `--text-primary` | `--text-disabled` |
| **Line in the Stepper** | `--border-subtle` | the same |

**Figures**

| The figure | Colour | Sign |
| --- | --- | --- |
| **a plain amount or share** | `--text-primary` | none |
| **a gain** | `--text-positive` | `+` |
| **a loss** | `--text-negative` | `-` |
| **no change** | `--text-secondary` | none |

- A Subtitle value with no gain or loss is in `--text-secondary`.
- In a disabled row, every figure is in `--text-disabled`.
- In a chart's legend, the Leading glyph is `square` in the colour of its part of the chart.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | every row | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Subtitle** | Medium | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Detail, Pop-up option, Button** | every row | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, Change value** | every row | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Second value, Change percent, Subtitle value** | Medium | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Date and time in a picker** | every row | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Rows in Medium with two lines and with one, and in Small, with the height, the padding, the gaps and the text styles](pictures/list-item-size.png)

| Size | Lines | Min height | Text padding top, bottom |
| --- | --- | --- | --- |
| **Medium** | one | 56 | 14 |
| **Medium** | two | 72 | 14 |
| **Small** | one | 48 `--sizing-hit-target` | 12 `--spacing-04` |

| Part | Size |
| --- | --- |
| **Space outside the row**, left and right | 8 `--spacing-03` |
| **Row padding**, left and right | 8 `--spacing-03` |
| **Gap** between the edit control, the leading part, the text and the end | 8 `--spacing-03` |
| **Gap** between two parts at the end, such as a Detail and a Chevron | 16 `--spacing-05` |
| **Gap** between the two pickers | 8 `--spacing-03` |
| **Gap** between the Label and the Title icon | 4 `--spacing-02` |
| **Label to Subtitle** | 0 |
| **Row radius** | 12 |
| **Focus ring** | 2 `--sizing-focus-ring` |
| **Values**, min width in a Medium row | 112 |
| **Glyphs** at the end | 17 |
| **Unread dot** | 8 × 8 |
| **Skeleton bar** | 80 × 8, square corners, in `--skeleton-background` |

- In px, with the token's name in code where it has one. Icons are Font Awesome Sharp Solid, unless a table says Regular.
- **The height is a minimum:** the row grows when a text wraps or the user enlarges it. All its parts stay centred on the height.
- **Small** has no Subtitle, Subtitle value, Second value or Change. A row that needs one is Medium.
- The Label and the Subtitle wrap. Beside the texts, a Detail stays on one line and ends in "…" when it doesn't fit; a date is never cut. Under the texts, it wraps.
- With a Value, the figures start on the Label's line.
- The Label takes the width that is left. Show a Change only where the labels are short.
- With nothing at the end, the texts stop 8 before the row's padding: the gap before the End stays.
- **At the largest text sizes**, put the End under the texts. **Open question 1**

### The start of the row

![A row with each Leading: a small, a medium and a large glyph, and a picture, with the size of each](pictures/list-item-leading.png)

| Leading | What it holds | Size | The text starts at |
| --- | --- | --- | --- |
| **None** | nothing | none | 16 |
| **Small** | a glyph | 13, in a box 20 × 20 | 44 |
| **Medium** | a glyph | 17, in a box 24 × 24 | 48 |
| **Large** | a glyph | 28, in a box 36 × 36 | 60 |
| **Custom** | a picture, an avatar or a brand mark | 36 × 36; a rounded photo has radius 8 | 60 |

- The text starts at this distance from the edge of the list, in px. An edit control moves it by 56 more.
- Use one Leading for a whole list, so that the texts line up.
- Don't put a glyph on a grey circle: that looks like a button.

### In a list

- Rows sit on the page at the content's width, the full width of a phone, with no card round them.
- The last row of a group has no Divider.
- List items and [Checkbox](checkbox.md) rows have the same sides, ring and Divider.

## States

| State | On the web | What happens |
|---|---|---|
| Active | `:active` | the row gets a fill, with radius 12 |
| Focus | `:focus-visible` on the row, or `:has(:focus-visible)` where the row's own control has the focus | a 2 ring just inside the row, following its radius |
| Disabled | `disabled`, or `aria-disabled="true"` on a link with no `href` | all texts, icons and controls dim |
| Skeleton | no text | a bar stands for the texts and the End is hidden. The Leading part, the edit control and the Grabber are hidden and keep their space |

- There is no Hover look.
- When a part inside the row has the focus, such as a button, it shows its own ring and the row shows none.
- While a list loads, show as many Skeleton rows as the screen will hold.

## Behaviour

**Who takes the tap**

| The row | What takes the tap |
|---|---|
| opens something: a Chevron, a Disclosure, Info, a Title icon | the whole row |
| has a Pop-up | the whole row, which opens the choice |
| has a Toggle, a Checkbox, a Radio or a Checkmark | the whole row, which changes the choice |
| has a Stepper, a Button or a Picker | only the buttons. The row itself does nothing |
| only shows something | nothing: build it as text, with no Active or Focus |

- These are always targets of their own: the Subtitle button, and a Remove or Add edit control. Each is at least 48 × 48.
- Don't put a button inside a row that is a button. Put them side by side in the same row.
- A tap on the Subtitle button copies the text, and a [Snackbar](snackbar.md) says so.
- The unread dot goes away when the user opens the row.

### Editing and moving rows

![A row with a Grabber, and rows with each edit control: Remove, Add, Selected and Unselected, with the size of each](pictures/list-item-editing.png)

| Edit control | What it says | Icon | Weight | Colour |
| --- | --- | --- | --- | --- |
| **Remove** | takes the row out of the list | `circle-minus` | Solid | `--icon-negative` |
| **Add** | puts the row in the list | `circle-plus` | Solid | `--icon-positive` |
| **Selected** | the row is chosen | `circle-check` | Solid | `--icon-primary` |
| **Unselected** | the row is not chosen | `circle` | Regular | `--icon-secondary` |

- **Selected or Unselected:** the whole row takes the tap and changes the choice.
- **The Grabber** is `grip-lines` on web and Android, and `bars` on iOS, in a box 48 × 48. It starts a drag; a tap on it does nothing on iOS and Android.
- While it is dragged, the row lifts and follows the finger or pointer, and the others make room.
- **Everything a drag does must work without one:** the row also has Move up and Move down. **Open question 2**

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| The row is pressed or let go | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | the same: it is colour only |
| Other rows make room for a dragged one | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | nothing slides, and the row drops in place |

On iOS, moving rows uses the system's own motion and haptic. Elsewhere there is no haptic. Each control moves as its own page says.

## Accessibility

| The row | Web | iOS | Android |
|---|---|---|---|
| The list | `<ul>` named by its heading, each row an `<li>` | a list | a list |
| Opens a page | `<a href>` | button trait | `Role.Button` |
| Does something else | `<button>` | button trait | `Role.Button` |
| Has a Title icon | `<button aria-haspopup="menu" aria-expanded>` | a `Menu` | `Role.Button`, its name ends in "menu" |
| Toggle | `role="switch"` | the switch's own | `Role.Switch` |
| Checkbox, or Selected and Unselected | `<input type="checkbox">` | a button with the toggle trait | `Role.Checkbox` |
| Radio, or Checkmark | `<input type="radio">` | a button with the selected trait | `Role.RadioButton` |
| Only shows something | text | text | text |

- **A choice of one** is a group with a name: a `<fieldset>` with a `<legend>` round the list, or `role="radiogroup"`. The arrow keys move inside it, as [Radio](radio.md) says.
- **Name:** the Label. The Subtitle is its description: `aria-describedby` on the web, a hint on iOS.
- **What is read:** the Label, then the Detail. For figures: the Label, the Value, the change, then the Subtitle or the Subtitle value.
- **An unread row** has "ใหม่" at the end of its name. The dot itself is hidden.
- **Hide** every glyph and mark in the row from a screen reader. A picture is hidden too, unless it says something that the Label doesn't. When a Symbol has a meaning, such as a favourite, say it in the row's name.
- **Stops:** one for each row. The Checkbox, Radio and Toggle inside it are not a second one. In a row whose buttons take the tap, each button is a stop.
- **Order:** the Remove or Add control, the row, the Subtitle button, then the next row.
- **Names of the buttons:** the action and the Label, such as "ลบ กองทุน A" or "คัดลอกรหัสแผน". For a Stepper: "ลดจำนวนเดือน" and "เพิ่มจำนวนเดือน".
- **Keyboard:** Tab reaches each row; Enter opens it. Space and the arrow keys work as each control's own page says.
- **Move up and Move down** are custom actions of the row on iOS and Android. After a move, focus stays on the row, and its new place is read. **Open question 2**
- **When Remove takes a row out**, don't let focus fall to the top of the document. **Open question 3**
- **While a list loads**, set `aria-busy="true"` on it and hide the Skeleton rows from a screen reader.

## Example

One way to write it, not the only one.

```html
<h2 id="settings">การตั้งค่า</h2>
<ul class="list" aria-labelledby="settings">
  <li>
    <a class="list-item" href="/settings/language" aria-describedby="language-detail">
      <span class="list-item__text">
        <span class="list-item__label">ภาษา</span>
        <span class="list-item__subtitle" id="language-detail" aria-hidden="true">ใช้กับแอปและอีเมล</span>
      </span>
      <span class="list-item__detail">ไทย</span>
      <span class="icon" aria-hidden="true"></span>
    </a>
  </li>
  <li>
    <label class="list-item">
      <span class="list-item__text">
        <span class="list-item__label">รับข่าวสารทางอีเมล</span>
      </span>
      <button type="button" role="switch" class="toggle" aria-checked="true"></button>
    </label>
  </li>
  <li class="list-item list-item--static">
    <span class="list-item__label">ค่าธรรมเนียม</span>
    <span class="list-item__value">25.00 ฿</span>
  </li>
</ul>
```

The Subtitle has `aria-hidden` so that it isn't read in the name and again as the description; `aria-describedby` still reads it.

A row with a second target puts the two side by side:

```html
<li class="list-item">
  <button type="button" class="icon-button" aria-label="ลบ กองทุน A"></button>
  <a class="list-item__main" href="/funds/a">กองทุน A</a>
</li>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap anywhere on a row that opens or changes something works, the space between its parts included.
- [ ] A row that only shows something isn't a Tab stop and isn't read as a button.
- [ ] Tab stops once on a row with a Toggle, a Checkbox or a Radio, and the ring shows round the whole row.
- [ ] No button is inside another button or a link.
- [ ] The last row has no Divider, and the Divider hides while its row is pressed or in focus.
- [ ] A long Thai Label wraps, and the parts beside it stay centred.
- [ ] With text at 200%, nothing is cut and nothing overlaps.
- [ ] Rows can be moved without a drag, with a keyboard and with a screen reader.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-positive` | `Icon/icon-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--link-primary` | `Link/link-primary` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-positive` | `Text/text-positive` | Green/155 `#006830` | Green/105 `#00db66` | Green/105 `#00db66` | Green/105 `#00db66` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **The largest text sizes.** The design says that the End goes under the texts when they don't fit side by side, but doesn't say from which size. This draft moves it when the Label would get less than half of the row.
2. **Moving a row without a drag, on the web.** The design asks for Move up and Move down in the row's menu, but the row has no menu, and it says that the Grabber is not a stop. This draft makes the Grabber a button on the web, named "ย้าย" and the Label, which opens a menu with the two actions.
3. **Focus after Remove.** The design doesn't say. This draft moves focus to the same control on the next row, or on the row before when the last one goes, or else to the list's heading.
