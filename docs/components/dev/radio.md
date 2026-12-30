# Radio: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Radio, and what to write in it, is in its [usage page](../radio.md).
> The tables are generated from the design's own values.

## Choose a Type

| Need | Use |
|---|---|
| A list or a settings sheet: rows with a fill, a divider and an optional Subtitle | Full-bleed |
| A form's column: the bare circle and label, under a group label | Inset |
| The circle in a row, a tile or a table that already has the words and takes the tap | Icon only |

A Radio is always one of a group of two or more, and the user chooses one. The circle comes first and the label after it. In a plain list of Full-bleed rows it may sit at the trailing end instead (`Alignment=Right`).

## Anatomy

```
Group label            Inset only, optional: names the options below it
Row                    at least 48 high, all of it takes the tap
  Circle               a 24 × 24 icon: an empty ring, or a ring around a dot
  Label                the option
  Subtitle             Full-bleed only, optional
Divider                Full-bleed only, under the row
```

## Color

![A selected Full-bleed row when enabled, pressed, focused and disabled, in Light and Dark, with the tokens of the row, the circle and the texts](pictures/radio-color.png)

| State | Row fill, Full-bleed | Circle | Label | Subtitle and group label | Focus ring |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | none |
| **Active** | `--layer-active-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | none |
| **Focus** | `--layer-01` | `--icon-primary` | `--text-primary` | `--text-secondary` | `--focus` |
| **Disabled** | `--layer-01` | `--icon-disabled` | `--text-disabled` | `--text-disabled` | none |

- Inset and Icon only have no fill: the surface shows through, and they have no Active look.
- The divider is 1 high in `--border-subtle`, 16 in from each side. It hides while its row is Active or in Focus.
- The colour is the same selected or not. Only the icon changes.

## The circle

| Selection | Looks like | Icon | Weight |
| --- | --- | --- | --- |
| **Unselected** | an empty ring | `circle` | Regular |
| **Selected** | a ring around a dot | `circle-dot` | Solid |

- The whole circle is one icon from Font Awesome Sharp, in a 24 × 24 box, so the label doesn't move when it changes. If you style a native `<input>` instead, match this look.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Group label** | Inset | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Full-bleed, Inset | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Subtitle** | Full-bleed | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Full-bleed row with a Subtitle and an Inset one under a group label: the height, the padding, the gap, the box and the text styles](pictures/radio-size.png)

![The touch target of each Type, 48 high](pictures/radio-touch.png)

| Type | Row min height | Padding left, right | Padding top, bottom | Circle to label | Row radius |
| --- | --- | --- | --- | --- | --- |
| **Full-bleed** | 48 | 8 `--spacing-03` | 12 `--spacing-04` | 8 `--spacing-03` | 12 `--radius-md` |
| **Inset** | 48 | 0 `--spacing-00` | 12 `--spacing-04` | 8 `--spacing-03` | round |
| **Icon only** | 48 | 0 `--spacing-00` | 12 `--spacing-04` | no label | round |

- In px, with the token's name in code where it has one.
- The height is a minimum: the row grows when the label wraps, when it has a Subtitle or when the user enlarges text. The circle stays on the label's first line.
- The label wraps and is never cut.
- A Full-bleed row also has 8 outside its fill at each side, so the fill doesn't touch the edge of the list.
- Stack a group, one option a row, never side by side. An indented Inset option sits one box and one gap (32) in.
- Leave 32 between a group and the next part of a form, or 24 or 16 where the form is tight.

## States

![Unselected and Selected in each state, in Light and Dark, and the ring round an Inset circle](pictures/radio-states.png)

| State | On the web | What happens |
|---|---|---|
| Active | `:active` | the row's fill changes, Full-bleed only |
| Focus | `:focus-visible` | Full-bleed: a 2 ring just inside the row, following its radius. Inset and Icon only: a round 2 ring, 4 outside the 24 × 24 box with a 2 gap (32 × 32) |
| Disabled | `disabled` | the circle and texts dim, and it keeps its value |
| Skeleton | no text | the circle stays, and a bar of 80 × 8 in `--skeleton-background` stands for the label |

There is no Hover look.

### A required group left unanswered

A Radio has no error look: the circles, the labels and the rows stay as they are. Show a message under the group, as [Checkbox](checkbox.md) does:

- The text is in `--text-negative`, Subheadline, 8 under the last row. Its icon, `circle-exclamation`, is 15, in `--icon-negative`, 4 before the text.
- It names the question, for example "กรุณาเลือกระดับขาดทุนที่รับได้".
- Show it after the user tries to go on, not before, and take it away once an option is selected.
- On the web, set `aria-invalid="true"` on the group (`role="radiogroup"`), and tie the message to the group with `aria-describedby`.
- A form with several errors may also show one In-line [Banner](banner.md) at its top. It adds to the message and never replaces it.

### Read-only

A Radio has no read-only look. Where the user can't change a choice, show it as text, for example "Dividends: reinvest". Don't use Disabled for this.

## Behaviour

- A tap anywhere on the row, the label included, selects the option and clears the one selected before. A tap on the selected option does nothing: a Radio can't be cleared.
- Selecting never opens another screen. It takes effect with the form's button; for a setting that is on or off and changes at once, use a Toggle.
- **How a group opens:** it may open with nothing selected. Select an option in advance only where a sensible default helps the user.
- **A question the user must answer for themselves**, such as a risk or suitability question, or a consent asked as a choice, always opens with nothing selected.
- Where "none" is a real answer, add an option for it.
- **Left unanswered:** keep the button that goes on enabled. On a tap, show the message described under States.
- Changes take 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. They are colour only, so reduced motion keeps them.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="radio">` | a button with the selected trait | `Role.RadioButton` |
| Name | the Label, from `<label for>` | the Label | the Label |
| Subtitle | `aria-describedby` | hint | read after the Label |
| Group | `<fieldset>` with the group label as its `<legend>`, or `role="radiogroup"` with a name | the group label is a header | `Modifier.selectableGroup()` |

- **What is read:** the Label, the role, and whether it is selected. The words, and the position such as "2 of 3", are the screen reader's own.
- **Every group has a name**, even where no group label shows.
- **Icon only** has no words of its own. The row it is in takes the tap, the focus and the name, so that there is one stop and not two.

### Keyboard

A group is one stop for the Tab key. Inside it, the arrow keys move the focus, and only one radio can be reached by Tab (a roving `tabindex`). Native radios that share a `name` do all of this.

| Key | What happens |
|---|---|
| Tab | enters the group at the selected radio, or at the first one when none is selected, without selecting it |
| Shift + Tab | leaves the group to the control before |
| Down or Right arrow | moves to the next radio and selects it; from the last, to the first |
| Up or Left arrow | moves to the previous radio and selects it; from the first, to the last |
| Space | selects the radio in focus |

The arrow keys skip a disabled radio. Going round from the last to the first is this draft's answer. **Open question 1**

## Example

One way to write it, not the only one.

```html
<fieldset class="radio-group">
  <legend>เงินปันผล</legend>
  <label class="radio"><input type="radio" name="dividend" value="cash"> รับเป็นเงินสด</label>
  <label class="radio"><input type="radio" name="dividend" value="reinvest"> นำไปลงทุนต่อ</label>
</fieldset>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap on the label, the Subtitle or the space beside them selects the option.
- [ ] Only one option in a group can be selected.
- [ ] Tab stops once in the group, and the arrow keys move and select inside it.
- [ ] Tab into an empty group selects nothing.
- [ ] Going on with a required group unanswered shows the message under it, and a screen reader reads it with the group.
- [ ] The ring shows for the keyboard and not for a mouse.
- [ ] A long Thai label wraps, and the circle stays on its first line.
- [ ] With text at 200%, nothing is cut.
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

## Open questions

1. **The ends of a group.** The design doesn't say what an arrow key does on the last radio. This draft goes round to the first, as native radios do in most browsers.
