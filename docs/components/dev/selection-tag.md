# Selection tag: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Selection tag, and what to write in it, is in its [usage page](../selection-tag.md).
> The tables are generated from the design's own values.

A Selection tag is a word or two that the user taps to choose, usually one of a group of filters.

## Choose a kind

| Need | Tag |
|---|---|
| Turn a filter on or off | Filter: the whole tag toggles |
| Pick one value from a list | Menu tag: an `angle-down` after the Label opens a menu, and the Label shows the choice |
| Take back something the user entered | Removable tag: an `xmark` after the Label; only the `xmark` acts |

- One job for each tag. Never put a menu and a remove on the same one.
- A word that nobody taps is a [Display tag](display-tag.md). A form's choice or an agreement is a [Checkbox](checkbox.md). Two to five views with one always on are a [Segmented control](segmented-control.md).

Choose one Hierarchy, one Color and one Size for a group. Secondary is the usual Hierarchy; Primary is for the main filter row of a view; Tertiary is the quietest.

## Anatomy

```
Selection tag            hugs its words, never stretched
  Leading image          optional: a photo or logo, not at XSmall
  Check                  on a selected tag only
  Leading icon           optional, not at Small; hidden while selected
  Label                  one line
  Menu icon or Remove    optional, one of the two
```

![A tag with an image, a tag that opens a menu and a removable tag](pictures/selection-tag-parts.png)

## Color

![Primary, Secondary and Tertiary tags of the White color, not selected and selected, in Light and Dark, with the tokens of the fill and the ring](pictures/selection-tag-color.png)

The table is for the White color.

| Hierarchy | State | Fill | Label, icons and check | Ring, not selected | Ring, selected |
| --- | --- | --- | --- | --- | --- |
| **Primary** | Enabled | `--tag-white-primary-background` | `--tag-white-primary-color` | `--tag-white-primary-background-hover` | `--tag-white-primary-border` |
| **Primary** | Hover | `--tag-white-primary-background-hover` | `--tag-white-primary-color` | `--tag-white-primary-background-hover` | `--tag-white-primary-border` |
| **Primary** | Disabled | `--tag-white-primary-background-disabled` | `--tag-white-primary-color-disabled` | `--tag-white-primary-border-disabled` | `--tag-white-primary-border-disabled` |
| **Secondary** | Enabled | `--tag-white-secondary-background` | `--tag-white-secondary-color` | `--tag-white-tertiary-border` | `--tag-white-secondary-border` |
| **Secondary** | Hover | `--tag-white-secondary-background-hover` | `--tag-white-secondary-color` | `--tag-white-tertiary-border` | `--tag-white-secondary-border` |
| **Secondary** | Disabled | `--tag-white-secondary-background-disabled` | `--tag-white-secondary-color-disabled` | `--tag-white-secondary-border-disabled` | `--tag-white-secondary-border-disabled` |
| **Tertiary** | Enabled | `--tag-white-tertiary-background` | `--tag-white-tertiary-color` | `--tag-white-tertiary-border` | `--tag-white-tertiary-color` |
| **Tertiary** | Hover | `--tag-white-tertiary-background-hover` | `--tag-white-tertiary-color` | `--tag-white-tertiary-border` | `--tag-white-tertiary-color` |
| **Tertiary** | Disabled | `--tag-white-tertiary-background-disabled` | `--tag-white-tertiary-color-disabled` | `--tag-white-tertiary-border-disabled` | `--tag-white-tertiary-border-disabled` |

- There are ten colors: `white`, `yellow`, `navy`, `light-grey`, `green`, `blue`, `purple`, `red`, `orange`, `indigo`. For another one, put its name where the token says `white`: `--tag-green-secondary-color`.
- **Selected** adds a check before the Label and makes the ring 2 `--sizing-stroke-selected` instead of 1 `--sizing-stroke-default`, in px. The fill doesn't change. Keep both cues, so that color isn't the only one.
- The ring is inside the tag: it never changes its size. A Disabled Primary or Secondary tag has a ring in its fill's color, so you see none.

![A selected Primary tag of each of the ten colors, in Light and Dark](pictures/selection-tag-palette.png)

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Label** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Small | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Label** | XSmall | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Icons are Font Awesome Sharp Solid, in the Label's color.

## Structure and size

![Each size, not selected and selected, with the height, the padding, the gap and the text style](pictures/selection-tag-size.png)

| Size | Height | Padding left, right | Padding top, bottom | Gap | Radius | Icon |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | 40 | 8 `--spacing-03` | 10 | 12 `--spacing-04` | 8 | 17 |
| **Medium** | 32 | 8 `--spacing-03` | 6 | 8 `--spacing-03` | 8 | 15 |
| **Small** | 24 | 6 | 2 `--spacing-01` | 4 `--spacing-02` | 4 | 13 |
| **XSmall** | 20 | 4 `--spacing-02` | 1 | 4 `--spacing-02` | 4 | 12 |

- In px, with the token's name in code where it has one.
- **Medium** is the default, for filter rows. Large is for a filter row that is the screen's main task, Small for a dense row or a card, XSmall for tags beside text.
- A selected tag with no icon is wider by the check and its gap. Never fix a tag's width.
- A Small tag takes no Leading icon, but it does show the check.
- The image is 24 at Large, and 18 at Medium and Small.
- A group wraps, with 8 between tags across and down. A row that scrolls sideways starts 16 from the screen's edge.
- A long Label is cut at the edge of the layout. It never wraps.
- **Touch target:** every tag is lower than 48. Make the tap area taller without changing the look. **Open question 1**

## States

![Primary, Secondary and Tertiary tags, not selected and selected, when enabled, hovered, focused and disabled, in Light and Dark](pictures/selection-tag-states.png)

| State | On the web | What happens |
|---|---|---|
| Selected | `aria-pressed="true"` | the check and the thicker ring |
| Hover | `:hover` | the fill changes; pointer only |
| Disabled | `disabled` | dimmed, and out of the Tab order; say why beside it |
| Focus | `:focus-visible` | the look stays, and a ring 2 `--sizing-focus-ring` thick in `--focus` goes round the tag, with a 2 gap. Its radius is 12 (Large, Medium) or 8 (Small, XSmall) |

- The fill and the ring change in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. The check appears at once. With reduced motion the change stays, as it is color only. **Open question 4**

There is no Pressed or Skeleton look.

## Behaviour

- **Filter:** a tap turns it on or off, and the list changes to match. With none selected in a group, there is no filter.
- **One of a row**, such as a scope row under a search field: one tag is always selected, "ทั้งหมด" first and by default. A tap on the selected one does nothing.
- **Menu tag:** the whole tag opens a menu 4 below it, with the chosen item checked. The tag is selected while the value isn't the default.
- **Removable:** only the `xmark` removes. The tag itself does nothing and is never selected. Give the user an easy way to add it back.
- Keep removable tags 8 apart, or 12 at Small and XSmall.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Filter | `<button aria-pressed>` | a button, with the selected trait | a selectable button |
| Menu tag | `<button aria-haspopup="menu" aria-expanded>` | a button that opens a menu | a button that opens a menu |
| Remove | `<button aria-label="ลบ …">` | a button | a button |
| Group | `role="group"` with an `aria-label` | a header above | a heading above |
| Keyboard | Tab moves between tags; Enter or Space selects | | |

- **Name:** the Label. The check is decoration: hide it, and every icon, from a screen reader.
- **What is read:** the Label, "button", and "pressed" or "not pressed" on a filter.
- **Removable:** the Label is read as text. The `xmark` is the one Tab stop, named "ลบ" and the Label ("ลบ กองทุนหุ้น"). Its tap area is at least 44 × 44 pt on iOS and 48 × 48 dp on Android.
- After a tag is removed, move the focus to the next one, or to the field that adds them.

## Example

One way to write it, not the only one.

```html
<div role="group" aria-label="ประเภทกองทุน">
  <button type="button" class="tag tag--white-secondary" aria-pressed="true"><span aria-hidden="true">check</span> หุ้นไทย</button>
  <button type="button" class="tag tag--white-secondary" aria-pressed="false">ตราสารหนี้</button>
</div>
```

## Check your build

- [ ] Every color comes from a token, with no hex in the component.
- [ ] A selected tag has the check and the thicker ring.
- [ ] Selecting doesn't move the ring outward or change the height.
- [ ] A group wraps on a narrow screen, and no tag is stretched.
- [ ] Every tag and every remove can be reached and used by keyboard, and you can see where the focus is.
- [ ] With text at 200%, no Label is cut at the top or bottom.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--tag-white-primary-background` | `Tag/White/Primary/background` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` |
| `--tag-white-primary-background-disabled` | `Tag/White/Primary/background-disabled` | Navy/5 `#f2f3f4` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` |
| `--tag-white-primary-background-hover` | `Tag/White/Primary/background-hover` | Navy/35 `#a6aeb5` | Navy/35 `#a6aeb5` | Navy/35 `#a6aeb5` | Navy/35 `#a6aeb5` |
| `--tag-white-primary-border` | `Tag/White/Primary/border` | Grey/100 `#000000` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` |
| `--tag-white-primary-border-disabled` | `Tag/White/Primary/border-disabled` | Tag/White/Primary/background-disabled `#f2f3f4` | Tag/White/Primary/background-disabled `#a6bfcc1f` | Tag/White/Primary/background-disabled `#a6bfcc1f` | Tag/White/Primary/background-disabled `#a6bfcc1f` |
| `--tag-white-primary-color` | `Tag/White/Primary/color` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` |
| `--tag-white-primary-color-disabled` | `Tag/White/Primary/color-disabled` | text-disabled `#00000073` | text-disabled `#ffffff73` | text-disabled `#ffffff73` | text-disabled `#ffffff73` |
| `--tag-white-secondary-background` | `Tag/White/Secondary/background` | Navy/5 `#f2f3f4` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` |
| `--tag-white-secondary-background-disabled` | `Tag/White/Secondary/background-disabled` | Navy/5 `#f2f3f4` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` |
| `--tag-white-secondary-background-hover` | `Tag/White/Secondary/background-hover` | Navy/10 `#e6e8ea` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` |
| `--tag-white-secondary-border` | `Tag/White/Secondary/border` | Tag/White/Secondary/color `#01172b` | Tag/White/Secondary/color `#ffffff` | Tag/White/Secondary/color `#ffffff` | Tag/White/Secondary/color `#ffffff` |
| `--tag-white-secondary-border-disabled` | `Tag/White/Secondary/border-disabled` | Tag/White/Secondary/background-disabled `#f2f3f4` | Tag/White/Secondary/background-disabled `#a6bfcc1f` | Tag/White/Secondary/background-disabled `#a6bfcc1f` | Tag/White/Secondary/background-disabled `#a6bfcc1f` |
| `--tag-white-secondary-color` | `Tag/White/Secondary/color` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--tag-white-secondary-color-disabled` | `Tag/White/Secondary/color-disabled` | text-disabled `#00000073` | text-disabled `#ffffff73` | text-disabled `#ffffff73` | text-disabled `#ffffff73` |
| `--tag-white-tertiary-background` | `Tag/White/Tertiary/background` | Navy/0A `#01172b00` | Navy/0A `#01172b00` | Navy/0A `#01172b00` | Navy/0A `#01172b00` |
| `--tag-white-tertiary-background-disabled` | `Tag/White/Tertiary/background-disabled` | White/0 `#ffffff00` | White/0 `#ffffff00` | White/0 `#ffffff00` | White/0 `#ffffff00` |
| `--tag-white-tertiary-background-hover` | `Tag/White/Tertiary/background-hover` | Navy/10 `#e6e8ea` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` |
| `--tag-white-tertiary-border` | `Tag/White/Tertiary/border` | Navy/15 `#d9dcdf` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` |
| `--tag-white-tertiary-border-disabled` | `Tag/White/Tertiary/border-disabled` | Navy/10 `#e6e8ea` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` | Light Grey/18A `#a6bfcc2e` |
| `--tag-white-tertiary-color` | `Tag/White/Tertiary/color` | Navy/65 `#5a6875` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--tag-white-tertiary-color-disabled` | `Tag/White/Tertiary/color-disabled` | text-disabled `#00000073` | text-disabled `#ffffff73` | text-disabled `#ffffff73` | text-disabled `#ffffff73` |

## Open questions

1. **Touch target.** The design sets no tap area for the tag itself. This draft extends it to 48 high where no other tag is near, and to half the gap between rows where one is.
2. **Large text.** The design's height is fixed, so large text spills out. This draft treats the height as a minimum, and lets the tag grow.
3. **One of a row.** The design calls every tag a button. This draft keeps `aria-pressed` for a row where one is always on; radio buttons would also fit.
4. **Motion.** The design names none. This draft uses the Button's change of color, 70 ms.
