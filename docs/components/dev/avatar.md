# Avatar: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use an Avatar is in its [usage page](../avatar.md).
> The tables are generated from the design's own values.

An Avatar is a person's photo, initials or an icon in a circle. **It is not interactive.** Where a tap is needed, its host takes it: a list row or an [Icon button](icon-button.md).

## Choose what it shows

| You have | Show |
|---|---|
| A photo | Image |
| No photo, but a name | Initials |
| Neither | Icon, `user` |
| A type or a step, not a person, such as an order type | Icon with Color Neutral and the type's own glyph |

## Anatomy

```
Avatar
  Circle                 clips what is in it
    Image, Initials or Icon
  Badge                  optional, outside the clip, with a ring
```

![An Avatar with a photo, with initials, with the person icon, and a Neutral one with an arrow icon](pictures/avatar-artwork.png)

## Color

![The seven person colors with initials and the Neutral one with an icon, in Light and Dark, with the tokens of the fill and of what is on it](pictures/avatar-color.png)

| Color | Fill | Initials | Icon |
| --- | --- | --- | --- |
| **Default** | `--button-primary` | `--text-on-color` | `--icon-on-color` |
| **Red** | `--tag-red-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Blue** | `--tag-blue-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Purple** | `--tag-purple-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Green** | `--tag-green-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Light Grey** | `--tag-light-grey-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Orange** | `--tag-orange-primary-background` | `--text-on-color` | `--icon-on-color` |
| **Neutral** | `--button-secondary` | `--text-primary` | `--icon-primary` |

**In a list of people**, give each person the next color: Default, Red, Blue, Purple, Green, Light Grey, Orange, then Default again. A person with a photo takes a place too.

- One Avatar on its own takes Default.
- The color has no meaning. Never use it for a role or a status.
- Neutral is only for a type or a step. It is not in the cycle, and never holds a photo or initials.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Initials** | 3XSmall | Caption 2 | 11 / 0.6875 | 16 / 1 | 400 |
| **Initials** | 2XSmall, XSmall | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Initials** | Small | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Initials** | Medium | Title 3 | 20 / 1.25 | 28 / 1.75 | 700 |
| **Initials** | Large | Title 1 | 28 / 1.75 | 40 / 2.5 | 700 |
| **Initials** | XLarge, 2XLarge, 3XLarge | Large Title | 34 / 2.125 | 48 / 3 | 700 |

- The typeface is Finnomena Trek.
- **The initials don't follow the reader's text size**, and nor does the circle. Set both in px, not rem. The name beside the Avatar does grow.

## Structure and size

![Each of the nine sizes with initials, with its width and height and its text style](pictures/avatar-size.png)

| Size | Width and height | Icon | Badge inset, top and end |
| --- | --- | --- | --- |
| **3XSmall** | 18 | 11 | 0 `--spacing-00` |
| **2XSmall** | 24 | 12 | 0 `--spacing-00` |
| **XSmall** | 28 | 12 | 0 `--spacing-00` |
| **Small** | 36 | 17 | 0 `--spacing-00` |
| **Medium** | 48 | 20 | 2 `--spacing-01` |
| **Large** | 64 | 28 | 4 `--spacing-02` |
| **XLarge** | 80 | 34 | 7 |
| **2XLarge** | 96 | 34 | 9 |
| **3XLarge** | 128 | 34 | 14 |

- In px, with the token's name in code where it has one.
- The circle is fully round (`border-radius: 50%`).
- Use only these sizes. Never scale or reshape an Avatar.
- In a [List item](list-item.md): 2XSmall in a one-line row, Small in a two-line row. As an account entry or in a card header: Large.

### The photo

- It fills the circle and is cropped to fit (`object-fit: cover`). It is never stretched. Crop from the center, unless you know where the face is. **Open question 2**
- The fill of its Color sits behind it, and shows through a transparent photo.

### The initials

At most two letters, on one line. They are never cut with an ellipsis: the circle clips a very wide pair.

| Name | Initials | Rule |
|---|---|---|
| A Latin name | `NK` | the first letter of the first and the last word, in capitals |
| A Thai name | `สจ` | the first consonant (ก to ฮ) of the first and the last word; skip เ แ โ ใ ไ and all vowel and tone marks |
| A mixed name | `สL` | each word keeps its own script |
| One word | `ส` | one letter |
| Only digits or emoji | the icon | a word with no letter is skipped |

- Remove a title first, such as นาย, นาง, คุณ, Mr. or Ms.
- At 3XSmall, a name in Thai shows the icon. The letters would be too small to read.

### The Badge

![A dot Badge on six sizes, with the inset from the top and the end of the circle](pictures/avatar-badge.png)

- It sits at the top end, inset by the value in the table above.
- A ring of 1 in `--background-primary` goes round it.
- It is a [Badge](badge.md): a dot, or a count.

## States

| State | What shows |
|---|---|
| Photo loading | the fill of its Color, with nothing on it. **Open question 1** |
| No photo | the initials; with no name, the icon |
| Photo fails to load | the initials, or the icon, in the same Color. **Open question 1** |

There is no tap target, no Hover, no Pressed, no Focus, no Disabled and no Skeleton look. While a list loads, the row draws its own Skeleton. A photo appears with no motion.

## Accessibility

**An Avatar beside a name is decorative.** A screen reader reads the name once, and nothing for the Avatar.

| | Web | iOS | Android |
|---|---|---|---|
| Photo | `<img alt="">` | `accessibilityHidden` | `importantForAccessibility="no"` |
| Initials and icon | `aria-hidden="true"` | `accessibilityHidden` | `importantForAccessibility="no"` |
| Keyboard | none: Tab goes to the host | not focusable | not focusable |

| The screen reader | When |
|---|---|
| **Says nothing** | about the photo, the initials, the icon or the color, in every state |
| **Reads** the person's name | from the text beside the Avatar |
| **Reads** the host's name | when the Avatar is all the host shows, for example a button named "Account" |
| **Reads** what a Badge means | in the host's name, for example "Nara, new message" |

- Every Avatar needs words for it: a name beside it, or a host with a name. Never leave a person shown by an Avatar alone, with neither.
- For a Neutral Avatar, the text of the row must say the type, such as "Buy".

## Example

One way to write it, not the only one.

```html
<span class="avatar avatar--red" aria-hidden="true">สจ</span> <span>สมชาย ใจดี</span>

<button type="button" aria-label="บัญชีของฉัน">
  <span class="avatar avatar--default" aria-hidden="true"><img src="photo.jpg" alt=""></span>
</button>
```

```js
function initials(name) {
  const letters = name.trim().split(/\s+/)
    .map((word) => word.match(/[A-Za-z\u00C0-\u024F\u0E01-\u0E2E]/)?.[0])
    .filter(Boolean);
  const pair = letters.length > 1 ? [letters[0], letters.at(-1)] : letters;
  return pair.join('').toUpperCase(); // '' means: show the icon
}
```

## Check your build

- [ ] Every color comes from a token, with no hex in the component.
- [ ] A screen reader reads each person's name once, and nothing for the Avatar.
- [ ] With the photo blocked, you see the initials or the icon, never a broken image.
- [ ] A Thai name that starts with a vowel, such as ไพโรจน์, gives its consonant.
- [ ] A tall or wide photo is cropped, not stretched.
- [ ] With text at 200%, the circle and the initials keep their size, and the name beside them grows.
- [ ] A Badge is not clipped by the circle, and its meaning is in the host's name.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--icon-on-color` | `Icon/icon-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--tag-blue-primary-background` | `Tag/Blue/Primary/background` | Blue/155 `#006d97` | Blue/155 `#006d97` | Blue/155 `#006d97` | Blue/155 `#006d97` |
| `--tag-green-primary-background` | `Tag/Green/Primary/background` | Green/150 `#007435` | Green/150 `#007435` | Green/150 `#007435` | Green/150 `#007435` |
| `--tag-light-grey-primary-background` | `Tag/Light Grey/Primary/background` | Light Grey/150 `#436476` | Light Grey/150 `#436476` | Light Grey/150 `#436476` | Light Grey/150 `#436476` |
| `--tag-orange-primary-background` | `Tag/Orange/Primary/background` | Orange/130 `#ae450a` | Orange/130 `#ae450a` | Orange/130 `#ae450a` | Orange/130 `#ae450a` |
| `--tag-purple-primary-background` | `Tag/Purple/Primary/background` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` | Purple/120 `#8a34a0` |
| `--tag-red-primary-background` | `Tag/Red/Primary/background` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` | Red/135 `#ba0707` |
| `--text-on-color` | `Text/text-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **While a photo loads.** The design shows the Color's fill behind a photo and doesn't say if initials show first. This draft shows the fill only, so that initials don't flash before a photo. The design keeps the Color when a photo fails, and doesn't say what goes on it: this draft shows the initials.
2. **Where to crop a photo.** The design says a photo fills the circle and not which part to keep. This draft crops from the center.
