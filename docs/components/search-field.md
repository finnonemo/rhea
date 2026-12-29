# Search field

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Search field finds content by the words the user types: a fund, a stock, an article (Carbon). It is a field with a magnifier, the query and Clear, and what it searches narrows under it. Base draws search as a prebuilt Text field; Core's set copies Text field's values.

## When to use

- A long or complex list the user would otherwise scroll through: funds, stocks, a statement (Carbon, When to use).
- At the level of what it searches: the whole app, one screen's content, or one component such as a table (Carbon).

- **Do**: a search above a long list: the user finds a fund by name instead of scrolling.
- **Don't**: a search above three items: everything already fits on the screen.

## When not to use

- A short list that fits on the screen, or information found at a glance: show it (Carbon, When not to use).
- A value that is then checked: a [Text field](text-field.md). A pick from a fixed list: a [Select](select.md).
- Narrowing by an attribute, not by words: [Selection Tags](selection-tag.md) on their own (ours).

## Anatomy

A Search field is a Field with a magnifier, the query and Clear (Carbon, Anatomy), with Text field's optional Label and Helper text around it.

1. **Label**: optional, off by default; only in a form (Label).
2. **Field**: the box the user types in.
3. **Magnifier**: marks the field as a search (Carbon); it is the field's label when Label is off.
4. **Value**, or the **Placeholder** while the field is empty.
5. **Clear**, shown with the first character, or the **Loading** spinner in its place.
6. **Helper text**: optional, off by default.

## Placement

- **In the toolbar**: the `Show Search` row of Toolbar - Top, under the title.
- **Inline**: the first part of the page component's content, above the list it filters, full width inside the 16 inset, pinned under the Toolbar when the list scrolls (HIG).
- **In a table**: the [Table](table.md)'s toolbar, at the top left, where Table toolbar pins it `Size=Small` with no Label or Helper text (Base, Data table).
- **The keyboard** opens with the field above it (HIG). No bottom-toolbar search and no Search tab: Core's Bottom Navigation is fixed.
- **Cancel** (iOS) and **Back** (Android) belong to the screen's toolbar or header, beside the field, not in it.

- **Do**: in the toolbar: the search row of Toolbar - Top, under the title.
- **Do**: inline: the first part of the content, above the list it filters, full width inside the 16 inset.
- **Don't**: under the list: the user has to scroll past what they came to search.

## Sizes

Three Sizes, by the Field's min height. Every search in the product takes the same Size where it can (Carbon, Sizing).

| `Size` | Field | Use for |
| --- | --- | --- |
| Medium | 48 | the default: the toolbar's search row and an inline search |
| Large | 56 | a search that is the screen's one task (Carbon's large, at the global level) |
| Small | 36 | a dense screen: a table's toolbar (Base, Data table) or a compact list; the tap target stays 48 (Hit target) |

- **Do**: Medium 48, as in the toolbar's search row: one Size for every search in the product.
- **Caution**: Small 36 only on a dense screen, such as over a table or a compact list; the tap target stays 48.

## Label

No Label: the magnifier and the Placeholder say what the field is for (Carbon, Search pattern: Don't include a label). Turn `Label` on only where the search sits in a form, among fields that each have one. With no Label, code gives the field its accessible name, such as "ค้นหากองทุน หุ้น": the Placeholder is never the name, and nothing the user needs is only there.

- **Do**: no Label: the magnifier and the Placeholder already say what the field is for.
- **Don't**: a Label "ค้นหา" over a search: it repeats the magnifier and pushes the list down.

## Results

- **As the user types**: the list under the field narrows with each character, with no Search button: an active search (Carbon, Search pattern). Clear shows with the first character and empties the field in one tap (Carbon, Interactions).
- **A search that goes to a results page** runs on the keyboard's search key, or Enter (Carbon, Interactions). On the web, Esc empties the field.

- **Do**: the list narrows with each character, under the field. Clear empties the field in one tap.
- **Don't**: a Search button beside the field: the list should already show the matches.

- **On focus, before the user types**: their recent searches as [List items](list-item.md), replaced by matches at the first character (Carbon, Search pattern).

- **Do**: on focus, before the user types: their recent searches, replaced by matches at the first character.
- **Don't**: nothing under a focused field: the user has to know what to type.

## Scope

Where one search covers several kinds of content, a row of [Selection Tags](selection-tag.md) under the field narrows it: `Hierarchy=Primary`, the filter row above search results ([Selection tag](selection-tag.md)), one tag selected at a time, "ทั้งหมด" first and selected by default, so the field searches everything until the user narrows it (Carbon, Search pattern, scope filter; Base, Data table's filter beside the search).

- **Do**: a scope under the field, "ทั้งหมด" first and selected: the field searches everything until the user narrows it.
- **Don't**: no "ทั้งหมด": the user can't tell what the field searches before they pick a scope.

## No results

Never a dead end: when nothing matches, an [Empty state](empty-state.md) says so, names the query, and offers a way on (Carbon, Search pattern, Avoid dead ends; Base, Empty state, Failure states).

- **Do**: no match: an Empty state says so and offers a way on.
- **Don't**: a blank screen under the field: the user can't tell whether it is still searching or found nothing.

## States

Seven `State`s. Which to use when:

- **Loading** when the results take more than a moment: the spinner takes Clear's place (Carbon, Search pattern). The list keeps the last results until the new ones arrive (ours).
- **Skeleton** while the screen first loads (Carbon).
- **Disabled** dims the field, its text and its glyphs, as Text field's does: out of the Tab order on the web, still found and announced as unavailable by a mobile screen reader, its value not sent.
- **Active** is editing after a tap or a click, with the cursor; **Focus** is the field reached from the keyboard.

## Content

What a Placeholder says. Base has no Search page and its Text field Content tab is retired, so Base gives no Content rule here.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Placeholder text | Names what can be searched, starting "ค้นหา" | ค้นหากองทุน หุ้น | ค้นหา | A bare "ค้นหา" repeats the magnifier; naming the content tells the user what will match (Carbon) |
| Placeholder text | What to search, not how to search | ค้นหากองทุน หุ้น | พิมพ์คำที่ต้องการแล้วกดค้นหา | The list narrows as they type, so the steps are already shown; the words tell what will match |
| Placeholder text | Short: two or three kinds of content at most | ค้นหากองทุน หุ้น | ค้นหากองทุน หุ้น ETF บทความ และข่าว | Useful and short (Carbon); a list of everything reads as a sentence, and a scope does the narrowing (Scope) |

- Carbon's sentence case is English only: Thai has no case.
