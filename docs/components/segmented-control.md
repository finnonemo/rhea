# Segmented control

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Segmented control switches between two to five views or filters of the same content, one at a time, in a fixed row of equal-width segments (Base; Carbon, Overview; HIG). Exactly one segment is selected, and the content below changes in place: the user stays on the same screen and the content of one segment often appears in another (Base, Segmented control versus tabs). Two sets carry it: `Segmented control`, whose Slot `Segments` holds the segments, and the private `_Segmented control item`, one segment. Its axes are `Size`, `State`, `Floating` and `iOS`.

## When to use

- **To switch the unit, period or presentation of one view**: a list or a map, `บาท · หน่วย`, the chart's period (Base, Use cases; Carbon, When to use).
- **To filter one view** with two to five options that fit one fixed row: `ทั้งหมด · กองทุน · หุ้น` (Base, Filter a view; Carbon's All, Read and Unread).
- **Two closely related views of one object**, such as a plan's ภาพรวม and ปรับพอร์ต: `Floating=True` over its scrolling content.
- **In a form, a short choice that sets how a field reads**: the unit above an amount, `บาท · หน่วย` (Base, Make a single selection). The answer itself is Radio or Select.

## When not to use

- **Separate sections of a page or the app**: [Tabs](tabs.md) for a page's sections, the [Tab Bar](tab-bar.md) for the app's destinations. Tabs move to other content; a Segmented control changes the view in place (Base, Segmented control versus tabs; Carbon, Distinct content areas; HIG).
- **Yes or no, on or off**: a [Toggle](toggle.md) (Base, Not for yes or no options; Carbon, Binary actions).
- **More than five options, or labels that don't fit one line**: a Tabs Pill row for a filter, [Radio](radio.md) or [Select](select.md) for a choice in a form (Base, Segmented control versus button group; HIG).
- **Actions**: a segment selects a view and never runs a command such as ซื้อ or ขาย. Actions are [Buttons](button.md) (HIG, Keep control types consistent).

- **Do**: a fund's sections: Tabs, under the Toolbar.
- **Don't**: a Segmented control for separate sections of a page.

- **Do**: an on or off setting: a Toggle.
- **Don't**: a Segmented control for yes or no, on or off.

- **Do**: more than five filters: a Tabs Pill row that scrolls.
- **Don't**: six segments squeezed into one row.

- **Do**: a short choice that sets how a field reads: บาท or หน่วย above the amount.
- **Don't**: options too long for one line: Radio buttons or a Select.

## Anatomy

A Segmented control is a row of at least two segments, one of them selected (Base, Anatomy; Carbon, Anatomy).

1. **Track**: the `Container`. On `Floating=False` it has no fill; Its Root is the 48 hit target (56 on Large).
2. **Selected segment**: exactly one. It slides to the newly selected segment (Motion).
3. **Segment**: a `_Segmented control item` in the Slot, as wide as the track's share; segments touch, with no gap.
4. **Label**: required, text only, one line at standard sizes (Content).

Two looks on each `Floating` value, by `iOS`:

- **`Floating=False`**, the control in the page: no track; the selected segment takes Button secondary's grey and its label `text-primary`.
- **`Floating=True`**, over scrolling content: `iOS=False` is Uber Base's look, a `button-secondary` track raised by `Elevation/Button inverse` with a white, outlined selected tile.

## Placement

- **The first part of the content it switches**: at the top of that content, in the page component, above what it changes (Base, Breakpoints; Carbon, Placement).
- **Full width on a phone**, that content's width inside the 16 margins (Base: the main content's width, or smaller). Never flush to a container's edge (Carbon, Alignment).
- **Under Tabs**: inside a tab's content, a Segmented control sits under the Tabs bar and switches only that tab's content; never above the Tabs (Carbon, When not to use).
- **On Regular width and wider**: it may be narrower than the content, its leading edge on the content's leading edge; never centred in the content (Carbon, Placement; Base, Breakpoints).
- **Floating**: a `Floating=True` control is the one exception. It sits absolute in the template's Content Area, after the page component, centred, 16 above the Area's bottom edge, fixed while the content scrolls. A `Floating=False` control never floats: it has no track to lift it off the content.

- **Do**: at the top of the content it switches, full width inside the 16 margins.
- **Don't**: below the content it switches.

- **Do**: inside a tab's content, under the Tabs.
- **Don't**: above the Tabs, as if it switched between them.

- **Do**: over scrolling content: `Floating=True`, centred 16 above the bottom.
- **Don't**: `Floating=False` over content: it has no track to lift it off the list.

## Segments and Sizes

- **Two to five segments**, equal widths, one line each (Base, Anatomy; HIG, about five on iPhone). The widths are the track's less its padding, over the number of segments; Core has no intrinsic widths.
- **The period selector** is the one exception: nine Latin labels, `1D 1W 1M 3M 6M YTD 1Y 3Y MAX`, on `Size=Small`, at 375. The labels keep the market's Latin convention.
- **Sizes**: Medium 48 is the default; Small 36 for the period selector and dense rows; Large 56 with `Body/Body` labels. Every segment keeps a 48 target (56 on Large).
- **Slot content isn't pinned**: set each segment's `Size`, `Floating` and `iOS` to the control's, and `Selected` on one segment.

- **Caution**: only the period selector takes more than five: nine Latin labels on `Size=Small`, at 375.

| `Size` | Track | Label | Use for |
| --- | --- | --- | --- |
| Large | 56 | `Body/Body` | a control on its own, with room around it |
| Medium | 48 | `Body/Subheadline` | the default |
| Small | 36 | `Body/Subheadline` | the period selector; the Root still gives a 48 target |

## States

- **Selected**: exactly one segment, always; the first by default, chosen by what users need most and the same each time the screen opens. Selecting another deselects it; the tile slides to the new segment and the content below crossfades (Base, Behavior; Carbon, Default selection).
- **Hover and Pressed**: tint an unselected segment (`layer-hover-01`, `layer-active-01`).
- **Focus**: the 2 `Focus/focus` ring inside the segment on the keyboard's stop; arrow keys move between segments.
- **Disabled**: `State=Disabled` dims the whole control to 50%, while the view it switches can't change. Avoid disabling one segment: a view with nothing to show keeps its segment, and the view says why ([rule 6](../hierarchy.md)'s reason).
- **Skeleton**: `State=Skeleton` holds the control's place while the screen loads.
- **Large text**: at AX sizes a label wraps to two lines and is never cut with an ellipsis.

- **Do**: one segment selected, the first by default.
- **Don't**: no segment selected: the view below has nothing to show.

- **Do**: at AX sizes a label wraps to two lines, never cut with an ellipsis.

## Content

What a segment's Label says. Uber Base's page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | One or two words: a noun for the view the segment shows, not a verb | ทั้งหมด | ดูทั้งหมด | A segment changes the view; a verb reads as a button that does something (Carbon; HIG) |
| Label | Short enough to fit one line at standard sizes, and close in length to the others | รายปี | ผลตอบแทนย้อนหลังรายปี | The segments are equal widths: a long label wraps or crowds its neighbours (HIG; Carbon, two to three words) |
| Label | Periods keep the market's Latin abbreviations | 1Y | 1 ปี | Nine Thai labels don't fit at 375, and the abbreviations are the market's convention |

- No introductory text is needed above a control whose labels name its views (HIG); a form's choice keeps the field title it sets.
- Base's and Carbon's sentence case and HIG's title case are English only: Thai has no case.
