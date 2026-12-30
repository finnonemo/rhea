# Display tag: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Display tag, and what to write in it, is in its usage page.
> The tables are generated from the design's own values.

A Display tag is a word or two that labels an item: a status, a category or a property. **It is not interactive.** It takes no tap and no focus. A tag that the user taps is a [Selection tag](selection-tag.md).

## Choose a Hierarchy, Color and Size

| Need | Hierarchy |
|---|---|
| A status that must be seen at a glance. At most one on each row or card | Primary |
| Properties of an item, in a group. The usual choice | Secondary |
| The quietest facts, beside Secondary tags | Tertiary |

- Color groups tags into categories. It has no meaning of its own: the Label must say everything.
- Use one Size in a group.

## Anatomy

```
Display tag              hugs its words, never stretched
  Leading icon           optional
  Label                  one line
  Trailing icon          optional
```

## Color

![Primary, Secondary and Tertiary tags of the Green color, enabled and disabled, in Light and Dark, with the tokens of the fill, the label, the icon and the outline](pictures/display-tag-color.png)

The table is for Green.

| Hierarchy | State | Fill | Label | Icons | Outline |
| --- | --- | --- | --- | --- | --- |
| **Primary** | Enabled | `--tag-green-primary-background` | `--tag-green-primary-color` | `--tag-green-primary-color` | none |
| **Primary** | Disabled | `--tag-green-primary-background-disabled` | `--text-disabled` | `--icon-disabled` | none |
| **Secondary** | Enabled | `--tag-green-secondary-background` | `--tag-green-secondary-color` | `--tag-green-secondary-color` | none |
| **Secondary** | Disabled | `--tag-green-secondary-background-disabled` | `--text-disabled` | `--icon-disabled` | none |
| **Tertiary** | Enabled | `--tag-green-tertiary-background` | `--tag-green-tertiary-color` | `--tag-green-tertiary-color` | `--tag-green-tertiary-border` |
| **Tertiary** | Disabled | `--tag-green-tertiary-background-disabled` | `--text-disabled` | `--icon-disabled` | `--tag-green-tertiary-border-disabled` |

- Only Tertiary has an outline, 1 `--sizing-stroke-default` thick, inside the tag. Its fill token is transparent.
- **Disabled** only says that the item the tag describes is unavailable. It looks the same on Primary and Secondary, so the words must say it too.
- Over an image, use Primary or Secondary. Tertiary has no fill to keep the Label apart from the picture.

### The ten colors

![Each of the ten colors as a Primary, a Secondary and a Tertiary tag, in Light and Dark](pictures/display-tag-palette.png)

| Color | Primary fill | Primary label | Secondary fill | Secondary label | Tertiary label | Tertiary outline |
| --- | --- | --- | --- | --- | --- | --- |
| **White** | `--tag-white-primary-background` | `--tag-white-primary-color` | `--tag-white-secondary-background` | `--tag-white-secondary-color` | `--tag-white-tertiary-color` | `--tag-white-tertiary-border` |
| **Yellow** | `--tag-yellow-primary-background` | `--tag-yellow-primary-color` | `--tag-yellow-secondary-background` | `--tag-yellow-secondary-color` | `--tag-yellow-tertiary-color` | `--tag-yellow-tertiary-border` |
| **Navy** | `--tag-navy-primary-background` | `--tag-navy-primary-color` | `--tag-navy-secondary-background` | `--tag-navy-secondary-color` | `--tag-navy-tertiary-color` | `--tag-navy-tertiary-border` |
| **Light Grey** | `--tag-light-grey-primary-background` | `--tag-light-grey-primary-color` | `--tag-light-grey-secondary-background` | `--tag-light-grey-secondary-color` | `--tag-light-grey-tertiary-color` | `--tag-light-grey-tertiary-border` |
| **Green** | `--tag-green-primary-background` | `--tag-green-primary-color` | `--tag-green-secondary-background` | `--tag-green-secondary-color` | `--tag-green-tertiary-color` | `--tag-green-tertiary-border` |
| **Blue** | `--tag-blue-primary-background` | `--tag-blue-primary-color` | `--tag-blue-secondary-background` | `--tag-blue-secondary-color` | `--tag-blue-tertiary-color` | `--tag-blue-tertiary-border` |
| **Purple** | `--tag-purple-primary-background` | `--tag-purple-primary-color` | `--tag-purple-secondary-background` | `--tag-purple-secondary-color` | `--tag-purple-tertiary-color` | `--tag-purple-tertiary-border` |
| **Red** | `--tag-red-primary-background` | `--tag-red-primary-color` | `--tag-red-secondary-background` | `--tag-red-secondary-color` | `--tag-red-tertiary-color` | `--tag-red-tertiary-border` |
| **Orange** | `--tag-orange-primary-background` | `--tag-orange-primary-color` | `--tag-orange-secondary-background` | `--tag-orange-secondary-color` | `--tag-orange-tertiary-color` | `--tag-orange-tertiary-border` |
| **Indigo** | `--tag-indigo-primary-background` | `--tag-indigo-primary-color` | `--tag-indigo-secondary-background` | `--tag-indigo-secondary-color` | `--tag-indigo-tertiary-color` | `--tag-indigo-tertiary-border` |

- The icons take the Label's token.
- When disabled, every color uses `--tag-<color>-<hierarchy>-background-disabled` for the fill and `--tag-<color>-tertiary-border-disabled` for Tertiary's outline, with the Label in `--text-disabled` and the icons in `--icon-disabled`.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Label** | Medium | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Label** | Small | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Label** | XSmall | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Icons are Font Awesome Sharp Solid, at the size in the table below.

## Structure and size

![Each size, with an icon and with the Label only: the height, the padding, the gap and the text style](pictures/display-tag-size.png)

| Size | Min height | Padding left, right | Padding top, bottom | Gap | Radius | Icon |
| --- | --- | --- | --- | --- | --- | --- |
| **Large** | 40 | 8 `--spacing-03` | 8 `--spacing-03` | 12 `--spacing-04` | 8 | 17 |
| **Medium** | 32 | 8 `--spacing-03` | 4 `--spacing-02` | 8 `--spacing-03` | 8 | 15 |
| **Small** | 24 | 6 | 2 `--spacing-01` | 4 `--spacing-02` | 4 | 13 |
| **XSmall** | 20 | 4 `--spacing-02` | 1 | 4 `--spacing-02` | 4 | 12 |

- In px, with the token's name in code where it has one.
- The height is a minimum: the tag grows when the user enlarges text.
- The width follows the words. Never fix it, and never stretch the tag.

### Long text

- A tag is always **one line**. It never wraps.
- Write 1 or 2 words. A tag that is wider than the room it has is cut at that edge with an ellipsis. **Open question 1**

```css
.tag { box-sizing: border-box; display: inline-flex; max-width: 100%; }
.tag-icon { flex-shrink: 0; }
.tag-label { min-width: 0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
```

The cut is only visual. A screen reader still reads the whole Label.

### Placement

- A group of tags wraps to the next row.
- A tag sits beside or under a title, or at the top of an image.
- Don't put a tag inside the text line of a [List item](list-item.md).

There is no tap target, no Hover, no Pressed, no Focus and no Skeleton look.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<span>`, with no role | static text, no button trait | plain text |
| Name | the Label text | the Label | the Label |
| Icons | `aria-hidden="true"` | hidden | hidden |
| Keyboard | none: Tab passes it | not focusable | not focusable |

| The screen reader | What |
|---|---|
| **Reads** | the Label, in reading order, with the content around it |
| **Says nothing** about | the icons, the color, the Hierarchy, the Size and Disabled |

- What a color or an icon shows must also be in words. "High risk" says it; a red "Fund A" doesn't.
- Where the Label alone isn't clear, add words that only a screen reader reads, for example "Order status:" before "Approved".
- Don't add `role="status"` to a tag. If a status changes while the screen is open, the screen decides what to announce. **Open question 2**

## Example

One way to write it, not the only one.

```html
<p class="fund-tags">
  <span class="tag tag--red-secondary"><span class="tag-label">เสี่ยงสูง</span></span>
  <span class="tag tag--blue-secondary"><span class="tag-label">ตราสารทุน</span></span>
</p>
```

## Check your build

- [ ] Every color comes from a token, with no hex in the component.
- [ ] Tab passes the tag, and nothing happens on a tap or a pointer over it.
- [ ] A screen reader reads the Label once, and no icon name.
- [ ] The tag says what it means with the colors taken away.
- [ ] A long Label stays on one line, is cut with an ellipsis, and is still read in full.
- [ ] With text at 200%, no Label is cut at the top or bottom.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--tag-blue-primary-background` | `Tag/Blue/Primary/background` | Blue/155 `#006d97` | Blue/155 `#006d97` | Blue/155 `#006d97` | Blue/155 `#006d97` |
| `--tag-blue-primary-color` | `Tag/Blue/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-blue-secondary-background` | `Tag/Blue/Secondary/background` | Blue/5 `#f6fdff` | Blue/12A `#50cfff1f` | Blue/12A `#50cfff1f` | Blue/12A `#50cfff1f` |
| `--tag-blue-secondary-color` | `Tag/Blue/Secondary/color` | Blue/155 `#006d97` | Blue/60 `#96e2ff` | Blue/120 `#0dbdff` | Blue/120 `#0dbdff` |
| `--tag-blue-tertiary-border` | `Tag/Blue/Tertiary/border` | Blue/15 `#e5f8ff` | Blue/25A `#50cfff40` | Blue/25A `#50cfff40` | Blue/25A `#50cfff40` |
| `--tag-blue-tertiary-color` | `Tag/Blue/Tertiary/color` | Blue/155 `#006d97` | Blue/60 `#96e2ff` | Blue/120 `#0dbdff` | Blue/120 `#0dbdff` |
| `--tag-green-primary-background` | `Tag/Green/Primary/background` | Green/150 `#007435` | Green/150 `#007435` | Green/150 `#007435` | Green/150 `#007435` |
| `--tag-green-primary-background-disabled` | `Tag/Green/Primary/background-disabled` | Green/5 `#f2fef8` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` |
| `--tag-green-primary-color` | `Tag/Green/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-green-secondary-background` | `Tag/Green/Secondary/background` | Green/5 `#f2fef8` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` |
| `--tag-green-secondary-background-disabled` | `Tag/Green/Secondary/background-disabled` | Green/5 `#f2fef8` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` | Green/12A `#00e76b1f` |
| `--tag-green-secondary-color` | `Tag/Green/Secondary/color` | Green/150 `#007435` | Green/65 `#59ef9f` | Green/110 `#00d060` | Green/110 `#00d060` |
| `--tag-green-tertiary-background` | `Tag/Green/Tertiary/background` | Green/0A `#00e76b00` | Green/0A `#00e76b00` | Green/0A `#00e76b00` | Green/0A `#00e76b00` |
| `--tag-green-tertiary-background-disabled` | `Tag/Green/Tertiary/background-disabled` | Green/0A `#00e76b00` | Green/0A `#00e76b00` | Green/0A `#00e76b00` | Green/0A `#00e76b00` |
| `--tag-green-tertiary-border` | `Tag/Green/Tertiary/border` | Green/15 `#d9fbe9` | Green/25A `#00e76b40` | Green/25A `#00e76b40` | Green/25A `#00e76b40` |
| `--tag-green-tertiary-border-disabled` | `Tag/Green/Tertiary/border-disabled` | Green/10 `#e6fdf0` | Green/18A `#00e76b2e` | Green/18A `#00e76b2e` | Green/18A `#00e76b2e` |
| `--tag-green-tertiary-color` | `Tag/Green/Tertiary/color` | Green/150 `#007435` | Green/65 `#59ef9f` | Green/110 `#00d060` | Green/110 `#00d060` |
| `--tag-indigo-primary-background` | `Tag/Indigo/Primary/background` | Indigo/85 `#3b3aeb` | Indigo/85 `#3b3aeb` | Indigo/85 `#3b3aeb` | Indigo/85 `#3b3aeb` |
| `--tag-indigo-primary-color` | `Tag/Indigo/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-indigo-secondary-background` | `Tag/Indigo/Secondary/background` | Indigo/5 `#f3f3fe` | Indigo/20A `#1817e733` | Indigo/20A `#1817e733` | Indigo/20A `#1817e733` |
| `--tag-indigo-secondary-color` | `Tag/Indigo/Secondary/color` | Indigo/85 `#3b3aeb` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/45 `#9797f4` |
| `--tag-indigo-tertiary-border` | `Tag/Indigo/Tertiary/border` | Indigo/15 `#dcdcfb` | Indigo/40A `#1817e766` | Indigo/40A `#1817e766` | Indigo/40A `#1817e766` |
| `--tag-indigo-tertiary-color` | `Tag/Indigo/Tertiary/color` | Indigo/85 `#3b3aeb` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/45 `#9797f4` |
| `--tag-light-grey-primary-background` | `Tag/Light Grey/Primary/background` | Light Grey/150 `#436476` | Light Grey/150 `#436476` | Light Grey/150 `#436476` | Light Grey/150 `#436476` |
| `--tag-light-grey-primary-color` | `Tag/Light Grey/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-light-grey-secondary-background` | `Tag/Light Grey/Secondary/background` | Grey/5 `#f2f2f7` | White/12A `#ffffff1f` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--tag-light-grey-secondary-color` | `Tag/Light Grey/Secondary/color` | Light Grey/150 `#436476` | Light Grey/30 `#e4ecf0` | Light Grey/75 `#bccfd9` | Light Grey/75 `#bccfd9` |
| `--tag-light-grey-tertiary-border` | `Tag/Light Grey/Tertiary/border` | Grey/15 `#d9d9de` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--tag-light-grey-tertiary-color` | `Tag/Light Grey/Tertiary/color` | Light Grey/150 `#436476` | Light Grey/30 `#e4ecf0` | Light Grey/75 `#bccfd9` | Light Grey/75 `#bccfd9` |
| `--tag-navy-primary-background` | `Tag/Navy/Primary/background` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` |
| `--tag-navy-primary-color` | `Tag/Navy/Primary/color` | Navy/10 `#e6e8ea` | Navy/10 `#e6e8ea` | Navy/10 `#e6e8ea` | Navy/10 `#e6e8ea` |
| `--tag-navy-secondary-background` | `Tag/Navy/Secondary/background` | Navy/5 `#f2f3f4` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` |
| `--tag-navy-secondary-color` | `Tag/Navy/Secondary/color` | Navy/160 `#000911` | Navy/15 `#d9dcdf` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` |
| `--tag-navy-tertiary-border` | `Tag/Navy/Tertiary/border` | Navy/15 `#d9dcdf` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` |
| `--tag-navy-tertiary-color` | `Tag/Navy/Tertiary/color` | Navy/150 `#000b16` | Navy/15 `#d9dcdf` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` |
| `--tag-orange-primary-background` | `Tag/Orange/Primary/background` | Orange/130 `#ae450a` | Orange/130 `#ae450a` | Orange/130 `#ae450a` | Orange/130 `#ae450a` |
| `--tag-orange-primary-color` | `Tag/Orange/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-orange-secondary-background` | `Tag/Orange/Secondary/background` | Orange/5 `#fef7f3` | Orange/12A `#f264141f` | Orange/12A `#f264141f` | Orange/12A `#f264141f` |
| `--tag-orange-secondary-color` | `Tag/Orange/Secondary/color` | Orange/130 `#ae450a` | Orange/45 `#f9b995` | Orange/75 `#f58b4f` | Orange/75 `#f58b4f` |
| `--tag-orange-tertiary-border` | `Tag/Orange/Tertiary/border` | Orange/15 `#fde8dc` | Orange/25A `#f2641440` | Orange/25A `#f2641440` | Orange/25A `#f2641440` |
| `--tag-orange-tertiary-color` | `Tag/Orange/Tertiary/color` | Orange/130 `#ae450a` | Orange/45 `#f9b995` | Orange/75 `#f58b4f` | Orange/75 `#f58b4f` |
| `--tag-purple-primary-background` | `Tag/Purple/Primary/background` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` |
| `--tag-purple-primary-color` | `Tag/Purple/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-purple-secondary-background` | `Tag/Purple/Secondary/background` | Purple/5 `#fbf6fc` | Purple/12A `#aa46c31f` | Purple/12A `#aa46c31f` | Purple/12A `#aa46c31f` |
| `--tag-purple-secondary-color` | `Tag/Purple/Secondary/color` | Purple/120 `#8a34a0` | Purple/40 `#ddb5e7` | Purple/60 `#cc90db` | Purple/60 `#cc90db` |
| `--tag-purple-tertiary-border` | `Tag/Purple/Tertiary/border` | Purple/15 `#f2e3f6` | Purple/25A `#aa46c340` | Purple/25A `#aa46c340` | Purple/25A `#aa46c340` |
| `--tag-purple-tertiary-color` | `Tag/Purple/Tertiary/color` | Purple/120 `#8a34a0` | Purple/40 `#ddb5e7` | Purple/60 `#cc90db` | Purple/60 `#cc90db` |
| `--tag-red-primary-background` | `Tag/Red/Primary/background` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` |
| `--tag-red-primary-color` | `Tag/Red/Primary/color` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` | text-on-color `#ffffff` |
| `--tag-red-secondary-background` | `Tag/Red/Secondary/background` | Red/5 `#fff5f5` | Red/12A `#f732321f` | Red/12A `#f732321f` | Red/12A `#f732321f` |
| `--tag-red-secondary-color` | `Tag/Red/Secondary/color` | Red/135 `#ba0707` | Red/40 `#fcadad` | Red/70 `#f97070` | Red/70 `#f97070` |
| `--tag-red-tertiary-border` | `Tag/Red/Tertiary/border` | Red/15 `#fee0e0` | Red/25A `#f7323240` | Red/25A `#f7323240` | Red/25A `#f7323240` |
| `--tag-red-tertiary-color` | `Tag/Red/Tertiary/color` | Red/135 `#ba0707` | Red/40 `#fcadad` | Red/70 `#f97070` | Red/70 `#f97070` |
| `--tag-white-primary-background` | `Tag/White/Primary/background` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` | Navy/25 `#c0c5ca` |
| `--tag-white-primary-color` | `Tag/White/Primary/color` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` | Navy/100 `#01172b` |
| `--tag-white-secondary-background` | `Tag/White/Secondary/background` | Navy/5 `#f2f3f4` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` | Light Grey/12A `#a6bfcc1f` |
| `--tag-white-secondary-color` | `Tag/White/Secondary/color` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--tag-white-tertiary-border` | `Tag/White/Tertiary/border` | Navy/15 `#d9dcdf` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` | Light Grey/25A `#a6bfcc40` |
| `--tag-white-tertiary-color` | `Tag/White/Tertiary/color` | Navy/65 `#5a6875` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--tag-yellow-primary-background` | `Tag/Yellow/Primary/background` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` |
| `--tag-yellow-primary-color` | `Tag/Yellow/Primary/color` | Yellow/185 `#2b2d01` | Yellow/185 `#2b2d01` | Yellow/185 `#2b2d01` | Yellow/185 `#2b2d01` |
| `--tag-yellow-secondary-background` | `Tag/Yellow/Secondary/background` | Yellow/5 `#fefff5` | Yellow/12A `#f2f93c1f` | Yellow/12A `#f2f93c1f` | Yellow/12A `#f2f93c1f` |
| `--tag-yellow-secondary-color` | `Tag/Yellow/Secondary/color` | Yellow/160 `#747804` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` |
| `--tag-yellow-tertiary-border` | `Tag/Yellow/Tertiary/border` | Yellow/15 `#fdfee2` | Yellow/25A `#f2f93c40` | Yellow/25A `#f2f93c40` | Yellow/25A `#f2f93c40` |
| `--tag-yellow-tertiary-color` | `Tag/Yellow/Tertiary/color` | Yellow/185 `#2b2d01` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` | Yellow/100 `#f2f93c` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |

## Open questions

1. **Long text.** The design says a tag is one line and is cut at the edge of the layout, and sets no way to cut it. This draft cuts at the end with an ellipsis, with no tooltip.
2. **A status that changes.** The design doesn't say if a new status is announced. This draft leaves that to the screen.
