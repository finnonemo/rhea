# Tabs: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use Tabs, and what to write in them, is in its [usage page](../tabs.md).
> The tables are generated from the design's own values.

Tabs move between groups of related content on one screen, one group at a time.

## Choose Width and Style

| Need | Use |
|---|---|
| Sections of a page | Underline |
| A scrolling row that filters a list inside one section | Pill |
| Up to four short labels | Fixed: the tabs share the width equally |
| More tabs, longer labels, or a wide screen | Intrinsic: each tab fits its label, and the row scrolls |

- Pill is always Intrinsic. Underline comes in Medium only; Pill in Medium and Small.
- When one label doesn't fit whole on a 375 wide screen at the largest text size you support, use Intrinsic.
- To change the unit or period of one view, use a [Segmented control](segmented-control.md). For the app's main destinations, use a [Tab Bar](../tab-bar.md).

## Anatomy

```
Tabs                     the bar, full width
  Track                  Underline only: a line under the whole bar
  Tab                    two or more; at least 48 × 48, all of it takes the tap
    Icon                 optional, on every tab or on none
    Label                one line, never cut
    Badge                optional, a count
    Indicator            selected tab: a line (Underline) or a fill and outline (Pill)
Tab panel                the content of the selected tab
```

## Color

![One tab of each Style, unselected and selected, in Light and Dark, with the tokens of its fill, label and indicator](pictures/tabs-color.png)

**Underline**

| State | Selected | Fill | Label | Icon | Underline | Focus ring |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | no | none | `--text-secondary` | `--icon-secondary` | none | none |
| **Enabled** | yes | none | `--text-primary` | `--icon-primary` | `--border-strong` | none |
| **Active** | no | `--layer-active-01` | `--text-secondary` | `--icon-secondary` | none | none |
| **Active** | yes | `--layer-active-01` | `--text-primary` | `--icon-primary` | `--border-strong` | none |
| **Focus** | no | none | `--text-secondary` | `--icon-secondary` | none | `--focus` |
| **Focus** | yes | none | `--text-primary` | `--icon-primary` | `--border-strong` | `--focus` |
| **Disabled** | no | none | `--text-disabled` | `--icon-disabled` | none | none |
| **Disabled** | yes | none | `--text-disabled` | `--icon-disabled` | `--border-disabled` | none |

**Pill**

| State | Selected | Fill | Label | Icon | Outline | Focus ring |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | no | none | `--text-secondary` | `--icon-secondary` | none | none |
| **Enabled** | yes | `--button-secondary` | `--text-primary` | `--icon-primary` | `--border-strong` | none |
| **Active** | no | `--layer-active-01` | `--text-primary` | `--icon-primary` | none | none |
| **Active** | yes | `--button-secondary` | `--text-primary` | `--icon-primary` | `--border-strong` | none |
| **Focus** | no | none | `--text-secondary` | `--icon-secondary` | none | `--focus` |
| **Focus** | yes | `--button-secondary` | `--text-primary` | `--icon-primary` | `--border-strong` | `--focus` |
| **Disabled** | no | none | `--text-disabled` | `--icon-disabled` | none | none |
| **Disabled** | yes | `--button-disabled` | `--text-disabled` | `--icon-disabled` | `--border-disabled` | none |

- **none** is no fill or no line: the surface shows through. The bar has no fill.
- The track is 1 high in `--border-subtle`, across the full width of the bar, also past the last tab. The selected tab's line is 2 high and drawn over it.
- On a selected Pill the fill alone is faint, so the outline carries the state. Don't leave it out. It is 2 `--sizing-focus-ring` thick, inside the Pill's edge. On focus, the ring takes the edge and the outline sits just inside it.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- The weight stays Regular when selected, so tabs don't move.
- The icon is from Font Awesome Sharp Solid, 15, in the box of a 24 line. The count is a [Badge](../badge.md).

## Structure and size

![An Underline tab, a Medium and a Small Pill and an icon-only tab, with their height, padding, gap and text style](pictures/tabs-size.png)

![A Small Pill in a touch target 48 high, and the focus ring on an Underline tab and on a selected Pill](pictures/tabs-touch-and-focus.png)

| Style, Size | Min height | Padding left, right | Padding top, bottom | Gap | Icon only: min width | Radius |
| --- | --- | --- | --- | --- | --- | --- |
| **Underline, Medium** | 48 | 16 `--spacing-05` | 12 `--spacing-04` | 8 `--spacing-03` | 48 `--sizing-control-medium` | none |
| **Pill, Medium** | 48 | 24 `--spacing-06` | 0 `--spacing-00` | 8 `--spacing-03` | 48 `--sizing-control-medium` | round |
| **Pill, Small** | 36 | 16 `--spacing-05` | 0 `--spacing-00` | 8 `--spacing-03` | 36 `--sizing-control-small` | round |

| Bar | Gap between tabs | Padding left, right |
| --- | --- | --- |
| **Underline** | 0 `--spacing-00` | 0 `--spacing-00` |
| **Pill**, Medium and Small | 8 `--spacing-03` | 16 `--spacing-05` |

- In px, with the token's name in code where it has one. A Pill is fully round (`border-radius: 9999px`).
- The height is a minimum: the tab grows when the user enlarges text.
- Every tab takes a tap in at least 48 × 48, a Small Pill too.
- **Fixed:** the bar's width divided by the number of tabs, label centred. Nothing scrolls.
- **Intrinsic:** the last tab can scroll up to the trailing edge. On a wide screen, the first label lines up with the content's leading edge.
- Put the bar at the top of the content, under the toolbar, and keep it there while the content scrolls.

## States

![Underline and Pill tabs, unselected and selected, when enabled, pressed, focused and disabled, and loading, in Light and Dark](pictures/tabs-states.png)

| State | On the web | What happens |
|---|---|---|
| Selected | `aria-selected="true"` | exactly one tab, the first by default |
| Pressed | `:active` | the tab's fill changes, except on a selected Pill |
| Focus | `:focus-visible` | a 2 ring just inside the tab |
| Disabled | `aria-disabled="true"` | avoid it: keep the tab, and let its panel say why it has nothing |
| Skeleton | no text | a bar of 80 × 8 in `--skeleton-background` for the label, 24 × 8 for an icon-only tab; none is selected |

There is no Hover look.

## Behaviour

- A tap selects the tab and shows its panel. The user stays on the same screen.
- Where swiping the content is usual, a swipe moves to the next tab. The row stretches back at its ends.
- The selected tab stays selected when the user leaves the screen and comes back.
- A row that scrolls always shows the selected tab and the focused tab whole.
- The indicator slides to the new tab in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`, and the label colours change with it. With reduced motion, both change at once.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Bar | `role="tablist"` with an `aria-label` | | |
| Tab | `<button role="tab">` | a button, with the selected trait | a tab, as in `TabLayout` |
| Panel | `role="tabpanel"`, `aria-labelledby` its tab | | |
| Selected | `aria-selected`, and `aria-controls` the panel | Selected | Selected |
| Disabled | `aria-disabled="true"` | dimmed | disabled |
| Name | the Label | the Label | the Label |

### Keyboard

| Key | What it does |
|---|---|
| Tab | into the bar, on the selected tab; again, out of the bar to the panel |
| Left and Right Arrow | the previous or next tab; from the last it goes to the first |
| Home, End | the first, the last tab |
| Enter, Space | selects the focused tab |

- **One tab stop:** the selected tab has `tabindex="0"`, the others `-1`.
- **Arrow keys select at once** when the panel is ready. When it must load first, they only move the focus, and Enter or Space selects. **Open question 1**
- A panel with nothing to focus takes `tabindex="0"`, so the keyboard can reach and scroll it.
- The arrows can land on a disabled tab, so people learn it is there, but it can't be selected.
- **What is read:** the Label, "tab", its place ("2 of 3") and "selected". With a Badge, add the count in words: "ข้อความ, 3 ใหม่".
- **Icon only** shows no Label: give the tab its Label as `aria-label`, and hide the icon from a screen reader.

## Example

One way to write it, not the only one.

```html
<div class="tabs" role="tablist" aria-label="ข้อมูลกองทุน">
  <button type="button" role="tab" id="tab-overview" aria-selected="true" aria-controls="panel-overview">ภาพรวม</button>
  <button type="button" role="tab" id="tab-docs" aria-selected="false" aria-controls="panel-docs" tabindex="-1">เอกสาร</button>
</div>
<div role="tabpanel" id="panel-overview" aria-labelledby="tab-overview" tabindex="0">…</div>
<div role="tabpanel" id="panel-docs" aria-labelledby="tab-docs" tabindex="0" hidden>…</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] One tab is selected, never two and never none.
- [ ] Tab enters the bar once; the arrows move inside it.
- [ ] The ring shows for the keyboard and not for a mouse.
- [ ] A selected Pill has its outline.
- [ ] A long Thai label isn't cut: the row is Intrinsic and scrolls.
- [ ] A Small Pill takes a tap anywhere in 48 × 48.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-disabled` | `Border/border-disabled` | Navy/45A `#01172b73` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-disabled` | `Button/button-disabled` | Navy/10A `#01172b1a` | Black/18A `#0000002e` | White/10A `#ffffff1a` | White/10A `#ffffff1a` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **When the arrows select.** The design says the arrows move between tabs, not whether they also select. This draft selects at once when the panel is ready, and waits for Enter when it must load.
2. **Tabs that change the address.** When each tab is its own page, this draft uses links in a `<nav>` with `aria-current="page"`, the same look, and the Tab key moves between them.
3. **A mouse and a row that scrolls.** The design has no scroll buttons. This draft scrolls with the wheel or a drag, and adds none.
