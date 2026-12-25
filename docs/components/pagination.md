# Pagination

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

Pagination splits a long list or Table into pages and moves between them. It shows which page the user is on and how many there are (Base; Carbon). Two Types, web only:

- **Numbered**: Previous, a button per page, and Next. For a list of up to nine pages, such as search results (Base: "9 or fewer pages").
- **Overflow**: Rows per page, the range shown, a page select with the total, and Previous and Next. For a Table, or for ten pages or more (Base: "10+ pages"; Carbon's Pagination).

`Table toolbar`, built with it, sits over the same Table: Search, actions and one action button, or the batch bar once rows are selected.

## When to use

- A list or Table with more rows than one page shows, where the user should know where they are and how much there is: a Table, search results, a statement (Base; Carbon). Under a list or Table that has more rows than one screen shows.
- When loading every row at once would take too long, or would be too much to read in one view (Carbon).

- **Do**: a Table longer than one page: Overflow under it.
- **Don't**: pages under a short list that fits on one screen.

## When not to use

- **A list that loads more on scroll**: in the app, and for a feed the user browses rather than searches, more rows load as the user scrolls, or from a Secondary [Button](button.md) "ดูเพิ่มเติม" at the list's end, never pages (Base: infinite scroll and load more are for browsing, and more common on mobile; Pagination is for search results and text-heavy content, more common on web). Pagination is web only, so an iOS or Android list always scrolls.

- **Do**: a feed on a phone: more loads at its end.
- **Don't**: Numbered pages under a feed on a phone.

- **A short list**: one that fits on one screen takes no Pagination (Carbon: don't use it where it doesn't help).
- **The steps of a flow**: [Progress steps](progress-steps.md) at the top, and the form's Buttons to go on and back (Carbon: not for a linear journey).

- **Do**: the steps of a form: Progress steps at the top.
- **Don't**: pages to move through the steps of a form.

- **Where a page sits, and going up a level**: [Breadcrumbs](breadcrumbs.md), at the top. Pagination moves between pages of one list, all at the same level; Breadcrumbs move up the hierarchy.

## Anatomy

Pagination is a bar of controls (Carbon; Base).

1. **Previous**: a chevron Icon button. Disabled on the first page.
2. **Page**: a page item, a 48 target.
3. **Current page**: Button Secondary's fill and a heavier weight.
4. **More pages**: the `…` item, which opens a Menu of the pages it hides.
5. **Next**: a chevron Icon button. Disabled on the last page.
6. **Rows per page**: a label and a Select (Overflow, web only).
7. **Range**: the rows shown and the total.
8. **Page select and total pages**: a Select and "จาก 10 หน้า".
9. **Previous and Next**: as 1 and 5.

## Placement

- **At the foot of the page, under its list or Table, never above it**, so the user has seen the rows before moving on (Base; Carbon).
- **Stacked under a Table with no gap**: the bar is the Table's footer (Carbon).
- **Width**: Numbered spans the screen on a phone (four items at 375) and the container on web, nine pages at most; Overflow spans the container, Rows per page only on web (Base, Breakpoints).

- **Do**: under the Table, with no gap.
- **Don't**: above the Table.

## Numbered or Overflow

- **Numbered** under a list or a gallery whose pages the reader jumps between, nine pages at most (Base).
- **Overflow** under a Table with a total and a rows-per-page choice, or for ten pages or more (Base). Many pages and no choice of rows: Overflow without Rows per page (hide the group), not Numbered with a long Slot.

- **Do**: many pages: Overflow, with a page select and the total.
- **Don't**: Numbered with a long row of pages: it runs out of room.

## Sizes

Two Sizes, the bar's min height: `Medium` 56 and `Small` 48. The bar takes the Size of the Table rows above it, Medium under Medium rows and Small under Small ones; under Table's Large 72 rows it is Medium (Carbon, Data table size pairings). Each control keeps its 48 target.

## The current page and the ends

- **Show the current page and the total**: the current page stands out, and the last page, or Overflow's "จาก 10 หน้า", gives the total. Never Previous and Next alone (Base).

- **Do**: the current page stands out, and the last page shows the total.
- **Don't**: only Previous and Next: the user can't tell where they are.

- **Previous and Next are Disabled on the first and last page**, in both Types, never hidden, so the pages don't shift (Uber's `Substate` First · Last).

- **Do**: on page 1, Previous is off but keeps its place.
- **Don't**: Previous hidden on page 1: the pages shift.

- **The `…` sits between pages**, never first or last: the first and the last page stay in view (Carbon, Overflow content).

- **Do**: the … between pages, with the last page after it.
- **Don't**: the … at the end: the user can't see how many pages there are.

- **At 375 Numbered shows four items** (1 2 … 10): five and both chevrons need 400. Overflow wraps its groups (Base, Narrow).

- **Do**: on a phone, four items across the screen.
- **Don't**: seven items on a phone: the bar runs out of room.

## States

Pagination has `Default` and `Skeleton`; its Icon buttons, Selects and page items bring their own Hover, Pressed, Focus and Disabled (Carbon: it inherits its nested components' states).

- **Skeleton** while the Table first loads, on the Pagination and the Table toolbar alike.

## Table toolbar

- **Over the Table**, at its left edge: Search, the Table's icon actions, and one action Button (Carbon's Data table toolbar; [Table](table.md)).
- **Once rows are selected, the batch bar takes the toolbar's place**: the count, the actions for the selected rows, and Cancel (Carbon's batch actions bar). It goes back when the selection is cleared.

- **Do**: a row selected: the batch bar takes the toolbar's place.
- **Don't**: a row selected, and the toolbar stays: the actions for it are hidden.

## Content

What the range, the total and the rows-per-page label say. Base's Pagination page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Total pages | "จาก" and the number of pages | จาก 10 หน้า | /10 | The user needs the total to know where they are (Base); a slash isn't read |
| Rows label | Short: what the select sets, with a colon | แถวต่อหน้า: | จำนวนรายการที่ต้องการให้แสดงในแต่ละหน้า | The label is read once and the select does the work; keep it as is unless a screen needs a word other than rows (Carbon) |

- The select's options are figures: 10, 20, 50, 100 rows, and the page numbers (Carbon).
- Carbon's sentence case is English only: Thai has no case.
