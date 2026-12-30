# Badge: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Badge, and what to count in it, is in its [usage page](../badge.md).
> The tables are generated from the design's own values.

A Badge says that something new waits behind the thing it sits on, its **host**: a tab, an avatar, an icon button or a list row. **It is not interactive.** The user taps the host, and the host's name tells a screen reader what the Badge means.

## Choose Count or Dot

| Need | Content |
|---|---|
| The user needs to know how many, such as unread messages | Count |
| Only that something is new matters | Dot |

- A [List item](list-item.md) takes the Dot only, as its Unread.
- A word such as "New" is not a Badge. Use a [Display tag](display-tag.md).

## Anatomy

```
Host                     takes the tap, the focus and the name
  Badge                  Container: a round pill, or a dot
    Number               Count only
```

## Color

![A Count and a Dot, in Light and Dark, with the tokens of the fill and the number](pictures/badge-color.png)

| Content | Looks like | Fill | Number |
| --- | --- | --- | --- |
| **Count** | a number in a round pill | `--miscellaneous-interactive` | `--text-inverse` |
| **Dot** | a small round dot | `--miscellaneous-interactive` | none |

A Badge has one color. It can't say success, warning or error.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Number** | Count | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that the number follows the reader's own size.

## Structure and size

![A Count with 1 digit, 2 digits and 99+, and a Dot, with the height, the side padding and the text style](pictures/badge-size.png)

| Content | Min width and height, px / rem | Padding left, right | Padding top, bottom | Radius |
| --- | --- | --- | --- | --- |
| **Count** | 20 / 1.25 | 4 `--spacing-02` | 0 `--spacing-00` | fully round |
| **Dot** | 8 `--spacing-03` | 0 `--spacing-00` | 0 `--spacing-00` | fully round |

- In px, with the token's name in code where it has one.
- A Count is a circle until its number needs more than 20, then a pill: 1 and 12 are circles, `99+` is a pill. Never fix or stretch its width.
- **Large text:** the Count's min size is one Footnote line, so set it in rem and it grows with the number. The Dot doesn't grow.

```css
.badge-count { box-sizing: border-box; display: inline-flex; align-items: center; justify-content: center;
  min-width: 1.25rem; min-height: 1.25rem; padding: 0 4px; border-radius: 9999px; white-space: nowrap; }
.badge-dot { width: 8px; height: 8px; border-radius: 50%; }
```

### The number

| The count | The Badge shows |
|---|---|
| 1 to 99 | the number |
| 100 or more | `99+` |
| 0, unknown or still loading | **no Badge** |

- Digits only: no word, unit, sign or thousands separator.
- It never wraps and is never cut with an ellipsis. Your code turns a big number into `99+`.

## Where it sits

![A Count and a Dot at the top end of an Avatar](pictures/badge-host-avatar.png)

![A Count after the Label of a tab](pictures/badge-host-tab.png)

| Host | Place |
|---|---|
| [Avatar](avatar.md) | top end, with a 1 ring in `--background-primary` around the Badge |
| [Tab](tabs.md) | after the Label |
| [Icon button](icon-button.md) | at the top end of the icon. **Open question 1** |
| [List item](list-item.md) | at the end of the row: a Dot |

Never show a Badge on its own, or on a disabled host. A Count on a small Avatar covers part of the initials. **Open question 2**

## Behaviour

- It has no tap, Hover, Pressed, Focus or Skeleton look.
- It follows the data. Decide what clears it, such as a visit to the page, before you ship it.
- It appears, changes and goes at once, with no motion.

## Accessibility

**Hide the Badge from a screen reader, and put its meaning in the host's name.** A number on an icon means nothing alone.

| | Web | iOS | Android |
|---|---|---|---|
| Badge | `aria-hidden="true"` | `accessibilityHidden` | `importantForAccessibility="no"` |
| Keyboard | none: Tab goes to the host | not focusable | not focusable |

| The host shows | Its name, for example |
|---|---|
| a Count of 3 | "Notifications, 3 new" |
| `99+` | "Notifications, more than 99 new" |
| a Dot | "Messages, new" |
| no Badge | "Notifications" |

| The screen reader | When |
|---|---|
| **Reads** the count or "new" | as part of the host's name, when the user reaches the host |
| **Says** the new name | politely, when the count changes while the screen is open, without moving the focus |
| **Says nothing** | about the Badge itself, its color, or a count of 0 |

On the web, a changed `aria-label` isn't announced. Keep a hidden element with `role="status"` on the page, and put the new words in it. Don't announce the counts that are there when the page first loads.

## Example

One way to write it, not the only one.

```html
<button type="button" class="icon-button" aria-label="การแจ้งเตือน, ใหม่ 3 รายการ">
  <span aria-hidden="true">bell</span>
  <span class="badge-count" aria-hidden="true">3</span>
</button>
<div role="status" class="visually-hidden"></div>
```

## Check your build

- [ ] Every color comes from a token, with no hex in the component.
- [ ] A screen reader reads one stop, the host, with the count or "new" in its name.
- [ ] At 0, while loading and on a disabled host, there is no Badge, and the name says nothing about it.
- [ ] 100 and more shows `99+` and is read as "more than 99".
- [ ] A count that changes is announced once, and the focus stays where it is.
- [ ] With text at 200%, the number is not cut, and a one-digit Count stays a circle.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |

## Open questions

1. **On an Icon button.** The design says the top end of the icon and gives no offset. This draft puts the Badge's center on the icon's top-end corner.
2. **A Count on an Avatar.** At 48 the design's Count covers part of the initials. This draft keeps the design's place. Use a Dot where the number doesn't matter.
