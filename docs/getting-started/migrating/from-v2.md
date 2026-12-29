# Migrating from v2

The guide for a product team moving from v2 (the `(v2) Components / Core` library) to v3 (`(v3) Components / Core`). The token tables are generated from the [tokens](../../foundations/tokens/README.md).

## Overview

v3 changes three things a v2 product notices:

- **Colour tokens follow Carbon's names, and many values moved.** v2 drew text from Navy (`#01172b`); v3 draws it from Black at an alpha (`text-primary` is `Black/85A`), and the dark themes are neutral greys rather than v2's inverted Navy. A token whose name stayed can still be **VALUE CHANGED**: check the screen, not only the name.
- **Fewer tokens per role.** v2's `field-01`…`03`, `icon/placeholder` and `icon/helper`, `text/error` and `text/sell` each fold into one v3 token (**MERGED**). v2's `*-on-color-*` variants are gone: one `text-on-color` and one `icon-on-color` serve every colour fill.
- **Data colours moved.** The asset class, sector, fund type and tax-saving colours of v2's Charts library are `Domain/*` in the Theme, with a Dark value; Risk (suitability, fund risk, credit rating) is new.
- **Titles are lighter.** Large Title to Title 3 were 500 Medium in v2 and are 400 Regular in v3; the Display and Quotation sizes changed too.
- **A Theme token aliases a Primitive in code too.** The tables give the alias beside the colour, and the Primitives to create first.
- **Seven widths, not four.** 12 columns start at 988, not 1080.

The Components collections, a component's own sizes and paddings, are not in these tables. [Not in these tables](#not-in-these-tables) lists everything left out, and why.

### The four themes

v3's Theme has four modes: **Light**, **Ash** (mid grey), **Onyx** (dark grey) and **Dark** (black). A token has the same name in all four; only what it aliases changes.

- **Ship the ones your product needs.** Light alone is fine, and so is Light with one dark theme. Theme colour concept says what each is for.
- **The tables below read Light / Dark.** For Ash or Onyx, take the same token's alias from its column in [Theme tokens](../../foundations/tokens/theme.md) and [Chart tokens](../../foundations/tokens/chart.md). Don't work it out from Dark: Ash's fields and secondary buttons are darker than the surface they sit on, and many data colours take their own step.
- **Did you copy v3's colours before 26 December 2026?** Copy the Primitives and the Theme and chart tokens again, together. No name changed, but the `Grey` steps have new values, matched to iOS, and some tokens moved to another step. Light changes too: `background-secondary` was `#f2f2f2` and is now `#f2f2f7`.
- **A token can't fix what doesn't use one.** Look for hard-coded colours, custom views, images and banners, and colours an API sends, in every theme you ship.

### How to read the tables

One row per v3 token, with the v2 token or tokens it replaces, its name in code, its value, and a Status. Starting from a name in your code? **Find your v2 token** lists every v2 name A to Z with where it goes.

| Status | Meaning | What to do |
|---|---|---|
| **NO CHANGE** | Same name, same Light and Dark values. | Nothing. |
| **UPDATED** | The role is the same; the name changed. | Rename. |
| **VALUE CHANGED** | Same name; Light or Dark resolves to another colour. | Keep the name; check the screen. |
| **SPLIT** | One v2 token became several v3 tokens. | Pick the v3 token by its Note. |
| **MERGED** | Several v2 tokens became this one. | Replace each with this token. |
| **NEW** | No v2 counterpart. | Create it in your theme. |

A v2 token no v3 token takes is in **Removed v2 tokens**, with what to use instead.

### Find the old names in your code

Download [`token-scan.mjs`](../../../tools/token-scan.mjs) at the root of your repository and run it there, with Node 18 or later. It skips itself; don't commit it.

```bash
curl -fO https://raw.githubusercontent.com/finnonemo/rhea/main/tools/token-scan.mjs
node token-scan.mjs . --from v2
```

It prints one line per use: the file and line, the v2 name, and its v3 token and status. It changes nothing. A token used by its hex isn't found.

### Components

Finnomena DS v3 has components in Figma, not a code package. A designer swaps the component in the Figma file; a developer updates the product's own component to the v3 spec, with the tokens below.

The tables below give the v3 component for each v2 component.

- **None** means v3 has no component for it.
- v2 components marked 🚫 aren't listed, nor are parts used only inside another component, such as `Tab Item` or `PIN Slot`: they come with the component.
- v2 names are spelled as they are in Figma (`Groupped`, `Intricsic`).
- A size name can stay while its height changes, so compare heights, not names.

#### Buttons and links

| v2 | v3 | What changes |
|---|---|---|
| Button, `Type=Text + Icon` | [Button](../../components/button.md) | `Style` splits into `Hierarchy` (Primary, Secondary, Tertiary) and `Type` (Default, Brand, Danger). Size `Default` is `Medium`, `Expressive` is `Medium (Expressive)`; the other heights keep their names. New: `State=Focus`, and an `iOS` axis for the glass look. |
| Button, `Shape=Rect` | [Button](../../components/button.md) | New work takes the pill. `Rect button` stays only for v3 screens that already use it. |
| Button, `Size=Text` | [Link](../../components/link.md) or [Button](../../components/button.md) | v3 has no 24 px button. Use Link if the tap goes somewhere, or Button `Size=XSmall` (28) if it does something: `Hierarchy=Secondary`, or Tertiary to cancel or skip. |
| Button, `Type=Icon` | [Icon button](../../components/icon-button.md) | Its own component. `Rect`, `Expressive` and `Text` are gone, and so is a Tertiary Danger; `XLarge` (64) is new. |
| Links | [Link](../../components/link.md) | `Style=Secondary` is gone: use Highlight or Primary. The icon sits after the label, not before it. `Large` is new. |
| Button Dock - iPhone (Compact), - XR, - iPad (Regular) | [Button dock](../../components/button-dock.md) | Three components become one. `Layout` picks the arrangement: Stacked, Two, Three, One, or Split for iPad. The checkbox goes in the accessory. |

#### Fields and selection

| v2 | v3 | What changes |
|---|---|---|
| Text Field | [Text field](../../components/text-field.md) | The Description line is gone: use the helper text. New states include Success, Warning, Read-only, Loading and Skeleton. |
| Number Field - Baht, - Unit, - Percent | [Text field](../../components/text-field.md) | Three components become Text field with `Unit` on; the unit is Baht, Units or Percent. |
| Amount Field (v1), (v2), (v3), Text Field (v3) | [Amount field](../../components/amount-field.md) | For the one large amount a screen is for; an amount in a form is a Text field with `Unit`. `Size` becomes `Text style` (Display 1, Large Title, Title 1). `Suggested` and the clear button are gone. Text Field (v3) is this field holding a word, such as "ทั้งหมด", in place of a number. |
| Amount Suggestion Item | [Button](../../components/button.md) or [Selection tag](../../components/selection-tag.md) | Under an Amount field, small Secondary Buttons. Use Selection tags where the picked amount must show as selected. |
| OTP Field, PIN Code (v2) | [PIN code](../../components/pin-code.md) | One component: a cell shows a digit for an OTP and a dot for a PIN. `Length` is 6 or 4. One size (48) replaces three. |
| Search Field | [Search field](../../components/search-field.md) | The Description line is gone. New: Loading, Skeleton and an `iOS` axis. |
| Select | [Select](../../components/select.md) | The Description line is gone. The open list is not part of the component: place a Menu under the field. |
| Date Picker | Date picker | The field and its calendar. `Type=Range` is new. For a typed date with no calendar, use [Date field](../../components/date-field.md). |
| Date Picker Calendar (web, iOS) | [Date and time](../../components/date-and-time.md) | One calendar for every platform: `Style` Inline or Compact, and `iOS` for the look. The separate month and year views are gone. |
| Checkbox | [Checkbox](../../components/checkbox.md) | One size replaces three. Read-only, Invalid and Warning are gone. `Type` (Full-bleed, Inset, Icon only) and `Alignment` are new. |
| Radio | [Radio](../../components/radio.md) | As Checkbox. `Selection=Checked` is now `Selected`. |
| Checkbox (Groupped), Radio (Groupped) | None | No group component: stack Checkboxes or Radios on the page. The horizontal group is gone. |
| Toggle | [Toggle](../../components/toggle.md) | `Size=Small` and `Style=Color` are gone. `Style=Toggle only`, `State=Pressed` and an `iOS` axis are new. |

#### Tags

| v2 | v3 | What changes |
|---|---|---|
| Display Tag | Display tag | **Sizes are renamed, so `Large` in v2 is not `Large` in v3**: Extra Large → Large (40), Large → Medium (32), Medium → Small (24), Small → XSmall (20). `Style` is `Hierarchy`, `Gray` is `Light Grey`. `Hover` and `Clear` are gone: it can't be tapped. |
| Selection Tag | [Selection tag](../../components/selection-tag.md) | The same renames as Display tag. `Selected` is a new axis. `Clear` is `Remove`. |
| Display Icon Tag, Selection Icon Tag | Display tag or [Selection tag](../../components/selection-tag.md) | v3 tags always have a label: add one of one or two words after the icon. If it is an action, use an [Icon button](../../components/icon-button.md). |
| Rich Text | Display tag | `Hierarchy=Tertiary`. If `Clear` is on, use a [Selection tag](../../components/selection-tag.md) with `Remove` on. |
| AI Label, AI Label - Inline | None | Nothing replaces it in v3. |

#### Messages

| v2 | v3 | What changes |
|---|---|---|
| Banner | [In-line banner](../../components/banner.md) or [Contextual banner](../../components/contextual-banner.md) | Pick by where the action sits: beside the message (In-line) or on its own line under it (Contextual). `Hierachy` High and Low become `Hierarchy` Primary and Secondary. The six statuses stay. |
| System Banner | [System banner](../../components/system-banner.md), for a message about the whole app only | v2 used it for one account's status too. A lost connection, planned maintenance or a required update takes a System banner. An account's status, such as an expired KYC, takes a [Contextual banner](../../components/contextual-banner.md). Maintenance that stops the app takes an [Empty state](../../components/empty-state.md) over the whole page. Something the user must acknowledge first takes an [Alert](../../components/alert.md). |
| Snackbar | [Snackbar](../../components/snackbar.md) | It sits at the top of the screen. `Style` splits into `Leading` (Icon, None, Loading) and `Status` (Info, Success, Warning, Error); Failure and Deleted are gone. |
| Toast | [Snackbar](../../components/snackbar.md) or [In-line banner](../../components/banner.md) | One short message: Snackbar. A title with a paragraph: In-line banner, or Contextual banner when the action needs its own line. `Advise` is gone. |
| Tooltip | [Tooltip](../../components/tooltip.md) or [Toggletip](../../components/toggletip.md) | Tooltip names an icon-only button or defines a term, on the web. `Type=Standard`, and any tip opened by a tap, is Toggletip. |
| Empty State (v1), (v2) | [Empty state](../../components/empty-state.md) | No HTTP code or type axis: set the artwork, title, description and button per case. Loading is a Skeleton, not an empty state. |

#### Cards and tiles

| v2 | v3 | What changes |
|---|---|---|
| Message Card | [Message card](../../components/message-card.md) | For a campaign, a feature or an offer. Default and Gray become `Style=White`, Yellow becomes Light and Navy becomes Dark. `Hierachy` is gone. |
| Action Card with a status | [Contextual banner](../../components/contextual-banner.md) | `Positive` is `Success` and `Negative` is `Error`; Warning, Info and the two Cautions keep their names. Use `Artwork=Icon`. |
| Action Card, `Status` Default, Brand, Primary or Highlight | [Tile](../../components/tile.md) | Not a v3 component: build it in the product from a Tile, with the icon, title, description and button. |
| Investor Card | None | Not a v3 component: build it in the product. If the card is tapped, use an [Action tile](../../components/tile.md); if not, see Tile, `Type=Default`. |
| Tile, `Type=Default` | None | Put content that isn't tapped on the page itself, with a [Section heading](../../components/section-heading.md) and [List items](../../components/list-item.md). If it has one button, use an [Action tile](../../components/tile.md) with the Button in its Slot; the tile itself isn't tapped. |
| Tile, `Type=Clickable` | [Action tile](../../components/tile.md) | Tile is two components now; this one opens a place or starts an action. No Disabled state. |
| Tile, `Type` Single-select, Multi-select or Toggle | [Selection tile](../../components/tile.md) | The control is `Trailing content` Radio, Checkbox or Toggle, and `Selected` is an axis. No Disabled state. |
| Payment Lists | [List item control](../../components/list-item.md) | Not a v3 component: rows with a Radio, and the bank mark as the leading artwork. |
| Balance Link - Error | None | Show a [Value](../../components/value.md) at `State=Empty` (`-- ฿`) with a [Button](../../components/button.md) `Hierarchy=Secondary`, `Size=XSmall` that loads it again, and Skeleton while it loads. If the whole section failed, use an [Empty state](../../components/empty-state.md). |
| Payment Tiles | [List item control](../../components/list-item.md) | Not a v3 component: v3 shows bank accounts and cards as rows, not tiles. |

#### Lists and tables

| v2 | v3 | What changes |
|---|---|---|
| Tables: Left / Title, Right / Label + Icon, Right / Detail, Right / Date and Time, Left / Date and Time, Right / Recurring Date, Right / Bank Account | [List item](../../components/list-item.md) or [Table](../../components/table.md) | v2 paired cells into a row by hand. In v3 the row is the component: a List item for one term and its detail, a Table for columns. |
| Tables: Right / Value, Right / Value + Percent | [Value](../../components/value.md) | One component. `Class` becomes `Text style`: Label is Body and Footnote stays. Caption becomes Footnote, the smallest. `Change` is None, Positive, Negative or Zero, `Unit` is Baht, Units or Percent, and `--` is `State=Empty`. |
| Tables: Left / Value | [Value](../../components/value.md) | `Text style=Large Title` for the screen's one total, Title 1 where room is tight, such as a sheet, and Body in a row. The label and description sit outside it. |
| Header / Portfolio Value Item | None | Not a v3 component: build it in the product, a label with each [Value](../../components/value.md). A gain or loss takes `Change`; an API error takes `State=Empty`. |
| Menu, with its Menu List Item, Search Item and Header Item | [Menu](../../components/menu.md) | The three sizes are gone, and Destructive is `Danger`. No results is an Empty state inside the menu. |
| Header Item above a list | [Section heading](../../components/section-heading.md) | `Size` Large, Medium and Small become `Hierarchy` Primary, Secondary and Tertiary. |
| Separator | [Divider](../../components/divider.md) | It fills its container; `Inset=Start` starts it 16 in. |
| Dash-line | [Divider](../../components/divider.md) | v3 has no dashed line. Where space already sets the groups apart, use no line. |

#### Sheets and dialogs

| v2 | v3 | What changes |
|---|---|---|
| Dialog | [Alert](../../components/alert.md) | For a short question with two or three answers. Artwork, a logo, a close button or longer content goes in a Sheet. |
| Sheets - iPhone, Sheets (v2), Sheets - Web (v2) Compact | [Sheet - iPhone](../../components/sheet.md) | `iOS=False` is the Android and web look. Artwork goes in the content. |
| Sheets - iPad, Sheets - Web (v2) Regular | [Sheet - iPad](../../components/sheet.md) | Centred over the dimming. Page Sheet and Form Sheet are one component. |
| Sheet Header Item | Toolbar - Top | Comes inside the Sheet, as its header. |
| Sheet Action Item | [Button dock](../../components/button-dock.md) | A sheet's footer. For a short list of choices, use an [Action Sheet](../../components/action-sheet.md). |
| Modal Action Item | [Alert](../../components/alert.md) | An Alert has its own buttons. |
| Dimming Overlay | [Sheet](../../components/sheet.md) | Sheet brings its own dimming. Elsewhere, use the `overlay` token. |

#### Navigation

| v2 | v3 | What changes |
|---|---|---|
| Navigation Bar - iPhone, - iOS 26 | Toolbar - Top | `iOS=True`. |
| App Bar - Android, - XR | Toolbar - Top | `iOS=False`, for Android and the web. |
| Navigation Bar - iPad (Regular), (Compact) | Toolbar - Top - iPad | Both take the iPad toolbar. In a column under 600 wide, its Slots hold fewer buttons. |
| Controls - Leading, Controls - Trailing | [Icon button group](../../components/icon-button.md) | Placed inside a toolbar. |
| Header, Sub-header (web) | None | v3 has no web site header: build it in the product. A web app uses Toolbar - Top `iOS=False` with a [Sidebar](../../components/sidebar.md). |
| Tabs, Tabs - Intricsic Width, Tabs - XR | [Tabs](../../components/tabs.md) | One component: `Width` is Fixed or Intrinsic. The Warning and Danger tabs are gone: put the status in the content, or use a Badge. |
| Breadcrumb | [Breadcrumbs](../../components/breadcrumbs.md) | `Compact` is gone. A path that doesn't fit collapses into the Overflow item (`⋯`), which opens a [Menu](../../components/menu.md) with the hidden links. |

#### Progress and artwork

| v2 | v3 | What changes |
|---|---|---|
| Progress Bar | [Progress bar](../../components/progress-bar.md) | The stepped bar is Progress steps, `Artwork=Bar`. Cancel and Refund are gone. |
| Progress Circle | [Progress circle](../../components/progress-circle.md) | The sizes changed: v2 has 18, 24, 40 and 48; v3 has XSmall 15, Small 24, Medium 36, Large 48 and XLarge 64. `Mode=On Color` is gone. |
| Progress Indicator (v1), (v2) | [Progress steps](../../components/progress-steps.md) | `Direction` is Vertical, Vertical reverse (v1's Z->A) or Horizontal. |
| Avatar | [Avatar](../../components/avatar.md) | XSmall to XLarge keep their sizes (28 to 80). XXLarge (116) becomes 3XLarge (128), or 2XLarge (96) where room is tight. |
| Logo / Finnomena | None | Not in the component library: the logos are in `(v3) Foundations / Icons`, on the page `Brand marks / Finnomena`. |
| Skeleton / Artwork, / Label, / Caption | None | Use the component's own `State=Skeleton`. |

#### New in v3

These have no v2 component: [Accordion](../../components/accordion.md), [Badge](../../components/badge.md), File upload, [Narrow action tile](../../components/narrow-action-tile.md), [Pagination](../../components/pagination.md), [Password field](../../components/password-field.md), [Popover](../../components/popover.md), [Segmented control](../../components/segmented-control.md), [Sidebar](../../components/sidebar.md), [Slider](../../components/slider.md), [Sliding button](../../components/sliding-button.md), [Stepper](../../components/stepper.md), [Tab Bar](../../components/tab-bar.md), [Text area](../../components/text-area.md), and the charts.

#### Deprecated in v3

These v3 components are already deprecated (🚫) and shouldn't be adopted:

| Deprecated | Use instead |
|---|---|
| 🚫 Detail row | List item, with no action |
| 🚫 Grouped list | List items stacked on the page, or Menu |
| 🚫 Navigation | Tab Bar (Bottom, Rail, Top) and Sidebar |
| 🚫 Top navigation bar | Toolbar - Top, `iOS=False` |

<!-- generated: never edited by hand -->

## Summary

Every product-facing v3 token, one row each, with its value. **NEW** is a token your product has to create: 461 in all. What is left out, and why: [Not in these tables](#not-in-these-tables).

| Section | v3 tokens | NO CHANGE | UPDATED | VALUE CHANGED | SPLIT | MERGED | NEW |
|---|---|---|---|---|---|---|---|
| Primitives | 319 | 0 | 184 | 0 | 0 | 12 | 123 |
| Color | 190 | 10 | 57 | 43 | 0 | 30 | 50 |
| Button, Tag, Banner and Notification | 296 | 3 | 185 | 15 | 0 | 31 | 62 |
| Typography | 18 | 0 | 16 | 0 | 0 | 1 | 1 |
| Spacing, Sizing and Radius | 34 | 0 | 14 | 0 | 0 | 7 | 13 |
| Breakpoint and Layout | 137 | 0 | 3 | 1 | 4 | 2 | 127 |
| Chart | 120 | 0 | 35 | 0 | 0 | 0 | 85 |
| **All** | 1114 | 13 | 494 | 59 | 4 | 83 | 461 |

### Names in code

The v3 token is the Figma variable's path (`Text/text-primary`). The **CSS variable** column is the name to give it in code: the path's last part when that says its group (`--text-primary`, `--layer-01`), else the whole path (`--accent-green-100`).

## Primitives

All values: [Color tokens](../../foundations/tokens/color.md).

Create these first: a Theme token aliases a Primitive and never holds a colour itself, so `--text-primary` is `var(--black-85a)`, not a hex. A product still binds the Theme token. Listed are the steps a Theme or a chart token uses; the palette has more.

v2 wrote an opaque step `navy-opaque/75` and an alpha one `navy/75`. v3 writes them `Navy/75` and `Navy/75A`, so rename the alpha steps first: done the other way, `navy-opaque/75` turns into a name the second pass renames again. v2's `gray` is `Light Grey`; v3's `Grey` is a neutral v2 didn't have. The same step isn't always the same colour: most steps above 100 changed, Yellow, Blue and Red the most.

| v3 token | CSS variable | v2 token | Status | Value | Note |
|---|---|---|---|---|---|
| `Black/100` | `--black-100` | `black/100` | **UPDATED** | `#000000` |  |
| `Black/85A` | `--black-85a` | `black/85` | **UPDATED** | `#000000d9` |  |
| `Black/65A` | `--black-65a` | `black/65` | **UPDATED** | `#000000a6` |  |
| `Black/50A` | `--black-50a` | `black/50` | **UPDATED** | `#00000080` |  |
| `Black/45A` | `--black-45a` | `black/45` | **UPDATED** | `#00000073` |  |
| `Black/30A` | `--black-30a` | `black/30` | **UPDATED** | `#0000004d` |  |
| `Black/25A` | `--black-25a` | `black/25` | **UPDATED** | `#00000040` |  |
| `Black/20A` | `--black-20a` | `black/20` | **UPDATED** | `#00000033` |  |
| `Black/18A` | `--black-18a` | – | **NEW** | `#0000002e` |  |
| `Black/15A` | `--black-15a` | `black/15` | **UPDATED** | `#00000026` |  |
| `Black/12A` | `--black-12a` | `black/12` | **UPDATED** | `#0000001f` |  |
| `Black/8A` | `--black-8a` | `black/8` | **UPDATED** | `#00000014` |  |
| `Black/5A` | `--black-5a` | `black/5` | **UPDATED** | `#0000000d` |  |
| `White/0` | `--white-0` | `white/0` | **UPDATED** | `#ffffff00` |  |
| `White/100` | `--white-100` | `white/100` | **UPDATED** | `#ffffff` |  |
| `White/70A` | `--white-70a` | – | **NEW** | `#ffffffb2` |  |
| `White/65A` | `--white-65a` | `white/65` | **UPDATED** | `#ffffffa6` |  |
| `White/45A` | `--white-45a` | `white/45` | **UPDATED** | `#ffffff73` |  |
| `White/25A` | `--white-25a` | `white/25` | **UPDATED** | `#ffffff40` |  |
| `White/18A` | `--white-18a` | – | **NEW** | `#ffffff2e` |  |
| `White/15A` | `--white-15a` | `white/15` | **UPDATED** | `#ffffff26` |  |
| `White/12A` | `--white-12a` | `white/12` | **UPDATED** | `#ffffff1f` |  |
| `White/10A` | `--white-10a` | `white/10` | **UPDATED** | `#ffffff1a` |  |
| `White/8A` | `--white-8a` | `white/8` | **UPDATED** | `#ffffff14` |  |
| `White/5A` | `--white-5a` | `white/5` | **UPDATED** | `#ffffff0d` |  |
| `White/3A` | `--white-3a` | `white/3` | **UPDATED** | `#ffffff08` |  |
| `Grey/0` | `--grey-0` | – | **NEW** | `#ffffff` |  |
| `Grey/5` | `--grey-5` | – | **NEW** | `#f2f2f7` |  |
| `Grey/10` | `--grey-10` | – | **NEW** | `#e5e5ea` |  |
| `Grey/15` | `--grey-15` | – | **NEW** | `#d9d9de` |  |
| `Grey/40` | `--grey-40` | – | **NEW** | `#99999e` |  |
| `Grey/45` | `--grey-45` | – | **NEW** | `#8e8e93` |  |
| `Grey/50` | `--grey-50` | – | **NEW** | `#7c7c80` |  |
| `Grey/55` | `--grey-55` | – | **NEW** | `#636366` |  |
| `Grey/60` | `--grey-60` | – | **NEW** | `#545456` |  |
| `Grey/65` | `--grey-65` | – | **NEW** | `#48484a` |  |
| `Grey/70` | `--grey-70` | – | **NEW** | `#3a3a3c` |  |
| `Grey/75` | `--grey-75` | – | **NEW** | `#333335` |  |
| `Grey/80` | `--grey-80` | – | **NEW** | `#2c2c2e` |  |
| `Grey/85` | `--grey-85` | – | **NEW** | `#242426` |  |
| `Grey/90` | `--grey-90` | – | **NEW** | `#1c1c1e` |  |
| `Grey/95` | `--grey-95` | – | **NEW** | `#161618` |  |
| `Grey/100` | `--grey-100` | – | **NEW** | `#000000` |  |
| `Yellow/5` | `--yellow-5` | `yellow-opaque/5` | **UPDATED** | `#fefff5` |  |
| `Yellow/10` | `--yellow-10` | `yellow-opaque/10` | **UPDATED** | `#fefeec` | v2 was `#fdfee8`. Its value changed too. |
| `Yellow/15` | `--yellow-15` | `yellow-opaque/15` | **UPDATED** | `#fdfee2` |  |
| `Yellow/25` | `--yellow-25` | `yellow-opaque/25` | **UPDATED** | `#fcfece` | v2 was `#fbfdbf`. Its value changed too. |
| `Yellow/50` | `--yellow-50` | `yellow-opaque/50` | **UPDATED** | `#f9fc9e` | v2 was `#f8fc97`. Its value changed too. |
| `Yellow/75` | `--yellow-75` | `yellow-opaque/75` | **UPDATED** | `#f5fb6d` | v2 was `#f5fb6b`. Its value changed too. |
| `Yellow/85` | `--yellow-85` | `yellow-opaque/85` | **UPDATED** | `#f4fa59` |  |
| `Yellow/100` | `--yellow-100` | `yellow-opaque/100`, `yellow/100` | **MERGED** | `#f2f93c` |  |
| `Yellow/115` | `--yellow-115` | `yellow-opaque/115` | **UPDATED** | `#eff80f` | v2 was `#ced433`. Its value changed too. |
| `Yellow/120` | `--yellow-120` | – | **NEW** | `#e7f007` |  |
| `Yellow/125` | `--yellow-125` | `yellow-opaque/125` | **UPDATED** | `#d9e107` | v2 was `#b5bb2d`. Its value changed too. |
| `Yellow/130` | `--yellow-130` | – | **NEW** | `#cad206` |  |
| `Yellow/135` | `--yellow-135` | `yellow-opaque/135` | **UPDATED** | `#bcc306` | v2 was `#9da227`. Its value changed too. |
| `Yellow/140` | `--yellow-140` | – | **NEW** | `#adb406` |  |
| `Yellow/145` | `--yellow-145` | `yellow-opaque/145` | **UPDATED** | `#9fa505` | v2 was `#858921`. Its value changed too. |
| `Yellow/150` | `--yellow-150` | `yellow-opaque/150` | **UPDATED** | `#919605` | v2 was `#797d1e`. Its value changed too. |
| `Yellow/155` | `--yellow-155` | `yellow-opaque/155` | **UPDATED** | `#828704` | v2 was `#6d701b`. Its value changed too. |
| `Yellow/160` | `--yellow-160` | – | **NEW** | `#747804` |  |
| `Yellow/165` | `--yellow-165` | `yellow-opaque/165` | **UPDATED** | `#656903` | v2 was `#555715`. Its value changed too. |
| `Yellow/175` | `--yellow-175` | `yellow-opaque/175` | **UPDATED** | `#484b02` | v2 was `#3d3e0f`. Its value changed too. |
| `Yellow/185` | `--yellow-185` | `yellow-opaque/185` | **UPDATED** | `#2b2d01` | v2 was `#242509`. Its value changed too. |
| `Yellow/25A` | `--yellow-25a` | `yellow/25` | **UPDATED** | `#f2f93c40` |  |
| `Yellow/18A` | `--yellow-18a` | – | **NEW** | `#f2f93c2e` |  |
| `Yellow/12A` | `--yellow-12a` | – | **NEW** | `#f2f93c1f` |  |
| `Yellow/0A` | `--yellow-0a` | – | **NEW** | `#f2f93c00` |  |
| `Navy/3` | `--navy-3` | `navy-opaque/3` | **UPDATED** | `#f7f8f9` |  |
| `Navy/5` | `--navy-5` | `navy-opaque/5` | **UPDATED** | `#f2f3f4` |  |
| `Navy/8` | `--navy-8` | `navy-opaque/8` | **UPDATED** | `#ebecee` |  |
| `Navy/10` | `--navy-10` | `navy-opaque/10` | **UPDATED** | `#e6e8ea` |  |
| `Navy/15` | `--navy-15` | `navy-opaque/15` | **UPDATED** | `#d9dcdf` |  |
| `Navy/25` | `--navy-25` | `navy-opaque/25` | **UPDATED** | `#c0c5ca` | v2 was `#bfc5ca`. Its value changed too. |
| `Navy/35` | `--navy-35` | `navy-opaque/35` | **UPDATED** | `#a6aeb5` |  |
| `Navy/40` | `--navy-40` | – | **NEW** | `#99a2aa` |  |
| `Navy/50` | `--navy-50` | `navy-opaque/50` | **UPDATED** | `#808b95` |  |
| `Navy/55` | `--navy-55` | `navy-opaque/55` | **UPDATED** | `#737f8a` |  |
| `Navy/60` | `--navy-60` | – | **NEW** | `#677480` |  |
| `Navy/65` | `--navy-65` | `navy-opaque/65` | **UPDATED** | `#5a6875` |  |
| `Navy/70` | `--navy-70` | – | **NEW** | `#4d5d6b` |  |
| `Navy/75` | `--navy-75` | `navy-opaque/75` | **UPDATED** | `#415160` |  |
| `Navy/80` | `--navy-80` | – | **NEW** | `#344555` |  |
| `Navy/90` | `--navy-90` | – | **NEW** | `#1a2e40` |  |
| `Navy/95` | `--navy-95` | `navy-opaque/95` | **UPDATED** | `#0e2336` |  |
| `Navy/100` | `--navy-100` | `navy-opaque/100`, `navy/100` | **MERGED** | `#01172b` |  |
| `Navy/115` | `--navy-115` | `navy-opaque/115` | **UPDATED** | `#011425` |  |
| `Navy/150` | `--navy-150` | `navy-opaque/150` | **UPDATED** | `#000b16` | v2 was `#010c16`. Its value changed too. |
| `Navy/160` | `--navy-160` | – | **NEW** | `#000911` |  |
| `Navy/45A` | `--navy-45a` | `navy/45` | **UPDATED** | `#01172b73` |  |
| `Navy/25A` | `--navy-25a` | `navy/25` | **UPDATED** | `#01172b40` |  |
| `Navy/15A` | `--navy-15a` | `navy/15` | **UPDATED** | `#01172b26` |  |
| `Navy/12A` | `--navy-12a` | `navy/12` | **UPDATED** | `#01172b1f` |  |
| `Navy/10A` | `--navy-10a` | `navy/10` | **UPDATED** | `#01172b1a` |  |
| `Navy/8A` | `--navy-8a` | `navy/8` | **UPDATED** | `#01172b14` |  |
| `Navy/5A` | `--navy-5a` | `navy/5` | **UPDATED** | `#01172b0d` |  |
| `Navy/0A` | `--navy-0a` | – | **NEW** | `#01172b00` |  |
| `Light Grey/5` | `--light-grey-5` | `gray-opaque/5` | **UPDATED** | `#fbfcfc` |  |
| `Light Grey/10` | `--light-grey-10` | `gray-opaque/10` | **UPDATED** | `#f6f9fa` |  |
| `Light Grey/25` | `--light-grey-25` | `gray-opaque/25` | **UPDATED** | `#e9eff2` |  |
| `Light Grey/30` | `--light-grey-30` | – | **NEW** | `#e4ecf0` |  |
| `Light Grey/50` | `--light-grey-50` | `gray-opaque/50` | **UPDATED** | `#d3dfe6` | v2 was `#d3dfe5`. Its value changed too. |
| `Light Grey/75` | `--light-grey-75` | `gray-opaque/75` | **UPDATED** | `#bccfd9` |  |
| `Light Grey/100` | `--light-grey-100` | `gray-opaque/100`, `gray/100` | **MERGED** | `#a6bfcc` |  |
| `Light Grey/150` | `--light-grey-150` | `gray-opaque/150` | **UPDATED** | `#436476` | v2 was `#536066`. Its value changed too. |
| `Light Grey/160` | `--light-grey-160` | – | **NEW** | `#36505e` |  |
| `Light Grey/25A` | `--light-grey-25a` | `gray/25` | **UPDATED** | `#a6bfcc40` |  |
| `Light Grey/18A` | `--light-grey-18a` | – | **NEW** | `#a6bfcc2e` |  |
| `Light Grey/15A` | `--light-grey-15a` | `gray/15` | **UPDATED** | `#a6bfcc26` |  |
| `Light Grey/12A` | `--light-grey-12a` | – | **NEW** | `#a6bfcc1f` |  |
| `Light Grey/8A` | `--light-grey-8a` | – | **NEW** | `#a6bfcc14` |  |
| `Green/5` | `--green-5` | `green-opaque/5` | **UPDATED** | `#f2fef8` |  |
| `Green/10` | `--green-10` | `green-opaque/10` | **UPDATED** | `#e6fdf0` | v2 was `#e5fdf0`. Its value changed too. |
| `Green/15` | `--green-15` | `green-opaque/15` | **UPDATED** | `#d9fbe9` |  |
| `Green/20` | `--green-20` | – | **NEW** | `#ccfae1` |  |
| `Green/25` | `--green-25` | `green-opaque/25` | **UPDATED** | `#bff9da` |  |
| `Green/30` | `--green-30` | – | **NEW** | `#b3f8d3` |  |
| `Green/40` | `--green-40` | – | **NEW** | `#99f5c4` |  |
| `Green/50` | `--green-50` | `green-opaque/50` | **UPDATED** | `#80f3b5` |  |
| `Green/60` | `--green-60` | – | **NEW** | `#66f1a6` |  |
| `Green/65` | `--green-65` | `green-opaque/65` | **UPDATED** | `#59ef9f` |  |
| `Green/70` | `--green-70` | – | **NEW** | `#4dee97` |  |
| `Green/75` | `--green-75` | `green-opaque/75` | **UPDATED** | `#40ed90` |  |
| `Green/90` | `--green-90` | – | **NEW** | `#19e97a` |  |
| `Green/100` | `--green-100` | `green-opaque/100`, `green/100` | **MERGED** | `#00e76b` |  |
| `Green/105` | `--green-105` | `green-opaque/105` | **UPDATED** | `#00db66` |  |
| `Green/110` | `--green-110` | – | **NEW** | `#00d060` |  |
| `Green/115` | `--green-115` | `green-opaque/115` | **UPDATED** | `#00c45b` |  |
| `Green/120` | `--green-120` | – | **NEW** | `#00b956` |  |
| `Green/125` | `--green-125` | `green-opaque/125` | **UPDATED** | `#00ad50` |  |
| `Green/130` | `--green-130` | – | **NEW** | `#00a24b` |  |
| `Green/135` | `--green-135` | `green-opaque/135` | **UPDATED** | `#009646` |  |
| `Green/140` | `--green-140` | – | **NEW** | `#008b40` |  |
| `Green/145` | `--green-145` | `green-opaque/145` | **UPDATED** | `#007f3b` |  |
| `Green/150` | `--green-150` | `green-opaque/150` | **UPDATED** | `#007435` | v2 was `#007436`. Its value changed too. |
| `Green/155` | `--green-155` | `green-opaque/155` | **UPDATED** | `#006830` |  |
| `Green/160` | `--green-160` | – | **NEW** | `#005c2b` |  |
| `Green/165` | `--green-165` | `green-opaque/165` | **UPDATED** | `#005125` |  |
| `Green/175` | `--green-175` | `green-opaque/175` | **UPDATED** | `#003a1b` |  |
| `Green/25A` | `--green-25a` | `green/25` | **UPDATED** | `#00e76b40` |  |
| `Green/18A` | `--green-18a` | – | **NEW** | `#00e76b2e` |  |
| `Green/15A` | `--green-15a` | `green/15` | **UPDATED** | `#00e76b26` |  |
| `Green/12A` | `--green-12a` | – | **NEW** | `#00e76b1f` |  |
| `Green/0A` | `--green-0a` | – | **NEW** | `#00e76b00` |  |
| `Blue/5` | `--blue-5` | `blue-opaque/5` | **UPDATED** | `#f6fdff` |  |
| `Blue/10` | `--blue-10` | `blue-opaque/10` | **UPDATED** | `#eefaff` | v2 was `#edfaff`. Its value changed too. |
| `Blue/15` | `--blue-15` | `blue-opaque/15` | **UPDATED** | `#e5f8ff` |  |
| `Blue/25` | `--blue-25` | `blue-opaque/25` | **UPDATED** | `#d3f3ff` |  |
| `Blue/45` | `--blue-45` | `blue-opaque/45` | **UPDATED** | `#b0e9ff` |  |
| `Blue/50` | `--blue-50` | `blue-opaque/50` | **UPDATED** | `#a8e7ff` | v2 was `#a7e7ff`. Its value changed too. |
| `Blue/60` | `--blue-60` | – | **NEW** | `#96e2ff` |  |
| `Blue/65` | `--blue-65` | `blue-opaque/65` | **UPDATED** | `#8de0ff` |  |
| `Blue/75` | `--blue-75` | `blue-opaque/75` | **UPDATED** | `#7cdbff` |  |
| `Blue/85` | `--blue-85` | `blue-opaque/85` | **UPDATED** | `#6ad6ff` |  |
| `Blue/95` | `--blue-95` | `blue-opaque/95` | **UPDATED** | `#59d1ff` |  |
| `Blue/100` | `--blue-100` | `blue-opaque/100`, `blue/100` | **MERGED** | `#50cfff` |  |
| `Blue/115` | `--blue-115` | `blue-opaque/115` | **UPDATED** | `#1ec1ff` | v2 was `#44b0d9`. Its value changed too. |
| `Blue/120` | `--blue-120` | – | **NEW** | `#0dbdff` |  |
| `Blue/125` | `--blue-125` | `blue-opaque/125` | **UPDATED** | `#00b6fb` | v2 was `#3c9bbf`. Its value changed too. |
| `Blue/130` | `--blue-130` | – | **NEW** | `#00aaeb` |  |
| `Blue/135` | `--blue-135` | `blue-opaque/135` | **UPDATED** | `#009eda` | v2 was `#3487a6`. Its value changed too. |
| `Blue/140` | `--blue-140` | – | **NEW** | `#0092c9` |  |
| `Blue/150` | `--blue-150` | `blue-opaque/150` | **UPDATED** | `#007aa8` | v2 was `#286880`. Its value changed too. |
| `Blue/155` | `--blue-155` | `blue-opaque/155` | **UPDATED** | `#006d97` | v2 was `#245d73`. Its value changed too. |
| `Blue/160` | `--blue-160` | – | **NEW** | `#006186` |  |
| `Blue/175` | `--blue-175` | `blue-opaque/175` | **UPDATED** | `#003d54` | v2 was `#143440`. Its value changed too. |
| `Blue/180` | `--blue-180` | – | **NEW** | `#003143` |  |
| `Blue/190` | `--blue-190` | – | **NEW** | `#001821` |  |
| `Blue/25A` | `--blue-25a` | `blue/25` | **UPDATED** | `#50cfff40` |  |
| `Blue/18A` | `--blue-18a` | – | **NEW** | `#50cfff2e` |  |
| `Blue/12A` | `--blue-12a` | – | **NEW** | `#50cfff1f` |  |
| `Blue/0A` | `--blue-0a` | – | **NEW** | `#50cfff00` |  |
| `Purple/5` | `--purple-5` | `purple-opaque/5` | **UPDATED** | `#fbf6fc` |  |
| `Purple/10` | `--purple-10` | `purple-opaque/10` | **UPDATED** | `#f7edf9` | v2 was `#f6ecf9`. Its value changed too. |
| `Purple/15` | `--purple-15` | `purple-opaque/15` | **UPDATED** | `#f2e3f6` |  |
| `Purple/25` | `--purple-25` | `purple-opaque/25` | **UPDATED** | `#ead1f0` |  |
| `Purple/40` | `--purple-40` | – | **NEW** | `#ddb5e7` |  |
| `Purple/45` | `--purple-45` | `purple-opaque/45` | **UPDATED** | `#d9ace4` |  |
| `Purple/50` | `--purple-50` | `purple-opaque/50` | **UPDATED** | `#d5a3e1` | v2 was `#d5a2e1`. Its value changed too. |
| `Purple/55` | `--purple-55` | `purple-opaque/55` | **UPDATED** | `#d099de` |  |
| `Purple/60` | `--purple-60` | – | **NEW** | `#cc90db` |  |
| `Purple/65` | `--purple-65` | `purple-opaque/65` | **UPDATED** | `#c887d8` |  |
| `Purple/70` | `--purple-70` | – | **NEW** | `#c47ed5` |  |
| `Purple/75` | `--purple-75` | `purple-opaque/75` | **UPDATED** | `#bf74d2` |  |
| `Purple/80` | `--purple-80` | – | **NEW** | `#bb6bcf` |  |
| `Purple/85` | `--purple-85` | `purple-opaque/85` | **UPDATED** | `#b762cc` |  |
| `Purple/90` | `--purple-90` | – | **NEW** | `#b359c9` |  |
| `Purple/100` | `--purple-100` | `purple-opaque/100`, `purple/100` | **MERGED** | `#aa46c3` |  |
| `Purple/115` | `--purple-115` | `purple-opaque/115` | **UPDATED** | `#9337aa` | v2 was `#913ca6`. Its value changed too. |
| `Purple/120` | `--purple-120` | – | **NEW** | `#8a34a0` |  |
| `Purple/130` | `--purple-130` | – | **NEW** | `#792d8c` |  |
| `Purple/25A` | `--purple-25a` | `purple/25` | **UPDATED** | `#aa46c340` |  |
| `Purple/18A` | `--purple-18a` | – | **NEW** | `#aa46c32e` |  |
| `Purple/15A` | `--purple-15a` | `purple/15` | **UPDATED** | `#aa46c326` |  |
| `Purple/12A` | `--purple-12a` | – | **NEW** | `#aa46c31f` |  |
| `Purple/0A` | `--purple-0a` | – | **NEW** | `#aa46c300` |  |
| `Red/5` | `--red-5` | `red-opaque/5` | **UPDATED** | `#fff5f5` |  |
| `Red/8` | `--red-8` | – | **NEW** | `#feefef` |  |
| `Red/10` | `--red-10` | `red-opaque/10` | **UPDATED** | `#feebeb` | v2 was `#feeaea`. Its value changed too. |
| `Red/15` | `--red-15` | `red-opaque/15` | **UPDATED** | `#fee0e0` |  |
| `Red/20` | `--red-20` | – | **NEW** | `#fdd6d6` |  |
| `Red/25` | `--red-25` | `red-opaque/25` | **UPDATED** | `#fdcccc` |  |
| `Red/35` | `--red-35` | `red-opaque/35` | **UPDATED** | `#fcb7b7` |  |
| `Red/40` | `--red-40` | – | **NEW** | `#fcadad` |  |
| `Red/45` | `--red-45` | `red-opaque/45` | **UPDATED** | `#fba3a3` |  |
| `Red/50` | `--red-50` | `red-opaque/50` | **UPDATED** | `#fb9999` | v2 was `#fb9898`. Its value changed too. |
| `Red/55` | `--red-55` | `red-opaque/55` | **UPDATED** | `#fb8e8e` |  |
| `Red/60` | `--red-60` | – | **NEW** | `#fa8484` |  |
| `Red/70` | `--red-70` | – | **NEW** | `#f97070` |  |
| `Red/75` | `--red-75` | `red-opaque/75` | **UPDATED** | `#f96565` |  |
| `Red/85` | `--red-85` | `red-opaque/85` | **UPDATED** | `#f85151` |  |
| `Red/90` | `--red-90` | – | **NEW** | `#f84747` |  |
| `Red/95` | `--red-95` | `red-opaque/95` | **UPDATED** | `#f73c3c` |  |
| `Red/100` | `--red-100` | `red-opaque/100`, `red/100` | **MERGED** | `#f73232` |  |
| `Red/110` | `--red-110` | – | **NEW** | `#f61515` |  |
| `Red/115` | `--red-115` | `red-opaque/115` | **UPDATED** | `#f30909` | v2 was `#d22b2b`. Its value changed too. |
| `Red/120` | `--red-120` | – | **NEW** | `#e50909` |  |
| `Red/125` | `--red-125` | `red-opaque/125` | **UPDATED** | `#d60808` | v2 was `#b92626`. Its value changed too. |
| `Red/130` | `--red-130` | – | **NEW** | `#c80808` |  |
| `Red/135` | `--red-135` | `red-opaque/135` | **UPDATED** | `#ba0707` | v2 was `#a12020`. Its value changed too. |
| `Red/140` | `--red-140` | – | **NEW** | `#ac0707` |  |
| `Red/145` | `--red-145` | `red-opaque/145` | **UPDATED** | `#9d0606` | v2 was `#881c1c`. Its value changed too. |
| `Red/160` | `--red-160` | – | **NEW** | `#720404` |  |
| `Red/170` | `--red-170` | – | **NEW** | `#560303` |  |
| `Red/25A` | `--red-25a` | `red/25` | **UPDATED** | `#f7323240` |  |
| `Red/18A` | `--red-18a` | – | **NEW** | `#f732322e` |  |
| `Red/15A` | `--red-15a` | `red/15` | **UPDATED** | `#f7323226` |  |
| `Red/12A` | `--red-12a` | – | **NEW** | `#f732321f` |  |
| `Red/0A` | `--red-0a` | – | **NEW** | `#f7323200` |  |
| `Orange/5` | `--orange-5` | `orange-opaque/5` | **UPDATED** | `#fef7f3` |  |
| `Orange/10` | `--orange-10` | `orange-opaque/10` | **UPDATED** | `#fef0e8` | v2 was `#feefe7`. Its value changed too. |
| `Orange/15` | `--orange-15` | `orange-opaque/15` | **UPDATED** | `#fde8dc` |  |
| `Orange/25` | `--orange-25` | `orange-opaque/25` | **UPDATED** | `#fcd8c4` |  |
| `Orange/45` | `--orange-45` | `orange-opaque/45` | **UPDATED** | `#f9b995` |  |
| `Orange/50` | `--orange-50` | `orange-opaque/50` | **UPDATED** | `#f9b28a` | v2 was `#f9b189`. Its value changed too. |
| `Orange/55` | `--orange-55` | `orange-opaque/55` | **UPDATED** | `#f8aa7e` |  |
| `Orange/60` | `--orange-60` | – | **NEW** | `#f7a272` |  |
| `Orange/65` | `--orange-65` | `orange-opaque/65` | **UPDATED** | `#f79a66` |  |
| `Orange/75` | `--orange-75` | `orange-opaque/75` | **UPDATED** | `#f58b4f` |  |
| `Orange/80` | `--orange-80` | – | **NEW** | `#f58343` |  |
| `Orange/85` | `--orange-85` | `orange-opaque/85` | **UPDATED** | `#f47b37` |  |
| `Orange/90` | `--orange-90` | – | **NEW** | `#f3742b` |  |
| `Orange/100` | `--orange-100` | `orange-opaque/100`, `orange/100` | **MERGED** | `#f26414` |  |
| `Orange/105` | `--orange-105` | `orange-opaque/105` | **UPDATED** | `#ec5d0d` | v2 was `#e65f13`. Its value changed too. |
| `Orange/115` | `--orange-115` | `orange-opaque/115` | **UPDATED** | `#d3540c` | v2 was `#ce5511`. Its value changed too. |
| `Orange/120` | `--orange-120` | – | **NEW** | `#c74f0b` |  |
| `Orange/125` | `--orange-125` | `orange-opaque/125` | **UPDATED** | `#ba4a0a` | v2 was `#b54b0f`. Its value changed too. |
| `Orange/130` | `--orange-130` | – | **NEW** | `#ae450a` |  |
| `Orange/145` | `--orange-145` | `orange-opaque/145` | **UPDATED** | `#893608` | v2 was `#85370b`. Its value changed too. |
| `Orange/25A` | `--orange-25a` | `orange/25` | **UPDATED** | `#f2641440` |  |
| `Orange/18A` | `--orange-18a` | – | **NEW** | `#f264142e` |  |
| `Orange/15A` | `--orange-15a` | `orange/15` | **UPDATED** | `#f2641426` |  |
| `Orange/12A` | `--orange-12a` | – | **NEW** | `#f264141f` |  |
| `Orange/0A` | `--orange-0a` | – | **NEW** | `#f2641400` |  |
| `Indigo/0` | `--indigo-0` | – | **NEW** | `#ffffff` |  |
| `Indigo/3` | `--indigo-3` | `indigo-opaque/3` | **UPDATED** | `#f8f8fe` |  |
| `Indigo/5` | `--indigo-5` | `indigo-opaque/5` | **UPDATED** | `#f3f3fe` |  |
| `Indigo/10` | `--indigo-10` | `indigo-opaque/10` | **UPDATED** | `#e8e8fd` |  |
| `Indigo/12` | `--indigo-12` | – | **NEW** | `#e3e3fc` |  |
| `Indigo/15` | `--indigo-15` | `indigo-opaque/15` | **UPDATED** | `#dcdcfb` |  |
| `Indigo/18` | `--indigo-18` | – | **NEW** | `#d5d5fb` |  |
| `Indigo/20` | `--indigo-20` | – | **NEW** | `#d1d1fa` |  |
| `Indigo/25` | `--indigo-25` | `indigo-opaque/25` | **UPDATED** | `#c5c5f9` |  |
| `Indigo/30` | `--indigo-30` | – | **NEW** | `#bab9f8` |  |
| `Indigo/35` | `--indigo-35` | `indigo-opaque/35` | **UPDATED** | `#aeaef7` |  |
| `Indigo/40` | `--indigo-40` | – | **NEW** | `#a3a2f5` |  |
| `Indigo/45` | `--indigo-45` | `indigo-opaque/45` | **UPDATED** | `#9797f4` |  |
| `Indigo/50` | `--indigo-50` | `indigo-opaque/50` | **UPDATED** | `#8c8bf3` | v2 was `#8b8bf3`. Its value changed too. |
| `Indigo/55` | `--indigo-55` | `indigo-opaque/55` | **UPDATED** | `#807ff2` |  |
| `Indigo/60` | `--indigo-60` | – | **NEW** | `#7474f1` |  |
| `Indigo/65` | `--indigo-65` | `indigo-opaque/65` | **UPDATED** | `#6968ef` |  |
| `Indigo/70` | `--indigo-70` | – | **NEW** | `#5d5dee` |  |
| `Indigo/75` | `--indigo-75` | `indigo-opaque/75` | **UPDATED** | `#5251ed` |  |
| `Indigo/85` | `--indigo-85` | `indigo-opaque/85` | **UPDATED** | `#3b3aeb` |  |
| `Indigo/90` | `--indigo-90` | – | **NEW** | `#2f2ee9` |  |
| `Indigo/100` | `--indigo-100` | `indigo-opaque/100`, `indigo/100` | **MERGED** | `#1817e7` |  |
| `Indigo/115` | `--indigo-115` | `indigo-opaque/115` | **UPDATED** | `#1414c4` |  |
| `Indigo/130` | `--indigo-130` | – | **NEW** | `#1110a2` |  |
| `Indigo/150` | `--indigo-150` | `indigo-opaque/150` | **UPDATED** | `#0c0c74` |  |
| `Indigo/170` | `--indigo-170` | – | **NEW** | `#070745` |  |
| `Indigo/40A` | `--indigo-40a` | – | **NEW** | `#1817e766` |  |
| `Indigo/30A` | `--indigo-30a` | – | **NEW** | `#1817e74d` |  |
| `Indigo/25A` | `--indigo-25a` | `indigo/25` | **UPDATED** | `#1817e740` |  |
| `Indigo/20A` | `--indigo-20a` | – | **NEW** | `#1817e733` |  |
| `Indigo/10A` | `--indigo-10a` | `indigo/10` | **UPDATED** | `#1817e71a` |  |
| `Indigo/0A` | `--indigo-0a` | – | **NEW** | `#1817e700` |  |
| `Violet/5` | `--violet-5` | `violet-opaque/5` | **UPDATED** | `#f8f6fc` |  |
| `Violet/8` | `--violet-8` | – | **NEW** | `#f3f0fa` |  |
| `Violet/20` | `--violet-20` | – | **NEW** | `#e1daf3` |  |
| `Violet/35` | `--violet-35` | `violet-opaque/35` | **UPDATED** | `#cbbeea` |  |
| `Violet/50` | `--violet-50` | `violet-opaque/50` | **UPDATED** | `#b5a3e1` | v2 was `#b5a2e1`. Its value changed too. |
| `Violet/55` | `--violet-55` | `violet-opaque/55` | **UPDATED** | `#ae99de` |  |
| `Violet/65` | `--violet-65` | `violet-opaque/65` | **UPDATED** | `#9f87d8` |  |
| `Violet/75` | `--violet-75` | `violet-opaque/75` | **UPDATED** | `#9074d2` |  |
| `Violet/90` | `--violet-90` | – | **NEW** | `#7a59c9` |  |
| `Violet/100` | `--violet-100` | `violet-opaque/100`, `violet/100` | **MERGED** | `#6b46c3` |  |
| `Violet/105` | `--violet-105` | `violet-opaque/105` | **UPDATED** | `#643ebe` | v2 was `#6643b9`. Its value changed too. |
| `Violet/135` | `--violet-135` | `violet-opaque/135` | **UPDATED** | `#442a82` | v2 was `#462e7f`. Its value changed too. |
| `Violet/155` | `--violet-155` | `violet-opaque/155` | **UPDATED** | `#2f1d5a` | v2 was `#302058`. Its value changed too. |
| `Violet/175` | `--violet-175` | `violet-opaque/175` | **UPDATED** | `#1a1032` | v2 was `#1b1231`. Its value changed too. |
| `Teal/15` | `--teal-15` | `teal-opaque/15` | **UPDATED** | `#e3f6f1` |  |
| `Teal/40` | `--teal-40` | – | **NEW** | `#b5e7db` |  |
| `Teal/75` | `--teal-75` | `teal-opaque/75` | **UPDATED** | `#74d2bb` |  |
| `Teal/100` | `--teal-100` | `teal-opaque/100`, `teal/100` | **MERGED** | `#46c3a4` |  |
| `Teal/105` | `--teal-105` | `teal-opaque/105` | **UPDATED** | `#3ebe9e` | v2 was `#43b99c`. Its value changed too. |
| `Teal/120` | `--teal-120` | – | **NEW** | `#34a085` |  |
| `Teal/130` | `--teal-130` | – | **NEW** | `#2d8c75` |  |
| `Teal/140` | `--teal-140` | – | **NEW** | `#277864` |  |
| `Teal/155` | `--teal-155` | `teal-opaque/155` | **UPDATED** | `#1d5a4b` | v2 was `#20584a`. Its value changed too. |
| `Teal/170` | `--teal-170` | – | **NEW** | `#133c32` |  |
| `Teal/180` | `--teal-180` | – | **NEW** | `#0d2821` |  |
| `Teal/185` | `--teal-185` | `teal-opaque/185` | **UPDATED** | `#0a1e19` | v2 was `#0a1d19`. Its value changed too. |
| `Magenta/30` | `--magenta-30` | – | **NEW** | `#fdc2df` |  |
| `Magenta/55` | `--magenta-55` | `magenta-opaque/55` | **UPDATED** | `#fb8ec4` |  |
| `Magenta/90` | `--magenta-90` | – | **NEW** | `#f8479f` |  |
| `Magenta/100` | `--magenta-100` | `magenta-opaque/100`, `magenta/100` | **MERGED** | `#f73294` |  |
| `Magenta/105` | `--magenta-105` | `magenta-opaque/105` | **UPDATED** | `#f6248d` | v2 was `#eb308d`. Its value changed too. |
| `Magenta/130` | `--magenta-130` | – | **NEW** | `#c80867` |  |
| `Magenta/145` | `--magenta-145` | `magenta-opaque/145` | **UPDATED** | `#9d0651` | v2 was `#881c51`. Its value changed too. |

## Color

All values: [Theme tokens](../../foundations/tokens/theme.md).

**Aliases** is what the token points to in Light / Dark, and the next column the colour that gives. Set the alias in code, not the colour. Ash and Onyx are on the Theme tokens page.

| v3 token | CSS variable | v2 token | Status | Aliases | Light / Dark | Note |
|---|---|---|---|---|---|---|
| `Text/text-primary` | `--text-primary` | `text/primary` | **VALUE CHANGED** | `Black/85A / White/100` | `#000000d9 / #ffffff` | v2 was `#01172b / #ffffff`. |
| `Text/text-secondary` | `--text-secondary` | `text/secondary` | **VALUE CHANGED** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` | v2 was `#01172ba6 / #ffffffa6`. |
| `Text/text-placeholder` | `--text-placeholder` | `text/placeholder` | **VALUE CHANGED** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` | v2 was `#01172ba6 / #ffffffa6`. |
| `Text/text-on-color` | `--text-on-color` | `text/on-color` | **VALUE CHANGED** | `White/100 / White/100` | `#ffffff / #ffffff` | v2 was `#ffffff / #01172b`. |
| `Text/text-on-color-disabled` | `--text-on-color-disabled` | `text/on-color-disabled` | **VALUE CHANGED** | `White/45A / White/45A` | `#ffffff73 / #ffffff73` | v2 was `#ffffff73 / #01172b73`. |
| `Text/text-on-brand` | `--text-on-brand` | – | **NEW** | `Black/85A / Black/85A` | `#000000d9 / #000000d9` | Text on `button-brand` and `background-brand`. v2 used `text/primary` there. |
| `Text/text-helper` | `--text-helper` | `text/helper` | **VALUE CHANGED** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` | v2 was `#01172ba6 / #ffffffa6`. |
| `Text/text-positive` | `--text-positive` | `text/positive`, `text/buy` | **MERGED** | `Green/155 / Green/105` | `#006830 / #00db66` | v2 was `#007436 / #009646`. Buy colours are positive in v3. Its value changed too. |
| `Text/text-negative` | `--text-negative` | `text/negative`, `text/error`, `text/sell` | **MERGED** | `Red/145 / Red/45` | `#9d0606 / #fba3a3` | v2 was `#f73232 / #f73232`. Error and sell text are negative in v3; an error message's icon takes `icon-negative`. Its value changed too. |
| `Text/text-inverse` | `--text-inverse` | `text/inverse` | **VALUE CHANGED** | `White/100 / Black/85A` | `#ffffff / #000000d9` | v2 was `#ffffff / #01172b`. |
| `Text/text-disabled` | `--text-disabled` | `text/disabled` | **VALUE CHANGED** | `Black/45A / White/45A` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. |
| `Text/text-inverse-disabled` | `--text-inverse-disabled` | – | **NEW** | `White/45A / Black/45A` | `#ffffff73 / #00000073` |  |
| `Text/text-tertiary` | `--text-tertiary` | – | **NEW** | `Black/20A / White/25A` | `#00000033 / #ffffff40` |  |
| `Icon/icon-primary` | `--icon-primary` | `icon/primary` | **VALUE CHANGED** | `Black/85A / White/100` | `#000000d9 / #ffffff` | v2 was `#01172b / #ffffff`. |
| `Icon/icon-secondary` | `--icon-secondary` | `icon/secondary`, `icon/placeholder`, `icon/helper` | **MERGED** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` |  |
| `Icon/icon-on-color` | `--icon-on-color` | `icon/on-color` | **VALUE CHANGED** | `White/100 / White/100` | `#ffffff / #ffffff` | v2 was `#ffffff / #01172b`. |
| `Icon/icon-on-color-disabled` | `--icon-on-color-disabled` | `icon/on-color-disabled` | **VALUE CHANGED** | `White/45A / White/45A` | `#ffffff73 / #ffffff73` | v2 was `#ffffff73 / #01172b73`. |
| `Icon/icon-on-brand` | `--icon-on-brand` | – | **NEW** | `Black/85A / Black/85A` | `#000000d9 / #000000d9` |  |
| `Icon/icon-positive` | `--icon-positive` | `icon/positive`, `icon/buy` | **MERGED** | `Green/155 / Green/105` | `#006830 / #00db66` | v2 was `#007436 / #009646`. Its value changed too. |
| `Icon/icon-warning` | `--icon-warning` | – | **NEW** | `Orange/115 / Orange/90` | `#d3540c / #f3742b` |  |
| `Icon/icon-negative` | `--icon-negative` | `icon/negative`, `icon/error`, `icon/sell` | **MERGED** | `Red/145 / Red/45` | `#9d0606 / #fba3a3` | v2 was `#f73232 / #f73232`. Its value changed too. |
| `Icon/icon-inverse` | `--icon-inverse` | `icon/inverse` | **VALUE CHANGED** | `White/100 / Black/85A` | `#ffffff / #000000d9` | v2 was `#ffffff / #01172b`. |
| `Icon/icon-disabled` | `--icon-disabled` | `icon/disabled` | **VALUE CHANGED** | `Black/45A / White/45A` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. |
| `Icon/icon-inverse-disabled` | `--icon-inverse-disabled` | – | **NEW** | `White/45A / Black/45A` | `#ffffff73 / #00000073` |  |
| `Icon/icon-tertiary` | `--icon-tertiary` | – | **NEW** | `Black/20A / White/25A` | `#00000033 / #ffffff40` |  |
| `Field/field` | `--field` | `field/field-01`, `field/field-02`, `field/field-03` | **MERGED** | `Navy/10A / White/12A` | `#01172b1a / #ffffff1f` | One field fill on every layer, not one per layer. |
| `Field/field-hover` | `--field-hover` | `field/field-hover-01`, `field/field-hover-02`, `field/field-hover-03` | **MERGED** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` | v2 was `#01172b0d / #ffffff0d`. Its value changed too. |
| `Field/field-disabled` | `--field-disabled` | – | **NEW** | `Navy/5A / White/3A` | `#01172b0d / #ffffff08` |  |
| `Border/border-subtle` | `--border-subtle` | `border/subtle` | **VALUE CHANGED** | `Black/12A / White/18A` | `#0000001f / #ffffff2e` | v2 was `#01172b0d / #ffffff26`. |
| `Border/border-on-color` | `--border-on-color` | – | **NEW** | `Black/5A / Black/5A` | `#0000000d / #0000000d` |  |
| `Border/border-subtle-selected` | `--border-subtle-selected` | `border/subtle-selected` | **NO CHANGE** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Border/border-strong` | `--border-strong` | `border/strong` | **NO CHANGE** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Border/border-tile` | `--border-tile` | `border/tile` | **NO CHANGE** | `Navy/5A / White/5A` | `#01172b0d / #ffffff0d` |  |
| `Border/border-interactive` | `--border-interactive` | `border/interactive` | **VALUE CHANGED** | `Indigo/75 / Indigo/50` | `#5251ed / #8c8bf3` | v2 was `#0000001a / #0000001a`. |
| `Border/border-inverse` | `--border-inverse` | `border/inverse` | **VALUE CHANGED** | `White/100 / Black/100` | `#ffffff / #000000` | v2 was `#ffffff / #01172b`. |
| `Border/border-disabled` | `--border-disabled` | `border/disabled` | **NO CHANGE** | `Navy/45A / White/45A` | `#01172b73 / #ffffff73` |  |
| `Support/support-success` | `--support-success` | `support/success` | **VALUE CHANGED** | `Green/135 / Green/115` | `#009646 / #00c45b` | v2 was `#00ad50 / #00ad50`. |
| `Support/support-warning` | `--support-warning` | `support/warning` | **VALUE CHANGED** | `Orange/115 / Orange/90` | `#d3540c / #f3742b` | v2 was `#f26414 / #f26414`. |
| `Support/support-error` | `--support-error` | `support/error` | **VALUE CHANGED** | `Red/125 / Red/115` | `#d60808 / #f30909` | v2 was `#f73232 / #f73232`. |
| `Support/support-info` | `--support-info` | `support/info` | **VALUE CHANGED** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` | v2 was `#01172b / #01172b`. |
| `Support/support-caution-major` | `--support-caution-major` | `support/caution-major` | **VALUE CHANGED** | `Navy/150 / Navy/35` | `#000b16 / #a6aeb5` | v2 was `#01172b / #01172b`. |
| `Support/support-caution-minor` | `--support-caution-minor` | `support/caution-minor` | **VALUE CHANGED** | `Navy/100 / Navy/50` | `#01172b / #808b95` | v2 was `#01172b / #01172b`. |
| `Support/support-undefined` | `--support-undefined` | `support/undefined` | **VALUE CHANGED** | `Violet/100 / Purple/75` | `#6b46c3 / #bf74d2` | v2 was `#01172b / #01172b`. |
| `Focus/focus` | `--focus` | `focus/focus` | **VALUE CHANGED** | `Indigo/65 / Indigo/55` | `#6968ef / #807ff2` | v2 was `#5251ed / #5251ed`. |
| `Focus/focus-inset` | `--focus-inset` | `focus/inset` | **VALUE CHANGED** | `White/100 / Black/100` | `#ffffff / #000000` | v2 was `#ffffff / #01172b`. |
| `Focus/focus-inverse` | `--focus-inverse` | `focus/inverse` | **VALUE CHANGED** | `White/100 / Black/100` | `#ffffff / #000000` | v2 was `#ffffff / #01172b`. |
| `Status/status-primary` | `--status-primary` | – | **NEW** | `Green/125 / White/100` | `#00ad50 / #ffffff` | Status dots and badges. Each `status-*` aliases its `support-*` token. |
| `Status/status-success` | `--status-success` | – | **NEW** | `support-success / support-success` | `#009646 / #00c45b` |  |
| `Status/status-warning` | `--status-warning` | – | **NEW** | `support-warning / support-warning` | `#d3540c / #f3742b` |  |
| `Status/status-error` | `--status-error` | – | **NEW** | `support-error / support-error` | `#d60808 / #f30909` |  |
| `Status/status-info` | `--status-info` | – | **NEW** | `support-info / support-info` | `#1817e7 / #8c8bf3` |  |
| `Status/status-caution-major` | `--status-caution-major` | – | **NEW** | `support-caution-major / support-caution-major` | `#000b16 / #a6aeb5` |  |
| `Status/status-caution-minor` | `--status-caution-minor` | – | **NEW** | `support-caution-minor / support-caution-minor` | `#01172b / #808b95` |  |
| `Skeleton/skeleton-element` | `--skeleton-element` | `miscellaneous/skeleton/element` | **UPDATED** | `Navy/15 / Grey/70` | `#d9dcdf / #3a3a3c` | v2 was `#d9dcdf / #d9dcdf`. Its value changed too. |
| `Skeleton/skeleton-background` | `--skeleton-background` | `miscellaneous/skeleton/background` | **UPDATED** | `Navy/10 / Grey/80` | `#e6e8ea / #2c2c2e` | v2 was `#e6e8ea / #e6e8ea`. Its value changed too. |
| `Skeleton/skeleton-element-inverse` | `--skeleton-element-inverse` | – | **NEW** | `Grey/75 / Navy/15` | `#333335 / #d9dcdf` |  |
| `Miscellaneous/highlight` | `--miscellaneous-highlight` | `miscellaneous/highlight` | **VALUE CHANGED** | `Indigo/10A / Indigo/25A` | `#1817e71a / #1817e740` | v2 was `#1817e71a / #ffffff`. |
| `Miscellaneous/interactive` | `--miscellaneous-interactive` | `miscellaneous/interactive`, `icon/highlight`, `icon/switch`, `text/highlight`, `text/switch` | **MERGED** | `Indigo/75 / Indigo/50` | `#5251ed / #8c8bf3` | For a highlight, an interactive icon or a mark that isn't a link; a link is `Link/link-primary`. |
| `Miscellaneous/overlay` | `--miscellaneous-overlay` | `miscellaneous/overlay` | **NO CHANGE** | `Black/20A / Black/50A` | `#00000033 / #00000080` |  |
| `Miscellaneous/toggle-off` | `--miscellaneous-toggle-off` | `miscellaneous/toggle-off` | **VALUE CHANGED** | `Grey/50 / Grey/50` | `#7c7c80 / #7c7c80` | v2 was `#01172b1a / #ffffff1a`. |
| `Miscellaneous/segmented-control-selected` | `--miscellaneous-segmented-control-selected` | – | **NEW** | `White/100 / White/25A` | `#ffffff / #ffffff40` |  |
| `Link/link-primary` | `--link-primary` | `link/highlight`, `text/highlight`, `text/switch` | **MERGED** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` | v2 was `#1817e7 / #5251ed`. For a link: a highlight that isn't one is `Miscellaneous/interactive`. v3's link is indigo, v2's `link/highlight`. v2's navy `link/primary` has no v3 token: a navy link is `text-primary` underlined. Its value changed too. |
| `Link/link-primary-hover` | `--link-primary-hover` | `link/highlight/hover` | **UPDATED** | `Indigo/115 / Indigo/20` | `#1414c4 / #d1d1fa` | v2 was `#1414c4 / #6968ef`. Its value changed too. |
| `Link/link-inverse` | `--link-inverse` | `link/on-color` | **UPDATED** | `Indigo/50 / Indigo/100` | `#8c8bf3 / #1817e7` | v2 was `#ffffff / #01172b`. Its value changed too. |
| `Link/link-secondary` | `--link-secondary` | – | **NEW** | `Indigo/115 / Indigo/20` | `#1414c4 / #d1d1fa` |  |
| `Link/link-visited` | `--link-visited` | `link/visited` | **VALUE CHANGED** | `Violet/100 / Purple/70` | `#6b46c3 / #c47ed5` | v2 was `#aa46c3 / #aa46c3`. |
| `Layer/layer-01` | `--layer-01` | `layer/layer-01` | **NO CHANGE** | `White/100 / Grey/90` | `#ffffff / #1c1c1e` |  |
| `Layer/layer-02` | `--layer-02` | `layer/layer-02` | **VALUE CHANGED** | `Navy/5 / Grey/80` | `#f2f3f4 / #2c2c2e` | v2 was `#ffffff / #2c2c2e`. |
| `Layer/layer-03` | `--layer-03` | `layer/layer-03` | **VALUE CHANGED** | `Navy/10 / Grey/70` | `#e6e8ea / #3a3a3c` | v2 was `#01172b0d / #3a3a3c`. |
| `Layer/layer-hover-01` | `--layer-hover-01` | `layer/hover-01` | **VALUE CHANGED** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` | v2 was `#01172b14 / #ffffff14`. |
| `Layer/layer-hover-02` | `--layer-hover-02` | `layer/hover-02` | **VALUE CHANGED** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` | v2 was `#01172b14 / #ffffff14`. |
| `Layer/layer-hover-03` | `--layer-hover-03` | `layer/hover-03` | **VALUE CHANGED** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` | v2 was `#01172b14 / #ffffff14`. |
| `Layer/layer-active-01` | `--layer-active-01` | `layer/active-01` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#01172b1f / #ffffff1f`. |
| `Layer/layer-active-02` | `--layer-active-02` | `layer/active-02` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#01172b1f / #ffffff1f`. |
| `Layer/layer-active-03` | `--layer-active-03` | `layer/active-03` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#01172b1f / #ffffff1f`. |
| `Layer/layer-selected-01` | `--layer-selected-01` | `layer/selected-01` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#ffffff / #000000`. |
| `Layer/layer-selected-02` | `--layer-selected-02` | `layer/selected-02` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#01172b1f / #ffffff1f`. |
| `Layer/layer-selected-03` | `--layer-selected-03` | `layer/selected-03` | **VALUE CHANGED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` | v2 was `#01172b1f / #ffffff1f`. |
| `Layer/layer-selected-hover-01` | `--layer-selected-hover-01` | `layer/selected-hover-01` | **NO CHANGE** | `Navy/8A / White/8A` | `#01172b14 / #ffffff14` |  |
| `Layer/layer-selected-hover-02` | `--layer-selected-hover-02` | `layer/selected-hover-02` | **VALUE CHANGED** | `Navy/10A / White/15A` | `#01172b1a / #ffffff26` | v2 was `#01172b26 / #ffffff26`. |
| `Layer/layer-selected-hover-03` | `--layer-selected-hover-03` | `layer/selected-hover-03` | **VALUE CHANGED** | `Navy/10A / White/15A` | `#01172b1a / #ffffff26` | v2 was `#01172b26 / #ffffff26`. |
| `Layer/layer-selected-inverse` | `--layer-selected-inverse` | `layer/selected-inverse` | **VALUE CHANGED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#01172b26 / #ffffff26`. |
| `Layer/layer-selected-disabled` | `--layer-selected-disabled` | `layer/selected-disabled` | **NO CHANGE** | `Navy/15A / White/15A` | `#01172b26 / #ffffff26` |  |
| `Background/background-primary` | `--background-primary` | `background/default` | **UPDATED** | `Grey/0 / Grey/100` | `#ffffff / #000000` |  |
| `Background/background-secondary` | `--background-secondary` | – | **NEW** | `Grey/5 / Grey/90` | `#f2f2f7 / #1c1c1e` |  |
| `Background/background-tertiary` | `--background-tertiary` | – | **NEW** | `Grey/0 / Grey/80` | `#ffffff / #2c2c2e` |  |
| `Background/background-inverse` | `--background-inverse` | `background/inverse` | **NO CHANGE** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Background/background-brand` | `--background-brand` | `background/brand` | **NO CHANGE** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Background/background-grouped` | `--background-grouped` | – | **NEW** | `Grey/5 / Grey/100` | `#f2f2f7 / #000000` |  |
| `Accent/Yellow/25` | `--accent-yellow-25` | `background/yellow/25` | **UPDATED** | `Yellow/25 / Yellow/25` | `#fcfece / #fcfece` | v2 was `#fbfdbf / #fbfdbf`. Its value changed too. |
| `Accent/Yellow/50` | `--accent-yellow-50` | `background/yellow/50` | **UPDATED** | `Yellow/50 / Yellow/50` | `#f9fc9e / #f9fc9e` | v2 was `#f8fc97 / #f8fc97`. Its value changed too. |
| `Accent/Yellow/75` | `--accent-yellow-75` | `background/yellow/75` | **UPDATED** | `Yellow/75 / Yellow/75` | `#f5fb6d / #f5fb6d` | v2 was `#f5fb6b / #f5fb6b`. Its value changed too. |
| `Accent/Yellow/100` | `--accent-yellow-100` | `background/yellow/100` | **UPDATED** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Accent/Navy/25` | `--accent-navy-25` | `background/navy/25` | **UPDATED** | `Navy/25 / Navy/25` | `#c0c5ca / #c0c5ca` | v2 was `#bfc5ca / #bfc5ca`. Its value changed too. |
| `Accent/Navy/50` | `--accent-navy-50` | `background/navy/50` | **UPDATED** | `Navy/50 / Navy/50` | `#808b95 / #808b95` |  |
| `Accent/Navy/75` | `--accent-navy-75` | `background/navy/75` | **UPDATED** | `Navy/75 / Navy/75` | `#415160 / #415160` | v2 was `#415160 / #5a6875`. Its value changed too. |
| `Accent/Navy/100` | `--accent-navy-100` | `background/navy/100` | **UPDATED** | `Navy/100 / Navy/100` | `#01172b / #01172b` | v2 was `#01172b / #415160`. Its value changed too. |
| `Accent/Light Grey/25` | `--accent-light-grey-25` | `background/gray/25` | **UPDATED** | `Light Grey/25 / Light Grey/25` | `#e9eff2 / #e9eff2` |  |
| `Accent/Light Grey/50` | `--accent-light-grey-50` | `background/gray/50` | **UPDATED** | `Light Grey/50 / Light Grey/50` | `#d3dfe6 / #d3dfe6` | v2 was `#d3dfe5 / #d3dfe5`. Its value changed too. |
| `Accent/Light Grey/75` | `--accent-light-grey-75` | `background/gray/75` | **UPDATED** | `Light Grey/75 / Light Grey/75` | `#bccfd9 / #bccfd9` |  |
| `Accent/Light Grey/100` | `--accent-light-grey-100` | `background/gray/100` | **UPDATED** | `Light Grey/100 / Light Grey/100` | `#a6bfcc / #a6bfcc` |  |
| `Accent/Green/25` | `--accent-green-25` | `background/green/25` | **UPDATED** | `Green/25 / Green/25` | `#bff9da / #bff9da` |  |
| `Accent/Green/50` | `--accent-green-50` | `background/green/50` | **UPDATED** | `Green/50 / Green/50` | `#80f3b5 / #80f3b5` |  |
| `Accent/Green/75` | `--accent-green-75` | `background/green/75` | **UPDATED** | `Green/75 / Green/75` | `#40ed90 / #40ed90` |  |
| `Accent/Green/100` | `--accent-green-100` | `background/green/100` | **UPDATED** | `Green/100 / Green/100` | `#00e76b / #00e76b` |  |
| `Accent/Blue/25` | `--accent-blue-25` | `background/blue/25` | **UPDATED** | `Blue/25 / Blue/25` | `#d3f3ff / #d3f3ff` |  |
| `Accent/Blue/50` | `--accent-blue-50` | `background/blue/50` | **UPDATED** | `Blue/50 / Blue/50` | `#a8e7ff / #a8e7ff` | v2 was `#a7e7ff / #a7e7ff`. Its value changed too. |
| `Accent/Blue/75` | `--accent-blue-75` | `background/blue/75` | **UPDATED** | `Blue/75 / Blue/75` | `#7cdbff / #7cdbff` |  |
| `Accent/Blue/100` | `--accent-blue-100` | `background/blue/100` | **UPDATED** | `Blue/100 / Blue/100` | `#50cfff / #50cfff` |  |
| `Accent/Purple/25` | `--accent-purple-25` | `background/purple/25` | **UPDATED** | `Purple/25 / Purple/25` | `#ead1f0 / #ead1f0` |  |
| `Accent/Purple/50` | `--accent-purple-50` | `background/purple/50` | **UPDATED** | `Purple/50 / Purple/50` | `#d5a3e1 / #d5a3e1` | v2 was `#d5a2e1 / #d5a2e1`. Its value changed too. |
| `Accent/Purple/75` | `--accent-purple-75` | `background/purple/75` | **UPDATED** | `Purple/75 / Purple/75` | `#bf74d2 / #bf74d2` |  |
| `Accent/Purple/100` | `--accent-purple-100` | `background/purple/100` | **UPDATED** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Accent/Red/25` | `--accent-red-25` | `background/red/25` | **UPDATED** | `Red/25 / Red/25` | `#fdcccc / #fdcccc` |  |
| `Accent/Red/50` | `--accent-red-50` | `background/red/50` | **UPDATED** | `Red/50 / Red/50` | `#fb9999 / #fb9999` | v2 was `#fb9898 / #fb9898`. Its value changed too. |
| `Accent/Red/75` | `--accent-red-75` | `background/red/75` | **UPDATED** | `Red/75 / Red/75` | `#f96565 / #f96565` |  |
| `Accent/Red/100` | `--accent-red-100` | `background/red/100` | **UPDATED** | `Red/100 / Red/100` | `#f73232 / #f73232` |  |
| `Accent/Orange/25` | `--accent-orange-25` | `background/orange/25` | **UPDATED** | `Orange/25 / Orange/25` | `#fcd8c4 / #fcd8c4` |  |
| `Accent/Orange/50` | `--accent-orange-50` | `background/orange/50` | **UPDATED** | `Orange/50 / Orange/50` | `#f9b28a / #f9b28a` | v2 was `#f9b189 / #f9b189`. Its value changed too. |
| `Accent/Orange/75` | `--accent-orange-75` | `background/orange/75` | **UPDATED** | `Orange/75 / Orange/75` | `#f58b4f / #f58b4f` |  |
| `Accent/Orange/100` | `--accent-orange-100` | `background/orange/100` | **UPDATED** | `Orange/100 / Orange/100` | `#f26414 / #f26414` |  |
| `Domain/Super sector/Cyclical/basic-materials` | `--domain-super-sector-cyclical-basic-materials` | `Super sector (v2)/Cyclical/basic-materials`, `Super sector (v1)/03` | **MERGED** | `Purple/80 / Purple/60` | `#bb6bcf / #cc90db` | v2 was `#552362 (Light only)`. Its value changed too. |
| `Domain/Super sector/Cyclical/consumer-cyclical` | `--domain-super-sector-cyclical-consumer-cyclical` | `Super sector (v2)/Cyclical/consumer-cyclical`, `Super sector (v1)/02` | **MERGED** | `Purple/120 / Purple/100` | `#8a34a0 / #aa46c3` | v2 was `#803592 (Light only)`. Its value changed too. |
| `Domain/Super sector/Cyclical/financial-services` | `--domain-super-sector-cyclical-financial-services` | `Super sector (v2)/Cyclical/financial-services`, `Super sector (v1)/01` | **MERGED** | `Purple/75 / Purple/55` | `#bf74d2 / #d099de` |  |
| `Domain/Super sector/Cyclical/real-estate` | `--domain-super-sector-cyclical-real-estate` | `Super sector (v2)/Cyclical/real-estate`, `Super sector (v1)/12` | **MERGED** | `Purple/115 / Purple/90` | `#9337aa / #b359c9` | v2 was `#d5a2e1 (Light only)`. Its value changed too. |
| `Domain/Super sector/Sensitive/consumer-services` | `--domain-super-sector-sensitive-consumer-services` | `Super sector (v2)/Sensitive/consumer-services`, `Super sector (v1)/04` | **MERGED** | `Blue/140 / Blue/100` | `#0092c9 / #50cfff` | v2 was `#286880 (Light only)`. Its value changed too. |
| `Domain/Super sector/Sensitive/energy` | `--domain-super-sector-sensitive-energy` | `Super sector (v2)/Sensitive/energy`, `Super sector (v1)/10` | **MERGED** | `Blue/160 / Blue/140` | `#006186 / #0092c9` | v2 was `#3c9bbf (Light only)`. Its value changed too. |
| `Domain/Super sector/Sensitive/industrials` | `--domain-super-sector-sensitive-industrials` | `Super sector (v2)/Sensitive/industrials`, `Super sector (v1)/05` | **MERGED** | `Blue/135 / Blue/75` | `#009eda / #7cdbff` | v2 was `#7cdbff (Light only)`. Its value changed too. |
| `Domain/Super sector/Sensitive/technology` | `--domain-super-sector-sensitive-technology` | `Super sector (v2)/Sensitive/technology`, `Super sector (v1)/11` | **MERGED** | `Blue/155 / Blue/130` | `#006d97 / #00aaeb` | v2 was `#a7e7ff (Light only)`. Its value changed too. |
| `Domain/Super sector/Defensive/consumer-defensive` | `--domain-super-sector-defensive-consumer-defensive` | `Super sector (v2)/Defensive/consumer-defensive`, `Super sector (v1)/08` | **MERGED** | `Green/135 / Green/100` | `#009646 / #00e76b` | v2 was `#007436 (Light only)`. Its value changed too. |
| `Domain/Super sector/Defensive/healthcare` | `--domain-super-sector-defensive-healthcare` | `Super sector (v2)/Defensive/healthcare`, `Super sector (v1)/07` | **MERGED** | `Green/165 / Green/125` | `#005125 / #00ad50` | v2 was `#00ad50 (Light only)`. Its value changed too. |
| `Domain/Super sector/Defensive/utilities` | `--domain-super-sector-defensive-utilities` | `Super sector (v2)/Defensive/utilities`, `Super sector (v1)/06` | **MERGED** | `Green/130 / Green/75` | `#00a24b / #40ed90` | v2 was `#40ed90 (Light only)`. Its value changed too. |
| `Domain/Super sector/Defensive/medical` | `--domain-super-sector-defensive-medical` | `Super sector (v2)/Defensive/medical`, `Super sector (v1)/09` | **MERGED** | `Green/155 / Green/120` | `#006830 / #00b956` | v2 was `#80f3b5 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/equity` | `--domain-asset-allocation-equity` | `Asset allocation (v2)/equity`, `Asset allocation (v1)/05` | **MERGED** | `Orange/100 / Orange/100` | `#f26414 / #f26414` | v2 was `#e65f13 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/fixed-income` | `--domain-asset-allocation-fixed-income` | `Asset allocation (v2)/fixed-income`, `Asset allocation (v1)/07` | **MERGED** | `Green/130 / Green/100` | `#00a24b / #00e76b` | v2 was `#40ed90 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/gold` | `--domain-asset-allocation-gold` | `Asset allocation (v2)/gold`, `Asset allocation (v1)/06` | **MERGED** | `Yellow/150 / Yellow/85` | `#919605 / #f4fa59` | v2 was `#6d701b (Light only)`. Its value changed too. |
| `Domain/Asset allocation/cash` | `--domain-asset-allocation-cash` | `Asset allocation (v2)/cash`, `Asset allocation (v1)/02` | **MERGED** | `Green/155 / Green/125` | `#006830 / #00ad50` | v2 was `#007436 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/government-bond` | `--domain-asset-allocation-government-bond` | `Asset allocation (v2)/goverment-bond`, `Asset allocation (v1)/03` | **MERGED** | `Blue/135 / Blue/100` | `#009eda / #50cfff` | v2 was `#4cc5f2 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/unit-trust` | `--domain-asset-allocation-unit-trust` | `Asset allocation (v2)/unit-trust`, `Asset allocation (v1)/01` | **MERGED** | `Yellow/130 / Yellow/100` | `#cad206 / #f2f93c` | v2 was `#e6ed39 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/derivatives` | `--domain-asset-allocation-derivatives` | `Asset allocation (v2)/derivatives`, `Asset allocation (v1)/08` | **MERGED** | `Red/145 / Red/100` | `#9d0606 / #f73232` | v2 was `#7c1919 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/warrant` | `--domain-asset-allocation-warrant` | `Asset allocation (v2)/warrant`, `Asset allocation (v1)/04` | **MERGED** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` | v2 was `#913ca6 (Light only)`. Its value changed too. |
| `Domain/Asset allocation/miscellaneous` | `--domain-asset-allocation-miscellaneous` | `Asset allocation (v2)/miscellaneous`, `Asset allocation (v1)/09` | **MERGED** | `Navy/50 / Grey/40` | `#808b95 / #99999e` | v2 was `#d9dcdf (Light only)`. Its value changed too. |
| `Domain/Multi-asset/equity` | `--domain-multi-asset-equity` | `Multi-asset/equity` | **UPDATED** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Domain/Multi-asset/thai-equity` | `--domain-multi-asset-thai-equity` | `Multi-asset/thai-equity` | **UPDATED** | `Indigo/100 / Indigo/75` | `#1817e7 / #5251ed` | v2 was `#1211ad (Light only)`. Its value changed too. |
| `Domain/Multi-asset/gold` | `--domain-multi-asset-gold` | `Multi-asset/gold` | **UPDATED** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | v2 was `#e6ed39 (Light only)`. Its value changed too. |
| `Domain/Multi-asset/cash` | `--domain-multi-asset-cash` | `Multi-asset/cash` | **UPDATED** | `Green/150 / Green/110` | `#007435 / #00d060` | v2 was `#007436 (Light only)`. Its value changed too. |
| `Domain/Multi-asset/mutual-fund` | `--domain-multi-asset-mutual-fund` | `Multi-asset/mutual-fund` | **UPDATED** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Domain/Multi-asset/tax-saving` | `--domain-multi-asset-tax-saving` | `Multi-asset/tax-saving` | **UPDATED** | `Blue/135 / Blue/100` | `#009eda / #50cfff` | v2 was `#50cfff (Light only)`. Its value changed too. |
| `Domain/Multi-asset/esavings` | `--domain-multi-asset-esavings` | `Multi-asset/esavings` | **UPDATED** | `Green/130 / Green/100` | `#00a24b / #00e76b` | v2 was `#40ed90 (Light only)`. Its value changed too. |
| `Domain/Multi-asset/cryptocurrency` | `--domain-multi-asset-cryptocurrency` | `Multi-asset/cryptocurrency` | **UPDATED** | `Red/135 / Red/110` | `#ba0707 / #f61515` | v2 was `#7c1919 (Light only)`. Its value changed too. |
| `Domain/Multi-asset/crowdfunding` | `--domain-multi-asset-crowdfunding` | `Multi-asset/crowdfunding` | **UPDATED** | `Red/100 / Red/100` | `#f73232 / #f73232` | v2 was `#b92626 (Light only)`. Its value changed too. |
| `Domain/Multi-asset/p2p-lending` | `--domain-multi-asset-p2p-lending` | `Multi-asset/p2p-lending` | **UPDATED** | `Orange/100 / Orange/100` | `#f26414 / #f26414` | v2 was `#b54b0f (Light only)`. Its value changed too. |
| `Domain/Mutual fund/equity` | `--domain-mutual-fund-equity` | `Mutual fund/equity` | **UPDATED** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` | v2 was `#5e276b (Light only)`. Its value changed too. |
| `Domain/Mutual fund/fixed-income` | `--domain-mutual-fund-fixed-income` | `Mutual fund/fixed-income` | **UPDATED** | `Green/130 / Green/100` | `#00a24b / #00e76b` | v2 was `#009646 (Light only)`. Its value changed too. |
| `Domain/Mutual fund/balanced` | `--domain-mutual-fund-balanced` | `Mutual fund/balanced` | **UPDATED** | `Navy/100 / Navy/60` | `#01172b / #677480` | v2 was `#bccfd9 (Light only)`. Its value changed too. |
| `Domain/Mutual fund/reits` | `--domain-mutual-fund-reits` | `Mutual fund/reits` | **UPDATED** | `Blue/135 / Blue/100` | `#009eda / #50cfff` | v2 was `#4cc5f2 (Light only)`. Its value changed too. |
| `Domain/Mutual fund/commodities` | `--domain-mutual-fund-commodities` | `Mutual fund/commodities` | **UPDATED** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | v2 was `#ced433 (Light only)`. Its value changed too. |
| `Domain/Tax saving/ssf` | `--domain-tax-saving-ssf` | `tax-saving/ssf` | **UPDATED** | `Blue/135 / Blue/100` | `#009eda / #50cfff` | v2 was `#50cfff (Light only)`. v2 dropped v1's tax-saving colours; v3 brings them back as a Domain set. Its value changed too. |
| `Domain/Tax saving/rmf` | `--domain-tax-saving-rmf` | `tax-saving/rmf` | **UPDATED** | `Purple/115 / Purple/100` | `#9337aa / #aa46c3` | v2 was `#aa46c3 (Light only)`. Its value changed too. |
| `Domain/Tax saving/thaiesg` | `--domain-tax-saving-thaiesg` | `tax-saving/thaiesg` | **UPDATED** | `Green/130 / Green/100` | `#00a24b / #00e76b` | v2 was `#80f3b5 (Light only)`. Its value changed too. |
| `Domain/Tax saving/thaiesgx` | `--domain-tax-saving-thaiesgx` | `tax-saving/thaiesgx` | **UPDATED** | `Green/135 / Green/110` | `#009646 / #00d060` | v2 was `#007436 (Light only)`. Its value changed too. |
| `Domain/Tax saving/ltf` | `--domain-tax-saving-ltf` | `tax-saving/ltf` | **UPDATED** | `Navy/100 / Navy/60` | `#01172b / #677480` | v2 was `#bfc5ca (Light only)`. Its value changed too. |
| `Risk/Suitability/suitability-01` | `--suitability-01` | – | **NEW** | `Green/130 / Green/130` | `#00a24b / #00a24b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-02` | `--suitability-02` | – | **NEW** | `Green/100 / Green/100` | `#00e76b / #00e76b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-03` | `--suitability-03` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-04` | `--suitability-04` | – | **NEW** | `Orange/100 / Orange/75` | `#f26414 / #f58b4f` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-05` | `--suitability-05` | – | **NEW** | `Red/130 / Red/100` | `#c80808 / #f73232` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-01` | `--fund-risk-01` | – | **NEW** | `Green/155 / Green/145` | `#006830 / #007f3b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-02` | `--fund-risk-02` | – | **NEW** | `Green/130 / Green/125` | `#00a24b / #00ad50` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-03` | `--fund-risk-03` | – | **NEW** | `Green/115 / Green/105` | `#00c45b / #00db66` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-04` | `--fund-risk-04` | – | **NEW** | `Green/100 / Green/50` | `#00e76b / #80f3b5` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-05` | `--fund-risk-05` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-06` | `--fund-risk-06` | – | **NEW** | `Orange/90 / Orange/60` | `#f3742b / #f7a272` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-07` | `--fund-risk-07` | – | **NEW** | `Orange/120 / Orange/100` | `#c74f0b / #f26414` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-08` | `--fund-risk-08` | – | **NEW** | `Red/130 / Red/125` | `#c80808 / #d60808` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aaa` | `--credit-aaa` | – | **NEW** | `Green/155 / Green/145` | `#006830 / #007f3b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa-plus` | `--credit-aa-plus` | – | **NEW** | `Green/145 / Green/135` | `#007f3b / #009646` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa` | `--credit-aa` | – | **NEW** | `Green/130 / Green/125` | `#00a24b / #00ad50` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa-minus` | `--credit-aa-minus` | – | **NEW** | `Green/115 / Green/110` | `#00c45b / #00d060` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a-plus` | `--credit-a-plus` | – | **NEW** | `Green/100 / Green/90` | `#00e76b / #19e97a` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a` | `--credit-a` | – | **NEW** | `Green/50 / Green/50` | `#80f3b5 / #80f3b5` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a-minus` | `--credit-a-minus` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb-plus` | `--credit-bbb-plus` | – | **NEW** | `Orange/65 / Orange/45` | `#f79a66 / #f9b995` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb` | `--credit-bbb` | – | **NEW** | `Orange/100 / Orange/75` | `#f26414 / #f58b4f` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb-minus` | `--credit-bbb-minus` | – | **NEW** | `Orange/125 / Orange/105` | `#ba4a0a / #ec5d0d` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-other` | `--credit-other` | – | **NEW** | `Navy/25 / Grey/50` | `#c0c5ca / #7c7c80` | A risk gauge or mark fill, always shown with the level's number or name. |
| `System banner/Info/background` | `--system-banner-info-background` | – | **NEW** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Success/background` | `--system-banner-success-background` | – | **NEW** | `Green/145 / Green/115` | `#007f3b / #00c45b` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Warning/background` | `--system-banner-warning-background` | – | **NEW** | `Orange/125 / Orange/90` | `#ba4a0a / #f3742b` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Error/background` | `--system-banner-error-background` | – | **NEW** | `Red/125 / Red/90` | `#d60808 / #f84747` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |

## Button, Tag, Banner and Notification

All values: [Theme tokens](../../foundations/tokens/theme.md).

Theme tokens one component uses. Take them when you build that component in code; nothing else binds them, with one exception.

v2 had no Banner tokens, and gave a tag's icon a colour of its own; in v3 the icon takes the tag's `color`.

| v3 token | CSS variable | v2 token | Status | Aliases | Light / Dark | Note |
|---|---|---|---|---|---|---|
| `Notification/notification-success-background` | `--notification-success-background` | `notification/success-background` | **VALUE CHANGED** | `Green/10 / Green/15A` | `#e6fdf0 / #00e76b26` | v2 was `#e5fdf0 / #e5fdf0`. |
| `Notification/support-success-border` | `--notification-support-success-border` | – | **NEW** | `Green/10 / Green/15A` | `#e6fdf0 / #00e76b26` |  |
| `Notification/notification-warning-background` | `--notification-warning-background` | `notification/warning-background` | **VALUE CHANGED** | `Orange/5 / Orange/15A` | `#fef7f3 / #f2641426` | v2 was `#fef7f3 / #fef7f3`. |
| `Notification/support-warning-border` | `--notification-support-warning-border` | – | **NEW** | `Orange/5 / Orange/15A` | `#fef7f3 / #f2641426` |  |
| `Notification/notification-error-background` | `--notification-error-background` | `notification/error-background` | **VALUE CHANGED** | `Red/5 / Red/15A` | `#fff5f5 / #f7323226` | v2 was `#fff5f5 / #fff5f5`. |
| `Notification/support-error-border` | `--notification-support-error-border` | – | **NEW** | `Red/5 / Red/15A` | `#fff5f5 / #f7323226` |  |
| `Notification/notification-info-background` | `--notification-info-background` | `notification/info-background`, `notification/advise-background` | **MERGED** | `Indigo/5 / Indigo/25A` | `#f3f3fe / #1817e740` | Indigo, as v2's advise was; v2's info was Navy (`#f2f3f4`). |
| `Notification/support-info-border` | `--notification-support-info-border` | – | **NEW** | `Indigo/5 / Indigo/25A` | `#f3f3fe / #1817e740` |  |
| `Notification/notification-caution-major-background` | `--notification-caution-major-background` | `notification/caution-major-background` | **VALUE CHANGED** | `Navy/8 / Light Grey/15A` | `#ebecee / #a6bfcc26` | v2 was `#ebecee / #ebecee`. |
| `Notification/support-caution-major-border` | `--notification-support-caution-major-border` | – | **NEW** | `Navy/8 / Light Grey/15A` | `#ebecee / #a6bfcc26` |  |
| `Notification/notification-caution-minor-background` | `--notification-caution-minor-background` | `notification/caution-minor-background` | **VALUE CHANGED** | `Navy/3 / Light Grey/8A` | `#f7f8f9 / #a6bfcc14` | v2 was `#f7f8f9 / #f7f8f9`. |
| `Notification/support-caution-minor-border` | `--notification-support-caution-minor-border` | – | **NEW** | `Navy/3 / Light Grey/8A` | `#f7f8f9 / #a6bfcc14` |  |
| `Notification/notification-undefined-background` | `--notification-undefined-background` | – | **NEW** | `Violet/5 / Purple/15A` | `#f8f6fc / #aa46c326` | Violet and purple, as `support-undefined`; v1's was grey. |
| `Button/button-primary` | `--button-primary` | `button/primary` | **VALUE CHANGED** | `Navy/100 / Navy/75` | `#01172b / #415160` | v2 was `#01172b / #ffffff`. |
| `Button/button-primary-hover` | `--button-primary-hover` | `button/primary/hover` | **VALUE CHANGED** | `Navy/90 / Navy/65` | `#1a2e40 / #5a6875` | v2 was `#0e2336 / #fffffff2`. |
| `Button/button-primary-active` | `--button-primary-active` | `button/primary/active` | **VALUE CHANGED** | `Navy/80 / Navy/65` | `#344555 / #5a6875` | v2 was `#273a4b / #ffffffd9`. |
| `Button/button-secondary` | `--button-secondary` | `button/secondary` | **VALUE CHANGED** | `Navy/10A / White/12A` | `#01172b1a / #ffffff1f` | v2 was `#01172b1a / #ffffff1a`. |
| `Button/button-secondary-hover` | `--button-secondary-hover` | `button/secondary/hover` | **VALUE CHANGED** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` | v2 was `#01172b1a / #ffffff1a`. |
| `Button/button-secondary-active` | `--button-secondary-active` | `button/secondary/active` | **NO CHANGE** | `Navy/15A / White/15A` | `#01172b26 / #ffffff26` |  |
| `Button/button-tertiary` | `--button-tertiary` | `button/tertiary` | **NO CHANGE** | `Navy/0A / White/0` | `#01172b00 / #ffffff00` |  |
| `Button/button-tertiary-hover` | `--button-tertiary-hover` | `button/tertiary/hover` | **VALUE CHANGED** | `Navy/8A / White/8A` | `#01172b14 / #ffffff14` | v2 was `#01172b1a / #ffffff1a`. |
| `Button/button-tertiary-active` | `--button-tertiary-active` | `button/tertiary/active` | **VALUE CHANGED** | `Navy/10A / White/10A` | `#01172b1a / #ffffff1a` | v2 was `#01172b26 / #ffffff26`. |
| `Button/button-highlight` | `--button-highlight` | `button/brand` | **UPDATED** | `Yellow/100 / Yellow/125` | `#f2f93c / #d9e107` | v2 was `#f2f93c / #f2f93c`. Its value changed too. |
| `Button/button-highlight-hover` | `--button-highlight-hover` | `button/brand/hover` | **UPDATED** | `Yellow/85 / Yellow/85` | `#f4fa59 / #f4fa59` | v2 was `#f3f946 / #f3f946`. Its value changed too. |
| `Button/button-highlight-active` | `--button-highlight-active` | `button/brand/active` | **UPDATED** | `Yellow/75 / Yellow/75` | `#f5fb6d / #f5fb6d` | v2 was `#f4fa59 / #f4fa59`. Its value changed too. |
| `Button/button-danger` | `--button-danger` | `button/danger` | **VALUE CHANGED** | `Red/125 / Red/125` | `#d60808 / #d60808` | v2 was `#f73232 / #f73232`. |
| `Button/button-danger-hover` | `--button-danger-hover` | `button/danger/hover` | **VALUE CHANGED** | `Red/135 / Red/135` | `#ba0707 / #ba0707` | v2 was `#eb3030 / #eb3030`. |
| `Button/button-danger-active` | `--button-danger-active` | `button/danger/active` | **VALUE CHANGED** | `Red/145 / Red/145` | `#9d0606 / #9d0606` | v2 was `#d22b2b / #d22b2b`. |
| `Button/button-disabled` | `--button-disabled` | `button/disabled` | **NO CHANGE** | `Navy/10A / White/10A` | `#01172b1a / #ffffff1a` |  |
| `Button/button-tertiary-inverse-hover` | `--button-tertiary-inverse-hover` | – | **NEW** | `White/12A / Navy/12A` | `#ffffff1f / #01172b1f` |  |
| `Button/button-tertiary-inverse-active` | `--button-tertiary-inverse-active` | – | **NEW** | `White/15A / Navy/15A` | `#ffffff26 / #01172b26` |  |
| `Button/button-inverse` | `--button-inverse` | `button/on-color-primary` | **UPDATED** | `Grey/0 / Grey/90` | `#ffffff / #1c1c1e` | v2 was `#ffffff / #01172b`. On a fill that inverts with the mode. Its value changed too. |
| `Button/button-inverse-hover` | `--button-inverse-hover` | – | **NEW** | `Grey/10 / Grey/85` | `#e5e5ea / #242426` |  |
| `Button/button-inverse-active` | `--button-inverse-active` | – | **NEW** | `Grey/15 / Grey/75` | `#d9d9de / #333335` |  |
| `Button/button-inverse-disabled` | `--button-inverse-disabled` | – | **NEW** | `White/10A / Navy/10A` | `#ffffff1a / #01172b1a` |  |
| `Button/button-secondary-inverse` | `--button-secondary-inverse` | `button/on-color-secondary` | **UPDATED** | `Grey/0 / Grey/75` | `#ffffff / #333335` | v2 was `#ffffff1a / #01172b1a`. Solid in v3; v2's let the fill through. Its value changed too. |
| `Button/button-secondary-inverse-hover` | `--button-secondary-inverse-hover` | – | **NEW** | `Grey/10 / Grey/70` | `#e5e5ea / #3a3a3c` |  |
| `Button/button-secondary-inverse-active` | `--button-secondary-inverse-active` | – | **NEW** | `Grey/15 / Grey/70` | `#d9d9de / #3a3a3c` |  |
| `Tag/White/Primary/background` | `--tag-white-primary-background` | `tag/white/primary/background` | **UPDATED** | `Navy/25 / Navy/25` | `#c0c5ca / #c0c5ca` | v2 was `#415160 / #415160`. Its value changed too. |
| `Tag/White/Primary/background-hover` | `--tag-white-primary-background-hover` | `tag/white/primary/background-hover` | **UPDATED** | `Navy/35 / Navy/35` | `#a6aeb5 / #a6aeb5` | v2 was `#273a4b / #273a4b`. Its value changed too. |
| `Tag/White/Primary/background-disabled` | `--tag-white-primary-background-disabled` | `tag/white/primary/background-disabled` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/White/Primary/border` | `--tag-white-primary-border` | `tag/white/primary/border` | **UPDATED** | `Grey/100 / Grey/50` | `#000000 / #7c7c80` | v2 was `#273a4b / #273a4b`. Its value changed too. |
| `Tag/White/Primary/border-disabled` | `--tag-white-primary-border-disabled` | `tag/white/primary/border-disabled` | **UPDATED** | `Tag/White/Primary/background-disabled / Tag/White/Primary/background-disabled` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/White/Primary/color` | `--tag-white-primary-color` | `tag/white/primary/color`, `tag/white/primary/icon` | **MERGED** | `Navy/100 / Navy/100` | `#01172b / #01172b` | v2 was `#e6e8ea / #e6e8ea`. Its value changed too. |
| `Tag/White/Primary/color-disabled` | `--tag-white-primary-color-disabled` | `tag/white/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/White/Secondary/background` | `--tag-white-secondary-background` | `tag/white/secondary/background` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #ffffff1a`. Its value changed too. |
| `Tag/White/Secondary/background-hover` | `--tag-white-secondary-background-hover` | `tag/white/secondary/background-hover` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#e6e8ea / #ffffff26`. Its value changed too. |
| `Tag/White/Secondary/background-disabled` | `--tag-white-secondary-background-disabled` | `tag/white/secondary/background-disabled` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #ffffff0d`. Its value changed too. |
| `Tag/White/Secondary/border` | `--tag-white-secondary-border` | `tag/white/secondary/border` | **UPDATED** | `Tag/White/Secondary/color / Tag/White/Secondary/color` | `#01172b / #ffffff` | v2 was `#e6e8ea / #ffffff26`. Its value changed too. |
| `Tag/White/Secondary/border-disabled` | `--tag-white-secondary-border-disabled` | `tag/white/secondary/border-disabled` | **UPDATED** | `Tag/White/Secondary/background-disabled / Tag/White/Secondary/background-disabled` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/White/Secondary/color` | `--tag-white-secondary-color` | `tag/white/secondary/color`, `tag/white/secondary/icon` | **MERGED** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Tag/White/Secondary/color-disabled` | `--tag-white-secondary-color-disabled` | `tag/white/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/White/Tertiary/background` | `--tag-white-tertiary-background` | `tag/white/tertiary/background` | **UPDATED** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/White/Tertiary/background-hover` | `--tag-white-tertiary-background-hover` | `tag/white/tertiary/background-hover` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#01172b1a / #ffffff1a`. Its value changed too. |
| `Tag/White/Tertiary/background-disabled` | `--tag-white-tertiary-background-disabled` | `tag/white/tertiary/background-disabled` | **UPDATED** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/White/Tertiary/border` | `--tag-white-tertiary-border` | `tag/white/tertiary/border` | **UPDATED** | `Navy/15 / Light Grey/25A` | `#d9dcdf / #a6bfcc40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/White/Tertiary/border-disabled` | `--tag-white-tertiary-border-disabled` | `tag/white/tertiary/border-disabled` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/White/Tertiary/color` | `--tag-white-tertiary-color` | `tag/white/tertiary/color`, `tag/white/tertiary/icon` | **MERGED** | `Navy/65 / White/100` | `#5a6875 / #ffffff` | v2 was `#8d97a0 / #ffffff73`. Its value changed too. |
| `Tag/White/Tertiary/color-disabled` | `--tag-white-tertiary-color-disabled` | `tag/white/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Yellow/Primary/background` | `--tag-yellow-primary-background` | `tag/yellow/primary/background` | **UPDATED** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Tag/Yellow/Primary/background-hover` | `--tag-yellow-primary-background-hover` | `tag/yellow/primary/background-hover` | **UPDATED** | `Yellow/115 / Yellow/115` | `#eff80f / #eff80f` | v2 was `#ced433 / #ced433`. Its value changed too. |
| `Tag/Yellow/Primary/background-disabled` | `--tag-yellow-primary-background-disabled` | `tag/yellow/primary/background-disabled` | **UPDATED** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Primary/border` | `--tag-yellow-primary-border` | `tag/yellow/primary/border` | **UPDATED** | `Grey/100 / Yellow/160` | `#000000 / #747804` | v2 was `#ced433 / #ced433`. Its value changed too. |
| `Tag/Yellow/Primary/border-disabled` | `--tag-yellow-primary-border-disabled` | `tag/yellow/primary/border-disabled` | **UPDATED** | `Tag/Yellow/Primary/background-disabled / Tag/Yellow/Primary/background-disabled` | `#fefff5 / #f2f93c1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Primary/color` | `--tag-yellow-primary-color` | `tag/yellow/primary/color`, `tag/yellow/primary/icon` | **MERGED** | `Yellow/185 / Yellow/185` | `#2b2d01 / #2b2d01` | v2 was `#3d3e0f / #242509`. Its value changed too. |
| `Tag/Yellow/Primary/color-disabled` | `--tag-yellow-primary-color-disabled` | `tag/yellow/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Yellow/Secondary/background` | `--tag-yellow-secondary-background` | `tag/yellow/secondary/background` | **UPDATED** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` | v2 was `#fbfdbf / #fbfdbf`. Its value changed too. |
| `Tag/Yellow/Secondary/background-hover` | `--tag-yellow-secondary-background-hover` | `tag/yellow/secondary/background-hover` | **UPDATED** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` | v2 was `#fafdbb / #fafdbb`. Its value changed too. |
| `Tag/Yellow/Secondary/background-disabled` | `--tag-yellow-secondary-background-disabled` | `tag/yellow/secondary/background-disabled` | **UPDATED** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Secondary/border` | `--tag-yellow-secondary-border` | `tag/yellow/secondary/border` | **UPDATED** | `Tag/Yellow/Secondary/color / Tag/Yellow/Secondary/color` | `#747804 / #f2f93c` | v2 was `#f9fca7 / #f9fca7`. Its value changed too. |
| `Tag/Yellow/Secondary/border-disabled` | `--tag-yellow-secondary-border-disabled` | `tag/yellow/secondary/border-disabled` | **UPDATED** | `Tag/Yellow/Secondary/background-disabled / Tag/Yellow/Secondary/background-disabled` | `#fefff5 / #f2f93c1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Secondary/color` | `--tag-yellow-secondary-color` | `tag/yellow/secondary/color`, `tag/yellow/secondary/icon` | **MERGED** | `Yellow/160 / Yellow/100` | `#747804 / #f2f93c` | v2 was `#3d3e0f / #6d701b`. Its value changed too. |
| `Tag/Yellow/Secondary/color-disabled` | `--tag-yellow-secondary-color-disabled` | `tag/yellow/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Yellow/Tertiary/background` | `--tag-yellow-tertiary-background` | `tag/yellow/tertiary/background` | **UPDATED** | `Yellow/0A / Yellow/0A` | `#f2f93c00 / #f2f93c00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Yellow/Tertiary/background-hover` | `--tag-yellow-tertiary-background-hover` | `tag/yellow/tertiary/background-hover` | **UPDATED** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` | v2 was `#f2f93c1a / #f2f93c1a`. Its value changed too. |
| `Tag/Yellow/Tertiary/background-disabled` | `--tag-yellow-tertiary-background-disabled` | `tag/yellow/tertiary/background-disabled` | **UPDATED** | `Yellow/0A / Yellow/0A` | `#f2f93c00 / #f2f93c00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Yellow/Tertiary/border` | `--tag-yellow-tertiary-border` | `tag/yellow/tertiary/border` | **UPDATED** | `Yellow/15 / Yellow/25A` | `#fdfee2 / #f2f93c40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Tertiary/border-disabled` | `--tag-yellow-tertiary-border-disabled` | `tag/yellow/tertiary/border-disabled` | **UPDATED** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Yellow/Tertiary/color` | `--tag-yellow-tertiary-color` | `tag/yellow/tertiary/color`, `tag/yellow/tertiary/icon` | **MERGED** | `Yellow/185 / Yellow/100` | `#2b2d01 / #f2f93c` |  |
| `Tag/Yellow/Tertiary/color-disabled` | `--tag-yellow-tertiary-color-disabled` | `tag/yellow/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Navy/Primary/background` | `--tag-navy-primary-background` | `tag/navy/primary/background` | **UPDATED** | `Navy/100 / Navy/100` | `#01172b / #01172b` |  |
| `Tag/Navy/Primary/background-hover` | `--tag-navy-primary-background-hover` | `tag/navy/primary/background-hover` | **UPDATED** | `Navy/115 / Navy/115` | `#011425 / #011425` | v2 was `#273a4b / #273a4b`. Its value changed too. |
| `Tag/Navy/Primary/background-disabled` | `--tag-navy-primary-background-disabled` | `tag/navy/primary/background-disabled` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Primary/border` | `--tag-navy-primary-border` | `tag/navy/primary/border` | **UPDATED** | `Navy/55 / Grey/0` | `#737f8a / #ffffff` | v2 was `#273a4b / #273a4b`. Its value changed too. |
| `Tag/Navy/Primary/border-disabled` | `--tag-navy-primary-border-disabled` | `tag/navy/primary/border-disabled` | **UPDATED** | `Tag/Navy/Primary/background-disabled / Tag/Navy/Primary/background-disabled` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Primary/color` | `--tag-navy-primary-color` | `tag/navy/primary/color`, `tag/navy/primary/icon` | **MERGED** | `Navy/10 / Navy/10` | `#e6e8ea / #e6e8ea` |  |
| `Tag/Navy/Primary/color-disabled` | `--tag-navy-primary-color-disabled` | `tag/navy/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Navy/Secondary/background` | `--tag-navy-secondary-background` | `tag/navy/secondary/background` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#d9dcdf / #d9dcdf`. Its value changed too. |
| `Tag/Navy/Secondary/background-hover` | `--tag-navy-secondary-background-hover` | `tag/navy/secondary/background-hover` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#bfc5ca / #bfc5ca`. Its value changed too. |
| `Tag/Navy/Secondary/background-disabled` | `--tag-navy-secondary-background-disabled` | `tag/navy/secondary/background-disabled` | **UPDATED** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Secondary/border` | `--tag-navy-secondary-border` | `tag/navy/secondary/border` | **UPDATED** | `Tag/Navy/Secondary/color / Tag/Navy/Secondary/color` | `#000911 / #c0c5ca` | v2 was `#bfc5ca / #bfc5ca`. Its value changed too. |
| `Tag/Navy/Secondary/border-disabled` | `--tag-navy-secondary-border-disabled` | `tag/navy/secondary/border-disabled` | **UPDATED** | `Tag/Navy/Secondary/background-disabled / Tag/Navy/Secondary/background-disabled` | `#f2f3f4 / #a6bfcc1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Secondary/color` | `--tag-navy-secondary-color` | `tag/navy/secondary/color`, `tag/navy/secondary/icon` | **MERGED** | `Navy/160 / Navy/25` | `#000911 / #c0c5ca` | v2 was `#01172b / #01172b`. Its value changed too. |
| `Tag/Navy/Secondary/color-disabled` | `--tag-navy-secondary-color-disabled` | `tag/navy/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Navy/Tertiary/background` | `--tag-navy-tertiary-background` | `tag/navy/tertiary/background` | **UPDATED** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Navy/Tertiary/background-hover` | `--tag-navy-tertiary-background-hover` | `tag/navy/tertiary/background-hover` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#01172b1a / #ffffff1a`. Its value changed too. |
| `Tag/Navy/Tertiary/background-disabled` | `--tag-navy-tertiary-background-disabled` | `tag/navy/tertiary/background-disabled` | **UPDATED** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Navy/Tertiary/border` | `--tag-navy-tertiary-border` | `tag/navy/tertiary/border` | **UPDATED** | `Navy/15 / Light Grey/25A` | `#d9dcdf / #a6bfcc40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Tertiary/border-disabled` | `--tag-navy-tertiary-border-disabled` | `tag/navy/tertiary/border-disabled` | **UPDATED** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Navy/Tertiary/color` | `--tag-navy-tertiary-color` | `tag/navy/tertiary/color`, `tag/navy/tertiary/icon` | **MERGED** | `Navy/150 / Navy/25` | `#000b16 / #c0c5ca` |  |
| `Tag/Navy/Tertiary/color-disabled` | `--tag-navy-tertiary-color-disabled` | `tag/navy/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Light Grey/Primary/background` | `--tag-light-grey-primary-background` | `tag/gray/primary/background` | **UPDATED** | `Light Grey/150 / Light Grey/150` | `#436476 / #436476` | v2 was `#a6bfcc / #5b6970`. Its value changed too. |
| `Tag/Light Grey/Primary/background-hover` | `--tag-light-grey-primary-background-hover` | `tag/gray/primary/background-hover` | **UPDATED** | `Light Grey/160 / Light Grey/160` | `#36505e / #36505e` | v2 was `#8da2ad / #4b565c`. Its value changed too. |
| `Tag/Light Grey/Primary/background-disabled` | `--tag-light-grey-primary-background-disabled` | `tag/gray/primary/background-disabled` | **UPDATED** | `Light Grey/5 / White/12A` | `#fbfcfc / #ffffff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Primary/border` | `--tag-light-grey-primary-border` | `tag/gray/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#4b565c / #7d8f99`. Its value changed too. |
| `Tag/Light Grey/Primary/border-disabled` | `--tag-light-grey-primary-border-disabled` | `tag/gray/primary/border-disabled` | **UPDATED** | `Tag/Light Grey/Primary/background-disabled / Tag/Light Grey/Primary/background-disabled` | `#fbfcfc / #ffffff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Primary/color` | `--tag-light-grey-primary-color` | `tag/gray/primary/color`, `tag/gray/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Light Grey/Primary/color-disabled` | `--tag-light-grey-primary-color-disabled` | `tag/gray/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Light Grey/Secondary/background` | `--tag-light-grey-secondary-background` | `tag/gray/secondary/background` | **UPDATED** | `Grey/5 / White/12A` | `#f2f2f7 / #ffffff1f` | v2 was `#d3dfe5 / #f2f5f7`. Its value changed too. |
| `Tag/Light Grey/Secondary/background-hover` | `--tag-light-grey-secondary-background-hover` | `tag/gray/secondary/background-hover` | **UPDATED** | `Grey/10 / White/18A` | `#e5e5ea / #ffffff2e` | v2 was `#e9eff2 / #e9eff2`. Its value changed too. |
| `Tag/Light Grey/Secondary/background-disabled` | `--tag-light-grey-secondary-background-disabled` | `tag/gray/secondary/background-disabled` | **UPDATED** | `Light Grey/5 / White/12A` | `#fbfcfc / #ffffff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Secondary/border` | `--tag-light-grey-secondary-border` | `tag/gray/secondary/border` | **UPDATED** | `Tag/Light Grey/Secondary/color / Tag/Light Grey/Secondary/color` | `#436476 / #bccfd9` | v2 was `#e9eff2 / #e9eff2`. Its value changed too. |
| `Tag/Light Grey/Secondary/border-disabled` | `--tag-light-grey-secondary-border-disabled` | `tag/gray/secondary/border-disabled` | **UPDATED** | `Tag/Light Grey/Secondary/background-disabled / Tag/Light Grey/Secondary/background-disabled` | `#fbfcfc / #ffffff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Secondary/color` | `--tag-light-grey-secondary-color` | `tag/gray/secondary/color`, `tag/gray/secondary/icon` | **MERGED** | `Light Grey/150 / Light Grey/75` | `#436476 / #bccfd9` | v2 was `#2a3033 / #4b565c`. Its value changed too. |
| `Tag/Light Grey/Secondary/color-disabled` | `--tag-light-grey-secondary-color-disabled` | `tag/gray/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Light Grey/Tertiary/background` | `--tag-light-grey-tertiary-background` | `tag/gray/tertiary/background` | **UPDATED** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/Light Grey/Tertiary/background-hover` | `--tag-light-grey-tertiary-background-hover` | `tag/gray/tertiary/background-hover` | **UPDATED** | `Grey/10 / White/18A` | `#e5e5ea / #ffffff2e` | v2 was `#a6bfcc1a / #a6bfcc1a`. Its value changed too. |
| `Tag/Light Grey/Tertiary/background-disabled` | `--tag-light-grey-tertiary-background-disabled` | `tag/gray/tertiary/background-disabled` | **UPDATED** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/Light Grey/Tertiary/border` | `--tag-light-grey-tertiary-border` | `tag/gray/tertiary/border` | **UPDATED** | `Grey/15 / White/25A` | `#d9d9de / #ffffff40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Tertiary/border-disabled` | `--tag-light-grey-tertiary-border-disabled` | `tag/gray/tertiary/border-disabled` | **UPDATED** | `Light Grey/10 / White/18A` | `#f6f9fa / #ffffff2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Light Grey/Tertiary/color` | `--tag-light-grey-tertiary-color` | `tag/gray/tertiary/color`, `tag/gray/tertiary/icon` | **MERGED** | `Light Grey/150 / Light Grey/75` | `#436476 / #bccfd9` |  |
| `Tag/Light Grey/Tertiary/color-disabled` | `--tag-light-grey-tertiary-color-disabled` | `tag/gray/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Green/Primary/background` | `--tag-green-primary-background` | `tag/green/primary/background` | **UPDATED** | `Green/150 / Green/150` | `#007435 / #007435` | v2 was `#007f3b / #007f3b`. Its value changed too. |
| `Tag/Green/Primary/background-hover` | `--tag-green-primary-background-hover` | `tag/green/primary/background-hover` | **UPDATED** | `Green/155 / Green/155` | `#006830 / #006830` |  |
| `Tag/Green/Primary/background-disabled` | `--tag-green-primary-background-disabled` | `tag/green/primary/background-disabled` | **UPDATED** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Primary/border` | `--tag-green-primary-border` | `tag/green/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#006830 / #006830`. Its value changed too. |
| `Tag/Green/Primary/border-disabled` | `--tag-green-primary-border-disabled` | `tag/green/primary/border-disabled` | **UPDATED** | `Tag/Green/Primary/background-disabled / Tag/Green/Primary/background-disabled` | `#f2fef8 / #00e76b1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Primary/color` | `--tag-green-primary-color` | `tag/green/primary/color`, `tag/green/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` | v2 was `#e5fdf0 / #e5fdf0`. Its value changed too. |
| `Tag/Green/Primary/color-disabled` | `--tag-green-primary-color-disabled` | `tag/green/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Green/Secondary/background` | `--tag-green-secondary-background` | `tag/green/secondary/background` | **UPDATED** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` | v2 was `#f2fef8 / #00e76b26`. Its value changed too. |
| `Tag/Green/Secondary/background-hover` | `--tag-green-secondary-background-hover` | `tag/green/secondary/background-hover` | **UPDATED** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` | v2 was `#d9fbe9 / #00e76b40`. Its value changed too. |
| `Tag/Green/Secondary/background-disabled` | `--tag-green-secondary-background-disabled` | `tag/green/secondary/background-disabled` | **UPDATED** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Secondary/border` | `--tag-green-secondary-border` | `tag/green/secondary/border` | **UPDATED** | `Tag/Green/Secondary/color / Tag/Green/Secondary/color` | `#007435 / #00d060` | v2 was `#d9fbe9 / #00e76b40`. Its value changed too. |
| `Tag/Green/Secondary/border-disabled` | `--tag-green-secondary-border-disabled` | `tag/green/secondary/border-disabled` | **UPDATED** | `Tag/Green/Secondary/background-disabled / Tag/Green/Secondary/background-disabled` | `#f2fef8 / #00e76b1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Secondary/color` | `--tag-green-secondary-color` | `tag/green/secondary/color`, `tag/green/secondary/icon` | **MERGED** | `Green/150 / Green/110` | `#007435 / #00d060` | v2 was `#006830 / #009646`. Its value changed too. |
| `Tag/Green/Secondary/color-disabled` | `--tag-green-secondary-color-disabled` | `tag/green/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Green/Tertiary/background` | `--tag-green-tertiary-background` | `tag/green/tertiary/background` | **UPDATED** | `Green/0A / Green/0A` | `#00e76b00 / #00e76b00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Green/Tertiary/background-hover` | `--tag-green-tertiary-background-hover` | `tag/green/tertiary/background-hover` | **UPDATED** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` | v2 was `#00e76b1a / #00e76b1a`. Its value changed too. |
| `Tag/Green/Tertiary/background-disabled` | `--tag-green-tertiary-background-disabled` | `tag/green/tertiary/background-disabled` | **UPDATED** | `Green/0A / Green/0A` | `#00e76b00 / #00e76b00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Green/Tertiary/border` | `--tag-green-tertiary-border` | `tag/green/tertiary/border` | **UPDATED** | `Green/15 / Green/25A` | `#d9fbe9 / #00e76b40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Tertiary/border-disabled` | `--tag-green-tertiary-border-disabled` | `tag/green/tertiary/border-disabled` | **UPDATED** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Green/Tertiary/color` | `--tag-green-tertiary-color` | `tag/green/tertiary/color`, `tag/green/tertiary/icon` | **MERGED** | `Green/150 / Green/110` | `#007435 / #00d060` | v2 was `#009646 / #009646`. Its value changed too. |
| `Tag/Green/Tertiary/color-disabled` | `--tag-green-tertiary-color-disabled` | `tag/green/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Blue/Primary/background` | `--tag-blue-primary-background` | `tag/blue/primary/background` | **UPDATED** | `Blue/155 / Blue/155` | `#006d97 / #006d97` | v2 was `#44b0d9 / #44b0d9`. Its value changed too. |
| `Tag/Blue/Primary/background-hover` | `--tag-blue-primary-background-hover` | `tag/blue/primary/background-hover` | **UPDATED** | `Blue/160 / Blue/160` | `#006186 / #006186` | v2 was `#3c9bbf / #3c9bbf`. Its value changed too. |
| `Tag/Blue/Primary/background-disabled` | `--tag-blue-primary-background-disabled` | `tag/blue/primary/background-disabled` | **UPDATED** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Primary/border` | `--tag-blue-primary-border` | `tag/blue/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#3c9bbf / #3c9bbf`. Its value changed too. |
| `Tag/Blue/Primary/border-disabled` | `--tag-blue-primary-border-disabled` | `tag/blue/primary/border-disabled` | **UPDATED** | `Tag/Blue/Primary/background-disabled / Tag/Blue/Primary/background-disabled` | `#f6fdff / #50cfff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Primary/color` | `--tag-blue-primary-color` | `tag/blue/primary/color`, `tag/blue/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` | v2 was `#edfaff / #edfaff`. Its value changed too. |
| `Tag/Blue/Primary/color-disabled` | `--tag-blue-primary-color-disabled` | `tag/blue/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Blue/Secondary/background` | `--tag-blue-secondary-background` | `tag/blue/secondary/background` | **UPDATED** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` | v2 was `#edfaff / #edfaff`. Its value changed too. |
| `Tag/Blue/Secondary/background-hover` | `--tag-blue-secondary-background-hover` | `tag/blue/secondary/background-hover` | **UPDATED** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` | v2 was `#e5f8ff / #e5f8ff`. Its value changed too. |
| `Tag/Blue/Secondary/background-disabled` | `--tag-blue-secondary-background-disabled` | `tag/blue/secondary/background-disabled` | **UPDATED** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Secondary/border` | `--tag-blue-secondary-border` | `tag/blue/secondary/border` | **UPDATED** | `Tag/Blue/Secondary/color / Tag/Blue/Secondary/color` | `#006d97 / #0dbdff` | v2 was `#e5f8ff / #e5f8ff`. Its value changed too. |
| `Tag/Blue/Secondary/border-disabled` | `--tag-blue-secondary-border-disabled` | `tag/blue/secondary/border-disabled` | **UPDATED** | `Tag/Blue/Secondary/background-disabled / Tag/Blue/Secondary/background-disabled` | `#f6fdff / #50cfff1f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Secondary/color` | `--tag-blue-secondary-color` | `tag/blue/secondary/color`, `tag/blue/secondary/icon` | **MERGED** | `Blue/155 / Blue/120` | `#006d97 / #0dbdff` | v2 was `#245d73 / #245d73`. Its value changed too. |
| `Tag/Blue/Secondary/color-disabled` | `--tag-blue-secondary-color-disabled` | `tag/blue/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Blue/Tertiary/background` | `--tag-blue-tertiary-background` | `tag/blue/tertiary/background` | **UPDATED** | `Blue/0A / Blue/0A` | `#50cfff00 / #50cfff00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Blue/Tertiary/background-hover` | `--tag-blue-tertiary-background-hover` | `tag/blue/tertiary/background-hover` | **UPDATED** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` | v2 was `#50cfff1a / #50cfff1a`. Its value changed too. |
| `Tag/Blue/Tertiary/background-disabled` | `--tag-blue-tertiary-background-disabled` | `tag/blue/tertiary/background-disabled` | **UPDATED** | `Blue/0A / Blue/0A` | `#50cfff00 / #50cfff00` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Blue/Tertiary/border` | `--tag-blue-tertiary-border` | `tag/blue/tertiary/border` | **UPDATED** | `Blue/15 / Blue/25A` | `#e5f8ff / #50cfff40` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Tertiary/border-disabled` | `--tag-blue-tertiary-border-disabled` | `tag/blue/tertiary/border-disabled` | **UPDATED** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Blue/Tertiary/color` | `--tag-blue-tertiary-color` | `tag/blue/tertiary/color`, `tag/blue/tertiary/icon` | **MERGED** | `Blue/155 / Blue/120` | `#006d97 / #0dbdff` |  |
| `Tag/Blue/Tertiary/color-disabled` | `--tag-blue-tertiary-color-disabled` | `tag/blue/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Purple/Primary/background` | `--tag-purple-primary-background` | `tag/purple/primary/background` | **UPDATED** | `Purple/120 / Purple/120` | `#8a34a0 / #8a34a0` | v2 was `#aa46c3 / #aa46c3`. Its value changed too. |
| `Tag/Purple/Primary/background-hover` | `--tag-purple-primary-background-hover` | `tag/purple/primary/background-hover` | **UPDATED** | `Purple/130 / Purple/130` | `#792d8c / #792d8c` | v2 was `#913ca6 / #913ca6`. Its value changed too. |
| `Tag/Purple/Primary/background-disabled` | `--tag-purple-primary-background-disabled` | `tag/purple/primary/background-disabled` | **UPDATED** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Primary/border` | `--tag-purple-primary-border` | `tag/purple/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#913ca6 / #913ca6`. Its value changed too. |
| `Tag/Purple/Primary/border-disabled` | `--tag-purple-primary-border-disabled` | `tag/purple/primary/border-disabled` | **UPDATED** | `Tag/Purple/Primary/background-disabled / Tag/Purple/Primary/background-disabled` | `#fbf6fc / #aa46c31f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Primary/color` | `--tag-purple-primary-color` | `tag/purple/primary/color`, `tag/purple/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` | v2 was `#f6ecf9 / #f6ecf9`. Its value changed too. |
| `Tag/Purple/Primary/color-disabled` | `--tag-purple-primary-color-disabled` | `tag/purple/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Purple/Secondary/background` | `--tag-purple-secondary-background` | `tag/purple/secondary/background` | **UPDATED** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` | v2 was `#f6ecf9 / #f6ecf9`. Its value changed too. |
| `Tag/Purple/Secondary/background-hover` | `--tag-purple-secondary-background-hover` | `tag/purple/secondary/background-hover` | **UPDATED** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` | v2 was `#f2e3f6 / #f2e3f6`. Its value changed too. |
| `Tag/Purple/Secondary/background-disabled` | `--tag-purple-secondary-background-disabled` | `tag/purple/secondary/background-disabled` | **UPDATED** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Secondary/border` | `--tag-purple-secondary-border` | `tag/purple/secondary/border` | **UPDATED** | `Tag/Purple/Secondary/color / Tag/Purple/Secondary/color` | `#8a34a0 / #cc90db` | v2 was `#f2e3f6 / #f2e3f6`. Its value changed too. |
| `Tag/Purple/Secondary/border-disabled` | `--tag-purple-secondary-border-disabled` | `tag/purple/secondary/border-disabled` | **UPDATED** | `Tag/Purple/Secondary/background-disabled / Tag/Purple/Secondary/background-disabled` | `#fbf6fc / #aa46c31f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Secondary/color` | `--tag-purple-secondary-color` | `tag/purple/secondary/color`, `tag/purple/secondary/icon` | **MERGED** | `Purple/120 / Purple/60` | `#8a34a0 / #cc90db` | v2 was `#913ca6 / #913ca6`. Its value changed too. |
| `Tag/Purple/Secondary/color-disabled` | `--tag-purple-secondary-color-disabled` | `tag/purple/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Purple/Tertiary/background` | `--tag-purple-tertiary-background` | `tag/purple/tertiary/background` | **UPDATED** | `Purple/0A / Purple/0A` | `#aa46c300 / #aa46c300` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Purple/Tertiary/background-hover` | `--tag-purple-tertiary-background-hover` | `tag/purple/tertiary/background-hover` | **UPDATED** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` | v2 was `#aa46c31a / #aa46c31a`. Its value changed too. |
| `Tag/Purple/Tertiary/background-disabled` | `--tag-purple-tertiary-background-disabled` | `tag/purple/tertiary/background-disabled` | **UPDATED** | `Purple/0A / Purple/0A` | `#aa46c300 / #aa46c300` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Purple/Tertiary/border` | `--tag-purple-tertiary-border` | `tag/purple/tertiary/border` | **UPDATED** | `Purple/15 / Purple/25A` | `#f2e3f6 / #aa46c340` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Tertiary/border-disabled` | `--tag-purple-tertiary-border-disabled` | `tag/purple/tertiary/border-disabled` | **UPDATED** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Purple/Tertiary/color` | `--tag-purple-tertiary-color` | `tag/purple/tertiary/color`, `tag/purple/tertiary/icon` | **MERGED** | `Purple/120 / Purple/60` | `#8a34a0 / #cc90db` |  |
| `Tag/Purple/Tertiary/color-disabled` | `--tag-purple-tertiary-color-disabled` | `tag/purple/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Red/Primary/background` | `--tag-red-primary-background` | `tag/red/primary/background` | **UPDATED** | `Red/135 / Red/135` | `#ba0707 / #ba0707` | v2 was `#d22b2b / #d22b2b`. Its value changed too. |
| `Tag/Red/Primary/background-hover` | `--tag-red-primary-background-hover` | `tag/red/primary/background-hover` | **UPDATED** | `Red/145 / Red/145` | `#9d0606 / #9d0606` | v2 was `#b92626 / #b92626`. Its value changed too. |
| `Tag/Red/Primary/background-disabled` | `--tag-red-primary-background-disabled` | `tag/red/primary/background-disabled` | **UPDATED** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Primary/border` | `--tag-red-primary-border` | `tag/red/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#b92626 / #b92626`. Its value changed too. |
| `Tag/Red/Primary/border-disabled` | `--tag-red-primary-border-disabled` | `tag/red/primary/border-disabled` | **UPDATED** | `Tag/Red/Primary/background-disabled / Tag/Red/Primary/background-disabled` | `#fff5f5 / #f732321f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Primary/color` | `--tag-red-primary-color` | `tag/red/primary/color`, `tag/red/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` | v2 was `#feeaea / #feeaea`. Its value changed too. |
| `Tag/Red/Primary/color-disabled` | `--tag-red-primary-color-disabled` | `tag/red/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Red/Secondary/background` | `--tag-red-secondary-background` | `tag/red/secondary/background` | **UPDATED** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` | v2 was `#fff5f5 / #f7323226`. Its value changed too. |
| `Tag/Red/Secondary/background-hover` | `--tag-red-secondary-background-hover` | `tag/red/secondary/background-hover` | **UPDATED** | `Red/10 / Red/18A` | `#feebeb / #f732322e` | v2 was `#fee0e0 / #f7323240`. Its value changed too. |
| `Tag/Red/Secondary/background-disabled` | `--tag-red-secondary-background-disabled` | `tag/red/secondary/background-disabled` | **UPDATED** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Secondary/border` | `--tag-red-secondary-border` | `tag/red/secondary/border` | **UPDATED** | `Tag/Red/Secondary/color / Tag/Red/Secondary/color` | `#ba0707 / #f97070` | v2 was `#fee0e0 / #f7323240`. Its value changed too. |
| `Tag/Red/Secondary/border-disabled` | `--tag-red-secondary-border-disabled` | `tag/red/secondary/border-disabled` | **UPDATED** | `Tag/Red/Secondary/background-disabled / Tag/Red/Secondary/background-disabled` | `#fff5f5 / #f732321f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Secondary/color` | `--tag-red-secondary-color` | `tag/red/secondary/color`, `tag/red/secondary/icon` | **MERGED** | `Red/135 / Red/70` | `#ba0707 / #f97070` | v2 was `#d22b2b / #d22b2b`. Its value changed too. |
| `Tag/Red/Secondary/color-disabled` | `--tag-red-secondary-color-disabled` | `tag/red/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Red/Tertiary/background` | `--tag-red-tertiary-background` | `tag/red/tertiary/background` | **UPDATED** | `Red/0A / Red/0A` | `#f7323200 / #f7323200` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Red/Tertiary/background-hover` | `--tag-red-tertiary-background-hover` | `tag/red/tertiary/background-hover` | **UPDATED** | `Red/10 / Red/18A` | `#feebeb / #f732322e` | v2 was `#f732321a / #f732321a`. Its value changed too. |
| `Tag/Red/Tertiary/background-disabled` | `--tag-red-tertiary-background-disabled` | `tag/red/tertiary/background-disabled` | **UPDATED** | `Red/0A / Red/0A` | `#f7323200 / #f7323200` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Red/Tertiary/border` | `--tag-red-tertiary-border` | `tag/red/tertiary/border` | **UPDATED** | `Red/15 / Red/25A` | `#fee0e0 / #f7323240` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Tertiary/border-disabled` | `--tag-red-tertiary-border-disabled` | `tag/red/tertiary/border-disabled` | **UPDATED** | `Red/10 / Red/18A` | `#feebeb / #f732322e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Red/Tertiary/color` | `--tag-red-tertiary-color` | `tag/red/tertiary/color`, `tag/red/tertiary/icon` | **MERGED** | `Red/135 / Red/70` | `#ba0707 / #f97070` |  |
| `Tag/Red/Tertiary/color-disabled` | `--tag-red-tertiary-color-disabled` | `tag/red/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Orange/Primary/background` | `--tag-orange-primary-background` | `tag/orange/primary/background` | **UPDATED** | `Orange/130 / Orange/130` | `#ae450a / #ae450a` | v2 was `#ce5511 / #ce5511`. Its value changed too. |
| `Tag/Orange/Primary/background-hover` | `--tag-orange-primary-background-hover` | `tag/orange/primary/background-hover` | **UPDATED** | `Orange/145 / Orange/145` | `#893608 / #893608` | v2 was `#b54b0f / #b54b0f`. Its value changed too. |
| `Tag/Orange/Primary/background-disabled` | `--tag-orange-primary-background-disabled` | `tag/orange/primary/background-disabled` | **UPDATED** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Primary/border` | `--tag-orange-primary-border` | `tag/orange/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#b54b0f / #b54b0f`. Its value changed too. |
| `Tag/Orange/Primary/border-disabled` | `--tag-orange-primary-border-disabled` | `tag/orange/primary/border-disabled` | **UPDATED** | `Tag/Orange/Primary/background-disabled / Tag/Orange/Primary/background-disabled` | `#fef7f3 / #f264141f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Primary/color` | `--tag-orange-primary-color` | `tag/orange/primary/color`, `tag/orange/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` | v2 was `#feefe7 / #feefe7`. Its value changed too. |
| `Tag/Orange/Primary/color-disabled` | `--tag-orange-primary-color-disabled` | `tag/orange/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Orange/Secondary/background` | `--tag-orange-secondary-background` | `tag/orange/secondary/background` | **UPDATED** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` | v2 was `#feefe7 / #feefe7`. Its value changed too. |
| `Tag/Orange/Secondary/background-hover` | `--tag-orange-secondary-background-hover` | `tag/orange/secondary/background-hover` | **UPDATED** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` | v2 was `#fde8dc / #fde8dc`. Its value changed too. |
| `Tag/Orange/Secondary/background-disabled` | `--tag-orange-secondary-background-disabled` | `tag/orange/secondary/background-disabled` | **UPDATED** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Secondary/border` | `--tag-orange-secondary-border` | `tag/orange/secondary/border` | **UPDATED** | `Tag/Orange/Secondary/color / Tag/Orange/Secondary/color` | `#ae450a / #f58b4f` | v2 was `#fde8dc / #fde8dc`. Its value changed too. |
| `Tag/Orange/Secondary/border-disabled` | `--tag-orange-secondary-border-disabled` | `tag/orange/secondary/border-disabled` | **UPDATED** | `Tag/Orange/Secondary/background-disabled / Tag/Orange/Secondary/background-disabled` | `#fef7f3 / #f264141f` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Secondary/color` | `--tag-orange-secondary-color` | `tag/orange/secondary/color`, `tag/orange/secondary/icon` | **MERGED** | `Orange/130 / Orange/75` | `#ae450a / #f58b4f` | v2 was `#b54b0f / #b54b0f`. Its value changed too. |
| `Tag/Orange/Secondary/color-disabled` | `--tag-orange-secondary-color-disabled` | `tag/orange/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Orange/Tertiary/background` | `--tag-orange-tertiary-background` | `tag/orange/tertiary/background` | **UPDATED** | `Orange/0A / Orange/0A` | `#f2641400 / #f2641400` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Orange/Tertiary/background-hover` | `--tag-orange-tertiary-background-hover` | `tag/orange/tertiary/background-hover` | **UPDATED** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` | v2 was `#f264141a / #f264141a`. Its value changed too. |
| `Tag/Orange/Tertiary/background-disabled` | `--tag-orange-tertiary-background-disabled` | `tag/orange/tertiary/background-disabled` | **UPDATED** | `Orange/0A / Orange/0A` | `#f2641400 / #f2641400` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Orange/Tertiary/border` | `--tag-orange-tertiary-border` | `tag/orange/tertiary/border` | **UPDATED** | `Orange/15 / Orange/25A` | `#fde8dc / #f2641440` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Tertiary/border-disabled` | `--tag-orange-tertiary-border-disabled` | `tag/orange/tertiary/border-disabled` | **UPDATED** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Orange/Tertiary/color` | `--tag-orange-tertiary-color` | `tag/orange/tertiary/color`, `tag/orange/tertiary/icon` | **MERGED** | `Orange/130 / Orange/75` | `#ae450a / #f58b4f` |  |
| `Tag/Orange/Tertiary/color-disabled` | `--tag-orange-tertiary-color-disabled` | `tag/orange/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Tag/Indigo/Primary/background` | `--tag-indigo-primary-background` | `tag/indigo/primary/background` | **UPDATED** | `Indigo/85 / Indigo/85` | `#3b3aeb / #3b3aeb` | v2 was `#1817e7 / #3b3aeb`. Its value changed too. |
| `Tag/Indigo/Primary/background-hover` | `--tag-indigo-primary-background-hover` | `tag/indigo/primary/background-hover` | **UPDATED** | `Indigo/100 / Indigo/100` | `#1817e7 / #1817e7` | v2 was `#1414c4 / #1414c4`. Its value changed too. |
| `Tag/Indigo/Primary/background-disabled` | `--tag-indigo-primary-background-disabled` | `tag/indigo/primary/background-disabled` | **UPDATED** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Primary/border` | `--tag-indigo-primary-border` | `tag/indigo/primary/border` | **UPDATED** | `Grey/100 / Grey/0` | `#000000 / #ffffff` | v2 was `#1211ad / #1211ad`. Its value changed too. |
| `Tag/Indigo/Primary/border-disabled` | `--tag-indigo-primary-border-disabled` | `tag/indigo/primary/border-disabled` | **UPDATED** | `Tag/Indigo/Primary/background-disabled / Tag/Indigo/Primary/background-disabled` | `#f3f3fe / #1817e733` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Primary/color` | `--tag-indigo-primary-color` | `tag/indigo/primary/color`, `tag/indigo/primary/icon` | **MERGED** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Indigo/Primary/color-disabled` | `--tag-indigo-primary-color-disabled` | `tag/indigo/primary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Indigo/Secondary/background` | `--tag-indigo-secondary-background` | `tag/indigo/secondary/background` | **UPDATED** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` | v2 was `#f3f3fe / #e8e8fd`. Its value changed too. |
| `Tag/Indigo/Secondary/background-hover` | `--tag-indigo-secondary-background-hover` | `tag/indigo/secondary/background-hover` | **UPDATED** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` | v2 was `#e8e8fd / #e8e8fd`. Its value changed too. |
| `Tag/Indigo/Secondary/background-disabled` | `--tag-indigo-secondary-background-disabled` | `tag/indigo/secondary/background-disabled` | **UPDATED** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Secondary/border` | `--tag-indigo-secondary-border` | `tag/indigo/secondary/border` | **UPDATED** | `Tag/Indigo/Secondary/color / Tag/Indigo/Secondary/color` | `#3b3aeb / #9797f4` | v2 was `#e8e8fd / #e8e8fd`. Its value changed too. |
| `Tag/Indigo/Secondary/border-disabled` | `--tag-indigo-secondary-border-disabled` | `tag/indigo/secondary/border-disabled` | **UPDATED** | `Tag/Indigo/Secondary/background-disabled / Tag/Indigo/Secondary/background-disabled` | `#f3f3fe / #1817e733` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Secondary/color` | `--tag-indigo-secondary-color` | `tag/indigo/secondary/color`, `tag/indigo/secondary/icon` | **MERGED** | `Indigo/85 / Indigo/45` | `#3b3aeb / #9797f4` | v2 was `#1817e7 / #1817e7`. Its value changed too. |
| `Tag/Indigo/Secondary/color-disabled` | `--tag-indigo-secondary-color-disabled` | `tag/indigo/secondary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #01172b73`. Its value changed too. |
| `Tag/Indigo/Tertiary/background` | `--tag-indigo-tertiary-background` | `tag/indigo/tertiary/background` | **UPDATED** | `Indigo/0A / Indigo/0A` | `#1817e700 / #1817e700` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Indigo/Tertiary/background-hover` | `--tag-indigo-tertiary-background-hover` | `tag/indigo/tertiary/background-hover` | **UPDATED** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` | v2 was `#1817e71a / #1817e71a`. Its value changed too. |
| `Tag/Indigo/Tertiary/background-disabled` | `--tag-indigo-tertiary-background-disabled` | `tag/indigo/tertiary/background-disabled` | **UPDATED** | `Indigo/0A / Indigo/0A` | `#1817e700 / #1817e700` | v2 was `#ffffff00 / #ffffff00`. Its value changed too. |
| `Tag/Indigo/Tertiary/border` | `--tag-indigo-tertiary-border` | `tag/indigo/tertiary/border` | **UPDATED** | `Indigo/15 / Indigo/40A` | `#dcdcfb / #1817e766` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Tertiary/border-disabled` | `--tag-indigo-tertiary-border-disabled` | `tag/indigo/tertiary/border-disabled` | **UPDATED** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` | v2 was `#f2f3f4 / #f2f3f4`. Its value changed too. |
| `Tag/Indigo/Tertiary/color` | `--tag-indigo-tertiary-color` | `tag/indigo/tertiary/color`, `tag/indigo/tertiary/icon` | **MERGED** | `Indigo/85 / Indigo/45` | `#3b3aeb / #9797f4` | v2 was `#3b3aeb / #3b3aeb`. Its value changed too. |
| `Tag/Indigo/Tertiary/color-disabled` | `--tag-indigo-tertiary-color-disabled` | `tag/indigo/tertiary/disabled` | **UPDATED** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` | v2 was `#01172b73 / #ffffff73`. Its value changed too. |
| `Banner/Success/Primary/background` | `--banner-success-primary-background` | – | **NEW** | `notification-success-background / notification-success-background` | `#e6fdf0 / #00e76b26` |  |
| `Banner/Success/Primary/border` | `--banner-success-primary-border` | – | **NEW** | `notification-success-background / Green/0A` | `#e6fdf0 / #00e76b00` |  |
| `Banner/Success/Primary/text` | `--banner-success-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Primary/icon` | `--banner-success-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Secondary/background` | `--banner-success-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Success/Secondary/border` | `--banner-success-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Success/Secondary/text` | `--banner-success-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Secondary/icon` | `--banner-success-secondary-icon` | – | **NEW** | `support-success / support-success` | `#009646 / #00c45b` |  |
| `Banner/Warning/Primary/background` | `--banner-warning-primary-background` | – | **NEW** | `notification-warning-background / notification-warning-background` | `#fef7f3 / #f2641426` |  |
| `Banner/Warning/Primary/border` | `--banner-warning-primary-border` | – | **NEW** | `notification-warning-background / Orange/0A` | `#fef7f3 / #f2641400` |  |
| `Banner/Warning/Primary/text` | `--banner-warning-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Primary/icon` | `--banner-warning-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Secondary/background` | `--banner-warning-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Warning/Secondary/border` | `--banner-warning-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Warning/Secondary/text` | `--banner-warning-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Secondary/icon` | `--banner-warning-secondary-icon` | – | **NEW** | `support-warning / support-warning` | `#d3540c / #f3742b` |  |
| `Banner/Error/Primary/background` | `--banner-error-primary-background` | – | **NEW** | `notification-error-background / notification-error-background` | `#fff5f5 / #f7323226` |  |
| `Banner/Error/Primary/border` | `--banner-error-primary-border` | – | **NEW** | `notification-error-background / Red/0A` | `#fff5f5 / #f7323200` |  |
| `Banner/Error/Primary/text` | `--banner-error-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Primary/icon` | `--banner-error-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Secondary/background` | `--banner-error-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Error/Secondary/border` | `--banner-error-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Error/Secondary/text` | `--banner-error-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Secondary/icon` | `--banner-error-secondary-icon` | – | **NEW** | `support-error / support-error` | `#d60808 / #f30909` |  |
| `Banner/Info/Primary/background` | `--banner-info-primary-background` | – | **NEW** | `notification-info-background / notification-info-background` | `#f3f3fe / #1817e740` |  |
| `Banner/Info/Primary/border` | `--banner-info-primary-border` | – | **NEW** | `notification-info-background / Indigo/0A` | `#f3f3fe / #1817e700` |  |
| `Banner/Info/Primary/text` | `--banner-info-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Primary/icon` | `--banner-info-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Secondary/background` | `--banner-info-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Info/Secondary/border` | `--banner-info-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Info/Secondary/text` | `--banner-info-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Secondary/icon` | `--banner-info-secondary-icon` | – | **NEW** | `support-info / support-info` | `#1817e7 / #8c8bf3` |  |
| `Banner/Caution major/Primary/background` | `--banner-caution-major-primary-background` | – | **NEW** | `notification-caution-major-background / notification-caution-major-background` | `#ebecee / #a6bfcc26` |  |
| `Banner/Caution major/Primary/border` | `--banner-caution-major-primary-border` | – | **NEW** | `notification-caution-major-background / White/0` | `#ebecee / #ffffff00` |  |
| `Banner/Caution major/Primary/text` | `--banner-caution-major-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Primary/icon` | `--banner-caution-major-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Secondary/background` | `--banner-caution-major-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Caution major/Secondary/border` | `--banner-caution-major-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Caution major/Secondary/text` | `--banner-caution-major-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Secondary/icon` | `--banner-caution-major-secondary-icon` | – | **NEW** | `support-caution-major / support-caution-major` | `#000b16 / #a6aeb5` |  |
| `Banner/Caution minor/Primary/background` | `--banner-caution-minor-primary-background` | – | **NEW** | `notification-caution-minor-background / notification-caution-minor-background` | `#f7f8f9 / #a6bfcc14` |  |
| `Banner/Caution minor/Primary/border` | `--banner-caution-minor-primary-border` | – | **NEW** | `notification-caution-minor-background / White/0` | `#f7f8f9 / #ffffff00` |  |
| `Banner/Caution minor/Primary/text` | `--banner-caution-minor-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Primary/icon` | `--banner-caution-minor-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Secondary/background` | `--banner-caution-minor-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Caution minor/Secondary/border` | `--banner-caution-minor-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Caution minor/Secondary/text` | `--banner-caution-minor-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Secondary/icon` | `--banner-caution-minor-secondary-icon` | – | **NEW** | `Navy/150 / support-caution-minor` | `#000b16 / #808b95` |  |

## Typography

All values: [Typography tokens](../../foundations/tokens/typography.md).

v3 has a second, looser line height for long text, such as an article or terms: the `Leading` mode `Loose`. The table gives `Standard`, the one to use everywhere else; the Loose values are on the page linked above.

v2's values are the text styles of (v2) Foundations / Typography. Figma writes four of the names without `-01`: `large-title`, `callout`, `label` and `footnote`.

| v3 token | v2 token | Status | Size / line height, weight | Note |
|---|---|---|---|---|
| `Large Title` | `large-title-01` | **UPDATED** | `34 / 48, 400 Regular` | v2 was `34 / 48, 500 Medium`. Its value changed too. |
| `Title 1` | `title-01` | **UPDATED** | `28 / 40, 400 Regular` | v2 was `28 / 40, 500 Medium`. Its value changed too. |
| `Title 2` | `title-02` | **UPDATED** | `22 / 32, 400 Regular` | v2 was `22 / 34, 500 Medium`. v2's `title-02` is new in v2; v1's Headline 3 went with v2's old title-02. Its value changed too. |
| `Title 3` | `title-03` | **UPDATED** | `20 / 28, 400 Regular` | v2 was `20 / 32, 500 Medium`. Its value changed too. |
| `Headline` | `headline-01` | **UPDATED** | `17 / 24, 500 Medium` |  |
| `Body` | `body-01` | **UPDATED** | `17 / 24, 400 Regular` |  |
| `Subheadline` | `body-02`, `label-01` | **MERGED** | `15 / 24, 400 Regular` | v2's smaller body and its label both become this one style. The label was 500 Medium in v2: check each one. |
| `Callout` | `callout-01` | **UPDATED** | `16 / 24, 400 Regular` |  |
| `Footnote` | `footnote-01` | **UPDATED** | `13 / 20, 400 Regular` |  |
| `Caption 1` | `caption-01` | **UPDATED** | `12 / 18, 400 Regular` |  |
| `Caption 2` | `caption-02` | **UPDATED** | `11 / 16, 400 Regular` |  |
| `Display 1` | `display-01` | **UPDATED** | `92 / 102, 400 Regular` | v2 was `80 / 104, 500 Medium`. Its value changed too. |
| `Display 2` | `display-02` | **UPDATED** | `60 / 70, 400 Regular` | v2 was `60 / 80, 500 Medium`. Its value changed too. |
| `Display 3` | `display-03` | **UPDATED** | `54 / 64, 700 Bold` | v2 was `48 / 64, 500 Medium`. Its value changed too. |
| `Paragraph` | `paragraph-01` | **UPDATED** | `28 / 36, 400 Regular` |  |
| `Quotation 1` | `quotation-01` | **UPDATED** | `42 / 50, 400 Regular` | v2 was `48 / 56, 400 Regular`. Its value changed too. |
| `Quotation 2` | `quotation-02` | **UPDATED** | `24 / 30, 400 Regular` | v2 was `28 / 36, 400 Regular`. Its value changed too. |
| `Code` | – | **NEW** | `12 / 18` |  |

## Spacing, Sizing and Radius

All values: [Scale & Layout tokens](../../foundations/tokens/scale.md).

| v3 token | CSS variable | v2 token | Status | Value | Note |
|---|---|---|---|---|---|
| `Spacing/spacing-00` | `--spacing-00` | `Size/0px`, `Spacing/padding/none` | **MERGED** | `0 px` |  |
| `Spacing/spacing-01` | `--spacing-01` | `Size/2px` | **UPDATED** | `2 px` |  |
| `Spacing/spacing-02` | `--spacing-02` | `Size/4px`, `Spacing/padding/x-small` | **MERGED** | `4 px` |  |
| `Spacing/spacing-03` | `--spacing-03` | `Size/8px`, `Spacing/padding/small` | **MERGED** | `8 px` |  |
| `Spacing/spacing-04` | `--spacing-04` | `Size/12px` | **UPDATED** | `12 px` |  |
| `Spacing/spacing-05` | `--spacing-05` | `Size/16px`, `Spacing/padding/medium` | **MERGED** | `16 px` |  |
| `Spacing/spacing-06` | `--spacing-06` | `Size/24px`, `Spacing/padding/large` | **MERGED** | `24 px` |  |
| `Spacing/spacing-07` | `--spacing-07` | `Size/32px`, `Spacing/padding/x-large` | **MERGED** | `32 px` |  |
| `Spacing/spacing-08` | `--spacing-08` | `Size/40px` | **UPDATED** | `40 px` |  |
| `Spacing/spacing-09` | `--spacing-09` | `Size/48px`, `Spacing/padding/xx-large` | **MERGED** | `48 px` |  |
| `Spacing/spacing-10` | `--spacing-10` | `Size/64px` | **UPDATED** | `64 px` |  |
| `Spacing/spacing-11` | `--spacing-11` | `Size/80px` | **UPDATED** | `80 px` |  |
| `Spacing/spacing-12` | `--spacing-12` | `Size/96px` | **UPDATED** | `96 px` |  |
| `Spacing/spacing-13` | `--spacing-13` | `Size/160px` | **UPDATED** | `160 px` |  |
| `Sizing/control-xsmall` | `--sizing-control-xsmall` | – | **NEW** | `28 px` | v2 kept control heights in its Button collection, a component's. |
| `Sizing/control-small` | `--sizing-control-small` | – | **NEW** | `36 px` |  |
| `Sizing/control-medium` | `--sizing-control-medium` | – | **NEW** | `48 px` |  |
| `Sizing/control-large` | `--sizing-control-large` | – | **NEW** | `56 px` |  |
| `Sizing/control-xlarge` | `--sizing-control-xlarge` | – | **NEW** | `64 px` |  |
| `Sizing/hit-target` | `--sizing-hit-target` | – | **NEW** | `48 px` |  |
| `Sizing/stroke-default` | `--sizing-stroke-default` | – | **NEW** | `1 px` |  |
| `Sizing/stroke-selected` | `--sizing-stroke-selected` | – | **NEW** | `2 px` |  |
| `Sizing/stroke-field` | `--sizing-stroke-field` | – | **NEW** | `3 px` |  |
| `Sizing/focus-ring` | `--sizing-focus-ring` | – | **NEW** | `2 px` |  |
| `Radius/None (radius-0)` | `--radius-0` | `Radius/none` | **UPDATED** | `0 px` |  |
| `Radius/4px (radius-xs)` | `--radius-xs` | `Radius/xs` | **UPDATED** | `4 px` |  |
| `Radius/8px (radius-sm)` | `--radius-sm` | `Radius/sm` | **UPDATED** | `8 px` |  |
| `Radius/12px (radius-md)` | `--radius-md` | `Radius/md` | **UPDATED** | `12 px` |  |
| `Radius/16px (radius-lg)` | `--radius-lg` | `Radius/lg` | **UPDATED** | `16 px` |  |
| `Radius/24px (radius-xl)` | `--radius-xl` | `Radius/xl` | **UPDATED** | `24 px` |  |
| `Radius/32px (radius-2xl)` | `--radius-2xl` | – | **NEW** | `32 px` |  |
| `Radius/40px (radius-3xl)` | `--radius-3xl` | – | **NEW** | `40 px` |  |
| `Radius/48px (radius-4xl)` | `--radius-4xl` | – | **NEW** | `48 px` |  |
| `Radius/Round (radius-round)` | `--radius-round` | `Radius/round` | **UPDATED** | `200 px` |  |

## Breakpoint and Layout

All values: [Scale & Layout tokens](../../foundations/tokens/scale.md).

A frame binds `Layout/*`. Its mode is the layout (Simple, Detailed, Content, Immersive, Multi-column), and it reads that layout's `Breakpoint/*` value at the current width. In code, put the `Breakpoint/*` values in media queries; a CSS variable can't be used in the query itself.

v2 had four widths and v3 has seven, so a media query moves even where a token's name stays:

| v2 width | v3 width | What changes |
|---|---|---|
| Small, 320 | SM, 320 to 499 | Nothing |
| Medium - Large, 500 to 1079 | MD, 500 to 987, and LG, 988 to 1079 | One width is now two: 12 columns start at 988, not 1080 |
| Extra Large, 1080 | XL, 1080 to 1271 | Nothing |
| Max, 1272 | XXL, 1272 to 1439; XXXL, 1440 to 1919; Max, 1920 | One width is now three: gutters and end margins are 24 from 1440 |

### Layout

| v3 token | CSS variable | v2 token | Status | Reads | Note |
|---|---|---|---|---|---|
| `Layout/Gutter` | `--layout-gutter` | `Breakpoints/Wide grid/gutter` | **UPDATED** | `Breakpoint/<layout>/Gutter` | Its value changed too. |
| `Layout/End margins` | `--layout-end-margins` | `Breakpoints/end margins`, `Breakpoints/Wide grid/left end-margin`, `Breakpoints/Wide grid/right end-margin`, `Breakpoints/Wide grid/left end-margin with aside`, `Breakpoints/Wide grid/right end-margin with aside` | **MERGED** | `Breakpoint/<layout>/End margins` | One margin for both sides, with or without a sidebar. Its value changed too. |
| `Layout/Columns` | `--layout-columns` | `Breakpoints/columns`, `Breakpoints/Wide grid/columns` | **MERGED** | `Breakpoint/<layout>/Columns` | Its value changed too. |
| `Layout/Viewport size` | `--layout-viewport-size` | `Breakpoints/viewport size` | **VALUE CHANGED** | `Breakpoint/<layout>/Viewport size` |  |
| `Layout/Viewport min-width` | `--layout-viewport-min-width` | – | **NEW** | `Breakpoint/<layout>/Viewport min-width` |  |
| `Layout/Viewport max-width` | `--layout-viewport-max-width` | – | **NEW** | `Breakpoint/<layout>/Viewport max-width` |  |
| `Layout/Sidebar View width` | `--layout-sidebar-view-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar View width` |  |
| `Layout/Sidebar View min-width` | `--layout-sidebar-view-min-width` | `Breakpoints/aside left min-width` | **UPDATED** | `Breakpoint/<layout>/SidebarView min-width`; `Multi-column Layout/Sidebar View min-width` | The nearest role: v2's left aside is v3's Sidebar. v2's widths were 256, 72, 72 and 288. Its value changed too. |
| `Layout/Sidebar min-width` | `--layout-sidebar-min-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar min-width` |  |
| `Layout/Sidebar View max-width` | `--layout-sidebar-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar View max-width` |  |
| `Layout/Sidebar max-width` | `--layout-sidebar-max-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar max-width`; `Detailed Layout/Sidebar View max-width` |  |
| `Layout/Content View width` | `--layout-content-view-width` | – | **NEW** | `Breakpoint/<layout>/Content View width` |  |
| `Layout/Content View min-width` | `--layout-content-view-min-width` | – | **NEW** | `Breakpoint/<layout>/Content View min-width` |  |
| `Layout/Content min-width` | `--layout-content-min-width` | – | **NEW** | `Breakpoint/<layout>/Content min-width` |  |
| `Layout/Content View max-width` | `--layout-content-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Content View max-width` |  |
| `Layout/Content max-width` | `--layout-content-max-width` | – | **NEW** | `Breakpoint/<layout>/Content max-width` |  |
| `Layout/Inspector View width` | `--layout-inspector-view-width` | – | **NEW** | `Breakpoint/<layout>/Inspector View width` |  |
| `Layout/Inspector View min-width` | `--layout-inspector-view-min-width` | `Breakpoints/aside right min-width` | **UPDATED** | `Breakpoint/<layout>/Inspector View min-width` | The nearest role: v2's right aside is v3's Inspector. v2's widths were 256, 256, 320 and 336. Its value changed too. |
| `Layout/Inspector min-width` | `--layout-inspector-min-width` | – | **NEW** | `Breakpoint/<layout>/Inspector min-width` |  |
| `Layout/Inspector View max-width` | `--layout-inspector-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Inspector View max-width` |  |
| `Layout/Inspector max-width` | `--layout-inspector-max-width` | – | **NEW** | `Breakpoint/<layout>/Inspector max-width` |  |
| `Layout/Breakpoint` | `--layout-breakpoint` | – | **NEW** | `Breakpoint/<layout>/Breakpoint` |  |
| `Layout/Readable max-width` | `--layout-readable-max-width` | – | **NEW** | Simple `700 px`, Detailed `980 px`, Content `960 px`, Immersive `980 px`, Multi-column `980 px` |  |

### Breakpoint

| v3 token | CSS variable | v2 token | Status | SM | MD | LG | XL | XXL | XXXL | MAX | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `Breakpoint/Simple Layout/Gutter` | `--breakpoint-simple-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Simple Layout/End margins` | `--breakpoint-simple-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Simple Layout/Columns` | `--breakpoint-simple-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Simple Layout/Viewport size` | `--breakpoint-simple-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Simple Layout/Viewport min-width` | `--breakpoint-simple-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Simple Layout/Viewport max-width` | `--breakpoint-simple-layout-viewport-max-width` | – | **NEW** | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Simple Layout/Sidebar View width` | `--breakpoint-simple-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/SidebarView min-width` | `--breakpoint-simple-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Simple Layout/Sidebar min-width` | `--breakpoint-simple-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Simple Layout/Sidebar View max-width` | `--breakpoint-simple-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Simple Layout/Sidebar max-width` | `--breakpoint-simple-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Simple Layout/Content View width` | `--breakpoint-simple-layout-content-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Simple Layout/Content View min-width` | `--breakpoint-simple-layout-content-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Content min-width` | `--breakpoint-simple-layout-content-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Content View max-width` | `--breakpoint-simple-layout-content-view-max-width` | – | **NEW** | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Simple Layout/Content max-width` | `--breakpoint-simple-layout-content-max-width` | – | **NEW** | 3840 | 980 | 980 | 980 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Simple Layout/Inspector View width` | `--breakpoint-simple-layout-inspector-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Simple Layout/Inspector View min-width` | `--breakpoint-simple-layout-inspector-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Inspector min-width` | `--breakpoint-simple-layout-inspector-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Inspector View max-width` | `--breakpoint-simple-layout-inspector-view-max-width` | – | **NEW** | 3840 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Simple Layout/Inspector max-width` | `--breakpoint-simple-layout-inspector-max-width` | – | **NEW** | 3840 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Simple Layout/Breakpoint` | `--breakpoint-simple-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |  |
| `Breakpoint/Detailed Layout/Gutter` | `--breakpoint-detailed-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Detailed Layout/End margins` | `--breakpoint-detailed-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Detailed Layout/Columns` | `--breakpoint-detailed-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Detailed Layout/Viewport size` | `--breakpoint-detailed-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Detailed Layout/Viewport min-width` | `--breakpoint-detailed-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Detailed Layout/Viewport max-width` | `--breakpoint-detailed-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Detailed Layout/Sidebar View width` | `--breakpoint-detailed-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Sidebar min-width` | `--breakpoint-detailed-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Detailed Layout/SidebarView min-width` | `--breakpoint-detailed-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Detailed Layout/Sidebar View max-width` | `--breakpoint-detailed-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Sidebar max-width` | `--breakpoint-detailed-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Content View width` | `--breakpoint-detailed-layout-content-view-width` | – | **NEW** | 320 | 320 | 360 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Detailed Layout/Content View min-width` | `--breakpoint-detailed-layout-content-view-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Content min-width` | `--breakpoint-detailed-layout-content-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Content View max-width` | `--breakpoint-detailed-layout-content-view-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Detailed Layout/Content max-width` | `--breakpoint-detailed-layout-content-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Detailed Layout/Inspector View width` | `--breakpoint-detailed-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Detailed Layout/Inspector View min-width` | `--breakpoint-detailed-layout-inspector-view-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Inspector min-width` | `--breakpoint-detailed-layout-inspector-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Inspector View max-width` | `--breakpoint-detailed-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Detailed Layout/Inspector max-width` | `--breakpoint-detailed-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Detailed Layout/Breakpoint` | `--breakpoint-detailed-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Content Layout/Gutter` | `--breakpoint-content-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Content Layout/End margins` | `--breakpoint-content-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Content Layout/Columns` | `--breakpoint-content-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Content Layout/Viewport size` | `--breakpoint-content-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Content Layout/Viewport min-width` | `--breakpoint-content-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Content Layout/Viewport max-width` | `--breakpoint-content-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Content Layout/Sidebar View width` | `--breakpoint-content-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/SidebarView min-width` | `--breakpoint-content-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Content Layout/Sidebar min-width` | `--breakpoint-content-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Content Layout/Sidebar View max-width` | `--breakpoint-content-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Content Layout/Sidebar max-width` | `--breakpoint-content-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Content Layout/Content View width` | `--content-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Content Layout/Content View min-width` | `--content-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Content min-width` | `--content-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Content View max-width` | `--content-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Content Layout/Content max-width` | `--content-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Content Layout/Inspector View width` | `--breakpoint-content-layout-inspector-view-width` | – | **NEW** | 320 | 320 | 360 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Content Layout/Inspector View min-width` | `--breakpoint-content-layout-inspector-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Inspector min-width` | `--breakpoint-content-layout-inspector-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Inspector View max-width` | `--breakpoint-content-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Content Layout/Inspector max-width` | `--breakpoint-content-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Content Layout/Breakpoint` | `--breakpoint-content-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |  |
| `Breakpoint/Immersive Layout/Gutter` | `--breakpoint-immersive-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Immersive Layout/End margins` | `--breakpoint-immersive-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Immersive Layout/Columns` | `--breakpoint-immersive-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Immersive Layout/Viewport size` | `--breakpoint-immersive-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Immersive Layout/Viewport min-width` | `--breakpoint-immersive-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Immersive Layout/Viewport max-width` | `--breakpoint-immersive-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Immersive Layout/Sidebar View width` | `--breakpoint-immersive-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Sidebar min-width` | `--breakpoint-immersive-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Immersive Layout/SidebarView min-width` | `--breakpoint-immersive-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Immersive Layout/Sidebar View max-width` | `--breakpoint-immersive-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Immersive Layout/Sidebar max-width` | `--breakpoint-immersive-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Immersive Layout/Content View width` | `--breakpoint-immersive-layout-content-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Immersive Layout/Content View min-width` | `--breakpoint-immersive-layout-content-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Content min-width` | `--breakpoint-immersive-layout-content-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Content View max-width` | `--breakpoint-immersive-layout-content-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Immersive Layout/Content max-width` | `--breakpoint-immersive-layout-content-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Immersive Layout/Inspector View width` | `--breakpoint-immersive-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Immersive Layout/Inspector View min-width` | `--breakpoint-immersive-layout-inspector-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Inspector min-width` | `--breakpoint-immersive-layout-inspector-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Inspector View max-width` | `--breakpoint-immersive-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Immersive Layout/Inspector max-width` | `--breakpoint-immersive-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Immersive Layout/Breakpoint` | `--breakpoint-immersive-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Multi-column Layout/Gutter` | `--breakpoint-multi-column-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Multi-column Layout/End margins` | `--breakpoint-multi-column-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Multi-column Layout/Columns` | `--breakpoint-multi-column-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Multi-column Layout/Viewport size` | `--breakpoint-multi-column-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Multi-column Layout/Viewport min-width` | `--breakpoint-multi-column-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Multi-column Layout/Viewport max-width` | `--breakpoint-multi-column-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Multi-column Layout/Sidebar View width` | `--breakpoint-multi-column-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Sidebar min-width` | `--breakpoint-multi-column-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Multi-column Layout/Sidebar View min-width` | `--breakpoint-multi-column-layout-sidebar-view-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Multi-column Layout/Sidebar View max-width` | `--breakpoint-multi-column-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Multi-column Layout/Sidebar max-width` | `--breakpoint-multi-column-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Multi-column Layout/Content View width` | `--breakpoint-multi-column-layout-content-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Multi-column Layout/Content View min-width` | `--breakpoint-multi-column-layout-content-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Content min-width` | `--breakpoint-multi-column-layout-content-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Content View max-width` | `--breakpoint-multi-column-layout-content-view-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Multi-column Layout/Content max-width` | `--breakpoint-multi-column-layout-content-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Multi-column Layout/Inspector View width` | `--breakpoint-multi-column-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Multi-column Layout/Inspector View min-width` | `--breakpoint-multi-column-layout-inspector-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Inspector min-width` | `--breakpoint-multi-column-layout-inspector-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Inspector View max-width` | `--breakpoint-multi-column-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Multi-column Layout/Inspector max-width` | `--breakpoint-multi-column-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Multi-column Layout/Breakpoint` | `--breakpoint-multi-column-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Modal/Extra Small/Width` | `--breakpoint-modal-extra-small-width` | `Breakpoints/modal max-width` | **SPLIT** | 320 | 500 | 360 | 360 | 360 | 360 | 360 | v2's `Extra Small` Modal mode, 360 at its widest too. Its value changed too. |
| `Breakpoint/Modal/Small/Width` | `--breakpoint-modal-small-width` | `Breakpoints/modal max-width` | **SPLIT** | 320 | 500 | 480 | 480 | 480 | 480 | 480 | v2's `Small` Modal mode, 480 at its widest too. Its value changed too. |
| `Breakpoint/Modal/Medium/Width` | `--breakpoint-modal-medium-width` | `Breakpoints/modal max-width` | **SPLIT** | 320 | 500 | 600 | 600 | 600 | 600 | 600 | v2's `Medium` Modal mode, 600 at its widest too. Its value changed too. |
| `Breakpoint/Modal/Large/Width` | `--breakpoint-modal-large-width` | `Breakpoints/modal max-width` | **SPLIT** | 320 | 500 | 720 | 720 | 720 | 720 | 720 | v2's `Large` Modal mode, 720 at its widest too. Its value changed too. |

## Chart

All values: [Chart tokens](../../foundations/tokens/chart.md).

`Chart/*`, `Mutual fund/*` and `Dividend/*` read Light / Dark; their Ash and Onyx are on the Chart tokens page. `Categorical/*`, `Diverging/*` and `Monochromatic/*` read Option 1 / Option 2 and so on, in Light; where one takes a `chart-line-*` colour, its Dark is that token's Dark.

v2's side is (v2) Extensions / Charts, which had Light only. Its asset class, sector, fund type and tax-saving sets are `Domain/*` in v3, in [Color](#color).

| v3 token | CSS variable | v2 token | Status | Aliases | Value per mode | Note |
|---|---|---|---|---|---|---|
| `Chart/chart-axis` | `--chart-axis` | – | **NEW** | `Navy/25A / White/25A` | `#01172b40 / #ffffff40` |  |
| `Chart/chart-band-downside` | `--chart-band-downside` | – | **NEW** | `Green/110 / Green/145` | `#00d060 / #007f3b` |  |
| `Chart/chart-band-normal` | `--chart-band-normal` | – | **NEW** | `Green/60 / Green/160` | `#66f1a6 / #005c2b` |  |
| `Chart/chart-band-upside` | `--chart-band-upside` | – | **NEW** | `Green/20 / Green/175` | `#ccfae1 / #003a1b` |  |
| `Chart/chart-empty` | `--chart-empty` | `Miscellaneous/empty` | **UPDATED** | `Navy/8 / Grey/75` | `#ebecee / #333335` | v2 was `#f2f3f4 (Light only)`. Its value changed too. |
| `Chart/chart-gridline` | `--chart-gridline` | `Element/Ticks/major-gridline` | **UPDATED** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` | v2 was `#01172b40 (Light only)`. Its value changed too. |
| `Chart/chart-gridline-subtle` | `--chart-gridline-subtle` | `Element/Ticks/minor-gridline` | **UPDATED** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` | v2 was `#01172b1a (Light only)`. Its value changed too. |
| `Chart/chart-line-01` | `--chart-line-01` | `Compare - NAVs/01` | **UPDATED** | `Violet/105 / Violet/65` | `#643ebe / #9f87d8` | v2 was `#ced433 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-02` | `--chart-line-02` | `Compare - NAVs/02` | **UPDATED** | `Blue/135 / Blue/95` | `#009eda / #59d1ff` | v2 was `#b54b0f (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-03` | `--chart-line-03` | `Compare - NAVs/03` | **UPDATED** | `Teal/155 / Teal/120` | `#1d5a4b / #34a085` | v2 was `#913ca6 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-04` | `--chart-line-04` | `Compare - NAVs/04` | **UPDATED** | `Magenta/145 / Magenta/130` | `#9d0651 / #c80867` | v2 was `#4cc5f2 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-05` | `--chart-line-05` | `Compare - NAVs/05` | **UPDATED** | `Red/85 / Red/45` | `#f85151 / #fba3a3` | v2 was `#40ed90 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-06` | `--chart-line-06` | `Compare - NAVs/06` | **UPDATED** | `Red/170 / Red/85` | `#560303 / #f85151` | v2 was `#007436 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-07` | `--chart-line-07` | `Compare - NAVs/07` | **UPDATED** | `Green/145 / Green/40` | `#007f3b / #99f5c4` | v2 was `#7c1919 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-08` | `--chart-line-08` | `Compare - NAVs/08` | **UPDATED** | `Indigo/130 / Indigo/70` | `#1110a2 / #5d5dee` | v2 was `#bf74d2 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-09` | `--chart-line-09` | `Compare - NAVs/09` | **UPDATED** | `Magenta/90 / Magenta/55` | `#f8479f / #fb8ec4` | v2 was `#a7e7ff (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-line-10` | `--chart-line-10` | `Compare - NAVs/10` | **UPDATED** | `Yellow/150 / Yellow/135` | `#919605 / #bcc306` | v2 was `#552362 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Chart/chart-median` | `--chart-median` | – | **NEW** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Chart/chart-negative` | `--chart-negative` | `Performance/Negative/100` | **UPDATED** | `Red/125 / Red/115` | `#d60808 / #f30909` | v2 was `#f73232 (Light only)`. Its value changed too. |
| `Chart/chart-negative-area` | `--chart-negative-area` | – | **NEW** | `Red/15A / Red/25A` | `#f7323226 / #f7323240` |  |
| `Chart/chart-neutral` | `--chart-neutral` | `Performance/Neutral/100` | **UPDATED** | `Navy/55 / Grey/50` | `#737f8a / #7c7c80` | v2 was `#01172b (Light only)`. Its value changed too. |
| `Chart/chart-not-classified` | `--chart-not-classified` | `Miscellaneous/not-classified` | **UPDATED** | `Navy/25 / Grey/55` | `#c0c5ca / #636366` | v2 was `#bfc5ca (Light only)`. Its value changed too. |
| `Chart/chart-other` | `--chart-other` | `Miscellaneous/miscellaneous` | **UPDATED** | `Navy/50 / Grey/40` | `#808b95 / #99999e` | v2 was `#d9dcdf (Light only)`. Its value changed too. |
| `Chart/chart-positive` | `--chart-positive` | `Performance/Positive/100` | **UPDATED** | `Green/135 / Green/115` | `#009646 / #00c45b` | v2 was `#00e76b (Light only)`. Its value changed too. |
| `Chart/chart-positive-area` | `--chart-positive-area` | – | **NEW** | `Green/15A / Green/25A` | `#00e76b26 / #00e76b40` |  |
| `Chart/chart-tax-saving-ltf` | `--chart-tax-saving-ltf` | – | **NEW** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Chart/chart-tax-saving-rmf` | `--chart-tax-saving-rmf` | – | **NEW** | `Purple/115 / Purple/100` | `#9337aa / #aa46c3` |  |
| `Chart/chart-tax-saving-ssf` | `--chart-tax-saving-ssf` | – | **NEW** | `Blue/135 / Blue/100` | `#009eda / #50cfff` |  |
| `Chart/chart-tax-saving-thaiesg` | `--chart-tax-saving-thaiesg` | – | **NEW** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Chart/chart-tax-saving-thaiesgx` | `--chart-tax-saving-thaiesgx` | – | **NEW** | `Green/155 / Green/130` | `#006830 / #00a24b` |  |
| `Mutual fund/balanced/01` | `--mutual-fund-balanced-01` | – | **NEW** | `Navy/160 / Navy/60` | `#000911 / #677480` |  |
| `Mutual fund/balanced/02` | `--mutual-fund-balanced-02` | – | **NEW** | `Navy/100 / Navy/50` | `#01172b / #808b95` |  |
| `Mutual fund/balanced/03` | `--mutual-fund-balanced-03` | – | **NEW** | `Navy/90 / Navy/25` | `#1a2e40 / #c0c5ca` |  |
| `Mutual fund/balanced/04` | `--mutual-fund-balanced-04` | – | **NEW** | `Navy/80 / Navy/15` | `#344555 / #d9dcdf` |  |
| `Mutual fund/balanced/05` | `--mutual-fund-balanced-05` | – | **NEW** | `Navy/65 / Navy/8` | `#5a6875 / #ebecee` |  |
| `Mutual fund/commodities/01` | `--mutual-fund-commodities-01` | – | **NEW** | `Yellow/185 / Yellow/160` | `#2b2d01 / #747804` |  |
| `Mutual fund/commodities/02` | `--mutual-fund-commodities-02` | – | **NEW** | `Yellow/175 / Yellow/145` | `#484b02 / #9fa505` |  |
| `Mutual fund/commodities/03` | `--mutual-fund-commodities-03` | – | **NEW** | `Yellow/165 / Yellow/130` | `#656903 / #cad206` |  |
| `Mutual fund/commodities/04` | `--mutual-fund-commodities-04` | – | **NEW** | `Yellow/155 / Yellow/100` | `#828704 / #f2f93c` |  |
| `Mutual fund/commodities/05` | `--mutual-fund-commodities-05` | – | **NEW** | `Yellow/150 / Yellow/25` | `#919605 / #fcfece` |  |
| `Mutual fund/equity/01` | `--mutual-fund-equity-01` | – | **NEW** | `Purple/130 / Purple/100` | `#792d8c / #aa46c3` |  |
| `Mutual fund/equity/02` | `--mutual-fund-equity-02` | – | **NEW** | `Purple/115 / Purple/90` | `#9337aa / #b359c9` |  |
| `Mutual fund/equity/03` | `--mutual-fund-equity-03` | – | **NEW** | `Purple/100 / Purple/75` | `#aa46c3 / #bf74d2` |  |
| `Mutual fund/equity/04` | `--mutual-fund-equity-04` | – | **NEW** | `Purple/90 / Purple/60` | `#b359c9 / #cc90db` |  |
| `Mutual fund/equity/05` | `--mutual-fund-equity-05` | – | **NEW** | `Purple/75 / Purple/50` | `#bf74d2 / #d5a3e1` |  |
| `Mutual fund/fixed-income/01` | `--mutual-fund-fixed-income-01` | – | **NEW** | `Green/165 / Green/140` | `#005125 / #008b40` |  |
| `Mutual fund/fixed-income/02` | `--mutual-fund-fixed-income-02` | – | **NEW** | `Green/155 / Green/130` | `#006830 / #00a24b` |  |
| `Mutual fund/fixed-income/03` | `--mutual-fund-fixed-income-03` | – | **NEW** | `Green/150 / Green/115` | `#007435 / #00c45b` |  |
| `Mutual fund/fixed-income/04` | `--mutual-fund-fixed-income-04` | – | **NEW** | `Green/140 / Green/100` | `#008b40 / #00e76b` |  |
| `Mutual fund/fixed-income/05` | `--mutual-fund-fixed-income-05` | – | **NEW** | `Green/130 / Green/50` | `#00a24b / #80f3b5` |  |
| `Mutual fund/reits/01` | `--mutual-fund-reits-01` | – | **NEW** | `Blue/160 / Blue/150` | `#006186 / #007aa8` |  |
| `Mutual fund/reits/02` | `--mutual-fund-reits-02` | – | **NEW** | `Blue/155 / Blue/140` | `#006d97 / #0092c9` |  |
| `Mutual fund/reits/03` | `--mutual-fund-reits-03` | – | **NEW** | `Blue/150 / Blue/130` | `#007aa8 / #00aaeb` |  |
| `Mutual fund/reits/04` | `--mutual-fund-reits-04` | – | **NEW** | `Blue/140 / Blue/100` | `#0092c9 / #50cfff` |  |
| `Mutual fund/reits/05` | `--mutual-fund-reits-05` | – | **NEW** | `Blue/135 / Blue/50` | `#009eda / #a8e7ff` |  |
| `Dividend/payout/01` | `--dividend-payout-01` | – | **NEW** | `Indigo/25 / Indigo/3` | `#c5c5f9 / #f8f8fe` |  |
| `Dividend/payout/02` | `--dividend-payout-02` | – | **NEW** | `Indigo/40 / Indigo/18` | `#a3a2f5 / #d5d5fb` |  |
| `Dividend/payout/03` | `--dividend-payout-03` | – | **NEW** | `Indigo/60 / Indigo/35` | `#7474f1 / #aeaef7` |  |
| `Dividend/payout/04` | `--dividend-payout-04` | – | **NEW** | `Indigo/85 / Indigo/50` | `#3b3aeb / #8c8bf3` |  |
| `Dividend/payout/05` | `--dividend-payout-05` | – | **NEW** | `Indigo/130 / Indigo/65` | `#1110a2 / #6968ef` |  |
| `Dividend/payout/none` | `--dividend-payout-none` | – | **NEW** | `Navy/8 / Grey/75` | `#ebecee / #333335` |  |
| `Categorical/1-color group/01` | `--categorical-1-color-group-01` | – | **NEW** | `Violet/105 / Indigo/130 / Teal/155 / Blue/135 / White/100` | `#643ebe / #1110a2 / #1d5a4b / #009eda / #ffffff` |  |
| `Categorical/2-color group/01` | `--categorical-2-color-group-01` | – | **NEW** | `Violet/105 / Indigo/55 / Magenta/145 / Blue/135 / Teal/120` | `#643ebe / #807ff2 / #9d0651 / #009eda / #34a085` |  |
| `Categorical/2-color group/02` | `--categorical-2-color-group-02` | – | **NEW** | `Teal/120 / Red/170 / Red/170 / Teal/155 / Indigo/130` | `#34a085 / #560303 / #560303 / #1d5a4b / #1110a2` |  |
| `Categorical/3-color group/01` | `--categorical-3-color-group-01` | – | **NEW** | `Indigo/55 / Magenta/145 / Indigo/55 / Magenta/90 / Navy/95` | `#807ff2 / #9d0651 / #807ff2 / #f8479f / #0e2336` |  |
| `Categorical/3-color group/02` | `--categorical-3-color-group-02` | – | **NEW** | `Teal/155 / Red/85 / Teal/155 / Blue/135 / Violet/105` | `#1d5a4b / #f85151 / #1d5a4b / #009eda / #643ebe` |  |
| `Categorical/3-color group/03` | `--categorical-3-color-group-03` | – | **NEW** | `Magenta/145 / Red/170 / Indigo/130 / Violet/105 / Teal/120` | `#9d0651 / #560303 / #1110a2 / #643ebe / #34a085` |  |
| `Categorical/4-color group/01` | `--categorical-4-color-group-01` | – | **NEW** | `Magenta/145 / Violet/105 / Teal/120 / White/100 / White/100` | `#9d0651 / #643ebe / #34a085 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/02` | `--categorical-4-color-group-02` | – | **NEW** | `Red/85 / Navy/95 / Indigo/130 / White/100 / White/100` | `#f85151 / #0e2336 / #1110a2 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/03` | `--categorical-4-color-group-03` | – | **NEW** | `Red/170 / Teal/120 / Indigo/55 / White/100 / White/100` | `#560303 / #34a085 / #807ff2 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/04` | `--categorical-4-color-group-04` | – | **NEW** | `Indigo/55 / Magenta/90 / Magenta/145 / White/100 / White/100` | `#807ff2 / #f8479f / #9d0651 / #ffffff / #ffffff` |  |
| `Categorical/5-color group/01` | `--categorical-5-color-group-01` | – | **NEW** | `Violet/105 / Indigo/130 / White/100 / White/100 / White/100` | `#643ebe / #1110a2 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/02` | `--categorical-5-color-group-02` | – | **NEW** | `Blue/135 / Teal/120 / White/100 / White/100 / White/100` | `#009eda / #34a085 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/03` | `--categorical-5-color-group-03` | – | **NEW** | `Teal/155 / Magenta/145 / White/100 / White/100 / White/100` | `#1d5a4b / #9d0651 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/04` | `--categorical-5-color-group-04` | – | **NEW** | `Magenta/145 / Red/170 / White/100 / White/100 / White/100` | `#9d0651 / #560303 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/05` | `--categorical-5-color-group-05` | – | **NEW** | `Red/170 / Indigo/55 / White/100 / White/100 / White/100` | `#560303 / #807ff2 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/Full/01` | `--categorical-full-01` | `Categorical/01` | **UPDATED** | `chart-line-01 / White/100 / White/100 / White/100 / White/100` | `#643ebe / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#ced433 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/02` | `--categorical-full-02` | `Categorical/02` | **UPDATED** | `chart-line-02 / White/100 / White/100 / White/100 / White/100` | `#009eda / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#b54b0f (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/03` | `--categorical-full-03` | `Categorical/03` | **UPDATED** | `chart-line-03 / White/100 / White/100 / White/100 / White/100` | `#1d5a4b / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#913ca6 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/04` | `--categorical-full-04` | `Categorical/04` | **UPDATED** | `chart-line-04 / White/100 / White/100 / White/100 / White/100` | `#9d0651 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#4cc5f2 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/05` | `--categorical-full-05` | `Categorical/05` | **UPDATED** | `chart-line-05 / White/100 / White/100 / White/100 / White/100` | `#f85151 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#40ed90 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/06` | `--categorical-full-06` | `Categorical/06` | **UPDATED** | `chart-line-06 / White/100 / White/100 / White/100 / White/100` | `#560303 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#007436 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/07` | `--categorical-full-07` | `Categorical/07` | **UPDATED** | `chart-line-07 / White/100 / White/100 / White/100 / White/100` | `#007f3b / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#7c1919 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/08` | `--categorical-full-08` | `Categorical/08` | **UPDATED** | `chart-line-08 / White/100 / White/100 / White/100 / White/100` | `#1110a2 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#bf74d2 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/09` | `--categorical-full-09` | `Categorical/09` | **UPDATED** | `chart-line-09 / White/100 / White/100 / White/100 / White/100` | `#f8479f / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#a7e7ff (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/10` | `--categorical-full-10` | `Categorical/10` | **UPDATED** | `chart-line-10 / White/100 / White/100 / White/100 / White/100` | `#919605 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#552362 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/11` | `--categorical-full-11` | `Categorical/11` | **UPDATED** | `Teal/120 / White/100 / White/100 / White/100 / White/100` | `#34a085 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#e65f13 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/12` | `--categorical-full-12` | `Categorical/12` | **UPDATED** | `Navy/95 / White/100 / White/100 / White/100 / White/100` | `#0e2336 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#286880 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/13` | `--categorical-full-13` | `Categorical/13` | **UPDATED** | `Orange/145 / White/100 / White/100 / White/100 / White/100` | `#893608 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#00db66 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Categorical/Full/14` | `--categorical-full-14` | `Categorical/14` | **UPDATED** | `Indigo/55 / White/100 / White/100 / White/100 / White/100` | `#807ff2 / #ffffff / #ffffff / #ffffff / #ffffff` | v2 was `#ead1f0 (Light only)`. The same place in the order, a new colour. Its value changed too. |
| `Diverging/01` | `--diverging-01` | – | **NEW** | `Red/160 / Violet/135` | `#720404 / #442a82` |  |
| `Diverging/02` | `--diverging-02` | – | **NEW** | `Red/140 / Violet/105` | `#ac0707 / #643ebe` |  |
| `Diverging/03` | `--diverging-03` | – | **NEW** | `Red/125 / Violet/90` | `#d60808 / #7a59c9` |  |
| `Diverging/04` | `--diverging-04` | – | **NEW** | `Red/85 / Violet/75` | `#f85151 / #9074d2` |  |
| `Diverging/05` | `--diverging-05` | – | **NEW** | `Red/60 / Violet/55` | `#fa8484 / #ae99de` |  |
| `Diverging/06` | `--diverging-06` | – | **NEW** | `Red/35 / Violet/35` | `#fcb7b7 / #cbbeea` |  |
| `Diverging/07` | `--diverging-07` | – | **NEW** | `Red/20 / Violet/20` | `#fdd6d6 / #e1daf3` |  |
| `Diverging/08` | `--diverging-08` | – | **NEW** | `Red/8 / Violet/8` | `#feefef / #f3f0fa` |  |
| `Diverging/09` | `--diverging-09` | – | **NEW** | `Blue/15 / Teal/15` | `#e5f8ff / #e3f6f1` |  |
| `Diverging/10` | `--diverging-10` | – | **NEW** | `Blue/45 / Teal/40` | `#b0e9ff / #b5e7db` |  |
| `Diverging/11` | `--diverging-11` | – | **NEW** | `Blue/85 / Teal/75` | `#6ad6ff / #74d2bb` |  |
| `Diverging/12` | `--diverging-12` | – | **NEW** | `Blue/125 / Teal/105` | `#00b6fb / #3ebe9e` |  |
| `Diverging/13` | `--diverging-13` | – | **NEW** | `Blue/135 / Teal/120` | `#009eda / #34a085` |  |
| `Diverging/14` | `--diverging-14` | – | **NEW** | `Blue/150 / Teal/140` | `#007aa8 / #277864` |  |
| `Diverging/15` | `--diverging-15` | – | **NEW** | `Blue/160 / Teal/155` | `#006186 / #1d5a4b` |  |
| `Diverging/16` | `--diverging-16` | – | **NEW** | `Blue/175 / Teal/170` | `#003d54 / #133c32` |  |
| `Monochromatic/01` | `--monochromatic-01` | – | **NEW** | `Indigo/5 / Violet/8 / Blue/15 / Teal/15` | `#f3f3fe / #f3f0fa / #e5f8ff / #e3f6f1` |  |
| `Monochromatic/02` | `--monochromatic-02` | – | **NEW** | `Indigo/15 / Violet/20 / Blue/45 / Teal/40` | `#dcdcfb / #e1daf3 / #b0e9ff / #b5e7db` |  |
| `Monochromatic/03` | `--monochromatic-03` | – | **NEW** | `Indigo/25 / Violet/35 / Blue/85 / Teal/75` | `#c5c5f9 / #cbbeea / #6ad6ff / #74d2bb` |  |
| `Monochromatic/04` | `--monochromatic-04` | – | **NEW** | `Indigo/40 / Violet/55 / Blue/125 / Teal/105` | `#a3a2f5 / #ae99de / #00b6fb / #3ebe9e` |  |
| `Monochromatic/05` | `--monochromatic-05` | – | **NEW** | `Indigo/60 / Violet/75 / Blue/135 / Teal/120` | `#7474f1 / #9074d2 / #009eda / #34a085` |  |
| `Monochromatic/06` | `--monochromatic-06` | – | **NEW** | `Indigo/75 / Violet/90 / Blue/150 / Teal/140` | `#5251ed / #7a59c9 / #007aa8 / #277864` |  |
| `Monochromatic/07` | `--monochromatic-07` | – | **NEW** | `Indigo/90 / Violet/105 / Blue/160 / Teal/155` | `#2f2ee9 / #643ebe / #006186 / #1d5a4b` |  |
| `Monochromatic/08` | `--monochromatic-08` | – | **NEW** | `Indigo/130 / Violet/135 / Blue/175 / Teal/170` | `#1110a2 / #442a82 / #003d54 / #133c32` |  |
| `Monochromatic/09` | `--monochromatic-09` | – | **NEW** | `Indigo/150 / Violet/155 / Blue/180 / Teal/180` | `#0c0c74 / #2f1d5a / #003143 / #0d2821` |  |
| `Monochromatic/10` | `--monochromatic-10` | – | **NEW** | `Indigo/170 / Violet/175 / Blue/190 / Teal/185` | `#070745 / #1a1032 / #001821 / #0a1e19` |  |
| `Alert/01` | `--alert-01` | `Alert/error` | **UPDATED** | `Red/125` | `#d60808` | v2 was `#b92626 (Light only)`. Its value changed too. |
| `Alert/02` | `--alert-02` | `Alert/warning` | **UPDATED** | `Orange/80` | `#f58343` | v2 was `#b54b0f (Light only)`. Its value changed too. |
| `Alert/03` | `--alert-03` | – | **NEW** | `Yellow/130` | `#cad206` |  |
| `Alert/04` | `--alert-04` | `Alert/success` | **UPDATED** | `Green/145` | `#007f3b` | v2 was `#00ad50 (Light only)`. Its value changed too. |

## Find your v2 token

Every v2 token a v3 token takes, A to Z, and where it goes. One in Removed is in the next table.

| v2 token | v3 token | How to pick |
|---|---|---|
| `Alert/error` | `Alert/01` |  |
| `Alert/success` | `Alert/04` |  |
| `Alert/warning` | `Alert/02` |  |
| `Asset allocation (v1)/01` | `Domain/Asset allocation/unit-trust` |  |
| `Asset allocation (v1)/02` | `Domain/Asset allocation/cash` |  |
| `Asset allocation (v1)/03` | `Domain/Asset allocation/government-bond` |  |
| `Asset allocation (v1)/04` | `Domain/Asset allocation/warrant` |  |
| `Asset allocation (v1)/05` | `Domain/Asset allocation/equity` |  |
| `Asset allocation (v1)/06` | `Domain/Asset allocation/gold` |  |
| `Asset allocation (v1)/07` | `Domain/Asset allocation/fixed-income` |  |
| `Asset allocation (v1)/08` | `Domain/Asset allocation/derivatives` |  |
| `Asset allocation (v1)/09` | `Domain/Asset allocation/miscellaneous` |  |
| `Asset allocation (v2)/cash` | `Domain/Asset allocation/cash` |  |
| `Asset allocation (v2)/derivatives` | `Domain/Asset allocation/derivatives` |  |
| `Asset allocation (v2)/equity` | `Domain/Asset allocation/equity` |  |
| `Asset allocation (v2)/fixed-income` | `Domain/Asset allocation/fixed-income` |  |
| `Asset allocation (v2)/gold` | `Domain/Asset allocation/gold` |  |
| `Asset allocation (v2)/goverment-bond` | `Domain/Asset allocation/government-bond` |  |
| `Asset allocation (v2)/miscellaneous` | `Domain/Asset allocation/miscellaneous` |  |
| `Asset allocation (v2)/unit-trust` | `Domain/Asset allocation/unit-trust` |  |
| `Asset allocation (v2)/warrant` | `Domain/Asset allocation/warrant` |  |
| `background/blue/25` | `Accent/Blue/25` |  |
| `background/blue/50` | `Accent/Blue/50` |  |
| `background/blue/75` | `Accent/Blue/75` |  |
| `background/blue/100` | `Accent/Blue/100` |  |
| `background/brand` | `Background/background-brand` |  |
| `background/default` | `Background/background-primary` |  |
| `background/gray/25` | `Accent/Light Grey/25` |  |
| `background/gray/50` | `Accent/Light Grey/50` |  |
| `background/gray/75` | `Accent/Light Grey/75` |  |
| `background/gray/100` | `Accent/Light Grey/100` |  |
| `background/green/25` | `Accent/Green/25` |  |
| `background/green/50` | `Accent/Green/50` |  |
| `background/green/75` | `Accent/Green/75` |  |
| `background/green/100` | `Accent/Green/100` |  |
| `background/inverse` | `Background/background-inverse` |  |
| `background/navy/25` | `Accent/Navy/25` |  |
| `background/navy/50` | `Accent/Navy/50` |  |
| `background/navy/75` | `Accent/Navy/75` |  |
| `background/navy/100` | `Accent/Navy/100` |  |
| `background/orange/25` | `Accent/Orange/25` |  |
| `background/orange/50` | `Accent/Orange/50` |  |
| `background/orange/75` | `Accent/Orange/75` |  |
| `background/orange/100` | `Accent/Orange/100` |  |
| `background/purple/25` | `Accent/Purple/25` |  |
| `background/purple/50` | `Accent/Purple/50` |  |
| `background/purple/75` | `Accent/Purple/75` |  |
| `background/purple/100` | `Accent/Purple/100` |  |
| `background/red/25` | `Accent/Red/25` |  |
| `background/red/50` | `Accent/Red/50` |  |
| `background/red/75` | `Accent/Red/75` |  |
| `background/red/100` | `Accent/Red/100` |  |
| `background/yellow/25` | `Accent/Yellow/25` |  |
| `background/yellow/50` | `Accent/Yellow/50` |  |
| `background/yellow/75` | `Accent/Yellow/75` |  |
| `background/yellow/100` | `Accent/Yellow/100` |  |
| `black/5` | `Black/5A` |  |
| `black/8` | `Black/8A` |  |
| `black/12` | `Black/12A` |  |
| `black/15` | `Black/15A` |  |
| `black/20` | `Black/20A` |  |
| `black/25` | `Black/25A` |  |
| `black/30` | `Black/30A` |  |
| `black/45` | `Black/45A` |  |
| `black/50` | `Black/50A` |  |
| `black/65` | `Black/65A` |  |
| `black/85` | `Black/85A` |  |
| `black/100` | `Black/100` |  |
| `blue-opaque/5` | `Blue/5` |  |
| `blue-opaque/10` | `Blue/10` |  |
| `blue-opaque/15` | `Blue/15` |  |
| `blue-opaque/25` | `Blue/25` |  |
| `blue-opaque/45` | `Blue/45` |  |
| `blue-opaque/50` | `Blue/50` |  |
| `blue-opaque/65` | `Blue/65` |  |
| `blue-opaque/75` | `Blue/75` |  |
| `blue-opaque/85` | `Blue/85` |  |
| `blue-opaque/95` | `Blue/95` |  |
| `blue-opaque/100` | `Blue/100` |  |
| `blue-opaque/115` | `Blue/115` |  |
| `blue-opaque/125` | `Blue/125` |  |
| `blue-opaque/135` | `Blue/135` |  |
| `blue-opaque/150` | `Blue/150` |  |
| `blue-opaque/155` | `Blue/155` |  |
| `blue-opaque/175` | `Blue/175` |  |
| `blue/25` | `Blue/25A` |  |
| `blue/100` | `Blue/100` |  |
| `body-01` | `Body` |  |
| `body-02` | `Subheadline` |  |
| `border/disabled` | `Border/border-disabled` |  |
| `border/interactive` | `Border/border-interactive` |  |
| `border/inverse` | `Border/border-inverse` |  |
| `border/strong` | `Border/border-strong` |  |
| `border/subtle` | `Border/border-subtle` |  |
| `border/subtle-selected` | `Border/border-subtle-selected` |  |
| `border/tile` | `Border/border-tile` |  |
| `Breakpoints/aside left min-width` | `Layout/Sidebar View min-width` |  |
| `Breakpoints/aside right min-width` | `Layout/Inspector View min-width` |  |
| `Breakpoints/columns` | `Layout/Columns` |  |
| `Breakpoints/end margins` | `Layout/End margins` |  |
| `Breakpoints/modal max-width` | `Breakpoint/Modal/Extra Small/Width`, `Breakpoint/Modal/Small/Width`, `Breakpoint/Modal/Medium/Width`, `Breakpoint/Modal/Large/Width` |  |
| `Breakpoints/viewport size` | `Layout/Viewport size` |  |
| `Breakpoints/Wide grid/columns` | `Layout/Columns` |  |
| `Breakpoints/Wide grid/gutter` | `Layout/Gutter` |  |
| `Breakpoints/Wide grid/left end-margin` | `Layout/End margins` |  |
| `Breakpoints/Wide grid/left end-margin with aside` | `Layout/End margins` |  |
| `Breakpoints/Wide grid/right end-margin` | `Layout/End margins` |  |
| `Breakpoints/Wide grid/right end-margin with aside` | `Layout/End margins` |  |
| `button/brand` | `Button/button-highlight` |  |
| `button/brand/active` | `Button/button-highlight-active` |  |
| `button/brand/hover` | `Button/button-highlight-hover` |  |
| `button/danger` | `Button/button-danger` |  |
| `button/danger/active` | `Button/button-danger-active` |  |
| `button/danger/hover` | `Button/button-danger-hover` |  |
| `button/disabled` | `Button/button-disabled` |  |
| `button/on-color-primary` | `Button/button-inverse` |  |
| `button/on-color-secondary` | `Button/button-secondary-inverse` |  |
| `button/primary` | `Button/button-primary` |  |
| `button/primary/active` | `Button/button-primary-active` |  |
| `button/primary/hover` | `Button/button-primary-hover` |  |
| `button/secondary` | `Button/button-secondary` |  |
| `button/secondary/active` | `Button/button-secondary-active` |  |
| `button/secondary/hover` | `Button/button-secondary-hover` |  |
| `button/tertiary` | `Button/button-tertiary` |  |
| `button/tertiary/active` | `Button/button-tertiary-active` |  |
| `button/tertiary/hover` | `Button/button-tertiary-hover` |  |
| `callout-01` | `Callout` |  |
| `caption-01` | `Caption 1` |  |
| `caption-02` | `Caption 2` |  |
| `Categorical/01` | `Categorical/Full/01` |  |
| `Categorical/02` | `Categorical/Full/02` |  |
| `Categorical/03` | `Categorical/Full/03` |  |
| `Categorical/04` | `Categorical/Full/04` |  |
| `Categorical/05` | `Categorical/Full/05` |  |
| `Categorical/06` | `Categorical/Full/06` |  |
| `Categorical/07` | `Categorical/Full/07` |  |
| `Categorical/08` | `Categorical/Full/08` |  |
| `Categorical/09` | `Categorical/Full/09` |  |
| `Categorical/10` | `Categorical/Full/10` |  |
| `Categorical/11` | `Categorical/Full/11` |  |
| `Categorical/12` | `Categorical/Full/12` |  |
| `Categorical/13` | `Categorical/Full/13` |  |
| `Categorical/14` | `Categorical/Full/14` |  |
| `Compare - NAVs/01` | `Chart/chart-line-01` |  |
| `Compare - NAVs/02` | `Chart/chart-line-02` |  |
| `Compare - NAVs/03` | `Chart/chart-line-03` |  |
| `Compare - NAVs/04` | `Chart/chart-line-04` |  |
| `Compare - NAVs/05` | `Chart/chart-line-05` |  |
| `Compare - NAVs/06` | `Chart/chart-line-06` |  |
| `Compare - NAVs/07` | `Chart/chart-line-07` |  |
| `Compare - NAVs/08` | `Chart/chart-line-08` |  |
| `Compare - NAVs/09` | `Chart/chart-line-09` |  |
| `Compare - NAVs/10` | `Chart/chart-line-10` |  |
| `display-01` | `Display 1` |  |
| `display-02` | `Display 2` |  |
| `display-03` | `Display 3` |  |
| `Element/Ticks/major-gridline` | `Chart/chart-gridline` |  |
| `Element/Ticks/minor-gridline` | `Chart/chart-gridline-subtle` |  |
| `field/field-01` | `Field/field` |  |
| `field/field-02` | `Field/field` |  |
| `field/field-03` | `Field/field` |  |
| `field/field-hover-01` | `Field/field-hover` |  |
| `field/field-hover-02` | `Field/field-hover` |  |
| `field/field-hover-03` | `Field/field-hover` |  |
| `focus/focus` | `Focus/focus` |  |
| `focus/inset` | `Focus/focus-inset` |  |
| `focus/inverse` | `Focus/focus-inverse` |  |
| `footnote-01` | `Footnote` |  |
| `gray-opaque/5` | `Light Grey/5` |  |
| `gray-opaque/10` | `Light Grey/10` |  |
| `gray-opaque/25` | `Light Grey/25` |  |
| `gray-opaque/50` | `Light Grey/50` |  |
| `gray-opaque/75` | `Light Grey/75` |  |
| `gray-opaque/100` | `Light Grey/100` |  |
| `gray-opaque/150` | `Light Grey/150` |  |
| `gray/15` | `Light Grey/15A` |  |
| `gray/25` | `Light Grey/25A` |  |
| `gray/100` | `Light Grey/100` |  |
| `green-opaque/5` | `Green/5` |  |
| `green-opaque/10` | `Green/10` |  |
| `green-opaque/15` | `Green/15` |  |
| `green-opaque/25` | `Green/25` |  |
| `green-opaque/50` | `Green/50` |  |
| `green-opaque/65` | `Green/65` |  |
| `green-opaque/75` | `Green/75` |  |
| `green-opaque/100` | `Green/100` |  |
| `green-opaque/105` | `Green/105` |  |
| `green-opaque/115` | `Green/115` |  |
| `green-opaque/125` | `Green/125` |  |
| `green-opaque/135` | `Green/135` |  |
| `green-opaque/145` | `Green/145` |  |
| `green-opaque/150` | `Green/150` |  |
| `green-opaque/155` | `Green/155` |  |
| `green-opaque/165` | `Green/165` |  |
| `green-opaque/175` | `Green/175` |  |
| `green/15` | `Green/15A` |  |
| `green/25` | `Green/25A` |  |
| `green/100` | `Green/100` |  |
| `headline-01` | `Headline` |  |
| `icon/buy` | `Icon/icon-positive` |  |
| `icon/disabled` | `Icon/icon-disabled` |  |
| `icon/error` | `Icon/icon-negative` |  |
| `icon/helper` | `Icon/icon-secondary` |  |
| `icon/highlight` | `Miscellaneous/interactive` |  |
| `icon/inverse` | `Icon/icon-inverse` |  |
| `icon/negative` | `Icon/icon-negative` |  |
| `icon/on-color` | `Icon/icon-on-color` |  |
| `icon/on-color-disabled` | `Icon/icon-on-color-disabled` |  |
| `icon/placeholder` | `Icon/icon-secondary` |  |
| `icon/positive` | `Icon/icon-positive` |  |
| `icon/primary` | `Icon/icon-primary` |  |
| `icon/secondary` | `Icon/icon-secondary` |  |
| `icon/sell` | `Icon/icon-negative` |  |
| `icon/switch` | `Miscellaneous/interactive` |  |
| `indigo-opaque/3` | `Indigo/3` |  |
| `indigo-opaque/5` | `Indigo/5` |  |
| `indigo-opaque/10` | `Indigo/10` |  |
| `indigo-opaque/15` | `Indigo/15` |  |
| `indigo-opaque/25` | `Indigo/25` |  |
| `indigo-opaque/35` | `Indigo/35` |  |
| `indigo-opaque/45` | `Indigo/45` |  |
| `indigo-opaque/50` | `Indigo/50` |  |
| `indigo-opaque/55` | `Indigo/55` |  |
| `indigo-opaque/65` | `Indigo/65` |  |
| `indigo-opaque/75` | `Indigo/75` |  |
| `indigo-opaque/85` | `Indigo/85` |  |
| `indigo-opaque/100` | `Indigo/100` |  |
| `indigo-opaque/115` | `Indigo/115` |  |
| `indigo-opaque/150` | `Indigo/150` |  |
| `indigo/10` | `Indigo/10A` |  |
| `indigo/25` | `Indigo/25A` |  |
| `indigo/100` | `Indigo/100` |  |
| `label-01` | `Subheadline` |  |
| `large-title-01` | `Large Title` |  |
| `layer/active-01` | `Layer/layer-active-01` |  |
| `layer/active-02` | `Layer/layer-active-02` |  |
| `layer/active-03` | `Layer/layer-active-03` |  |
| `layer/hover-01` | `Layer/layer-hover-01` |  |
| `layer/hover-02` | `Layer/layer-hover-02` |  |
| `layer/hover-03` | `Layer/layer-hover-03` |  |
| `layer/layer-01` | `Layer/layer-01` |  |
| `layer/layer-02` | `Layer/layer-02` |  |
| `layer/layer-03` | `Layer/layer-03` |  |
| `layer/selected-01` | `Layer/layer-selected-01` |  |
| `layer/selected-02` | `Layer/layer-selected-02` |  |
| `layer/selected-03` | `Layer/layer-selected-03` |  |
| `layer/selected-disabled` | `Layer/layer-selected-disabled` |  |
| `layer/selected-hover-01` | `Layer/layer-selected-hover-01` |  |
| `layer/selected-hover-02` | `Layer/layer-selected-hover-02` |  |
| `layer/selected-hover-03` | `Layer/layer-selected-hover-03` |  |
| `layer/selected-inverse` | `Layer/layer-selected-inverse` |  |
| `link/highlight` | `Link/link-primary` |  |
| `link/highlight/hover` | `Link/link-primary-hover` |  |
| `link/on-color` | `Link/link-inverse` |  |
| `link/visited` | `Link/link-visited` |  |
| `magenta-opaque/55` | `Magenta/55` |  |
| `magenta-opaque/100` | `Magenta/100` |  |
| `magenta-opaque/105` | `Magenta/105` |  |
| `magenta-opaque/145` | `Magenta/145` |  |
| `magenta/100` | `Magenta/100` |  |
| `Miscellaneous/empty` | `Chart/chart-empty` |  |
| `miscellaneous/highlight` | `Miscellaneous/highlight` |  |
| `miscellaneous/interactive` | `Miscellaneous/interactive` |  |
| `Miscellaneous/miscellaneous` | `Chart/chart-other` |  |
| `Miscellaneous/not-classified` | `Chart/chart-not-classified` |  |
| `miscellaneous/overlay` | `Miscellaneous/overlay` |  |
| `miscellaneous/skeleton/background` | `Skeleton/skeleton-background` |  |
| `miscellaneous/skeleton/element` | `Skeleton/skeleton-element` |  |
| `miscellaneous/toggle-off` | `Miscellaneous/toggle-off` |  |
| `Multi-asset/cash` | `Domain/Multi-asset/cash` |  |
| `Multi-asset/crowdfunding` | `Domain/Multi-asset/crowdfunding` |  |
| `Multi-asset/cryptocurrency` | `Domain/Multi-asset/cryptocurrency` |  |
| `Multi-asset/equity` | `Domain/Multi-asset/equity` |  |
| `Multi-asset/esavings` | `Domain/Multi-asset/esavings` |  |
| `Multi-asset/gold` | `Domain/Multi-asset/gold` |  |
| `Multi-asset/mutual-fund` | `Domain/Multi-asset/mutual-fund` |  |
| `Multi-asset/p2p-lending` | `Domain/Multi-asset/p2p-lending` |  |
| `Multi-asset/tax-saving` | `Domain/Multi-asset/tax-saving` |  |
| `Multi-asset/thai-equity` | `Domain/Multi-asset/thai-equity` |  |
| `Mutual fund/balanced` | `Domain/Mutual fund/balanced` |  |
| `Mutual fund/commodities` | `Domain/Mutual fund/commodities` |  |
| `Mutual fund/equity` | `Domain/Mutual fund/equity` |  |
| `Mutual fund/fixed-income` | `Domain/Mutual fund/fixed-income` |  |
| `Mutual fund/reits` | `Domain/Mutual fund/reits` |  |
| `navy-opaque/3` | `Navy/3` |  |
| `navy-opaque/5` | `Navy/5` |  |
| `navy-opaque/8` | `Navy/8` |  |
| `navy-opaque/10` | `Navy/10` |  |
| `navy-opaque/15` | `Navy/15` |  |
| `navy-opaque/25` | `Navy/25` |  |
| `navy-opaque/35` | `Navy/35` |  |
| `navy-opaque/50` | `Navy/50` |  |
| `navy-opaque/55` | `Navy/55` |  |
| `navy-opaque/65` | `Navy/65` |  |
| `navy-opaque/75` | `Navy/75` |  |
| `navy-opaque/95` | `Navy/95` |  |
| `navy-opaque/100` | `Navy/100` |  |
| `navy-opaque/115` | `Navy/115` |  |
| `navy-opaque/150` | `Navy/150` |  |
| `navy/5` | `Navy/5A` |  |
| `navy/8` | `Navy/8A` |  |
| `navy/10` | `Navy/10A` |  |
| `navy/12` | `Navy/12A` |  |
| `navy/15` | `Navy/15A` |  |
| `navy/25` | `Navy/25A` |  |
| `navy/45` | `Navy/45A` |  |
| `navy/100` | `Navy/100` |  |
| `notification/advise-background` | `Notification/notification-info-background` |  |
| `notification/caution-major-background` | `Notification/notification-caution-major-background` |  |
| `notification/caution-minor-background` | `Notification/notification-caution-minor-background` |  |
| `notification/error-background` | `Notification/notification-error-background` |  |
| `notification/info-background` | `Notification/notification-info-background` |  |
| `notification/success-background` | `Notification/notification-success-background` |  |
| `notification/warning-background` | `Notification/notification-warning-background` |  |
| `orange-opaque/5` | `Orange/5` |  |
| `orange-opaque/10` | `Orange/10` |  |
| `orange-opaque/15` | `Orange/15` |  |
| `orange-opaque/25` | `Orange/25` |  |
| `orange-opaque/45` | `Orange/45` |  |
| `orange-opaque/50` | `Orange/50` |  |
| `orange-opaque/55` | `Orange/55` |  |
| `orange-opaque/65` | `Orange/65` |  |
| `orange-opaque/75` | `Orange/75` |  |
| `orange-opaque/85` | `Orange/85` |  |
| `orange-opaque/100` | `Orange/100` |  |
| `orange-opaque/105` | `Orange/105` |  |
| `orange-opaque/115` | `Orange/115` |  |
| `orange-opaque/125` | `Orange/125` |  |
| `orange-opaque/145` | `Orange/145` |  |
| `orange/15` | `Orange/15A` |  |
| `orange/25` | `Orange/25A` |  |
| `orange/100` | `Orange/100` |  |
| `paragraph-01` | `Paragraph` |  |
| `Performance/Negative/100` | `Chart/chart-negative` |  |
| `Performance/Neutral/100` | `Chart/chart-neutral` |  |
| `Performance/Positive/100` | `Chart/chart-positive` |  |
| `purple-opaque/5` | `Purple/5` |  |
| `purple-opaque/10` | `Purple/10` |  |
| `purple-opaque/15` | `Purple/15` |  |
| `purple-opaque/25` | `Purple/25` |  |
| `purple-opaque/45` | `Purple/45` |  |
| `purple-opaque/50` | `Purple/50` |  |
| `purple-opaque/55` | `Purple/55` |  |
| `purple-opaque/65` | `Purple/65` |  |
| `purple-opaque/75` | `Purple/75` |  |
| `purple-opaque/85` | `Purple/85` |  |
| `purple-opaque/100` | `Purple/100` |  |
| `purple-opaque/115` | `Purple/115` |  |
| `purple/15` | `Purple/15A` |  |
| `purple/25` | `Purple/25A` |  |
| `purple/100` | `Purple/100` |  |
| `quotation-01` | `Quotation 1` |  |
| `quotation-02` | `Quotation 2` |  |
| `Radius/lg` | `Radius/16px (radius-lg)` |  |
| `Radius/md` | `Radius/12px (radius-md)` |  |
| `Radius/none` | `Radius/None (radius-0)` |  |
| `Radius/round` | `Radius/Round (radius-round)` |  |
| `Radius/sm` | `Radius/8px (radius-sm)` |  |
| `Radius/xl` | `Radius/24px (radius-xl)` |  |
| `Radius/xs` | `Radius/4px (radius-xs)` |  |
| `red-opaque/5` | `Red/5` |  |
| `red-opaque/10` | `Red/10` |  |
| `red-opaque/15` | `Red/15` |  |
| `red-opaque/25` | `Red/25` |  |
| `red-opaque/35` | `Red/35` |  |
| `red-opaque/45` | `Red/45` |  |
| `red-opaque/50` | `Red/50` |  |
| `red-opaque/55` | `Red/55` |  |
| `red-opaque/75` | `Red/75` |  |
| `red-opaque/85` | `Red/85` |  |
| `red-opaque/95` | `Red/95` |  |
| `red-opaque/100` | `Red/100` |  |
| `red-opaque/115` | `Red/115` |  |
| `red-opaque/125` | `Red/125` |  |
| `red-opaque/135` | `Red/135` |  |
| `red-opaque/145` | `Red/145` |  |
| `red/15` | `Red/15A` |  |
| `red/25` | `Red/25A` |  |
| `red/100` | `Red/100` |  |
| `Size/0px` | `Spacing/spacing-00` |  |
| `Size/2px` | `Spacing/spacing-01` |  |
| `Size/4px` | `Spacing/spacing-02` |  |
| `Size/8px` | `Spacing/spacing-03` |  |
| `Size/12px` | `Spacing/spacing-04` |  |
| `Size/16px` | `Spacing/spacing-05` |  |
| `Size/24px` | `Spacing/spacing-06` |  |
| `Size/32px` | `Spacing/spacing-07` |  |
| `Size/40px` | `Spacing/spacing-08` |  |
| `Size/48px` | `Spacing/spacing-09` |  |
| `Size/64px` | `Spacing/spacing-10` |  |
| `Size/80px` | `Spacing/spacing-11` |  |
| `Size/96px` | `Spacing/spacing-12` |  |
| `Size/160px` | `Spacing/spacing-13` |  |
| `Spacing/padding/large` | `Spacing/spacing-06` |  |
| `Spacing/padding/medium` | `Spacing/spacing-05` |  |
| `Spacing/padding/none` | `Spacing/spacing-00` |  |
| `Spacing/padding/small` | `Spacing/spacing-03` |  |
| `Spacing/padding/x-large` | `Spacing/spacing-07` |  |
| `Spacing/padding/x-small` | `Spacing/spacing-02` |  |
| `Spacing/padding/xx-large` | `Spacing/spacing-09` |  |
| `Super sector (v1)/01` | `Domain/Super sector/Cyclical/financial-services` |  |
| `Super sector (v1)/02` | `Domain/Super sector/Cyclical/consumer-cyclical` |  |
| `Super sector (v1)/03` | `Domain/Super sector/Cyclical/basic-materials` |  |
| `Super sector (v1)/04` | `Domain/Super sector/Sensitive/consumer-services` |  |
| `Super sector (v1)/05` | `Domain/Super sector/Sensitive/industrials` |  |
| `Super sector (v1)/06` | `Domain/Super sector/Defensive/utilities` |  |
| `Super sector (v1)/07` | `Domain/Super sector/Defensive/healthcare` |  |
| `Super sector (v1)/08` | `Domain/Super sector/Defensive/consumer-defensive` |  |
| `Super sector (v1)/09` | `Domain/Super sector/Defensive/medical` |  |
| `Super sector (v1)/10` | `Domain/Super sector/Sensitive/energy` |  |
| `Super sector (v1)/11` | `Domain/Super sector/Sensitive/technology` |  |
| `Super sector (v1)/12` | `Domain/Super sector/Cyclical/real-estate` |  |
| `Super sector (v2)/Cyclical/basic-materials` | `Domain/Super sector/Cyclical/basic-materials` |  |
| `Super sector (v2)/Cyclical/consumer-cyclical` | `Domain/Super sector/Cyclical/consumer-cyclical` |  |
| `Super sector (v2)/Cyclical/financial-services` | `Domain/Super sector/Cyclical/financial-services` |  |
| `Super sector (v2)/Cyclical/real-estate` | `Domain/Super sector/Cyclical/real-estate` |  |
| `Super sector (v2)/Defensive/consumer-defensive` | `Domain/Super sector/Defensive/consumer-defensive` |  |
| `Super sector (v2)/Defensive/healthcare` | `Domain/Super sector/Defensive/healthcare` |  |
| `Super sector (v2)/Defensive/medical` | `Domain/Super sector/Defensive/medical` |  |
| `Super sector (v2)/Defensive/utilities` | `Domain/Super sector/Defensive/utilities` |  |
| `Super sector (v2)/Sensitive/consumer-services` | `Domain/Super sector/Sensitive/consumer-services` |  |
| `Super sector (v2)/Sensitive/energy` | `Domain/Super sector/Sensitive/energy` |  |
| `Super sector (v2)/Sensitive/industrials` | `Domain/Super sector/Sensitive/industrials` |  |
| `Super sector (v2)/Sensitive/technology` | `Domain/Super sector/Sensitive/technology` |  |
| `support/caution-major` | `Support/support-caution-major` |  |
| `support/caution-minor` | `Support/support-caution-minor` |  |
| `support/error` | `Support/support-error` |  |
| `support/info` | `Support/support-info` |  |
| `support/success` | `Support/support-success` |  |
| `support/undefined` | `Support/support-undefined` |  |
| `support/warning` | `Support/support-warning` |  |
| `tag/blue/primary/background` | `Tag/Blue/Primary/background` |  |
| `tag/blue/primary/background-disabled` | `Tag/Blue/Primary/background-disabled` |  |
| `tag/blue/primary/background-hover` | `Tag/Blue/Primary/background-hover` |  |
| `tag/blue/primary/border` | `Tag/Blue/Primary/border` |  |
| `tag/blue/primary/border-disabled` | `Tag/Blue/Primary/border-disabled` |  |
| `tag/blue/primary/color` | `Tag/Blue/Primary/color` |  |
| `tag/blue/primary/disabled` | `Tag/Blue/Primary/color-disabled` |  |
| `tag/blue/primary/icon` | `Tag/Blue/Primary/color` |  |
| `tag/blue/secondary/background` | `Tag/Blue/Secondary/background` |  |
| `tag/blue/secondary/background-disabled` | `Tag/Blue/Secondary/background-disabled` |  |
| `tag/blue/secondary/background-hover` | `Tag/Blue/Secondary/background-hover` |  |
| `tag/blue/secondary/border` | `Tag/Blue/Secondary/border` |  |
| `tag/blue/secondary/border-disabled` | `Tag/Blue/Secondary/border-disabled` |  |
| `tag/blue/secondary/color` | `Tag/Blue/Secondary/color` |  |
| `tag/blue/secondary/disabled` | `Tag/Blue/Secondary/color-disabled` |  |
| `tag/blue/secondary/icon` | `Tag/Blue/Secondary/color` |  |
| `tag/blue/tertiary/background` | `Tag/Blue/Tertiary/background` |  |
| `tag/blue/tertiary/background-disabled` | `Tag/Blue/Tertiary/background-disabled` |  |
| `tag/blue/tertiary/background-hover` | `Tag/Blue/Tertiary/background-hover` |  |
| `tag/blue/tertiary/border` | `Tag/Blue/Tertiary/border` |  |
| `tag/blue/tertiary/border-disabled` | `Tag/Blue/Tertiary/border-disabled` |  |
| `tag/blue/tertiary/color` | `Tag/Blue/Tertiary/color` |  |
| `tag/blue/tertiary/disabled` | `Tag/Blue/Tertiary/color-disabled` |  |
| `tag/blue/tertiary/icon` | `Tag/Blue/Tertiary/color` |  |
| `tag/gray/primary/background` | `Tag/Light Grey/Primary/background` |  |
| `tag/gray/primary/background-disabled` | `Tag/Light Grey/Primary/background-disabled` |  |
| `tag/gray/primary/background-hover` | `Tag/Light Grey/Primary/background-hover` |  |
| `tag/gray/primary/border` | `Tag/Light Grey/Primary/border` |  |
| `tag/gray/primary/border-disabled` | `Tag/Light Grey/Primary/border-disabled` |  |
| `tag/gray/primary/color` | `Tag/Light Grey/Primary/color` |  |
| `tag/gray/primary/disabled` | `Tag/Light Grey/Primary/color-disabled` |  |
| `tag/gray/primary/icon` | `Tag/Light Grey/Primary/color` |  |
| `tag/gray/secondary/background` | `Tag/Light Grey/Secondary/background` |  |
| `tag/gray/secondary/background-disabled` | `Tag/Light Grey/Secondary/background-disabled` |  |
| `tag/gray/secondary/background-hover` | `Tag/Light Grey/Secondary/background-hover` |  |
| `tag/gray/secondary/border` | `Tag/Light Grey/Secondary/border` |  |
| `tag/gray/secondary/border-disabled` | `Tag/Light Grey/Secondary/border-disabled` |  |
| `tag/gray/secondary/color` | `Tag/Light Grey/Secondary/color` |  |
| `tag/gray/secondary/disabled` | `Tag/Light Grey/Secondary/color-disabled` |  |
| `tag/gray/secondary/icon` | `Tag/Light Grey/Secondary/color` |  |
| `tag/gray/tertiary/background` | `Tag/Light Grey/Tertiary/background` |  |
| `tag/gray/tertiary/background-disabled` | `Tag/Light Grey/Tertiary/background-disabled` |  |
| `tag/gray/tertiary/background-hover` | `Tag/Light Grey/Tertiary/background-hover` |  |
| `tag/gray/tertiary/border` | `Tag/Light Grey/Tertiary/border` |  |
| `tag/gray/tertiary/border-disabled` | `Tag/Light Grey/Tertiary/border-disabled` |  |
| `tag/gray/tertiary/color` | `Tag/Light Grey/Tertiary/color` |  |
| `tag/gray/tertiary/disabled` | `Tag/Light Grey/Tertiary/color-disabled` |  |
| `tag/gray/tertiary/icon` | `Tag/Light Grey/Tertiary/color` |  |
| `tag/green/primary/background` | `Tag/Green/Primary/background` |  |
| `tag/green/primary/background-disabled` | `Tag/Green/Primary/background-disabled` |  |
| `tag/green/primary/background-hover` | `Tag/Green/Primary/background-hover` |  |
| `tag/green/primary/border` | `Tag/Green/Primary/border` |  |
| `tag/green/primary/border-disabled` | `Tag/Green/Primary/border-disabled` |  |
| `tag/green/primary/color` | `Tag/Green/Primary/color` |  |
| `tag/green/primary/disabled` | `Tag/Green/Primary/color-disabled` |  |
| `tag/green/primary/icon` | `Tag/Green/Primary/color` |  |
| `tag/green/secondary/background` | `Tag/Green/Secondary/background` |  |
| `tag/green/secondary/background-disabled` | `Tag/Green/Secondary/background-disabled` |  |
| `tag/green/secondary/background-hover` | `Tag/Green/Secondary/background-hover` |  |
| `tag/green/secondary/border` | `Tag/Green/Secondary/border` |  |
| `tag/green/secondary/border-disabled` | `Tag/Green/Secondary/border-disabled` |  |
| `tag/green/secondary/color` | `Tag/Green/Secondary/color` |  |
| `tag/green/secondary/disabled` | `Tag/Green/Secondary/color-disabled` |  |
| `tag/green/secondary/icon` | `Tag/Green/Secondary/color` |  |
| `tag/green/tertiary/background` | `Tag/Green/Tertiary/background` |  |
| `tag/green/tertiary/background-disabled` | `Tag/Green/Tertiary/background-disabled` |  |
| `tag/green/tertiary/background-hover` | `Tag/Green/Tertiary/background-hover` |  |
| `tag/green/tertiary/border` | `Tag/Green/Tertiary/border` |  |
| `tag/green/tertiary/border-disabled` | `Tag/Green/Tertiary/border-disabled` |  |
| `tag/green/tertiary/color` | `Tag/Green/Tertiary/color` |  |
| `tag/green/tertiary/disabled` | `Tag/Green/Tertiary/color-disabled` |  |
| `tag/green/tertiary/icon` | `Tag/Green/Tertiary/color` |  |
| `tag/indigo/primary/background` | `Tag/Indigo/Primary/background` |  |
| `tag/indigo/primary/background-disabled` | `Tag/Indigo/Primary/background-disabled` |  |
| `tag/indigo/primary/background-hover` | `Tag/Indigo/Primary/background-hover` |  |
| `tag/indigo/primary/border` | `Tag/Indigo/Primary/border` |  |
| `tag/indigo/primary/border-disabled` | `Tag/Indigo/Primary/border-disabled` |  |
| `tag/indigo/primary/color` | `Tag/Indigo/Primary/color` |  |
| `tag/indigo/primary/disabled` | `Tag/Indigo/Primary/color-disabled` |  |
| `tag/indigo/primary/icon` | `Tag/Indigo/Primary/color` |  |
| `tag/indigo/secondary/background` | `Tag/Indigo/Secondary/background` |  |
| `tag/indigo/secondary/background-disabled` | `Tag/Indigo/Secondary/background-disabled` |  |
| `tag/indigo/secondary/background-hover` | `Tag/Indigo/Secondary/background-hover` |  |
| `tag/indigo/secondary/border` | `Tag/Indigo/Secondary/border` |  |
| `tag/indigo/secondary/border-disabled` | `Tag/Indigo/Secondary/border-disabled` |  |
| `tag/indigo/secondary/color` | `Tag/Indigo/Secondary/color` |  |
| `tag/indigo/secondary/disabled` | `Tag/Indigo/Secondary/color-disabled` |  |
| `tag/indigo/secondary/icon` | `Tag/Indigo/Secondary/color` |  |
| `tag/indigo/tertiary/background` | `Tag/Indigo/Tertiary/background` |  |
| `tag/indigo/tertiary/background-disabled` | `Tag/Indigo/Tertiary/background-disabled` |  |
| `tag/indigo/tertiary/background-hover` | `Tag/Indigo/Tertiary/background-hover` |  |
| `tag/indigo/tertiary/border` | `Tag/Indigo/Tertiary/border` |  |
| `tag/indigo/tertiary/border-disabled` | `Tag/Indigo/Tertiary/border-disabled` |  |
| `tag/indigo/tertiary/color` | `Tag/Indigo/Tertiary/color` |  |
| `tag/indigo/tertiary/disabled` | `Tag/Indigo/Tertiary/color-disabled` |  |
| `tag/indigo/tertiary/icon` | `Tag/Indigo/Tertiary/color` |  |
| `tag/navy/primary/background` | `Tag/Navy/Primary/background` |  |
| `tag/navy/primary/background-disabled` | `Tag/Navy/Primary/background-disabled` |  |
| `tag/navy/primary/background-hover` | `Tag/Navy/Primary/background-hover` |  |
| `tag/navy/primary/border` | `Tag/Navy/Primary/border` |  |
| `tag/navy/primary/border-disabled` | `Tag/Navy/Primary/border-disabled` |  |
| `tag/navy/primary/color` | `Tag/Navy/Primary/color` |  |
| `tag/navy/primary/disabled` | `Tag/Navy/Primary/color-disabled` |  |
| `tag/navy/primary/icon` | `Tag/Navy/Primary/color` |  |
| `tag/navy/secondary/background` | `Tag/Navy/Secondary/background` |  |
| `tag/navy/secondary/background-disabled` | `Tag/Navy/Secondary/background-disabled` |  |
| `tag/navy/secondary/background-hover` | `Tag/Navy/Secondary/background-hover` |  |
| `tag/navy/secondary/border` | `Tag/Navy/Secondary/border` |  |
| `tag/navy/secondary/border-disabled` | `Tag/Navy/Secondary/border-disabled` |  |
| `tag/navy/secondary/color` | `Tag/Navy/Secondary/color` |  |
| `tag/navy/secondary/disabled` | `Tag/Navy/Secondary/color-disabled` |  |
| `tag/navy/secondary/icon` | `Tag/Navy/Secondary/color` |  |
| `tag/navy/tertiary/background` | `Tag/Navy/Tertiary/background` |  |
| `tag/navy/tertiary/background-disabled` | `Tag/Navy/Tertiary/background-disabled` |  |
| `tag/navy/tertiary/background-hover` | `Tag/Navy/Tertiary/background-hover` |  |
| `tag/navy/tertiary/border` | `Tag/Navy/Tertiary/border` |  |
| `tag/navy/tertiary/border-disabled` | `Tag/Navy/Tertiary/border-disabled` |  |
| `tag/navy/tertiary/color` | `Tag/Navy/Tertiary/color` |  |
| `tag/navy/tertiary/disabled` | `Tag/Navy/Tertiary/color-disabled` |  |
| `tag/navy/tertiary/icon` | `Tag/Navy/Tertiary/color` |  |
| `tag/orange/primary/background` | `Tag/Orange/Primary/background` |  |
| `tag/orange/primary/background-disabled` | `Tag/Orange/Primary/background-disabled` |  |
| `tag/orange/primary/background-hover` | `Tag/Orange/Primary/background-hover` |  |
| `tag/orange/primary/border` | `Tag/Orange/Primary/border` |  |
| `tag/orange/primary/border-disabled` | `Tag/Orange/Primary/border-disabled` |  |
| `tag/orange/primary/color` | `Tag/Orange/Primary/color` |  |
| `tag/orange/primary/disabled` | `Tag/Orange/Primary/color-disabled` |  |
| `tag/orange/primary/icon` | `Tag/Orange/Primary/color` |  |
| `tag/orange/secondary/background` | `Tag/Orange/Secondary/background` |  |
| `tag/orange/secondary/background-disabled` | `Tag/Orange/Secondary/background-disabled` |  |
| `tag/orange/secondary/background-hover` | `Tag/Orange/Secondary/background-hover` |  |
| `tag/orange/secondary/border` | `Tag/Orange/Secondary/border` |  |
| `tag/orange/secondary/border-disabled` | `Tag/Orange/Secondary/border-disabled` |  |
| `tag/orange/secondary/color` | `Tag/Orange/Secondary/color` |  |
| `tag/orange/secondary/disabled` | `Tag/Orange/Secondary/color-disabled` |  |
| `tag/orange/secondary/icon` | `Tag/Orange/Secondary/color` |  |
| `tag/orange/tertiary/background` | `Tag/Orange/Tertiary/background` |  |
| `tag/orange/tertiary/background-disabled` | `Tag/Orange/Tertiary/background-disabled` |  |
| `tag/orange/tertiary/background-hover` | `Tag/Orange/Tertiary/background-hover` |  |
| `tag/orange/tertiary/border` | `Tag/Orange/Tertiary/border` |  |
| `tag/orange/tertiary/border-disabled` | `Tag/Orange/Tertiary/border-disabled` |  |
| `tag/orange/tertiary/color` | `Tag/Orange/Tertiary/color` |  |
| `tag/orange/tertiary/disabled` | `Tag/Orange/Tertiary/color-disabled` |  |
| `tag/orange/tertiary/icon` | `Tag/Orange/Tertiary/color` |  |
| `tag/purple/primary/background` | `Tag/Purple/Primary/background` |  |
| `tag/purple/primary/background-disabled` | `Tag/Purple/Primary/background-disabled` |  |
| `tag/purple/primary/background-hover` | `Tag/Purple/Primary/background-hover` |  |
| `tag/purple/primary/border` | `Tag/Purple/Primary/border` |  |
| `tag/purple/primary/border-disabled` | `Tag/Purple/Primary/border-disabled` |  |
| `tag/purple/primary/color` | `Tag/Purple/Primary/color` |  |
| `tag/purple/primary/disabled` | `Tag/Purple/Primary/color-disabled` |  |
| `tag/purple/primary/icon` | `Tag/Purple/Primary/color` |  |
| `tag/purple/secondary/background` | `Tag/Purple/Secondary/background` |  |
| `tag/purple/secondary/background-disabled` | `Tag/Purple/Secondary/background-disabled` |  |
| `tag/purple/secondary/background-hover` | `Tag/Purple/Secondary/background-hover` |  |
| `tag/purple/secondary/border` | `Tag/Purple/Secondary/border` |  |
| `tag/purple/secondary/border-disabled` | `Tag/Purple/Secondary/border-disabled` |  |
| `tag/purple/secondary/color` | `Tag/Purple/Secondary/color` |  |
| `tag/purple/secondary/disabled` | `Tag/Purple/Secondary/color-disabled` |  |
| `tag/purple/secondary/icon` | `Tag/Purple/Secondary/color` |  |
| `tag/purple/tertiary/background` | `Tag/Purple/Tertiary/background` |  |
| `tag/purple/tertiary/background-disabled` | `Tag/Purple/Tertiary/background-disabled` |  |
| `tag/purple/tertiary/background-hover` | `Tag/Purple/Tertiary/background-hover` |  |
| `tag/purple/tertiary/border` | `Tag/Purple/Tertiary/border` |  |
| `tag/purple/tertiary/border-disabled` | `Tag/Purple/Tertiary/border-disabled` |  |
| `tag/purple/tertiary/color` | `Tag/Purple/Tertiary/color` |  |
| `tag/purple/tertiary/disabled` | `Tag/Purple/Tertiary/color-disabled` |  |
| `tag/purple/tertiary/icon` | `Tag/Purple/Tertiary/color` |  |
| `tag/red/primary/background` | `Tag/Red/Primary/background` |  |
| `tag/red/primary/background-disabled` | `Tag/Red/Primary/background-disabled` |  |
| `tag/red/primary/background-hover` | `Tag/Red/Primary/background-hover` |  |
| `tag/red/primary/border` | `Tag/Red/Primary/border` |  |
| `tag/red/primary/border-disabled` | `Tag/Red/Primary/border-disabled` |  |
| `tag/red/primary/color` | `Tag/Red/Primary/color` |  |
| `tag/red/primary/disabled` | `Tag/Red/Primary/color-disabled` |  |
| `tag/red/primary/icon` | `Tag/Red/Primary/color` |  |
| `tag/red/secondary/background` | `Tag/Red/Secondary/background` |  |
| `tag/red/secondary/background-disabled` | `Tag/Red/Secondary/background-disabled` |  |
| `tag/red/secondary/background-hover` | `Tag/Red/Secondary/background-hover` |  |
| `tag/red/secondary/border` | `Tag/Red/Secondary/border` |  |
| `tag/red/secondary/border-disabled` | `Tag/Red/Secondary/border-disabled` |  |
| `tag/red/secondary/color` | `Tag/Red/Secondary/color` |  |
| `tag/red/secondary/disabled` | `Tag/Red/Secondary/color-disabled` |  |
| `tag/red/secondary/icon` | `Tag/Red/Secondary/color` |  |
| `tag/red/tertiary/background` | `Tag/Red/Tertiary/background` |  |
| `tag/red/tertiary/background-disabled` | `Tag/Red/Tertiary/background-disabled` |  |
| `tag/red/tertiary/background-hover` | `Tag/Red/Tertiary/background-hover` |  |
| `tag/red/tertiary/border` | `Tag/Red/Tertiary/border` |  |
| `tag/red/tertiary/border-disabled` | `Tag/Red/Tertiary/border-disabled` |  |
| `tag/red/tertiary/color` | `Tag/Red/Tertiary/color` |  |
| `tag/red/tertiary/disabled` | `Tag/Red/Tertiary/color-disabled` |  |
| `tag/red/tertiary/icon` | `Tag/Red/Tertiary/color` |  |
| `tag/white/primary/background` | `Tag/White/Primary/background` |  |
| `tag/white/primary/background-disabled` | `Tag/White/Primary/background-disabled` |  |
| `tag/white/primary/background-hover` | `Tag/White/Primary/background-hover` |  |
| `tag/white/primary/border` | `Tag/White/Primary/border` |  |
| `tag/white/primary/border-disabled` | `Tag/White/Primary/border-disabled` |  |
| `tag/white/primary/color` | `Tag/White/Primary/color` |  |
| `tag/white/primary/disabled` | `Tag/White/Primary/color-disabled` |  |
| `tag/white/primary/icon` | `Tag/White/Primary/color` |  |
| `tag/white/secondary/background` | `Tag/White/Secondary/background` |  |
| `tag/white/secondary/background-disabled` | `Tag/White/Secondary/background-disabled` |  |
| `tag/white/secondary/background-hover` | `Tag/White/Secondary/background-hover` |  |
| `tag/white/secondary/border` | `Tag/White/Secondary/border` |  |
| `tag/white/secondary/border-disabled` | `Tag/White/Secondary/border-disabled` |  |
| `tag/white/secondary/color` | `Tag/White/Secondary/color` |  |
| `tag/white/secondary/disabled` | `Tag/White/Secondary/color-disabled` |  |
| `tag/white/secondary/icon` | `Tag/White/Secondary/color` |  |
| `tag/white/tertiary/background` | `Tag/White/Tertiary/background` |  |
| `tag/white/tertiary/background-disabled` | `Tag/White/Tertiary/background-disabled` |  |
| `tag/white/tertiary/background-hover` | `Tag/White/Tertiary/background-hover` |  |
| `tag/white/tertiary/border` | `Tag/White/Tertiary/border` |  |
| `tag/white/tertiary/border-disabled` | `Tag/White/Tertiary/border-disabled` |  |
| `tag/white/tertiary/color` | `Tag/White/Tertiary/color` |  |
| `tag/white/tertiary/disabled` | `Tag/White/Tertiary/color-disabled` |  |
| `tag/white/tertiary/icon` | `Tag/White/Tertiary/color` |  |
| `tag/yellow/primary/background` | `Tag/Yellow/Primary/background` |  |
| `tag/yellow/primary/background-disabled` | `Tag/Yellow/Primary/background-disabled` |  |
| `tag/yellow/primary/background-hover` | `Tag/Yellow/Primary/background-hover` |  |
| `tag/yellow/primary/border` | `Tag/Yellow/Primary/border` |  |
| `tag/yellow/primary/border-disabled` | `Tag/Yellow/Primary/border-disabled` |  |
| `tag/yellow/primary/color` | `Tag/Yellow/Primary/color` |  |
| `tag/yellow/primary/disabled` | `Tag/Yellow/Primary/color-disabled` |  |
| `tag/yellow/primary/icon` | `Tag/Yellow/Primary/color` |  |
| `tag/yellow/secondary/background` | `Tag/Yellow/Secondary/background` |  |
| `tag/yellow/secondary/background-disabled` | `Tag/Yellow/Secondary/background-disabled` |  |
| `tag/yellow/secondary/background-hover` | `Tag/Yellow/Secondary/background-hover` |  |
| `tag/yellow/secondary/border` | `Tag/Yellow/Secondary/border` |  |
| `tag/yellow/secondary/border-disabled` | `Tag/Yellow/Secondary/border-disabled` |  |
| `tag/yellow/secondary/color` | `Tag/Yellow/Secondary/color` |  |
| `tag/yellow/secondary/disabled` | `Tag/Yellow/Secondary/color-disabled` |  |
| `tag/yellow/secondary/icon` | `Tag/Yellow/Secondary/color` |  |
| `tag/yellow/tertiary/background` | `Tag/Yellow/Tertiary/background` |  |
| `tag/yellow/tertiary/background-disabled` | `Tag/Yellow/Tertiary/background-disabled` |  |
| `tag/yellow/tertiary/background-hover` | `Tag/Yellow/Tertiary/background-hover` |  |
| `tag/yellow/tertiary/border` | `Tag/Yellow/Tertiary/border` |  |
| `tag/yellow/tertiary/border-disabled` | `Tag/Yellow/Tertiary/border-disabled` |  |
| `tag/yellow/tertiary/color` | `Tag/Yellow/Tertiary/color` |  |
| `tag/yellow/tertiary/disabled` | `Tag/Yellow/Tertiary/color-disabled` |  |
| `tag/yellow/tertiary/icon` | `Tag/Yellow/Tertiary/color` |  |
| `tax-saving/ltf` | `Domain/Tax saving/ltf` |  |
| `tax-saving/rmf` | `Domain/Tax saving/rmf` |  |
| `tax-saving/ssf` | `Domain/Tax saving/ssf` |  |
| `tax-saving/thaiesg` | `Domain/Tax saving/thaiesg` |  |
| `tax-saving/thaiesgx` | `Domain/Tax saving/thaiesgx` |  |
| `teal-opaque/15` | `Teal/15` |  |
| `teal-opaque/75` | `Teal/75` |  |
| `teal-opaque/100` | `Teal/100` |  |
| `teal-opaque/105` | `Teal/105` |  |
| `teal-opaque/155` | `Teal/155` |  |
| `teal-opaque/185` | `Teal/185` |  |
| `teal/100` | `Teal/100` |  |
| `text/buy` | `Text/text-positive` |  |
| `text/disabled` | `Text/text-disabled` |  |
| `text/error` | `Text/text-negative` |  |
| `text/helper` | `Text/text-helper` |  |
| `text/highlight` | `Miscellaneous/interactive`, `Link/link-primary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text/inverse` | `Text/text-inverse` |  |
| `text/negative` | `Text/text-negative` |  |
| `text/on-color` | `Text/text-on-color` |  |
| `text/on-color-disabled` | `Text/text-on-color-disabled` |  |
| `text/placeholder` | `Text/text-placeholder` |  |
| `text/positive` | `Text/text-positive` |  |
| `text/primary` | `Text/text-primary` |  |
| `text/secondary` | `Text/text-secondary` |  |
| `text/sell` | `Text/text-negative` |  |
| `text/switch` | `Miscellaneous/interactive`, `Link/link-primary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `title-01` | `Title 1` |  |
| `title-02` | `Title 2` |  |
| `title-03` | `Title 3` |  |
| `violet-opaque/5` | `Violet/5` |  |
| `violet-opaque/35` | `Violet/35` |  |
| `violet-opaque/50` | `Violet/50` |  |
| `violet-opaque/55` | `Violet/55` |  |
| `violet-opaque/65` | `Violet/65` |  |
| `violet-opaque/75` | `Violet/75` |  |
| `violet-opaque/100` | `Violet/100` |  |
| `violet-opaque/105` | `Violet/105` |  |
| `violet-opaque/135` | `Violet/135` |  |
| `violet-opaque/155` | `Violet/155` |  |
| `violet-opaque/175` | `Violet/175` |  |
| `violet/100` | `Violet/100` |  |
| `white/0` | `White/0` |  |
| `white/3` | `White/3A` |  |
| `white/5` | `White/5A` |  |
| `white/8` | `White/8A` |  |
| `white/10` | `White/10A` |  |
| `white/12` | `White/12A` |  |
| `white/15` | `White/15A` |  |
| `white/25` | `White/25A` |  |
| `white/45` | `White/45A` |  |
| `white/65` | `White/65A` |  |
| `white/100` | `White/100` |  |
| `yellow-opaque/5` | `Yellow/5` |  |
| `yellow-opaque/10` | `Yellow/10` |  |
| `yellow-opaque/15` | `Yellow/15` |  |
| `yellow-opaque/25` | `Yellow/25` |  |
| `yellow-opaque/50` | `Yellow/50` |  |
| `yellow-opaque/75` | `Yellow/75` |  |
| `yellow-opaque/85` | `Yellow/85` |  |
| `yellow-opaque/100` | `Yellow/100` |  |
| `yellow-opaque/115` | `Yellow/115` |  |
| `yellow-opaque/125` | `Yellow/125` |  |
| `yellow-opaque/135` | `Yellow/135` |  |
| `yellow-opaque/145` | `Yellow/145` |  |
| `yellow-opaque/150` | `Yellow/150` |  |
| `yellow-opaque/155` | `Yellow/155` |  |
| `yellow-opaque/165` | `Yellow/165` |  |
| `yellow-opaque/175` | `Yellow/175` |  |
| `yellow-opaque/185` | `Yellow/185` |  |
| `yellow/25` | `Yellow/25A` |  |
| `yellow/100` | `Yellow/100` |  |

## Removed v2 tokens

v2 tokens no v3 token takes, and what to use instead.

| v2 token | Use instead |
|---|---|
| `text/on-color-secondary` | `text-on-color` (one strength on colour in v3) |
| `text/on-color-placeholder` | `text-on-color` |
| `text/on-color-positive` | `text-on-color` |
| `text/on-color-negative` | `text-on-color` |
| `text/information` | `text-helper`, or `text-disabled` for a disabled look |
| `text/on-color-information` | `text-on-color-disabled` |
| `icon/on-color-secondary` | `icon-on-color` |
| `icon/on-color-placeholder` | `icon-on-color` |
| `icon/on-color-positive` | `icon-on-color` |
| `icon/on-color-negative` | `icon-on-color` |
| `icon/information` | `icon-secondary` |
| `icon/on-color-information` | `icon-on-color-disabled` |
| `*/accent/blue` (2 tokens) | Text or an icon: `Tag/Blue/Tertiary/color` (`--tag-blue-tertiary-color`, `#006d97 / #0dbdff`). A fill takes `Accent/Blue/*`, a category colour takes its `Domain/*` token |
| `*/accent/*-on-color` (16 tokens) | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `*/accent/purple` (2 tokens) | Text or an icon: `Tag/Purple/Tertiary/color` (`--tag-purple-tertiary-color`, `#8a34a0 / #cc90db`). A fill takes `Accent/Purple/*`, a category colour takes its `Domain/*` token |
| `*/accent/green` (2 tokens) | By meaning, a gain or a success: `text-positive` for text, `icon-positive` for an icon. Only for its hue: `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`). A fill takes `Accent/Green/*`, a category colour takes its `Domain/*` token |
| `*/accent/dark-green` (2 tokens) | By meaning, a gain or a success: `text-positive` for text, `icon-positive` for an icon. Only for its hue: `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`). A fill takes `Accent/Green/*`, a category colour takes its `Domain/*` token |
| `*/accent/orange` (2 tokens) | A warning icon: `icon-warning`. Text, or an icon only for its hue: `Tag/Orange/Tertiary/color` (`--tag-orange-tertiary-color`, `#ae450a / #f58b4f`). A fill takes `Accent/Orange/*`, a category colour takes its `Domain/*` token |
| `*/accent/red` (2 tokens) | By meaning, a loss or an error: `text-negative` for text, `icon-negative` for an icon. Only for its hue: `Tag/Red/Tertiary/color` (`--tag-red-tertiary-color`, `#ba0707 / #f97070`). A fill takes `Accent/Red/*`, a category colour takes its `Domain/*` token |
| `*/accent/indigo` (2 tokens) | By role: `link-primary` for a link, `Miscellaneous/interactive` for an interactive icon or mark. Only for its hue: `Tag/Indigo/Tertiary/color` (`--tag-indigo-tertiary-color`, `#3b3aeb / #9797f4`) |
| `*/accent/gray` (2 tokens) | `text-secondary` for text, `icon-secondary` for an icon. Only for its hue: `Tag/Light Grey/Tertiary/color` (`--tag-light-grey-tertiary-color`, `#436476 / #bccfd9`). A fill takes `Accent/Light Grey/*`, a category colour takes its `Domain/*` token |
| `link/primary` | `text-primary`, underlined (v3's `link-primary` is v2's indigo `link/highlight`) |
| `link/primary/hover` | none: v3 has no navy link hover. v2's navy link is `text-primary` underlined in v3; v3's `link-primary-hover` is the indigo link's hover, a different colour |
| `link/primary/active` | none: v3 has no navy link hover. v2's navy link is `text-primary` underlined in v3; v3's `link-primary-hover` is the indigo link's hover, a different colour |
| `link/highlight/active` | `link-primary-hover` |
| `button/on-color-tertiary` | `button-tertiary`, which has no fill either |
| `button/separator` | none: v3 has no button separator. A line elsewhere is `border-subtle` |
| `support/on-color-*` (4 tokens) | the `support-*` token of the same status |
| `border/error` | `support-error` |
| `notification/default-background` | `layer-01` |
| `notification/*-on-color-background` (10 tokens) | `notification-*-background` of the same status: v3 has no solid status fill |
| `notification/brand-background` | none: v3 has no brand notification. Pick the status the message has |
| `notification/primary-background` | none: v3 has no primary notification. Pick the status the message has |
| `notification/notification-border` | the `support-*-border` token of the status |
| `miscellaneous/toggle-disabled` | the Toggle component |
| `miscellaneous/separator` | `border-subtle` |
| `miscellaneous/separator-opaque` | `border-subtle` |
| `miscellaneous/separator-on-color` | `border-on-color` |
| `miscellaneous/separator-on-color-opaque` | `border-on-color` |
| `background/hover` | `layer-hover-01` |
| `background/active` | `layer-active-01` |
| `background/selected` | `layer-selected-01` |
| `background/selected-hover` | `layer-selected-hover-01` |
| `background/inverse-hover` | `background-inverse` |
| `background/disabled` | `field-disabled`, or no fill |
| `background/navy/10` | `layer-03` |
| `background/navy/5` | `layer-02` |
| `background/navy/3` | `background-secondary` |
| `background/indigo/*` (4 tokens) | `Miscellaneous/interactive` or `Link/link-primary` by role; no indigo accent in v3 |
| `Size/1px` | `stroke-default` (1 px) for that role; as spacing, no 1 px step in v3: `spacing-00` (0 px) or `spacing-01` (2 px), or keep 1 px as a plain value |
| `Size/6px` | no 6 px step in v3: `spacing-02` (4 px) or `spacing-03` (8 px), or keep 6 px as a plain value |
| `Size/28px` | `control-xsmall` (28 px) for that role; as spacing, no 28 px step in v3: `spacing-06` (24 px) or `spacing-07` (32 px), or keep 28 px as a plain value |
| `Size/36px` | `control-small` (36 px) for that role; as spacing, no 36 px step in v3: `spacing-07` (32 px) or `spacing-08` (40 px), or keep 36 px as a plain value |
| `Size/56px` | `control-large` (56 px) for that role; as spacing, no 56 px step in v3: `spacing-09` (48 px) or `spacing-10` (64 px), or keep 56 px as a plain value |
| `Size/72px` | no 72 px step in v3: `spacing-10` (64 px) or `spacing-11` (80 px), or keep 72 px as a plain value |
| `Size/88px` | no 88 px step in v3: `spacing-11` (80 px) or `spacing-12` (96 px), or keep 88 px as a plain value |
| `Size/104px` | no 104 px step in v3: `spacing-12` (96 px) or `spacing-13` (160 px), or keep 104 px as a plain value |
| `Size/112px` | no 112 px step in v3: `spacing-12` (96 px) or `spacing-13` (160 px), or keep 112 px as a plain value |
| `Size/120px` | no 120 px step in v3: `spacing-12` (96 px) or `spacing-13` (160 px), or keep 120 px as a plain value |
| `Size/128px` | no 128 px step in v3: `spacing-12` (96 px) or `spacing-13` (160 px), or keep 128 px as a plain value |
| `Size/240px` | no 240 px step in v3: `spacing-13` (160 px), or keep 240 px as a plain value |
| `Size/256px` | no 256 px step in v3: `spacing-13` (160 px), or keep 256 px as a plain value |
| `Size/288px` | no 288 px step in v3: `spacing-13` (160 px), or keep 288 px as a plain value |
| `Spacing/layout/horizontal/between-button-group` | `spacing-05` (16 px) |
| `Spacing/layout/horizontal/between-cards` | `spacing-04` (12 px) |
| `Spacing/layout/horizontal/between-chips` | `spacing-03` (8 px) |
| `Spacing/layout/horizontal/screen-mobile` | `spacing-06` (24 px) |
| `Spacing/layout/horizontal/component-default` | `spacing-05` (16 px) |
| `Spacing/layout/vertical/between-text` | `spacing-03` (8 px) |
| `Spacing/layout/vertical/between-button-group` | `spacing-03` (8 px) |
| `Spacing/layout/vertical/image-bottom` | `spacing-03` (8 px) |
| `Spacing/layout/vertical/display-text-bottom` | `spacing-05` (16 px) |
| `Spacing/layout/vertical/text-to-component` | `spacing-06` (24 px) |
| `Spacing/layout/vertical/content-to-button` | `spacing-06` (24 px) |
| `Spacing/layout/vertical/between-sections` | `spacing-07` (32 px) |
| `Spacing/layout/vertical/between-options` | `spacing-00` (0 px) |
| `Spacing/layout/vertical/component-default` | `spacing-05` (16 px) |
| `Breakpoints/aside Left` | none: a layout with a sidebar is a `Layout` mode |
| `Breakpoints/modal min-width` | `Breakpoint/Modal/<size>/Width`: one width, not a minimum and a maximum |
| `Breakpoints/modal text margin right` | none: text fills the modal |
| `Breakpoints/class` | none: the width itself decides |
| `Breakpoints/show on *` (4 tokens) | none: hide or show it in a media query |
| `Breakpoints/hide on *` (5 tokens) | none: hide or show it in a media query |
| `Breakpoints/Wide grid/*with button` (2 tokens) | `Layout/End margins` |
| `Breakpoints/Wide grid/*spacer*` (3 tokens) | none: 0 at every width in v2 |
| `Breakpoints/Wide grid/* column *width` (7 tokens) | none: span that many of `Layout/Columns` |
| `Modal/*/min-width` (5 tokens) | `Breakpoint/Modal/<size>/Width`: one width, not a minimum and a maximum |
| `Modal/*/max-width` (5 tokens) | `Breakpoint/Modal/<size>/Width`: one width, not a minimum and a maximum |
| `Modal/*/text-margin-right` (5 tokens) | none: text fills the modal |
| `Modal/*/class` (5 tokens) | none: the width itself decides |
| `black/*` (12 tokens) | `Black/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `blue/*` (12 tokens) | `Blue/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `blue-opaque/*` (9 tokens) | `Blue/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `gray/*` (11 tokens) | `Light Grey/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `gray-opaque/*` (19 tokens) | `Light Grey/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `green/*` (11 tokens) | `Green/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `green-opaque/*` (9 tokens) | `Green/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `indigo/*` (11 tokens) | `Indigo/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `indigo-opaque/*` (11 tokens) | `Indigo/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `magenta/*` (13 tokens) | `Magenta/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `magenta-opaque/*` (22 tokens) | `Magenta/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `navy/*` (8 tokens) | `Navy/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `navy-opaque/*` (13 tokens) | `Navy/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `orange/*` (11 tokens) | `Orange/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `orange-opaque/*` (11 tokens) | `Orange/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `purple/*` (11 tokens) | `Purple/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `purple-opaque/*` (14 tokens) | `Purple/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `red/*` (11 tokens) | `Red/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `red-opaque/*` (10 tokens) | `Red/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `teal/*` (13 tokens) | `Teal/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `teal-opaque/*` (20 tokens) | `Teal/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `violet/*` (13 tokens) | `Violet/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `violet-opaque/*` (15 tokens) | `Violet/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `white/*` (6 tokens) | `White/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `yellow/*` (12 tokens) | `Yellow/<step>A`, the same step with an `A`. No Theme or chart token uses it: take a Theme token first |
| `yellow-opaque/*` (9 tokens) | `Yellow/<step>`, the same step. No Theme or chart token uses it: take a Theme token first |
| `Alert/*-hover` (4 tokens) | none: a mark keeps its colour on hover |
| `Alert/info` | none: v3's chart `Alert` has no info colour. `support-info` outside a chart |
| `Compare - Holdings/*` (5 tokens) | `Monochromatic/*`, one hue from light to dark |
| `Priority/*` (5 tokens) | `Monochromatic/*`, one hue from light to dark |
| `Priority/none` | `chart-other` |
| `Performance/Positive/*` (8 tokens) | `chart-positive` for a line or a mark, `chart-positive-area` for the wash under it |
| `Performance/Negative/*` (8 tokens) | `chart-negative` for a line or a mark, `chart-negative-area` for the wash under it |
| `Performance/Neutral/*` (8 tokens) | `chart-neutral` |
| `Element/Text/title` | `text-primary` |
| `Element/Text/subtitle` | `text-secondary` |
| `Element/Text/axis-title` | `text-secondary` |
| `Element/Text/*-axis-label` (2 tokens) | `text-secondary` |
| `Element/Text/postive` | `text-positive` |
| `Element/Text/*-on-color` (3 tokens) | `text-on-color` |
| `Element/Text/negative` | `text-negative` |
| `Element/Text/neutral` | `text-secondary` |
| `Element/Text/miscellaneous` | `text-secondary` |
| `Element/Text/not-classified` | `text-primary` |
| `Element/tax-saving/ssf` | The Display tag component for a fund type's name, or `Tag/Blue/Tertiary/color` (`--tag-blue-tertiary-color`, `#006d97 / #0dbdff`) for text alone. A mark takes `Domain/Tax saving/ssf` |
| `Element/tax-saving/*-on-color` (5 tokens) | `text-on-color` |
| `Element/tax-saving/rmf` | The Display tag component for a fund type's name, or `Tag/Purple/Tertiary/color` (`--tag-purple-tertiary-color`, `#8a34a0 / #cc90db`) for text alone. A mark takes `Domain/Tax saving/rmf` |
| `Element/tax-saving/tesg` | The Display tag component for a fund type's name, or `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`) for text alone. A mark takes `Domain/Tax saving/thaiesg` |
| `Element/tax-saving/thaiesgx` | The Display tag component for a fund type's name, or `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`) for text alone. A mark takes `Domain/Tax saving/thaiesgx` |
| `Element/tax-saving/ltf` | The Display tag component for a fund type's name, or `Tag/Light Grey/Tertiary/color` (`--tag-light-grey-tertiary-color`, `#436476 / #bccfd9`) for text alone. A mark takes `Domain/Tax saving/ltf` |
| `Element/Background/background` | `layer-01`, or `background-primary` straight on the page |
| `Element/Background/*/primary` (8 tokens) | `Accent/<Hue>/100` of the same hue (gray is Light Grey) |
| `Element/Background/*/secondary` (8 tokens) | `Accent/<Hue>/75` of the same hue (gray is Light Grey) |
| `Element/Background/*/tertiary` (8 tokens) | `Accent/<Hue>/50` of the same hue (gray is Light Grey) |
| `Element/Background/*/quaternary` (8 tokens) | `Accent/<Hue>/25` of the same hue (gray is Light Grey) |
| `Element/Background/indigo/*` (4 tokens) | `Miscellaneous/interactive` or `Link/link-primary` by role; no indigo accent in v3 |
| `5 Colors*` (20 tokens) | `Monochromatic/*`, one hue from light to dark |
| `Categorical/15` | `chart-other`: fold the smallest series into Other |

## Not in these tables

These v3 collections have no rows:

| v3 collection | Why |
|---|---|
| Components (Core and Charts) | A component's own sizes and paddings. They come with the component's spec |
| Theme: `Figma`, `Mode`, `Transparent` | Helpers for drawing in Figma |
| Safe area, Presentation, Platform, iOS UI Kit | Modes a Figma frame is set to. In code the device or the system gives the value |
| Type Primitives, Type Scale, Type Dynamic, Type Emphasis, Leading, Letter Spacing, Font Family, Font Weight, Language | What a text style is made of. Use the text style; the values are on [Typography tokens](../../foundations/tokens/typography.md) |
| Primitives no Theme or chart token uses | Nothing to migrate to. All of them are on [Color tokens](../../foundations/tokens/color.md) |

And these v2 ones:

| v2 collection | Why |
|---|---|
| Button | The Button component's sizes. They come with the v3 component |
| Color Palette, Color Palette 1 to 3 | They picked a Tag's colour; the `tag/*` tokens behind them are in the tables |
| Grid Mode, Aside | They passed on `Breakpoints/Wide grid/*` values, which are in the tables, or showed and hid a Figma layer |
| Layer | It switched `layer`, `field` and `border` tokens by depth. Use the numbered v3 token for the depth |
| Column Span | Empty |
| `global`, in the (v2) Foundations / Colors file | An early set of radius, opacity, border and spacing values. Core's own Radius, Spacing and Size are in the tables |
| Type Primitives, Type Scale, Type Style, Type Emphasis, Type Dynamic, Typography, Language | What a v2 text style was made of. The text styles are in the tables |

<!-- /generated -->

## FAQ

### Why move to v3?

v3 follows Carbon's token structure and Apple's sizes, gives every Theme colour a value for each of [four themes](#the-four-themes), covers the product's data colours (Domain, Risk, Chart). v2 gets no new tokens or components.

### Can v2 and v3 run side by side?

Yes, screen by screen. Don't mix them inside one component: a v2 component on a v3 theme gets v3 values under v2 names only where the row is NO CHANGE or VALUE CHANGED.

### Is there an end-of-support date for v2?

No date has been announced. v2 keeps working, but nothing new is added to it.

### In what order should we migrate?

1. Primitives, so the Theme has something to alias.
2. Theme colour tokens (this page's Color table), each set to its alias, in each theme you ship.
3. Text styles.
4. Spacing, Sizing and Radius.
5. Breakpoints and layout.
6. Each component, with its Button, Tag, Banner or Notification tokens; then charts.
7. Remove the v2 tokens and the deprecated components nothing uses any more.

### What does NEW mean for our code?

The token has no v2 counterpart, so your product's theme doesn't have it yet. Add it to your theme under the name in its **CSS variable** column, set to the **Aliases** in its row: `--text-primary: var(--black-85a)`. A row with no Aliases column holds the value itself.

### A v2 token I use is in Removed. What now?

Use the replacement its row names. When none fits your case, ask (below) before inventing a colour: a missing role is a gap the design system should fill.

### Do we need dark mode?

No. A product that ships Light only can still adopt v3. Every Theme and Chart token also has a value for three dark themes, Ash, Onyx and Dark, so what is drawn with tokens follows the theme you turn on. Hard-coded colours, images, and colours sent by an API do not: check those screen by screen. Which theme to pick, and other dark theme questions, are in Theme colour concept.

### Where are the values?

In each row of the tables above. Every token of a kind is on its own page: [Color](../../foundations/tokens/color.md) (the Primitives palette), [Theme](../../foundations/tokens/theme.md), [Typography](../../foundations/tokens/typography.md), [Scale & Layout](../../foundations/tokens/scale.md) and [Chart](../../foundations/tokens/chart.md).

### Who do I ask?

[An issue on `finnonemo/rhea`](https://github.com/finnonemo/rhea/issues). It is public: leave out product plans, customer data and screenshots of unreleased work.
