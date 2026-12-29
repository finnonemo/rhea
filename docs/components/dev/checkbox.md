# Checkbox: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Checkbox, and what to write in it, is in its [usage page](../checkbox.md).
> The tables are generated from the design's own values.

## Choose a Type

| Need | Use |
|---|---|
| A list or a settings sheet: rows with a fill, a divider and an optional Subtitle | Full-bleed |
| A form's column: the bare box and label, under a group label | Inset |
| The box in a row, a tile or a table that already has the words and takes the tap | Icon only |

The box comes first and the label after it. In a plain list of Full-bleed rows it may sit at the trailing end instead (`Alignment=Right`).

## Anatomy

```
Group label            Inset only, optional: names the options below it
Row                    at least 48 high, all of it takes the tap
  Box                  a 24 × 24 icon: empty, checked or a minus
  Label                wraps, never cut
  Subtitle             Full-bleed only, optional
Divider                Full-bleed only, under the row
```

## Color

![A checked Full-bleed row when enabled, pressed, focused and disabled, in Light and Dark, with the tokens of the row, the box and the texts](pictures/checkbox-color.png)

| State | Row fill, Full-bleed | Box | Label | Subtitle and group label | Focus ring |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | none |
| **Active** | `--layer-active-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | none |
| **Focus** | `--layer-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | `--focus` |
| **Disabled** | `--layer-01` | `--icon-disabled` | `--text-disabled` | `--text-disabled` | none |

- Inset and Icon only have no fill: the surface shows through, and they have no Active look.
- The divider is 1 high in `--border-subtle`, 16 in from each side. It hides while its row is Active or in Focus.
- The colour is the same checked or not. Only the icon changes.

## The box

| Selection | Looks like | Icon | Weight |
| --- | --- | --- | --- |
| **Unchecked** | an empty square | `square` | Regular |
| **Checked** | a filled square with a check | `square-check` | Solid |
| **Indeterminate** | a filled square with a minus | `square-minus` | Solid |

- The whole box is one icon from Font Awesome Sharp, 24 × 24, so the label doesn't move when it changes. If you style a native `<input>` instead, match this look.
- **Indeterminate** is for a parent whose children are partly checked. Your code sets it, never a tap.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Group label** | Inset | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Full-bleed, Inset | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Subtitle** | Full-bleed | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Full-bleed row with a Subtitle and an Inset one under a group label: the height, the padding, the gap, the box and the text styles](pictures/checkbox-size.png)

![The touch target of each Type, 48 high](pictures/checkbox-touch.png)

| Type | Row min height | Padding left, right | Padding top, bottom | Box to label | Row radius |
| --- | --- | --- | --- | --- | --- |
| **Full-bleed** | 48 | 8 `--spacing-03` | 12 `--spacing-04` | 8 `--spacing-03` | 12 `--radius-md` |
| **Inset** | 48 | 0 `--spacing-00` | 12 `--spacing-04` | 8 `--spacing-03` | none |
| **Icon only** | 48 | 0 `--spacing-00` | 12 `--spacing-04` | no label | none |

- In px, with the token's name in code where it has one.
- The height is a minimum: the row grows when the label wraps, when it has a Subtitle or when the user enlarges text. The box stays on the label's first line.
- A Full-bleed row also has 8 outside its fill at each side, so the fill doesn't touch the edge of the list.
- Stack a group, one option a row. Children sit one box and one gap (32) in from their parent.
- Leave 32 between a group and the next part of a form, or 24 or 16 where the form is tight.

## States

![Unchecked, Checked and Indeterminate in each state, in Light and Dark, and the ring round an Inset box](pictures/checkbox-states.png)

| State | On the web | What happens |
|---|---|---|
| Active | `:active` | the row's fill changes, Full-bleed only |
| Focus | `:focus-visible` | Full-bleed: a 2 ring just inside the row, following its radius. Inset and Icon only: a square 2 ring on the edge of the 24 × 24 box, round the drawn square |
| Disabled | `disabled` | the box and texts dim, and it keeps its value |
| Skeleton | no text | the box stays, and a bar of 80 × 8 in `--skeleton-background` stands for the label |

There is no Hover look.

### A required box left empty

The box keeps its look. Show a message under the group, as [Text field](text-field.md) does for an Error:

- The text is in `--text-negative`, Subheadline, 8 under the last row. Its icon, `circle-exclamation`, is 15, in `--icon-negative`, 4 before the text.
- Show it after the user tries to go on, not before, and take it away once the box is checked.
- On the web, set `aria-invalid="true"` on the box, and tie the message to it with `aria-describedby`.

### Read-only

A Checkbox has no read-only look. Where the user can't change a choice, show it as text, for example "Fund news: On". Don't use Disabled for this.

## Behaviour

- A tap anywhere on the row, the label included, changes the box. It takes effect with the form's button; for a setting that changes at once, use a Toggle.
- Nothing is checked when a group first shows. Never check consent for the user.
- **Parent and children:** checking the parent checks every child, and unchecking it clears them all. With some checked, the parent is Indeterminate, and a tap on it checks all.
- Changes take 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. They are colour only, so reduced motion keeps them.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="checkbox">` | a button with the toggle trait | `Role.Checkbox` |
| Name | the Label, from `<label for>` | the Label | the Label |
| Subtitle | `aria-describedby` | hint | read after the Label |
| Indeterminate | `input.indeterminate = true`, read as "mixed" | value "mixed" | `ToggleableState.Indeterminate` |
| Keyboard | Tab reaches each box, Space changes it | | |
| Group | `<fieldset>` with the group label as its `<legend>` | the group label is a header | the group label is a heading |

- **What is read:** the Label, then "checkbox", then "checked", "not checked" or "mixed". The words around it are the screen reader's own.
- **Icon only** has no words of its own. The row it is in takes the tap, the focus and the name, so that there is one stop and not two.
- Tab follows the order the options are read in.

## Example

One way to write it, not the only one.

```html
<fieldset class="checkbox-group">
  <legend>เลือกสินทรัพย์ที่สนใจ</legend>
  <label class="checkbox"><input type="checkbox" name="asset" value="thai"> หุ้นไทย</label>
  <label class="checkbox"><input type="checkbox" name="asset" value="gold"> ทองคำ</label>
</fieldset>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap on the label, the Subtitle or the space beside them changes the box.
- [ ] Space changes it and Tab leaves it; the ring shows for the Tab key and not for a mouse.
- [ ] Going on with a required box empty shows the message, and a screen reader reads it with the box.
- [ ] A long Thai label wraps, and the box stays on its first line.
- [ ] With text at 200%, nothing is cut.
- [ ] A parent with some children checked shows the minus, and a screen reader says "mixed".
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
