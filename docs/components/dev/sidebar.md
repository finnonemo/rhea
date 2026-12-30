# Sidebar: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look of the docked sidebar, in px (dp on Android). The iOS sidebar is the system's own. When to use a Sidebar, and what its rows say, is in its [usage page](../sidebar.md).
> The sizes are read from the design file.

A Sidebar is the column of an app's main destinations down the leading edge of a wide screen. On a small screen the [Tab Bar](tab-bar.md) takes its place.

## Choose a width

| Screen width | The Sidebar |
|---|---|
| Under 500 | none: a Tab Bar |
| 500 to 1079 | collapsed, 64 wide, icons only |
| 1080 to 1271 | expanded, 240 wide |
| 1272 and more | expanded, 320 wide |
| 1440 and more, in a list-and-detail layout | expanded, 360 wide |

## Anatomy

```
Sidebar                  leading edge, full height, no fill
  Header                 the logo, in a 64 band
  List                   scrolls when it is too long
    Row                  up to five fixed destinations: icon and Title
    Group                optional
      Group heading      opens and closes the group
      Row                a destination, one level in
  Footer                 one row, "Menu", that collapses and expands
```

## Color

![One row enabled, selected, hovered, pressed, focused and disabled, in Light and Dark, with the token of each](pictures/sidebar-states.png)

| Row state | Fill | Fill, selected row | Title | Icon | Focus ring |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | none | `--layer-selected-02` | `--text-primary` | `--icon-primary` | none |
| **Hover** | `--layer-hover-01` | `--layer-selected-02` | `--text-primary` | `--icon-primary` | none |
| **Pressed** | `--layer-active-01` | `--layer-active-01` | `--text-primary` | `--icon-primary` | none |
| **Focus** | none | `--layer-selected-02` | `--text-primary` | `--icon-primary` | `--focus`, 2 |
| **Disabled** | none | `--layer-selected-02` | `--text-disabled` | `--icon-disabled` | none |

| Part | Token |
| --- | --- |
| **Sidebar**, docked | none: the page's background shows |
| **Group heading** | `--text-secondary` |
| **Group chevron** | `--icon-secondary` |
| **Subtitle, count** | `--text-secondary` |
| **Logo** | `--icon-primary` |
| **Info, star and check marks at a row's end** | `--link-primary` |

- The selected row has its fill and a solid icon; the others have a regular icon.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | a row | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Count** | a row's end | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Subtitle** | a row | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Group heading** | a group | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |

- The typeface is Finnomena Trek. Use rem in code.
- Icons are Font Awesome Sharp, Regular, and Solid when selected.

## Structure and size

![An expanded sidebar 240 wide and a collapsed one 64 wide, with the header band and the padding](pictures/sidebar-size.png)

![A row, a row in a group and a collapsed row, with their padding and height](pictures/sidebar-row.png)

![A group heading open, closed and focused](pictures/sidebar-group.png)

| Part | Width × height | Padding | Radius |
| --- | --- | --- | --- |
| **Sidebar, expanded** | 240, 320 or 360 × full height | 8 at the sides and the bottom | none |
| **Sidebar, collapsed** | 64 × full height | 8 at the sides and the bottom | none |
| **Header** | fills × 64 | 8 above and below; the logo 16 in when expanded | none |
| **Row, expanded** | fills × at least 48 | left 10, 26 or 42 by level; right 8 | full |
| **Row, collapsed** | 48 × 48 | none: the icon is centred | full |
| **Icon** | 28 wide, 17 | 8 to the Title | none |
| **Group heading** | fills × at least 48 | left 10, right 8 | full |

- Rows touch: there is no gap between them.
- A Title is one line and ends with …. So do the Subtitle and the group heading. A count is never cut.
- A row grows when the user enlarges text.

## States

| State | On the web | What happens |
|---|---|---|
| Selected | `aria-current="page"` | one row, the destination the screen belongs to |
| Hover | `:hover` | the row's fill changes |
| Pressed | `:active` | the row's fill changes |
| Focus | `:focus-visible` | a 2 ring on the row's edge, following its round ends |
| Disabled | `aria-disabled="true"` | dimmed; avoid it, and let the screen say why it is empty |
| Loading | | none: the destinations are known when the screen opens |

## Behaviour

**Current item**

- A destination stays selected on every screen inside it, however deep.
- When the current screen is in a group, its row is selected and the group is open. If the user closes that group, mark its heading as selected too. **Open question 1**

**Groups**

- A tap on a heading opens or closes its group. The chevron points down when open and to the trailing side when closed.
- A group heading has the row's hover, pressed, focus and disabled looks. Its text is in `--text-secondary` until disabled.
- Two levels at most: a destination, and the rows of a group. Deeper pages take [Breadcrumbs](breadcrumbs.md) in the page.
- This draft remembers which groups are open.

**Collapse**

- The Footer row switches between expanded and collapsed. It shows when the screen opens in the form for its width. This draft keeps the user's choice after that.
- When collapsed, group headings are hidden and every row of every group shows its icon. **Open question 2**
- A collapsed row shows its Title in a [Tooltip](tooltip.md) on hover and keyboard focus. **Open question 3**
- The width changes in 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion, it changes at once.

**Scroll**

- The Sidebar doesn't move with the page. When its rows don't fit the height, the list between the Header and the Footer scrolls on its own. **Open question 4**
- Keep the selected row in view when the screen opens.

**Logo**

- The logo isn't a destination in the design. Give it the app's name as its text. **Open question 9**

**On a small screen**

- Under 500 there is no Sidebar, no menu button and no drawer: the Tab Bar shows the same first destinations, in the same order.
- A Tab Bar holds five at most. Put the grouped destinations inside a section's screen. **Open question 5**
- At 500 and more, never hide the Sidebar behind a menu button.
- At 200% zoom a wide window gets narrower in CSS px, so it moves to the collapsed Sidebar or the Tab Bar by the same widths.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Sidebar | `<nav aria-label="…">`, a landmark | the sidebar list of a split view | a navigation drawer; a rail when collapsed |
| Row | a link in a list | a button | a drawer or rail item |
| Current | `aria-current="page"` | Selected | Selected |
| Group heading | a `<button>` with `aria-expanded` and `aria-controls` | a disclosure row, Collapsed or Expanded | Expanded or not |
| Group | a nested list | | |
| Footer row | a `<button>` with `aria-expanded` | a button | a button |
| Keyboard | Tab goes through Header, rows and Footer in order; Enter follows a link; Enter or Space presses a button | | |

- **The landmark's name** says what it holds, such as "เมนูหลัก". Don't add the word "navigation": the screen reader says it.
- **A collapsed row keeps its Title as its name**, with `aria-label` or text hidden from sight. Hide the icon from a screen reader.
- Arrow keys may also move between rows. Tab must still work. **Open question 6**
- A count at a row's end is part of the row's name. Say what it counts, such as "การแจ้งเตือน, 3 ใหม่".
- The row keeps `aria-current="page"` on deeper screens of its section too. **Open question 7**
- Put the `<nav>` before the main content, and give the page a "Skip to main content" link first.

## Example

One way to write it, not the only one.

```html
<nav class="sidebar" aria-label="เมนูหลัก">
  <ul>
    <li><a href="/home" aria-current="page"><span aria-hidden="true" class="icon icon-house"></span><span>หน้าหลัก</span></a></li>
    <li>
      <button type="button" aria-expanded="true" aria-controls="group-account">บัญชี</button>
      <ul id="group-account">
        <li><a href="/documents"><span aria-hidden="true" class="icon icon-file"></span><span>เอกสาร</span></a></li>
      </ul>
    </li>
  </ul>
  <button type="button" aria-expanded="true"><span aria-hidden="true" class="icon icon-bars"></span><span>ย่อเมนู</span></button>
</nav>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] One row is current, and a screen reader says so.
- [ ] Every collapsed row has a name.
- [ ] A group heading says whether it is open.
- [ ] A short window can still reach every row and the Footer.
- [ ] Under 500 the Tab Bar shows, and every destination can still be reached.
- [ ] With text at 200%, nothing overlaps.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--layer-selected-02` | `Layer/layer-selected-02` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--link-primary` | `Link/link-primary` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **A closed group that holds the current screen.** The design keeps it open. This draft marks the heading if the user closes it.
2. **Groups in the collapsed column.** The design hides the headings and says nothing of their rows. This draft shows the rows.
3. **Names in the collapsed column.** The design shows icons only. This draft adds a Tooltip.
4. **Scrolling.** The design says the app scrolls the Sidebar. This draft keeps the Header and Footer still and scrolls the list.
5. **Grouped destinations on a small screen.** The design has a Tab Bar there and doesn't say where the rest go.
6. **Arrow keys.** The design lists them. This draft makes them optional, as for any list of links.
7. **`aria-current` on a deeper screen.** The design asks for "page", and this page follows it. We suggest "true" on deeper screens, where the link leads to another page than the one shown.
8. **The floating sidebar.** The design draws one for iPad. This page doesn't cover it for the web.
9. **The logo as a link.** The design doesn't say. This draft keeps it an image with the app's name; if you make it a link to Home, name it "หน้าหลัก".
