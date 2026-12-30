# Divider: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Divider, and when space or a heading does the job, is in its [usage page](../divider.md).
> The tables are generated from the design's own values.

## Decorative line or separator

A Divider is **always decorative**, with either Inset. A screen reader skips it.

| The line | Build |
|---|---|
| sets two groups of different content apart | a Divider, hidden from the screen reader |
| is between the groups of a menu | the separator of [Menu](menu.md), with `role="separator"` |
| is under each row of a list | the row's own line, part of [List item](list-item.md) or [Checkbox](checkbox.md), not a Divider |
| is under an Accordion | the line of [Accordion](accordion.md), not a Divider of your own |
| can be dragged to resize a panel | not a Divider: this design has no such part |

If the user needs to know where a group starts, name the group with a [Section heading](section-heading.md). A line can't say that.

## Anatomy

```
Divider          as wide as its container
  Line           1 high, after the inset
```

It has no text, no icon and no state.

## Color

![A Divider with Inset None and one with Inset Start, in Light and Dark, with the token of the line](pictures/divider-color.png)

| Inset | Line |
| --- | --- |
| **None** | `--border-subtle` |
| **Start** | `--border-subtle` |

- The line is faint on purpose. It carries no meaning, so it has no contrast target.

## Structure and size

![A Divider with Inset None and one with Inset Start, with the width and height of the line and the space before it](pictures/divider-size.png)

| Inset | The line | Line height | Space before the line | Space after it |
| --- | --- | --- | --- | --- |
| **None** | runs from edge to edge | 1 | 0 `--spacing-00` | 0 |
| **Start** | starts in from the leading edge, and runs to the far edge | 1 | 16 `--spacing-05` | 0 |

- In px, with the token's name in code where it has one.
- **None** goes between groups. **Start** goes between the items of one group, and lines up with text that starts 16 in.
- The line is 1 px, pt or dp on every platform. Don't use a thinner device hairline.
- A Divider adds no space above or below. The layout that holds it sets the gap.
- Never put one after the last row or section of a page.
- It is horizontal only. There is no vertical Divider.

## Behaviour

It does nothing: no press, no focus, no motion.

- Draw the line with a top border, not a background, so that it stays in the system's high contrast colours. **Open question 1**

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<hr aria-hidden="true">`, or a `<div>` with no role | `.accessibilityHidden(true)` | a line with no semantics |
| Role, name, state | none | none | none |
| Focus | never | never | never |

- An `<hr>` is a separator to a screen reader unless you hide it.
- Don't give it a label.

## Example

One way to write it, not the only one.

```html
<hr class="divider" aria-hidden="true">
<hr class="divider divider-start" aria-hidden="true">
```

```css
.divider { margin: 0; border: 0; border-top: 1px solid var(--border-subtle); }
.divider-start { margin-inline-start: var(--spacing-05); }
```

## Check your build

- [ ] The colour comes from the token, with no hex in the component.
- [ ] A screen reader passes it without saying "separator".
- [ ] Tab never stops on it.
- [ ] Start begins 16 in and reaches the far edge.
- [ ] It stays 1 high when the user enlarges text.
- [ ] No line sits between two rows that draw their own, or under the last section.
- [ ] It shows in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |

## Open questions

The proposal is this draft's. It needs the design owner's word.

1. **High contrast.** The design doesn't say whether the line stays in a system high contrast mode. Proposed, as above: it stays.
