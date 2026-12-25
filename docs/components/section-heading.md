# Section heading

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Section heading starts a group of related content, such as list rows, cards or tiles, and names it, so people see how the screen is built and find what they need (Base). It sits on top of its group like one more row. It isn't interactive; its trailing part can be (Base, Behavior). The title names the group; an optional description and one trailing part, a Link, Column labels, a Disclosure, an Image or an Icon button, sit beside or under it.

## When to use

- A screen with more than one group of rows, cards or tiles, where people need to tell the groups apart: a heading over each one (Base, When to use; HIG: the grouped style separates groups with headers). A settings screen: `บัญชี` and `การแจ้งเตือน`, Tertiary, `Trailing=None`, at the list's width.
- A group with a way to see all of it: `กองทุนแนะนำ`, Primary, `Trailing=Link` `ดูทั้งหมด` (Trailing).

- **Do**: A heading over each group: the user sees what each group holds and finds a setting fast.
- **Don't**: A line alone between the groups: it shows where a group ends, but not what it holds.

## When not to use

- **A page title**: the title belongs in the navigation bar (Toolbars). Never put a Section heading above the navigation bar or in its place (Base, Don't).

- **Do**: The page title in the navigation bar, and headings under it for the groups.
- **Don't**: A heading above the navigation bar: the page title belongs in the bar.

- **One list that the bar's title already names**: nothing. The bar's title is the label that gives the list its context (HIG: a single list with no heading takes a label or a header for context), so a heading that repeats it adds nothing (*Recommendation*).

- **Do**: One list on the page: the bar's title already says what it is, so it needs no heading.
- **Don't**: A heading that repeats the bar's title tells the user nothing new.

- **Only a line between groups**: a [Divider](divider.md) (`Inset=None`), where two groups of different content need no name (Base, Divider). Where the groups do need a name, a heading, not a line (When to use). A heading may sit right under such a Divider; never put one between a heading and its own rows. The rows' own lines are each [List item](list-item.md)'s `Bottom border`, off on the last row of a group.
- **A Tile's title**: Tile's own content Item.
- **Data compared across several columns with sorting or more than one header row**: a [Table](table.md) (Carbon, Contained list: several column headers are a structured list or a data table). Column labels are for a single header row over a list.

## Anatomy

A Section heading is a Container with the title, an optional description under it and one optional trailing part (Base, Anatomy: a heading, a sub-heading and trailing content; Carbon, Contained list: the list header area and its title).

1. **Title**: names the group (Content). Its text style is the `Hierarchy`'s (Hierarchy).
2. **Description**: optional, under the title (`Description`).
3. **Trailing part**: optional, one of `Trailing`'s values: a Link, Column labels, a Disclosure, an Image or an Icon button (Trailing).

## Placement

- **On top of its group, like one more row**: in the page's scrolling content, at the width of the group it names, full width on a phone, with the title starting where the rows' text starts, 16 in (Base, Best practice and Breakpoints: edge to edge when narrow, the width of the set it represents when wide).
- **Closer to its own group than to the one above**: the set pads 24 above the title and 8 below, so the heading reads with the rows under it (Base, Specs: 24 · 16 · 8 · 16). Don't add space under a heading.

- **Do**: More space above the heading than below it: it reads with the rows under it.
- **Don't**: Less space above the heading than below it: it reads as the end of the group above.

## Hierarchy

What each `Hierarchy` value is for.

A heading's `Hierarchy` is how prominent the heading is, not how important an action is. Uber's Section heading has no Hierarchy axis. It draws one heading, and for a long list of similar items it says to make the headings less prominent by overriding their text style and colour (Customizations › Text styles). The iOS kit's `Header` draws three tiers. Our three values map onto both:

| `Hierarchy` | Use for | Don't | Title style | Uber Base | iOS kit `Header` |
| --- | --- | --- | --- | --- | --- |
| **Primary** (default) | The heading of a main section of a scrolling screen, above a list, cards or tiles, often with a "see all" Link (Usage: `กองทุนแนะนำ`). Uber places section headings on top of related list items, cards and tiles. | Not a page title: never above a navigation header or in its place (Uber Don't). Not a Tile's title. | `Headings/Title 2` 22/32 Strong, `text-primary` | the default heading (`Heading/Small` 24/32) | Extra Prominent (22/28 Bold) |
| **Secondary** | *Recommendation*: a section one step below a Primary on the same screen, or a screen's sections when they aren't its main content (Usage: `การแจ้งเตือน` with its Description). No source says what this middle level is for. The iOS kit's Prominent tier is the only basis. | Not to make one group stand out from sibling groups (see the consistency rule below). | `Headings/Title 3` 20/28 Strong, `text-primary` | a less prominent override (no named style) | Prominent (20/25 Semibold) |
| **Tertiary** | A long run of similar groups, such as the groups on a settings screen, each above its Grouped list (Usage: `บัญชี`). This is Uber's less prominent heading for a long list of similar items. Apple's grouped style also separates groups with headers. Also a heading nested inside a Primary or Secondary section (the kit's Nested). | Don't mix it with Secondary on sibling groups of the same kind. | `Headings/Headline` 17/24 Medium, `text-secondary` | the less prominent override, in text style and colour | Nested (17/22 Semibold, `Labels/Secondary`) |

### Rules

- **Sibling headings take one `Hierarchy`.** Headings over similar content use the same value (Uber Don't: no inconsistent custom text styles across section headings with similar content).

- **Do**: A long list of dates: quiet headings, all in the same style.
- **Don't**: Dates in two styles: the bigger one looks more important, though it isn't.

- **Nest by stepping down one value.** A section inside a Primary section takes Secondary, and one inside that takes Tertiary. A screen needn't use all three. *Recommendation*, from the iOS kit's three tiers. No source states the step.
- **Several Primaries on one screen are fine**, one per main section. [Rule 1](../hierarchy.md) counts actions, not headings: a heading's `Hierarchy` is visual emphasis.
- **The order holds at every text size.** Primary and Secondary are Strong because Apple's bold trait adds a level of hierarchy.
- **Title copy**: descriptive, so people can find what they need (Uber, When to use). *Recommendation*: a noun or short noun phrase that names the group, with no ending punctuation. That is Apple's rule for column headings (Lists and tables), carried over to titles. The `_Column label`s follow Apple's rule directly. Title-style capitals apply to English copy only.

## Trailing

One trailing part at most: `Trailing` is one axis, so a heading never carries two (Base: off, a text button, an icon button or labels).

- **Link**: one short action on the group, most often `ดูทั้งหมด` to open all of it (Carbon, Contained list: a link in the header; the iOS kit's Action). A word or two: the title takes the width it needs first, and a long action pushes it onto more lines (Base, Wrapping: trailing content is as long as the leading content allows).

- **Do**: One short action at the end of the heading, here to see every fund.
- **Don't**: A long action squeezes the title onto two lines. Keep it to a word or two.

- **Disclosure**: the group's current value and a chevron, where the heading opens a page about the group (the iOS kit's Disclosure). The Pattern makes the heading the tap target, at least 48 tall.
- **Icon button**: one action as a glyph, such as adding to the group (Base: an icon button; the iOS kit's Button). It is Secondary (Nested parts).

## Column labels

`Trailing=Column labels` labels the columns of the rows under it, with no title: a heading above it is a second Section heading. A label is a noun or a short noun phrase for what the column holds, with no ending punctuation and no unit the figures already carry: `มูลค่า`, not `มูลค่าปัจจุบัน (บาท)` (HIG: column headings; Carbon, Structured list: one or two words).

- **Do**: Column labels over rows of figures: each label sits over its column.
- **Don't**: Column labels over rows with no columns: they label nothing.

## Wrapping

The title, the description and the column labels wrap onto more lines; none is ever cut. The heading grows taller, and the order of `Hierarchy`s holds at every text size (Hierarchy).

- **Do**: A long title wraps onto a second line, so the whole name shows.
- **Don't**: A title cut to one line: the user loses the end of it.

## Content

What a title, a description and a trailing action say; a column label's rule is in Column labels. Base's page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | A noun or a short noun phrase that names the group, a few words, with no ending punctuation | บัญชี | ตั้งค่าบัญชีของคุณได้ที่นี่ | A title is scanned, and names what is below; the row itself is where the user acts (Carbon: one to three words; HIG; Base: descriptive) |
| Description | One line that says what the group is for, with no ending punctuation | เลือกช่องทางที่ต้องการรับข่าวสาร | ในส่วนนี้คุณสามารถเลือกได้ว่าต้องการรับการแจ้งเตือนผ่านช่องทางใดบ้าง เช่น แอป อีเมล หรือ SMS | The description wraps with no line limit, so a paragraph pushes the group's rows off the screen (Carbon: concise, not paragraphs) |
| Link › Label | A word or two for what it opens | ดูทั้งหมด | คลิกที่นี่เพื่อดูกองทุนทั้งหมด | A long action squeezes the title (Trailing); "คลิกที่นี่" says nothing a link doesn't |

- Carbon's sentence case and HIG's title-style capitals are English only: Thai has no case.
