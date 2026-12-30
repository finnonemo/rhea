# Contextual banner: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The banner looks the same on web, iOS and Android, in px (pt, dp). The buttons and the Toggle inside it are the web and Android ones; their iOS glass look isn't here. When to use a Contextual banner, and what to write in it, is in its [usage page](../contextual-banner.md).
> The tables are generated from the design's own values.

## Choose the banner and its Action

A Contextual banner is a message about one page or one feature, with its action on a line of its own under the message.

| The screen needs | Use |
|---|---|
| a long button label, two next steps, an icon on top, or a Toggle under a long message | Contextual banner |
| no action, Close, or a short label at the end of the message | [In-line banner](banner.md) |
| the same message for the whole app | [System banner](system-banner.md) |
| feedback on what the user just did | [Snackbar](snackbar.md) |
| an answer before the user can go on | [Alert](alert.md) |

| The user can | Action |
|---|---|
| only read it, or must fix the cause first | None |
| close it | Icon Button |
| do one thing (preferred to two) | Button |
| pick between two next steps | 2 Buttons |
| turn the setting it is about on or off | Toggle |

`Action` takes one value, so a banner with a button or a Toggle has no Close.

Status and Hierarchy follow the [In-line banner](banner.md): **Primary** for a message the user has to notice or act on, **Secondary** for a state that can wait.

## Anatomy

```
Container              radius 16, with a border inside its edge
  Icon                 optional: Artwork=Icon (beside), Badge (larger, on top) or None
  Content
    Title              optional, bold, a few words
    Description        optional; wraps, never cut
    Link               optional: one, on its own line
    Action             a button, two buttons or a Toggle, under the text
  Close                only with Action=Icon Button, at the top right
```

## Color

![A banner with a button of each Status, Primary and Secondary, in Light and Dark, with the token of each Primary fill and each Secondary icon](pictures/contextual-banner-color.png)

| Status | Hierarchy | Fill | Border | Title and Description | Icon |
| --- | --- | --- | --- | --- | --- |
| **Success** | Primary | `--banner-success-primary-background` | `--banner-success-primary-border` | `--banner-success-primary-text` | `--banner-success-primary-icon` |
| **Success** | Secondary | `--banner-success-secondary-background` | `--banner-success-secondary-border` | `--banner-success-secondary-text` | `--banner-success-secondary-icon` |
| **Warning** | Primary | `--banner-warning-primary-background` | `--banner-warning-primary-border` | `--banner-warning-primary-text` | `--banner-warning-primary-icon` |
| **Warning** | Secondary | `--banner-warning-secondary-background` | `--banner-warning-secondary-border` | `--banner-warning-secondary-text` | `--banner-warning-secondary-icon` |
| **Error** | Primary | `--banner-error-primary-background` | `--banner-error-primary-border` | `--banner-error-primary-text` | `--banner-error-primary-icon` |
| **Error** | Secondary | `--banner-error-secondary-background` | `--banner-error-secondary-border` | `--banner-error-secondary-text` | `--banner-error-secondary-icon` |
| **Info** | Primary | `--banner-info-primary-background` | `--banner-info-primary-border` | `--banner-info-primary-text` | `--banner-info-primary-icon` |
| **Info** | Secondary | `--banner-info-secondary-background` | `--banner-info-secondary-border` | `--banner-info-secondary-text` | `--banner-info-secondary-icon` |
| **Caution major** | Primary | `--banner-caution-major-primary-background` | `--banner-caution-major-primary-border` | `--banner-caution-major-primary-text` | `--banner-caution-major-primary-icon` |
| **Caution major** | Secondary | `--banner-caution-major-secondary-background` | `--banner-caution-major-secondary-border` | `--banner-caution-major-secondary-text` | `--banner-caution-major-secondary-icon` |
| **Caution minor** | Primary | `--banner-caution-minor-primary-background` | `--banner-caution-minor-primary-border` | `--banner-caution-minor-primary-text` | `--banner-caution-minor-primary-icon` |
| **Caution minor** | Secondary | `--banner-caution-minor-secondary-background` | `--banner-caution-minor-secondary-border` | `--banner-caution-minor-secondary-text` | `--banner-caution-minor-secondary-icon` |

- **Primary** has a tinted fill. Its border has the fill's colour in Light and is clear in the dark themes, so it never shows.
- **Secondary** has the page's fill and a thin border. Only the icon carries the Status's colour.
- There is no shadow.

| Part | Token |
| --- | --- |
| **Link**, on Primary | `--text-primary`, underlined |
| **Link**, on Secondary | `--link-primary`, underlined |

- The buttons, Close and the Toggle keep their own colours on every banner: see [Button](button.md), [Icon button](icon-button.md) and [Toggle](toggle.md).

## The icon

| Status | Icon |
| --- | --- |
| **Success** | `circle-check` |
| **Warning** | `triangle-exclamation` |
| **Error** | `circle-exclamation` |
| **Info** | `circle-info` |
| **Caution major** | `diamond-exclamation` |
| **Caution minor** | `diamond-exclamation` |

- Icons are Font Awesome Sharp Solid.
- Both Cautions share one glyph, and Artwork=None has none. So the words must always say how things stand.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every banner | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Description** | every banner | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Link, underlined** | with a Link | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Button label** | Button, 2 Buttons | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Four banners: the icon beside with a button, the icon on top with two buttons, no icon with Close, and one with a Link, with the height, the padding, the gaps, the icon size and the text styles](pictures/contextual-banner-size.png)

| Artwork | Layout | Icon size |
| --- | --- | --- |
| **Badge** | the icon on top, the content under it | 34 |
| **Icon** | the icon beside the content | 17 |
| **None** | the content alone | no icon |

| Part | Size |
| --- | --- |
| **Min height** | 80 |
| **Padding**, all four sides | 16 `--spacing-05` |
| **Gap** between the icon and the content, beside or under it | 16 `--spacing-05` |
| **Radius** | 16 |
| **Border**, inside the edge | 1 `--sizing-stroke-default` |
| **Title to Description** | 0 |
| **Text to the buttons or the Toggle** | 8 |
| **Between two buttons** | 0: their 48 high targets touch |
| **Room kept for Close**, at the right of the content, Artwork=Icon or None | 32 |
| **Close** | 48 × 48, 4 from the top, flush with the right edge |
| **Link** | a row 32 high under the Description, with a touch target 48 high |

![A banner with each Action: Close, a button, two buttons and a Toggle, with the touch target of each](pictures/contextual-banner-actions.png)

| Action | What it is | Touch target |
| --- | --- | --- |
| **None** | nothing | none |
| **Icon Button** | Tertiary Small [Icon button](icon-button.md), `xmark` | 48 × 48 |
| **Button** | one Secondary Small [Button](button.md), as wide as its label | 48 high |
| **2 Buttons** | two Secondary Small [Buttons](button.md), stacked, each the full width of the text | 48 high each |
| **Toggle** | a [Toggle](toggle.md), Toggle only | 48 × 48 |

- In px, with the token's name in code where it has one.
- The height is a minimum: the banner grows with its content.
- The buttons and the Toggle start at the left edge of the text. With Artwork=Icon, that is beside the icon, not under it.
- With Close, the text keeps 32 free at its right so that it never runs under the button. With Artwork=Badge it needs none: the icon's line is beside Close.
- A button's label stays short enough for one line at the usual text size.
- There is no Skeleton.

**Where it goes**

- In the page's scrolling content: at the top, or next to what it is about. Never over the page, never pinned, and not inside a bottom button area.
- Inset 16 from each side of a phone's screen. On a wider screen, it takes the width of the main content.
- One at a time. Join several messages into one banner.
- For a form's errors: one banner at the top of the form, or at its end above the buttons. Each field keeps its own error.

## States

The banner itself has no hover, pressed, focus or disabled look, and a tap on it does nothing. Only its link, buttons, Close and Toggle have states.

## Behaviour

**How long it stays**

| Case | It leaves |
|---|---|
| Error | when the cause is fixed. Leave out Close |
| Warning, Caution | when the cause is gone, or on Close, if the page still makes sense without it |
| Info, Success | on Close, when the cause is gone, or after a number of times that your product sets |

- **Open question 4** covers the Cautions.
- It never leaves on a timer. That is a Snackbar.
- When the state changes, change the Status and the words in the same banner.
- A button does the next step; the banner leaves only when the state that caused it is resolved, not on the press alone. **Open question 6**
- The Toggle changes the setting at once. Keep the banner while the user may want to change it back. **Open question 6**
- The link opens a page or a sheet and changes nothing.

**Motion**

A banner that loads with the page doesn't move. One that comes or goes later moves like this. **Open question 1**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Appears: its space opens and it fades in | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | fade only |
| Leaves: it fades out and its space closes | 110 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |

On iOS, use the `.smooth` spring. The banner gives no haptic.

## Accessibility

**When it is announced.** Announced means that a screen reader says it at once, wherever the user is. **Open question 2**

| The banner | Announced | Web | iOS | Android |
|---|---|---|---|---|
| is there when the page opens | no: it is read in its place, like any text | no live region | nothing to post | no live region |
| appears, or its words change, while the user is on the page | yes, once, after what is being read | put the words in an element with `role="status"` | post an announcement | a polite live region |
| is an Error that appears after the user acts, such as sending a form | yes, at once | put the words in an element with `role="alert"` | post an announcement | an assertive live region |
| scrolls into view, or the user comes back to the page | no | | | |

- On the web, a live region must be in the page before its words arrive.
- Put only the Title and the Description in it, never the link or an action.
- It is not a dialog: don't use `role="alertdialog"`, don't trap focus, and don't close it with Escape.

| | Web | iOS | Android |
|---|---|---|---|
| Message | text: the Title, then the Description | one element | one merged node |
| Icon | `aria-hidden="true"` | hidden | not important for accessibility |
| Link | an `<a href>` | the link trait | the link role |
| Button | a `<button>` named by its label | a button | a button |
| Close | a `<button>` named "Close" in the language of the page | named "Close" | named "Close" |
| Toggle | `role="switch"`, named by the Title | the same | the same |

- **Order:** the message, the link, then the button or buttons, top first, or the Toggle. Close comes after the message and the link too, though it sits at the top. The message is not a Tab stop.
- A button and a link are read alone, so their words must say what they do: "ถ่ายรูปบัตรใหม่", not "ตกลง".
- **Keyboard:** Tab reaches each control. Enter or Space presses a button; Space changes the Toggle. The banner adds no keys of its own.
- **Focus:** showing a banner never moves focus.
- **When the banner is removed** while focus is in it, after Close or a button, don't let focus fall to the top of the document. **Open question 3**

## Example

One way to write it, not the only one. A banner that is there when the page opens:

```html
<div class="banner banner--error banner--primary">
  <span class="icon" aria-hidden="true"></span>
  <div class="banner__content">
    <p class="banner__title">ยืนยันตัวตนไม่สำเร็จ</p>
    <p>ถ่ายรูปบัตรให้เห็นชัด แล้วส่งอีกครั้ง</p>
    <button type="button" class="button button--secondary button--small">ถ่ายรูปบัตรใหม่</button>
  </div>
</div>
```

For one that appears later, keep an empty element with `role="status"` or `role="alert"` in the page from the start, and put the Title and the Description in it. Add the fill, the icon and the button round it.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It scrolls with the page, covers nothing and is inset from the edges of a phone.
- [ ] No banner has both Close and a button or a Toggle.
- [ ] It is still there after a minute.
- [ ] A screen reader doesn't announce a banner that was there when the page opened.
- [ ] It reads a banner that appears later once, and focus doesn't move.
- [ ] After Close, focus lands on the next control and not at the top of the page.
- [ ] Tab goes from the link to the buttons, in the order they are seen.
- [ ] The text never runs under Close.
- [ ] With text at 200%, a long Thai Title, Description and button label are not cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--banner-caution-major-primary-background` | `Banner/Caution major/Primary/background` | notification-caution-major-background `#ebecee` | notification-caution-major-background `#a6bfcc26` | notification-caution-major-background `#a6bfcc26` | notification-caution-major-background `#a6bfcc26` |
| `--banner-caution-major-primary-border` | `Banner/Caution major/Primary/border` | notification-caution-major-background `#ebecee` | White/0 `#ffffff00` | White/0 `#ffffff00` | White/0 `#ffffff00` |
| `--banner-caution-major-primary-icon` | `Banner/Caution major/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-caution-major-primary-text` | `Banner/Caution major/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-caution-major-secondary-background` | `Banner/Caution major/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-caution-major-secondary-border` | `Banner/Caution major/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-caution-major-secondary-icon` | `Banner/Caution major/Secondary/icon` | support-caution-major `#000b16` | support-caution-major `#a6aeb5` | support-caution-major `#a6aeb5` | support-caution-major `#a6aeb5` |
| `--banner-caution-major-secondary-text` | `Banner/Caution major/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-caution-minor-primary-background` | `Banner/Caution minor/Primary/background` | notification-caution-minor-background `#f7f8f9` | notification-caution-minor-background `#a6bfcc14` | notification-caution-minor-background `#a6bfcc14` | notification-caution-minor-background `#a6bfcc14` |
| `--banner-caution-minor-primary-border` | `Banner/Caution minor/Primary/border` | notification-caution-minor-background `#f7f8f9` | White/0 `#ffffff00` | White/0 `#ffffff00` | White/0 `#ffffff00` |
| `--banner-caution-minor-primary-icon` | `Banner/Caution minor/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-caution-minor-primary-text` | `Banner/Caution minor/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-caution-minor-secondary-background` | `Banner/Caution minor/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-caution-minor-secondary-border` | `Banner/Caution minor/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-caution-minor-secondary-icon` | `Banner/Caution minor/Secondary/icon` | Navy/150 `#000b16` | support-caution-minor `#99a2aa` | support-caution-minor `#808b95` | support-caution-minor `#808b95` |
| `--banner-caution-minor-secondary-text` | `Banner/Caution minor/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-error-primary-background` | `Banner/Error/Primary/background` | notification-error-background `#fff5f5` | notification-error-background `#f7323226` | notification-error-background `#f7323226` | notification-error-background `#f7323226` |
| `--banner-error-primary-border` | `Banner/Error/Primary/border` | notification-error-background `#fff5f5` | Red/0A `#f7323200` | Red/0A `#f7323200` | Red/0A `#f7323200` |
| `--banner-error-primary-icon` | `Banner/Error/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-error-primary-text` | `Banner/Error/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-error-secondary-background` | `Banner/Error/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-error-secondary-border` | `Banner/Error/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-error-secondary-icon` | `Banner/Error/Secondary/icon` | support-error `#d60808` | support-error `#f96565` | support-error `#f61515` | support-error `#f30909` |
| `--banner-error-secondary-text` | `Banner/Error/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-info-primary-background` | `Banner/Info/Primary/background` | notification-info-background `#f3f3fe` | notification-info-background `#1817e740` | notification-info-background `#1817e740` | notification-info-background `#1817e740` |
| `--banner-info-primary-border` | `Banner/Info/Primary/border` | notification-info-background `#f3f3fe` | Indigo/0A `#1817e700` | Indigo/0A `#1817e700` | Indigo/0A `#1817e700` |
| `--banner-info-primary-icon` | `Banner/Info/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-info-primary-text` | `Banner/Info/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-info-secondary-background` | `Banner/Info/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-info-secondary-border` | `Banner/Info/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-info-secondary-icon` | `Banner/Info/Secondary/icon` | support-info `#1817e7` | support-info `#bab9f8` | support-info `#9797f4` | support-info `#8c8bf3` |
| `--banner-info-secondary-text` | `Banner/Info/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-success-primary-background` | `Banner/Success/Primary/background` | notification-success-background `#e6fdf0` | notification-success-background `#00e76b26` | notification-success-background `#00e76b26` | notification-success-background `#00e76b26` |
| `--banner-success-primary-border` | `Banner/Success/Primary/border` | notification-success-background `#e6fdf0` | Green/0A `#00e76b00` | Green/0A `#00e76b00` | Green/0A `#00e76b00` |
| `--banner-success-primary-icon` | `Banner/Success/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-success-primary-text` | `Banner/Success/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-success-secondary-background` | `Banner/Success/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-success-secondary-border` | `Banner/Success/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-success-secondary-icon` | `Banner/Success/Secondary/icon` | support-success `#009646` | support-success `#00c45b` | support-success `#00c45b` | support-success `#00c45b` |
| `--banner-success-secondary-text` | `Banner/Success/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-warning-primary-background` | `Banner/Warning/Primary/background` | notification-warning-background `#fef7f3` | notification-warning-background `#f2641426` | notification-warning-background `#f2641426` | notification-warning-background `#f2641426` |
| `--banner-warning-primary-border` | `Banner/Warning/Primary/border` | notification-warning-background `#fef7f3` | Orange/0A `#f2641400` | Orange/0A `#f2641400` | Orange/0A `#f2641400` |
| `--banner-warning-primary-icon` | `Banner/Warning/Primary/icon` | icon-primary `#000000d9` | icon-primary `#ffffff` | icon-primary `#ffffff` | icon-primary `#ffffff` |
| `--banner-warning-primary-text` | `Banner/Warning/Primary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--banner-warning-secondary-background` | `Banner/Warning/Secondary/background` | background-primary `#ffffff` | background-primary `#333335` | background-primary `#161618` | background-primary `#000000` |
| `--banner-warning-secondary-border` | `Banner/Warning/Secondary/border` | border-subtle `#0000001f` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` | border-subtle `#ffffff2e` |
| `--banner-warning-secondary-icon` | `Banner/Warning/Secondary/icon` | support-warning `#d3540c` | support-warning `#f47b37` | support-warning `#f3742b` | support-warning `#f3742b` |
| `--banner-warning-secondary-text` | `Banner/Warning/Secondary/text` | text-primary `#000000d9` | text-primary `#ffffff` | text-primary `#ffffff` | text-primary `#ffffff` |
| `--link-primary` | `Link/link-primary` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Motion.** The design gives the banner none. This draft uses the design's times for a small part that opens in the page, as for the In-line banner.
2. **When it is announced.** The design doesn't say. This draft announces only a banner that appears or changes while the user is on the page: politely, or at once for an Error that follows the user's action.
3. **Focus after it is removed.** The design doesn't say. This draft moves focus to the next element after the banner that takes focus, or else to the heading of the section it was in.
4. **When a Caution leaves.** The design has a rule for the other four Statuses, and none for the Cautions. This draft gives them the Warning's.
5. **A long button label at large text sizes.** The design doesn't say whether it wraps. In this draft it wraps and the button grows.
6. **After a button or the Toggle.** The design doesn't say whether the banner stays. This draft keeps it until its cause is resolved, and keeps it after the Toggle changes.
