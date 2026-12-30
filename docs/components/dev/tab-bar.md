# Tab Bar: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Android and web look, in px (dp on Android); the iOS glass bar is the system's own, so use `UITabBar` there. When to use a Tab Bar, and what its tabs say, is in its [usage page](../tab-bar.md).
> The sizes are read from the design file.

A Tab Bar moves between an app's top-level sections. It is **navigation, not tabs**: each button leads to a section with its own screens. For parts of one screen, use [Tabs](tabs.md).

## Choose a Type

| Need | Use |
|---|---|
| Three to five destinations | Default |
| Search, plus one to four destinations | Search Role: Search is its own button at the trailing end |
| One special destination, such as a new order | Prominent: a plus button of its own at the trailing end |

- A tab leads somewhere. It never buys, sells or shares: put actions in the [toolbar](toolbars.md) or on the page.
- Count the Search or Prominent button as one of the five. Never add a sixth, or a "More" tab.

## Anatomy

```
Bar                      full width, at the bottom edge, over the content; no fill
  Surface                rounded and raised, behind the tabs
    Tab                  one to five
      Icon               filled, 17
      Title              one word, always shown
      Pill               behind the selected tab only
  Search or Prominent    optional, on its own round surface
```

## Color

![A tab bar with a Search button and one with a Prominent button, in Light and Dark, with the tokens of the surface, the selected pill, the icons and the titles. The Dark bars show the same placeholder icon and title on every tab](pictures/tab-bar-color.png)

| Part | Fill | Icon | Title |
| --- | --- | --- | --- |
| **Surface**, the rounded bar | `--layer-01` | none | none |
| **Tab** | none | `--icon-primary` | `--text-primary` |
| **Tab, selected** | `--layer-selected-02` | `--miscellaneous-interactive` | `--miscellaneous-interactive` |
| **Search button** | `--layer-01` | `--icon-primary` | none |
| **Prominent button** | `--button-inverse` | `--icon-primary` | none |

- The surface and the buttons have a shadow: `0 4px 16px` black at 12%.
- The bar has no fill and no line: the content shows around the surfaces.
- The selected tab differs by its pill as well as its colour. Keep both.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | bottom bar | Caption 2 | 11 / 0.6875 | 16 / 1 | 700 |
| **Title** | iPad top bar | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Title, selected** | iPad top bar | Subheadline | 15 / 0.9375 | 24 / 1.5 | 700 |

- The typeface is Finnomena Trek. Use rem in code.
- The bottom bar's Title is Bold, selected or not.
- The icons are from Font Awesome Sharp Solid. A selected tab keeps the same icon.

## Structure and size

![Bottom bars 402 wide: five destinations, one with a Search button and a minimized one, with their padding, gap and surface sizes](pictures/tab-bar-size.png)

![One tab, 56 high, with its padding and Title style, and the pill behind a selected tab](pictures/tab-bar-tab.png)

| Part | Size | Space | Radius |
| --- | --- | --- | --- |
| **Bar** | full width × 96 | around the tabs: 16 above, 24 below, 25 at the sides | none |
| **Surface** | 64 high | 4 past the tabs on every side: 21 from the screen's sides | full |
| **Tab**, four or five destinations | equal shares × 56 | inside: 6 above, 7 below, 8 at the sides; 1 from icon to Title | full, on the selected pill |
| **Tab**, two or three destinations | 93 × 56; 120 × 56 beside a Search button | the surface hugs them: centred, or at the leading end beside a Search button | full, on the selected pill |
| **Search button** | 56 × 56, on a 64 × 64 surface | 16 from the tabs, at the trailing end | full |
| **Prominent button** | 64 × 64 | at the trailing end | full |
| **Minimized bar** | full width × 88 | around the buttons: 18 above, 34 below, 32 at the sides | none |
| **Minimized tab or Search** | 36 × 36, on a 48 × 48 surface | one at each end | full |
| **Minimized Prominent button** | 48 × 48 | at the trailing end | full |

- With four or five destinations, the tabs share the bar's width equally. With fewer, they keep their width and the surface fits them. In the design, neighbours overlap by 8; a row of equal columns does the same job.
- A wider phone makes the tabs wider. The bar is for screens under 500 wide. From 500, use a [Sidebar](sidebar.md).

On iPad and iPhone Duo the system draws these; the sizes are for reference:

| Bar | Size | Tab | Space |
| --- | --- | --- | --- |
| **iPad, along the top** | 48 high, as wide as its tabs | 36 high, padding 6 and 18, fully round | 6 around the tabs |
| **iPhone Duo, down the side** | 48 wide | 48 × 48, icon only | 6 above and below, 2 between |

## Types and states

![Bottom bars with three destinations, a Search button, a Prominent button, and minimized](pictures/tab-bar-types.png)

| State | On the web | What happens |
|---|---|---|
| Selected | `aria-current` | exactly one tab, or none while a Search or Prominent screen is open and its button is current |
| Pressed | `:active` | the design has no pressed look: use your platform's touch feedback |
| Focus | `:focus-visible` | a 2 ring in `--focus`, just inside the tab. **Open question 1** |
| Disabled | | none. Never disable or hide a tab: let its screen say why it is empty |
| Loading | | none. The bar is known when the screen opens |

There is no Hover look.

## Behaviour

**A tap**

- On another tab: opens that section, where the user left it, with its screens and scroll position.
- On the current tab: from a deeper screen, goes back to the section's first screen; on the first screen, scrolls to the top. **Open question 2**

**When it shows**

| Situation | The bar |
|---|---|
| Any screen of a section, deep ones too | stays, with that section selected |
| A screen with a [Button dock](button-dock.md) | not there |
| A modal, [Sheet](sheet.md) or [Alert](alert.md) | covered |
| The keyboard is open | covered. On the web, hide it, so it doesn't ride on the keyboard |
| 500 wide and more, on the web | not there: a Sidebar takes its place |

A [Snackbar](snackbar.md) shows at the top of the screen, never over this bar.

**Minimized**

- As the content scrolls down, the bar can shrink to the selected tab and the Search or Prominent button. A tap on that tab, or a scroll back to the top, brings the whole bar back.
- This is an iOS behaviour. On Android and the web, keep the whole bar. **Open question 3**

**Content under it**

- The bar stays put while the content scrolls behind it. Give the content an end padding equal to the bar's height, and the same `scroll-padding-bottom`, so the last item and a focused one are never hidden.

**Safe area**

- The 24 under the tabs already leaves room for a gesture bar. Where the system's inset is larger, use the inset: `padding-bottom: max(24px, env(safe-area-inset-bottom))`, with `viewport-fit=cover`. On Android, use the navigation bar insets. **Open question 4**

**Large text**

- A Title is never cut. In the design it doesn't grow, as on iOS, where a long press shows it large.
- On the web and Android, let the Title follow the reader's text size, and let the bar grow with it. Keep Titles to one short word. **Open question 5**

## Badges

The design has no badge on a tab. Show what is new inside the section. **Open question 6**

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Bar | `<nav aria-label="…">`, a landmark | `UITabBar` | `NavigationBar` |
| Tab | a link in a list | a tab bar item | `NavigationBarItem` |
| Current | `aria-current` | Selected | Selected |
| Name | the Title | the Title | the Title |
| Keyboard | Tab goes to each link in turn, Enter follows it | | |

- **Don't use** `role="tablist"`, `tab` or `tabpanel`, and no arrow keys. These are links to other screens.
- The current link has `aria-current="page"`, on deeper screens of its section too. **Open question 7**
- **What is read:** the landmark's name, then each link's Title, with "current page" on the current one. The words around them are the screen reader's own.
- **Minimized, or any icon-only button:** keep the Title as its name. Search and the Prominent button have no visible words: name them with `aria-label`.
- Hide every icon from a screen reader.
- The order in the code is the order on screen: the tabs, then Search or the Prominent button. Put the `<nav>` after the main content.

## Example

One way to write it, not the only one.

```html
<nav class="tab-bar" aria-label="เมนูหลัก">
  <ul>
    <li><a href="/home" aria-current="page"><span aria-hidden="true" class="icon icon-house"></span>หน้าหลัก</a></li>
    <li><a href="/markets"><span aria-hidden="true" class="icon icon-chart-simple"></span>ตลาด</a></li>
    <li><a href="/portfolio"><span aria-hidden="true" class="icon icon-circle-three-quarters-stroke"></span>พอร์ต</a></li>
  </ul>
  <a class="tab-bar__search" href="/search" aria-label="ค้นหา"><span aria-hidden="true" class="icon icon-search"></span></a>
</nav>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] One tab is current, and a screen reader says so.
- [ ] Nothing has `role="tab"`.
- [ ] A deeper screen keeps the bar, with its section selected.
- [ ] A tap on the current tab goes to the top of its section.
- [ ] The last item of a long list can be seen above the bar.
- [ ] On a phone with a gesture bar, the tabs are above it.
- [ ] With five Thai Titles and text at 200%, no Title is cut or covers another.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-inverse` | `Button/button-inverse` | Grey/0 `#ffffff` | Grey/90 `#1c1c1e` | Grey/90 `#1c1c1e` | Grey/90 `#1c1c1e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-selected-02` | `Layer/layer-selected-02` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |

## Open questions

1. **Focus ring.** The design has none for these bars. The web needs one, so this draft draws a 2 ring inside the tab, as on Tabs.
2. **A tap on the current tab.** The design says it brings the section back to its top. This draft reads that as the first screen from a deeper one, and a scroll to the top on the first screen.
3. **Minimized on Android and web.** The design draws it for both looks, but describes it as iOS behaviour, and its tab is 36, under the 48 touch target. This draft doesn't minimize there. If you do, take taps on the whole 48 surface.
4. **The bottom safe area.** The design is drawn for iOS. This draft takes the larger of 24 and the system's inset.
5. **Large text.** The design's Titles don't grow. The web has no long press to show them large, so this draft lets them grow.
6. **A badge on a tab.** The design has none yet. If one is added, this draft puts a [Badge](badge.md) on the icon's top corner and adds the count to the link's name, such as "ข้อความ, 3 ใหม่".
7. **`aria-current` on a deeper screen.** The design asks for "page", and this page follows it. The link there leads to another page than the one shown, so we suggest "true" on deeper screens.
