# In-line banner: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The banner looks the same on web, iOS and Android, in px (pt, dp). The buttons and the Toggle inside it are the web and Android ones; their iOS glass look isn't here. When to use an In-line banner, and what to write in it, is in its [usage page](../banner.md).
> The tables are generated from the design's own values.

## Choose a Status, a Hierarchy and an Action

An In-line banner is a message about one page or one feature. It sits in the page's content and scrolls with it.

| The message | Status | Hierarchy |
|---|---|---|
| Something failed, or a form has errors | Error | Primary |
| The result may not be what the user expects | Warning | Primary when they should act first, Secondary when it only informs |
| Something to know before going on | Caution major | Primary |
| A smaller point to know | Caution minor | Secondary |
| More about the state of something | Info | Secondary |
| A task went as expected | Success | Secondary |

| The user can | Action |
|---|---|
| only read it, or must fix the cause first | None |
| close it | Icon Button |
| do one thing, with a label of one or two words | Button |
| turn the setting it is about on or off | Toggle |
| do two things that an icon alone makes clear | 2 Icon Buttons; one action is better |

For a long button label or two buttons, use a Contextual banner, which gives them a line of their own. For the whole app, use a [System banner](system-banner.md). For feedback on what the user just did, use a [Snackbar](snackbar.md).

## Anatomy

```
Container              radius 16, with a border inside its edge
  Icon                 optional: Artwork=Icon, Badge (larger) or None
  Text
    Title              optional, bold, a few words
    Tag                optional, after the Title: the state of a setting, such as "On"
    Description        optional; wraps, never cut
    Link               optional: one, on its own line
  Action               optional: Close, a button, two icon buttons or a Toggle
```

## Color

![A banner of each Status, Primary and Secondary, in Light and Dark, with the token of each Primary fill and each Secondary icon](pictures/banner-color.png)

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
| **Tag**, as it comes: border, label | `--tag-light-grey-tertiary-border`, `--tag-light-grey-tertiary-color` |

- A tag may take another colour for each state of the setting.
- The action keeps its own colours on every banner: see [Button](button.md), [Icon button](icon-button.md) and [Toggle](toggle.md).

## The icon

| Status | Icon |
| --- | --- |
| **Success** | `circle-check` |
| **Warning** | `triangle-exclamation` |
| **Error** | `circle-exclamation` |
| **Info** | `circle-info` |
| **Caution major** | `circle-check` |
| **Caution minor** | `circle-check` |

- Icons are Font Awesome Sharp Solid.
- Success and both Cautions share one glyph, and Artwork=None has none. So the words must always say how things stand.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | every banner | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Description** | every banner | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Link, underlined** | with a Link | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Tag** | with a Tag | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Button label** | Action=Button | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Four banners: with no action, with Close and the larger icon, with a Tag, and with a Link, with the height, the padding, the gaps, the icon size and the text styles](pictures/banner-size.png)

| Part | Size |
| --- | --- |
| **Min height** | 80 |
| **Padding** left, top, bottom | 16 `--spacing-05` |
| **Padding** right | by the Action, in the table below |
| **Gap** between the icon, the text and the action | 16 `--spacing-05` |
| **Radius** | 16 |
| **Border**, inside the edge | 1 `--sizing-stroke-default` |
| **Icon**: Artwork=Icon, Badge | 17, 34 |
| **Title to Tag**, and between their lines when the Tag wraps | 8 `--spacing-03` |
| **Title to Description** | 0 |
| **Link** | a row 32 high under the Description, with a touch target 48 high |

![A banner with each Action: Close, a button, two icon buttons and a Toggle, with the touch target of each](pictures/banner-actions.png)

| Action | What it is | Touch target | Padding right |
| --- | --- | --- | --- |
| **None** | nothing | none | 16 `--spacing-05` |
| **Icon Button** | Tertiary Small [Icon button](icon-button.md), `xmark` | 48 × 48 | 0 `--spacing-00` |
| **Button** | Secondary Small [Button](button.md) | 48 high | 16 `--spacing-05` |
| **2 Icon Buttons** | two Secondary Small [Icon buttons](icon-button.md), with no gap | 48 × 48 each | 10 |
| **Toggle** | a [Toggle](toggle.md), Toggle only | 48 × 48 | 16 `--spacing-05` |

- In px, with the token's name in code where it has one.
- The height is a minimum: the banner grows with its text. The icon and the action stay centred on the height.
- Beside Close there is no padding: the space inside its own 48 × 48 takes its place.
- The text takes the width that is left. The Description wraps; write for three lines at most on a phone.
- The Tag follows the Title's last word, and goes to the next line when both don't fit.
- **A Title that doesn't fit on one line** wraps in code. **Open question 1**
- At the largest text sizes, put the action under the text, so that the words keep their width.
- There is no Skeleton.

**Where it goes**

- In the page's scrolling content: at the top, or next to what it is about. Never over the page and never pinned.
- Inset 16 from each side of a phone's screen. On a wider screen, it takes the width of the main content.
- One at a time. Join several messages into one banner.
- For a form's errors: one banner at the top of the form, or as its last part above the buttons. Each field keeps its own error.
- Next to a button it bears on: above the button.

## States

The banner itself has no hover, pressed, focus or disabled look, and a tap on it does nothing. Only its link and its action have states.

## Behaviour

**How long it stays**

| Case | It leaves |
|---|---|
| Error | when the cause is fixed. Leave out Close when the user must act |
| Warning, Caution | when the cause is gone, or on Close, if the page still makes sense without it |
| Info, Success | on Close, when the cause is gone, or after a number of times that your product sets |

- **Open question 5** covers the Cautions.
- It never leaves on a timer. That is a Snackbar.
- When the state changes, change the Status and the words in the same banner.
- The link opens a page or a sheet and changes nothing. The action does the work.

**Motion**

A banner that loads with the page doesn't move. One that comes or goes later moves like this. **Open question 2**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Appears: its space opens and it fades in | 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | fade only |
| Leaves: it fades out and its space closes | 110 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |

On iOS, use the `.smooth` spring. The banner gives no haptic.

## Accessibility

**When it is announced.** Announced means that a screen reader says it at once, wherever the user is. **Open question 3**

| The banner | Announced | Web | iOS | Android |
|---|---|---|---|---|
| is there when the page opens | no: it is read in its place, like any text | no live region | nothing to post | no live region |
| appears, or its words change, while the user is on the page | yes, once, after what is being read | put the words in an element with `role="status"` | post an announcement | a polite live region |
| is an Error that appears after the user acts, such as sending a form | yes, at once | put the words in an element with `role="alert"` | post an announcement | an assertive live region |
| scrolls into view, or the user comes back to the page | no | | | |

- On the web, a live region must be in the page before its words arrive.
- Put only the Title, the Tag and the Description in it, never the link or the action.

| | Web | iOS | Android |
|---|---|---|---|
| Message | text: the Title, the Tag, then the Description | one element | one merged node |
| Icon | `aria-hidden="true"` | hidden | not important for accessibility |
| Link | an `<a href>` | the link trait | the link role |
| Close | a `<button>` named "Close" in the language of the page | named "Close" | named "Close" |
| Toggle | `role="switch"`, named by the Title | the same | the same |

- **What is read:** the message as one text, with the Tag right after the Title: "ลงทุนรายเดือน, เปิด".
- **Order:** the message, the link, then the action. The message is not a Tab stop, and neither is the Tag.
- The link and the button are read alone, so their words must make sense alone: "ดูตารางราคา", not "คลิกที่นี่".
- **Keyboard:** Tab reaches the link and the action. The banner adds no keys of its own.
- **Focus:** showing a banner never moves focus.
- **When Close removes it**, don't let focus fall to the top of the document. **Open question 4**

## Example

One way to write it, not the only one. A banner that is there when the page opens:

```html
<div class="banner banner--info banner--secondary">
  <span class="icon" aria-hidden="true"></span>
  <div class="banner__text">
    <p class="banner__title">ราคาอัปเดตทุกวันทำการ</p>
    <p>ราคาที่แสดงเป็นของวันทำการก่อนหน้า</p>
    <a class="link link--highlight" href="/prices">ดูตารางราคา</a>
  </div>
  <button type="button" class="icon-button icon-button--tertiary" aria-label="ปิด"></button>
</div>
```

An Error that appears after the user acts:

```html
<div class="banner-slot">
  <div class="banner__text" role="alert"></div>
</div>
```

The element with the role is in the page from the start, empty and unseen, but without `display: none` or `hidden`. When the payment fails, add the banner's fill, the icon and the button round it, and put the words in it:

```html
<div class="banner-slot banner banner--error banner--primary">
  <span class="icon" aria-hidden="true"></span>
  <div class="banner__text" role="alert">
    <p class="banner__title">ชำระเงินไม่สำเร็จ</p>
    <p>ตรวจยอดเงินในบัญชี แล้วลองอีกครั้ง</p>
  </div>
  <button type="button" class="button button--secondary button--small">ลองอีกครั้ง</button>
</div>
```

If this banner has a link, put it beside the element with the role, not inside it.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It scrolls with the page, covers nothing and is inset from the edges of a phone.
- [ ] It is still there after a minute.
- [ ] With colours off, the words still say how things stand.
- [ ] A screen reader doesn't announce a banner that was there when the page opened.
- [ ] It reads a banner that appears later once, and focus doesn't move.
- [ ] Tab reaches the link, then the action.
- [ ] With text at 200%, a long Thai Title and Description wrap and nothing is cut.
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
| `--tag-light-grey-tertiary-border` | `Tag/Light Grey/Tertiary/border` | Grey/15 `#d9d9de` | White/25A `#ffffff40` | White/25A `#ffffff40` | White/25A `#ffffff40` |
| `--tag-light-grey-tertiary-color` | `Tag/Light Grey/Tertiary/color` | Light Grey/150 `#436476` | Light Grey/30 `#e4ecf0` | Light Grey/75 `#bccfd9` | Light Grey/75 `#bccfd9` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **A long Title.** In the design the Title stays on one line, and a longer one is cut at the banner's edge. The design's own rule for enlarged text says that nothing is cut. This draft asks writers for a short Title and lets it wrap in code.
2. **Motion.** The design gives the banner none. This draft uses the design's times for a small part that opens in the page.
3. **When it is announced.** The design doesn't say. This draft announces only a banner that appears or changes while the user is on the page: politely, or at once for an Error that follows the user's action.
4. **Focus after Close.** The design doesn't say. This draft moves focus to the next element after the banner that takes focus, or else to the heading of the section it was in.
5. **When a Caution leaves.** The design has a rule for the other four Statuses, and none for the Cautions. This draft gives them the Warning's.
