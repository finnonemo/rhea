# Toolbars: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Android and web look of the top bar, in px (dp on Android). The iOS bars are the system's own: use its navigation bar and toolbar. When to use a toolbar, and what goes in it, is in its usage page.
> The sizes are read from the design file.

The top toolbar says where the user is, how to go back, and what they can do with the screen.

## Which bar

| You need | Use |
|---|---|
| A title, back or close, and a few actions | the top bar, on every screen |
| The app's main destinations | a [Tab Bar](tab-bar.md), not a toolbar |
| A form's submit, or an action with a long label | a [Button dock](button-dock.md), not a toolbar |

| Bar | Height | Where | On Android and the web |
| --- | --- | --- | --- |
| **iPad, top** | 58; Large Title 144 | the top of each column | use the top bar above |
| **iPhone, bottom** | 84 | the bottom edge of the view | no bottom toolbar: use a [Button dock](../button-dock.md) for actions |
| **iPhone Duo** | the system's | a strip down the trailing side when the phone is closed or in landscape | none |

A screen has **one** top bar. A title further down the page is a section heading, not a second bar.

## Anatomy

```
Bar                      full width, docked at the top, no fill
  Buttons' row
    Leading              back or close; empty on a first screen
    Title                the screen's name, with an optional Subtitle
    Trailing             up to two actions, the main action last
  Large Title            Large Title only, under the row
  Search row             optional
```

## Color

![Two top bars in Light and Dark, with the tokens of the buttons, the title and the subtitle](pictures/toolbars-color.png)

| Part | Fill | Text or icon |
| --- | --- | --- |
| **Bar** | none | none |
| **Title** | none | `--text-primary` |
| **Subtitle** | none | `--text-secondary` |
| **Back, close, other actions** | `--button-secondary` | `--icon-primary` |
| **The main action** | `--button-primary` | `--icon-on-color` |

- The buttons are [Icon buttons](icon-button.md), Medium: take their pressed, focused and disabled looks from that page.
- One main action at most. Back, close and the rest are never filled with the primary colour.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Default | Headline | 17 / 1.0625 | 24 / 1.5 | 700 |
| **Title** | two lines, centred or left | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |
| **Title** | Large Title, Compact Large | Large Title | 34 / 2.125 | 48 / 3 | 700 |
| **Subtitle** | two lines | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Subtitle** | Large Title | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The top bar's six styles and the Search row, 402 wide, with their height, padding, gaps and title styles](pictures/toolbars-size.png)

| Style | Bar height | Title | Use it for |
| --- | --- | --- | --- |
| **Default** | 64 | one line, centred | most screens |
| **Title 2 Line** | 64 | centred, a Subtitle under it | a name and its code or type |
| **Title 2 Line Left** | 64 | the same, after the back button | a long name |
| **Title Button** | 64 | a button with a subtitle | a title that opens a choice, such as an account |
| **Large Title** | 146, or 122 with no Subtitle | large, under the buttons | the first screen of a section |
| **Compact Large** | 64 | large, in the buttons' row | a first screen with no back button |

| Part | Size | Space |
| --- | --- | --- |
| **Bar** | full width | 8 above and below, none at the sides |
| **Buttons' row** | 48 high | 16 at the sides; 10 between buttons, and beside the title of a two-line bar; 5 beside a Compact Large title |
| **Button** | 48 × 48 | also the touch target |
| **Large Title block** | 48 high, or 72 with the Subtitle | 10 under the buttons' row, 16 at the sides |
| **Search row** | 56 high, with a 48 field | 8 above, 16 at the sides |

- Heights are minimums: the bar grows when the user enlarges text.
- The plus buttons in the Large Title picture are placeholders. Put two actions at most there too.

## Title

- One word or a short phrase that names the screen, never the app's name.
- **A long title** stays on one line and ends with …. The Subtitle does the same. Never let it push a button off the bar.
- Keep the whole title in the code, so a screen reader reads all of it. At large text, let it take a second line, and let the bar grow. **Open question 1**
- A centred title stays centred on the screen, not between uneven buttons, while there is room. When there is none, it takes the room between them.
- **Title Button:** keep both lines short, up to about 144 wide on a bar 402 wide and 102 on one 360 wide.
- Over a map or a photo, show no title and keep the buttons on their own fill.

## Actions

| Place | What goes there |
|---|---|
| Leading | back, `arrow-left`, to go up a flow. Close, `xmark`, on a screen opened over the flow |
| Trailing | up to two [Icon buttons](icon-button.md), or one short text button |
| Overflow | when there are more: the second button is `ellipsis-vertical` and opens a [Menu](menu.md) with the rest |

- Back and close are icons, never the words.
- A bar holds three buttons at most, back and the overflow included.
- Put the main action at the trailing end. Keep the overflow for extra actions only.

## Search

- The Search row is a Medium [Search field](search-field.md) under the buttons' row. It stays with the bar.
- Where a narrow column has no room for the row, a `magnifying-glass` button opens the field.

## Behaviour

**Docked and scrolling**

- The bar stays at the top of its column, under the status bar, while the content scrolls under it. It is never inside a card.
- The bar has no fill. Once content is under it, fade that content out behind the bar, from `--background-primary` at the top to clear at the bottom edge, so the title and buttons stay readable. **Open question 2**
- A focused item must not hide under the bar: set `scroll-padding-top` to the bar's height.
- On the web, add the safe area: keep the bar's 8 and add the inset: `padding-top: calc(8px + env(safe-area-inset-top))`, with `viewport-fit=cover`.

**Large Title**

- As the page scrolls up, a Large Title bar becomes the Default bar, with the title centred; at the top it grows back.
- Start with Default where height is short, such as over a map or with the keyboard open.
- With reduced motion, swap the two without animating. **Open question 3**

**Back and close**

- Back goes up one step of the flow, and matches the browser's and the system's back.
- Close leaves the screen that was opened over the flow.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Bar | `<header>`, with no `role="toolbar"` | the navigation bar | a top app bar |
| Title | the page's one `<h1>` | a header | a heading |
| Back | a button or link named "Back" | "Back" | "Navigate up" |
| Close | a button named "Close" | "Close" | "Close" |
| Overflow | a button named "More options", with `aria-haspopup="menu"` and `aria-expanded` | "More" | "More options" |
| Keyboard | Tab goes through the buttons and the field in the order they show | | |

- **Names** are in the app's language, such as "ย้อนกลับ" and "ปิด". Every icon button has one. Hide the icon itself.
- **One heading.** A Large Title and the small title it turns into are one `<h1>`, not two. With no title shown, keep the `<h1>` and hide it from sight only.
- Don't use `role="toolbar"`: it promises arrow keys between the buttons.
- **On the web**, when a new screen shows, set the page's `<title>`, and move focus to the `<h1>` (with `tabindex="-1"`). Where the header repeats on every page, add a "Skip to main content" link first. **Open question 4**
- In a [Sheet](sheet.md), the title names the dialog, with `aria-labelledby`.
- **A Title Button** is a button inside the `<h1>`, with `aria-expanded`. **Open question 5**
- In a right-to-left language the bar mirrors, and the back arrow turns round.

## Example

One way to write it, not the only one.

```html
<a class="skip-link" href="#content">ข้ามไปเนื้อหา</a>
<header class="toolbar">
  <button type="button" class="icon-button" aria-label="ย้อนกลับ"><span aria-hidden="true" class="icon icon-arrow-left"></span></button>
  <h1 class="toolbar__title">รายละเอียดกองทุน</h1>
  <button type="button" class="icon-button" aria-label="ตัวเลือกเพิ่มเติม" aria-haspopup="menu" aria-expanded="false"><span aria-hidden="true" class="icon icon-ellipsis-vertical"></span></button>
</header>
<main id="content">…</main>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A screen reader finds one heading, the title, and hears a name for every button.
- [ ] A long Thai title ends with …, and no button leaves the bar.
- [ ] No more than two actions show at the trailing end.
- [ ] Scrolled content doesn't make the title or buttons hard to read.
- [ ] Tabbing back up the page never puts focus under the bar.
- [ ] With text at 200%, the bar grows and nothing overlaps.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--button-primary` | `Button/button-primary` | Navy/100 `#01172b` | Navy/65 `#5a6875` | Navy/70 `#4d5d6b` | Navy/75 `#415160` |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--icon-on-color` | `Icon/icon-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A long title at large text.** The design cuts it at one line. This draft allows a second line at large text, so that no words are lost.
2. **Content under the bar.** The design says the screen draws a fade and gives no values. This draft fades from the page's background over the bar's height.
3. **Reduced motion.** The design doesn't say. This draft swaps the large and small titles without animation.
4. **Focus and a skip link on the web.** The design says nothing about either. This draft adds both.
5. **The heading of a Title Button.** The design doesn't say. This draft puts the button inside the `<h1>`.
