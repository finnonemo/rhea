# Segmented control: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Segmented control, and what to write in it, is in its [usage page](../segmented-control.md).
> The tables are generated from the design's own values.

## Choose a Size and a look

| Need | Use |
|---|---|
| The usual control | `Size=Medium` |
| A control on its own, with room round it | `Size=Large` |
| A chart's period selector, or a dense row | `Size=Small` |
| A control in the page, at the top of what it switches | `Floating=False`: no track |
| Two views of one thing, over content that scrolls | `Floating=True`: a track that lifts off the content |

There are two looks: one for Android and web, and one for iOS. Mobile web on an iPhone takes the Android and web look.

## Anatomy

```
Control                the touch target, the width of its container
  Track                holds the segments; it has a fill only when Floating
    Segment × 2 to 5   equal widths, no gap; exactly one is selected
      Label            text only
```

A period selector may have nine short Latin labels (`1D 1W 1M 3M 6M YTD 1Y 3Y MAX`), on `Size=Small`.

## Color

![The control in the page and floating, in both looks, then disabled and as a skeleton, in Light and Dark, with their tokens](pictures/segmented-control-color.png)

**In the page** (`Floating=False`):

| Segment | Fill | Outline | Label, Android and web | Label, iOS |
| --- | --- | --- | --- | --- |
| **Selected, enabled** | `--button-secondary` | none | `--text-primary` | `--text-primary` |
| **Selected, hover** | `--button-secondary-hover` | none | `--text-primary` | `--text-primary` |
| **Selected, pressed** | `--button-secondary-active` | none | `--text-primary` | `--text-primary` |
| **Selected, focus** | `--button-secondary-hover` | `--focus` | `--text-primary` | `--text-primary` |
| **Selected, disabled** | `--button-disabled` | none | `--text-disabled` | `--text-disabled` |
| **Not selected, enabled** | none | none | `--text-secondary` | `--text-primary` |
| **Not selected, hover** | `--layer-hover-01` | none | `--text-primary` | `--text-primary` |
| **Not selected, pressed** | `--layer-active-01` | none | `--text-primary` | `--text-primary` |
| **Not selected, focus** | none | `--focus` | `--text-secondary` | `--text-primary` |
| **Not selected, disabled** | none | none | `--text-disabled` | `--text-disabled` |

- There is no track. The selected fill is faint against the page, so keep the label's colour too, and its weight on iOS: they also mark the selection.

**Floating** (`Floating=True`):

| Segment | Fill, Android and web | Outline, Android and web | Label, Android and web | Fill, iOS | Label, iOS |
| --- | --- | --- | --- | --- | --- |
| **Selected, enabled** | `--background-primary` | `--border-strong` | `--text-primary` | `--miscellaneous-segmented-control-selected` | `--text-primary` |
| **Selected, hover** | `--background-primary` | `--border-strong` | `--text-primary` | `--miscellaneous-segmented-control-selected` | `--text-primary` |
| **Selected, pressed** | `--background-primary` | `--border-strong` | `--text-primary` | `--miscellaneous-segmented-control-selected` | `--text-primary` |
| **Selected, focus** | `--background-primary` | `--focus` | `--text-primary` | `--miscellaneous-segmented-control-selected` | `--text-primary` |
| **Selected, disabled** | `--background-primary` | none | `--text-disabled` | `--button-disabled` | `--text-disabled` |
| **Not selected, enabled** | none | none | `--text-secondary` | none | `--text-primary` |
| **Not selected, hover** | `--layer-hover-01` | none | `--text-primary` | `--layer-hover-01` | `--text-primary` |
| **Not selected, pressed** | `--layer-active-01` | none | `--text-primary` | `--layer-active-01` | `--text-primary` |
| **Not selected, focus** | none | `--focus` | `--text-secondary` | none | `--text-primary` |
| **Not selected, disabled** | none | none | `--text-disabled` | none | `--text-disabled` |

- **Outline:** 2 wide, inside the segment, so it takes no room. The focus ring is the same.
- **Shadow of the selected segment, iOS:** `0 2px 20px rgb(0 0 0 / 6%)`, none when disabled.
- **Track, Android and web:** `--button-secondary` with a shadow, `0 4px 16px rgb(0 0 0 / 12%)`.
- **Track, iOS:** no fill. It is the system's Liquid Glass material.
- **Skeleton:** the track is filled with `--skeleton-background` and has no segments.
- **Disabled, the whole control:** keep the enabled colours and set the control to 50% opacity. The "disabled" rows in the tables are for one disabled segment only: don't use both.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Label** | Medium, Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Selected label, iOS** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Selected label, iOS** | Medium, Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The control at Large, Medium and Small: the track height, its padding, the segment height and padding, and the text style](pictures/segmented-control-size.png)

![The touch target at each Size: 56 on Large, 48 on Medium and Small](pictures/segmented-control-touch.png)

| Size | Track min height | Touch target | Track padding | Segment min height | Segment padding left, right |
| --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 56 | 4 `--spacing-02` | 48 `--sizing-control-medium` | 8 `--spacing-03` |
| **Medium** | 48 `--sizing-control-medium` | 48 | 6 | 36 `--sizing-control-small` | 8 `--spacing-03` |
| **Small** | 36 `--sizing-control-small` | 48 | 4 `--spacing-02` | 28 `--sizing-control-xsmall` | 2 `--spacing-01` |

| Look | Track radius | Segment radius |
| --- | --- | --- |
| **Android and web** | 12 `--radius-md` | 8 `--radius-sm` |
| **iOS** | round | round |

- In px, with the token's name in code where it has one.
- **Width:** the width of the content, inside the screen's 16 margins. Each segment gets the track's width less its padding, divided by the number of segments. On a wide screen it may be narrower, aligned with the content's leading edge, not centred.
- **Height:** a minimum. The segments grow together when a label wraps.
- A Small track is 36 high; the touch target round it is still 48.
- **Floating:** centred, 16 above the bottom of the content area, and it stays there while the content scrolls. Leave 80 at the foot of the content, so that the last row scrolls clear.

## States

![A selected and an unselected segment when enabled, hovered, pressed, focused and disabled, and a selected floating segment when enabled and focused, in Light and Dark](pictures/segmented-control-states.png)

| State | On the web | What happens |
|---|---|---|
| Selected | `aria-checked="true"` or `aria-selected="true"` | one segment, always |
| Hover | `:hover` | the segment's fill changes |
| Pressed | `:active` | the segment's fill changes |
| Focus | `:focus-visible` | a 2 ring in `--focus` just inside the segment |
| Disabled, whole control | `aria-disabled="true"` on the group and every segment | 50% opacity. Use it while the view it switches can't change |
| Skeleton | no text | the track stands in while the screen loads |

Avoid disabling one segment. A view with nothing to show keeps its segment, and the view says why.

## Behaviour

- A tap on a segment selects it and changes the content below. The user stays on the same screen. A tap on the selected segment does nothing.
- The first segment is selected by default, the same each time the screen opens.
- A segment switches a view or a filter. It never runs an action such as buy or sell.
- **Motion:** the selected fill slides to the new segment in 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion it fades across in 110 ms.
- **Haptic:** one selection tick when the selection moves.
- **Large text:** a label wraps to two lines and is never cut with an ellipsis. If a label would need a third line, show a Select in the control's place. The nine-label period selector becomes a Select from the `xxxLarge` text size.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `role="radiogroup"` with `role="radio"`; `tablist` with `tab` where it switches a panel below | `UISegmentedControl`, or `Picker` with the segmented style | `SingleChoiceSegmentedButtonRow`, each `Role.RadioButton` |
| Group name | `aria-label` or `aria-labelledby` | `accessibilityLabel` or its heading | the same |
| Segment name | its label | its label | its label |
| State | `aria-checked`, or `aria-selected` for tabs; `aria-disabled` | selected | selected |

- **What is read:** the label, the role, selected or not, and the position such as "2 of 3". The words are the screen reader's own.
- With tabs, point each one at its panel with `aria-controls`.

### Keyboard

The whole control is one stop for the Tab key: a roving `tabindex`, `0` on the selected segment and `-1` on the others.

| Key | What happens |
|---|---|
| Tab | enters the control at the selected segment |
| Shift + Tab | leaves it to the control before |
| Right or Left arrow | moves to the next or previous segment and selects it |
| Home, End | moves to the first or last segment and selects it |
| Space, Enter | selects the segment in focus |

The arrows go round from the last segment to the first, and skip a disabled one. Selecting as the focus moves, going round, and Home and End are this draft's answers. **Open questions 1 and 2**

## Example

One way to write it, not the only one.

```html
<div class="segmented" role="radiogroup" aria-label="ช่วงเวลา">
  <button type="button" role="radio" aria-checked="true" tabindex="0">รายวัน</button>
  <button type="button" role="radio" aria-checked="false" tabindex="-1">รายเดือน</button>
  <button type="button" role="radio" aria-checked="false" tabindex="-1">รายปี</button>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] Exactly one segment is selected, always.
- [ ] The segments are equal widths, whatever their labels.
- [ ] Tab stops once, and the arrows move and select inside.
- [ ] The ring shows for the keyboard and not for a mouse.
- [ ] With large text a Thai label wraps between words and nothing is cut.
- [ ] A floating control doesn't hide the last row.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--button-disabled` | `Button/button-disabled` | Navy/10A `#01172b1a` | Black/18A `#0000002e` | White/10A `#ffffff1a` | White/10A `#ffffff1a` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--button-secondary-active` | `Button/button-secondary-active` | Navy/15A `#01172b26` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--button-secondary-hover` | `Button/button-secondary-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--miscellaneous-segmented-control-selected` | `Miscellaneous/segmented-control-selected` | White/100 `#ffffff` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Selecting with the arrows.** The design says the arrows move between segments, not whether that selects. This draft selects as the focus moves. Where a view is slow to load, move the focus only and select with Space or Enter.
2. **The ends.** The design doesn't name Home, End or what happens at the last segment. This draft goes round.
