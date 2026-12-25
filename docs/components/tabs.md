# Tabs

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

Tabs move between groups of related content on one screen, one group at a time (Base; Carbon). The groups are peers at the same level of the app (Base, Principles), and a tab changes the view below it without leaving the screen. Two sets carry it: `Tabs`, the bar, whose Slot holds the tabs, and `_Tab`, one tab. Its axes are `Width` (Fixed, Intrinsic), `Style` (Underline, Pill) and the Pill's `Size`.

## When to use

- To split one screen's content into peer sections the user moves between: a fund's ภาพรวม, ผลการดำเนินงาน and เอกสาร (Base, Usage; Carbon, When to use).
- Underline for those sections; a Pill row to filter a list in a scrolling row of categories.

## When not to use

- **Switching the unit, period or presentation of one view** (`บาท` · `หน่วย`, `1D` … `MAX`): a [Segmented control](segmented-control.md), for two to five views of one thing (Carbon: a content switcher).
- **The app's top-level destinations**: the [Tab Bar](tab-bar.md) (HIG's tab bar).
- **A step-by-step flow**: [Progress steps](progress-steps.md). Tabs don't order their content (Carbon).
- **Content the user has to compare** across groups: put it on one view. Tabs make them tap back and forth (Carbon).

- **Do**: a Segmented control to switch the unit of one figure.
- **Don't**: Tabs for two views of the same content.

## Anatomy

A Tabs bar is a track with at least two tabs on it; each tab is a label with an optional icon and badge, and the selected one carries the indicator (Base, Anatomy; Carbon, Formatting).

1. **Track**: the 1 px `border-subtle` line under the bar, at the container's full width. Pill has none.
2. **Tab**: a `_Tab` in the Slot; its Root is the 48 hit target.
3. **Icon**: optional, before the Label (Base, Leading icons).
4. **Label**: required, one line, never cut (Content).
5. **Badge**: optional, after the Label, for a count of what's new.
6. **Indicator**: on Underline, the 2 px `Line` under the selected tab; on Pill, the selected pill's 2 px `border-strong` outline over its fill. It slides to a newly selected tab (Motion).

## Placement

- At the top of the content, under the Toolbar - Top, above what the tabs switch; pinned under the Toolbar while the content scrolls (Base, Breakpoints).
- Full width on a phone, the track separating the bar from the content.
- Never at the bottom as the app's main destinations: that is the Tab Bar.

- **Do**: at the top of the content, under the Toolbar, pinned while the content scrolls.
- **Don't**: Tabs at the bottom for the app's main destinations.

On Regular width and wider: Intrinsic tabs, the track still at the container's full width, and the first label on the content's leading edge (Base, Wide; Carbon, Alignment). A Fixed row stretched across a wide screen spreads its labels apart.

- **Do**: Intrinsic tabs, the first label on the content's edge.
- **Don't**: Fixed tabs stretched across a wide screen.

## Width

Base's two widths, our `Width` axis (Base, Width; Specs).

- **Fixed**: the bar's width divided by the number of tabs; nothing scrolls. At most four tabs on a phone, each label whole. When one label doesn't fit at 375, in Thai, at the largest text size the screen supports, use Intrinsic.
- **Intrinsic**: each tab is its label plus 16 on either side, and the row scrolls on its own when the tabs don't fit; the last tab scrolls up to the trailing edge (Base, Horizontal scroll). For many tabs or long labels, and on wide screens.

- **Do**: up to four short labels, each one whole.
- **Don't**: five fixed tabs, whose labels run into each other and are cut.

- **Do**: many or long labels on Intrinsic; the row scrolls past the edge.
- **Don't**: a label cut to fit.

## Style and Sizes

- **Underline** for a page's sections, Medium (48) only.
- **Pill** for a scrolling row that filters the content inside one section, Intrinsic only, inset 16 from the screen's edges. Medium 48 or Small 36; Small for a second, denser row.
- One Underline row per screen: a second row of sections under the first is a Pill row or a new screen.

- **Do**: Underline for the page's sections; a Pill row filters the list inside one.
- **Don't**: two Underline rows.

| Style · `Size` | Height | Use for |
| --- | --- | --- |
| Underline · Medium | 48 | a page's sections |
| Pill · Medium | 48 | a filter row on its own |
| Pill · Small | 36 | a second, denser filter row; the Root still gives a 48 target |

## Icons and Badge

- **Icon**: on every tab of a row, or on none. It leads the Label (Base, Leading icons). Turn it on per tab in the Slot (`Icon`).
- **Badge**: a count of what's new in that tab's content, after the Label (`Badge`). The Label never carries the count (Content).
- **Icon only** (`Type=Icon only`): only for icons everyone knows, such as a line and a candlestick chart; each tab's square is 48 × 48. Set each tab's Label anyway: it is hidden but names the tab for assistive tech (Carbon, Icon-only tabs).

- **Do**: an icon on every tab, or on none; a Badge counts what's new.
- **Don't**: an icon on one tab only.

- **Do**: icon only for icons everyone knows, each tab keeping its Label as its name.
- **Don't**: icons for sections nobody can name at a glance.

## States

- **Selected**: exactly one tab, the first by default. Selecting another deselects it, and a tab stays selected when the user leaves the screen and comes back (Base, Principles; Carbon, States).
- **A selected Pill** has a 2 px outline as well as its fill, so it doesn't rely on colour. On Focus the ring takes the pill's edge and the outline sits inside it.
- **Moving between tabs**: tap a tab or swipe the content; the indicator slides, and the row rubber-bands at its ends (Base, Behavior).
- **Focus**: the 2 px `Focus/focus` ring inside the tab on the keyboard's stop; arrow keys move between tabs.
- **Skeleton**: the tabs hold their place, unselected, while the screen loads.
- **Disabled**: avoid it. A section the user can't open yet keeps its tab, and its content says why ([rule 6](../hierarchy.md)'s reason).

- **Do**: one tab selected, the first by default.
- **Don't**: two tabs selected at once.

## Content

What a tab's Label says.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | One or two words that name the view the tab shows | ภาพรวม | ภาพรวมพอร์ตการลงทุน | A short label is scanned at a glance and fits whole; a tab's label is never cut (Carbon; Base) |
| Label | A noun for the content, not a verb | เอกสาร | ดาวน์โหลดเอกสาร | A tab changes the view; it does nothing else (Carbon: the label says which view the user will see) |
| Label | No count or figure in the Label: the count is the tab's Badge | แจ้งเตือน | แจ้งเตือน (3) | The Badge is drawn and read out as a count; a figure in the text changes the tab's width as it changes |

- Base's and Carbon's sentence case is English only: Thai has no case.
