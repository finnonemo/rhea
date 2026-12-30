# Menu: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Android and web look, in px (dp on Android). When to use a Menu, and what to write in it, is in its [usage page](../menu.md).

## Choose the platform's menu or your own

| Platform | Build |
|---|---|
| iOS | the system's menu: `Menu` in SwiftUI, `UIMenu` in UIKit. The system draws the glass, the motion and the haptics. Give it the rows, and don't copy the look on this page |
| Android | the platform's drop-down menu, such as `DropdownMenu`, with this page's look |
| Web | your own, or a menu from your framework, with this page's look |

- A Menu holds **actions**, a **view setting** that takes effect at once, or a short list of places to go. For a value in a form, use a [Select](select.md).
- On iOS only, three frequent actions may sit side by side above the rows, as the system draws them. On Android and web, they are rows like the others.
- The rest of this page is the Android and web look. The order of the rows and the words are the same on iOS.

## Anatomy

```
Trigger               the button that opens the menu
Menu                  the surface, over the trigger
  Section title       optional, names the group under it
  Row                 one action or choice; all of it takes the tap
    Check             only in a menu that holds a choice
    Symbol            optional
    Label             wraps, never cut
    Subtitle          optional, one line
  Submenu row         a chevron at the end; its rows open under it
  Account row         an avatar in place of the Symbol
  Separator           between groups
```

The trigger is the Tertiary Default Medium [Icon button](icon-button.md) with `ellipsis-vertical`.

**Rules for the rows**

- About 10 rows at most. A longer list goes on its own sheet, with a search.
- Most used first. Related rows stay together, with a Separator between groups.
- **Danger** is for a row that deletes or cancels something. It comes last, after a Separator. If the action can't be undone, ask first.
- Give a Symbol to every row of a group, or to none.
- In a menu that holds a choice, every row keeps the Check's box, checked or not, so that the Labels line up.
- Submenus go one level deep, never more.

## Color

![An open menu in Light and Dark, with the token and the radius of its surface](pictures/menu-surface.png)

| Part | Token |
| --- | --- |
| **Surface** | `--layer-01` |
| **Section title** | `--text-secondary` |
| **Separator** | `--border-subtle` |

- The shadow is y 8, blur 24, black at 12%. It hardly shows in the dark themes, where the surface's own colour marks its edge.
- Nothing dims the screen behind it.

![A row with a Subtitle, a checked row, a Danger row and a Disabled row, in Light and Dark, with the tokens of their texts and icons](pictures/menu-color.png)

| State | Row fill | Row fill, open submenu | Label | Subtitle | Symbol, check, chevron | Danger: Label | Danger: Symbol, check | Focus ring |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | none | `--layer-selected-02` | `--text-primary` | `--text-secondary` | `--icon-primary` | `--text-negative` | `--icon-negative` | none |
| **Hover** | `--layer-hover-01` | `--layer-selected-02`, with `--layer-hover-01` over it | `--text-primary` | `--text-secondary` | `--icon-primary` | `--text-negative` | `--icon-negative` | none |
| **Pressed** | `--layer-active-01` | `--layer-selected-02`, with `--layer-active-01` over it | `--text-primary` | `--text-secondary` | `--icon-primary` | `--text-negative` | `--icon-negative` | none |
| **Focus** | none | `--layer-selected-02` | `--text-primary` | `--text-secondary` | `--icon-primary` | `--text-negative` | `--icon-negative` | `--focus`, 2 |
| **Disabled** | none | `--layer-selected-02` | `--text-disabled` | `--text-disabled` | `--icon-disabled` | `--text-disabled` | `--icon-disabled` | none |

- **none** is no fill: the surface shows through.
- Disabled looks the same on a Danger row as on any other.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | every row | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Subtitle** | every row | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Section title** | above a group | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![The button, 48 by 48, and an open menu with sample rows: 10 above and below its rows and 16 at each side](pictures/menu-structure.png)

| Part | Width | Padding top, bottom | Padding left, right | Radius |
| --- | --- | --- | --- | --- |
| **Menu** | 238 | 10 | 16 `--spacing-05` | 12 `--radius-md` |
| **Section title** | fills the menu | 4 `--spacing-02`, 8 `--spacing-03` | 6, 8 `--spacing-03` | none |
| **Separator** | fills the menu | 10 | 8 `--spacing-03` | none; the line is 1 high |

- The sample rows show each kind of row, with Danger last. A Section title starts where the text of a row with no Symbol does.
- In px, with the token's name in code where it has one. The menu is always this wide; its height follows its rows.
- A Section title has the smaller space above it. It stays on one line and ends in "…".

![Three rows: with a Symbol, with a Check and with a Subtitle, with their height, padding, gaps, icon boxes and text styles](pictures/menu-row.png)

![Submenu rows, closed, open, and in a menu with a check, where the left padding is 36](pictures/menu-submenu.png)

![An account row, 56 high with an avatar of 36, without and with a Check](pictures/menu-account.png)

| Row | Min height | Padding left | Padding right | Gap |
| --- | --- | --- | --- | --- |
| **Row** | 48 | 6 | 8 `--spacing-03` | 6 |
| **Submenu row** | 48 | 6; 36 in a menu with a check | 8 `--spacing-03` | 6 |
| **Account row** | 56 | 6 | 8 `--spacing-03` | 6 |

- The height is a minimum. A row grows when its Label wraps, when it has a Subtitle or when the user enlarges text. Everything beside the Label is centred on the row.
- The text has 12 `--spacing-04` above and below it, and 2 `--spacing-01` between the Label and the Subtitle. The Symbol is 8 `--spacing-03` from the text, and so is the avatar.
- The Subtitle stays on one line and ends in "…".
- A row is fully round (`border-radius: 9999px`): this is the shape of its fill and its ring. A row that wraps keeps that shape.
- A submenu row has no Check of its own. Its larger left padding puts it in line with the checked rows: 6, the 24 box and the gap of 6.

| Icon | Box | Glyph size | Weight | Glyph |
| --- | --- | --- | --- | --- |
| **Symbol** | 28 wide | 17 | Regular | your own |
| **Check** | 24 × 24 | 17 | Solid | `check` |
| **Chevron** | none | 15 | Solid | `chevron-right`, or `chevron-down` when open |

- Icons are Font Awesome Sharp. The Symbol is centred in its box, so Labels line up whatever the icon.

**Where it opens**

- From the trigger's own corner, over the trigger: its top right corner for a trigger at the right edge of the screen, its top left corner for one at the left.
- Over everything else on the screen, and never past its edges. **Open question 1**
- One menu is open at a time.

## States

![A row and a Danger row in each state, in Light and Dark](pictures/menu-states.png)

![A submenu row, closed and open, in each state, in Light and Dark](pictures/menu-submenu-states.png)

| State | On the web | What happens |
|---|---|---|
| Hover | `:hover`, only where the device has a pointer: `@media (hover: hover)` | the row gets a fill |
| Pressed | `:active` | the row gets a stronger fill |
| Focus | `:focus-visible` | a 2 ring on the row's edge, half inside and half outside. The row doesn't grow |
| Disabled | `aria-disabled="true"` | the row dims and does nothing |
| Open submenu | `aria-expanded="true"` | the row keeps a fill, and its chevron points down |
| Checked | `aria-checked="true"` | the Check shows. The row gets no fill |

- **Disabled** is for a row the user can use later. Leave out a row that this user can never use.
- A submenu row stays enabled even when all its rows are Disabled, so that people can see what it holds. The same goes for the menu's trigger.
- There is no Skeleton: a menu opens with its rows.

## Behaviour

- Only the user opens a menu, from its trigger. The app never opens one by itself.
- A tap on a row runs it and closes the menu. A tap on a submenu row opens or closes its rows, and the menu stays.
- A tap outside or Escape closes the menu and changes nothing. That tap doesn't also press what is under it. **Open question 2**
- A row whose action needs more from the user ends in "…", and opens a screen or a sheet.
- A submenu's rows open under it and push the rows below down. Opening another submenu closes the first. **Open question 3**

**Motion**

| Change | Web and Android | Reduced motion |
|---|---|---|
| Opens: fades in and grows from 96% to full size, from the corner it opens at | 240 ms, `cubic-bezier(0, 0, 0.38, 0.9)` | fade only |
| Closes: the same, backwards | 150 ms, `cubic-bezier(0.2, 0, 1, 0.9)` | fade only |
| A row's fill or ring | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | the same: it is colour only |

It gives no haptic.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Trigger | `<button aria-haspopup="menu" aria-expanded aria-controls>`, with a name such as "ตัวเลือกเพิ่มเติม" | a button with a label | an icon button with a content description, read as expanded or collapsed |
| Menu | `role="menu"`, named by its trigger with `aria-labelledby` | the system's | the system's |
| Row | `role="menuitem"` | the system's | `DropdownMenuItem` |
| Row that holds a choice | `menuitemradio` where one is chosen, `menuitemcheckbox` where several can be, with `aria-checked`. **Open question 4** | selected | selected |
| Submenu row | `menuitem` with `aria-haspopup="menu"` and `aria-expanded`; its rows in their own `role="menu"` | expanded or collapsed | expanded or collapsed |
| Group with a Section title | `role="group"`, named by the title | the system's | the title is read as text |
| Separator | `role="separator"` | hidden | hidden |
| Disabled | `aria-disabled="true"` | read as dimmed | read as disabled |

- A row's name is its Label, and its Subtitle is a description (`aria-describedby`). Hide the Symbol, the Check and the chevron from a screen reader.
- The words of a Danger row say what it does. Red alone is not enough.

**Keyboard**, on the web:

| Key | On the trigger | In the menu |
|---|---|---|
| Space, Enter | opens the menu, on the first row | runs the row, or opens the submenu |
| Down, Up | Down opens the menu, on the first row | the next or the previous row; from the last, back to the first |
| Home, End | | the first or the last row |
| Right | | on a submenu row: opens it and goes to its first row |
| Left | | in a submenu: closes it and goes back to its row |
| A letter | | the next row that starts with it |
| Escape | | closes the menu |
| Tab | moves on | closes the menu and moves on |

- Focus moves into the menu when it opens, and goes back to the trigger when it closes, except with Tab. If the row opened a screen or a sheet, focus goes there.
- Only one row is in the Tab order at a time: `tabindex="0"` on the current row and `-1` on the others.
- The arrows also stop on a Disabled row, so that a screen reader can find it. **Open question 5**
- The design gives the arrows, Home, End and Escape. The other keys are the draft's. **Open question 5**

## Example

One way to write it, not the only one.

```html
<button type="button" id="more" class="icon-button" aria-label="ตัวเลือกเพิ่มเติม"
        aria-haspopup="menu" aria-expanded="true" aria-controls="more-menu"></button>

<div id="more-menu" class="menu" role="menu" aria-labelledby="more">
  <button type="button" role="menuitem" tabindex="0"><span class="icon" aria-hidden="true"></span> แชร์</button>
  <button type="button" role="menuitem" tabindex="-1"><span class="icon" aria-hidden="true"></span> เพิ่มในรายการโปรด</button>
  <div role="separator"></div>
  <button type="button" role="menuitem" tabindex="-1" class="danger"><span class="icon" aria-hidden="true"></span> ลบ</button>
</div>
```

A menu that holds a choice, opened by a button with the id `sort`:

```html
<div class="menu" role="menu" aria-labelledby="sort">
  <div role="group" aria-labelledby="sort-title">
    <div id="sort-title">เรียงตาม</div>
    <button type="button" role="menuitemradio" aria-checked="true" tabindex="0">ชื่อ</button>
    <button type="button" role="menuitemradio" aria-checked="false" tabindex="-1">ราคาล่าสุด</button>
  </div>
</div>
```

## Check your build

- [ ] On iOS, it is the system's own menu.
- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It opens from the trigger's corner and stays on the screen at both edges.
- [ ] A tap on any part of a row runs it, and every row is at least 48 high.
- [ ] The keyboard alone can open it, reach every row, open a submenu and close it, and focus goes back to the trigger.
- [ ] The ring shows for the keyboard and not for a mouse or a finger.
- [ ] A screen reader says which row is checked, and whether a submenu is open.
- [ ] A long Thai Label wraps, and with text at 200% nothing is cut except a long Subtitle or Section title.
- [ ] With reduced motion, it fades and doesn't grow.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-negative` | `Icon/icon-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-active-01` | `Layer/layer-active-01` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--layer-hover-01` | `Layer/layer-hover-01` | Navy/5A `#01172b0d` | Black/15A `#00000026` | White/8A `#ffffff14` | White/8A `#ffffff14` |
| `--layer-selected-02` | `Layer/layer-selected-02` | Navy/8A `#01172b14` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-negative` | `Text/text-negative` | Red/145 `#9d0606` | Red/40 `#fcadad` | Red/45 `#fba3a3` | Red/45 `#fba3a3` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Near the bottom, and tall menus.** The design only opens downward and gives no longest height. This draft moves the menu up until it fits, keeps it 16 from the top and bottom of the screen, and lets its rows scroll inside.
2. **The tap that closes it.** The design says a tap outside closes the menu, and no more. In this draft that tap does nothing else, so nobody presses a button by mistake.
3. **Submenus.** The design draws a submenu's rows under it, but not how they move, or whether two can be open. This draft opens one at a time, in 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`, or at once with reduced motion.
4. **Roles of a choice.** The design names `menuitemcheckbox` for every choice. This draft uses `menuitemradio` where only one can be chosen, so that a screen reader says so.
5. **More keys.** This draft adds Right and Left for submenus, a letter to jump, Down on the trigger, and Tab to leave. Its arrows also stop on a Disabled row.
