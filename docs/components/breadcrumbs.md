# Breadcrumbs

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

Breadcrumbs is the path from the top of a web product down to the page the user is on: a link for each level above the page, then the page's own name (Base; Carbon). It tells the user where the page sits and takes them up to any level above it in one click. It is secondary navigation: the top bar, the Tab Bar or the product's main navigation still take the user between sections, and Breadcrumbs never replaces them (Carbon). Web only, at any width; apps go up with the back button in Toolbar - Top.

## When to use

- A web page deep in a hierarchy of levels: a fund in a category in a list, a plan in a portfolio (Base: "deep, multi-level navigation hierarchies"; Carbon: "more than two levels").
- A page the user may reach from outside its own path, from a search engine, a link in a message or a search result, so the path shows what sits above it (Base, Usage).
- On every page of that hierarchy below its top level, the same way across the product (Carbon, Variants).

- **Do**: A page three levels down: the path shows the way back up.
- **Don't**: A top-level page: the main navigation already says where the user is.

## When not to use

- **The steps of a flow** (open an account, buy a fund): [Progress steps](progress-steps.md). A step isn't a page above this one, and the user doesn't jump up a flow (Carbon: "use a progress indicator instead").

- **Do**: Steps in a flow: Progress steps show how far along the user is.
- **Don't**: Breadcrumbs for the steps of a flow: steps aren't pages to go back up to.

- **iOS and Android apps**: the back button at the leading end of Toolbar - Top, which takes the user one level up. Apple's HIG has no breadcrumbs: an iOS app goes up a level with the navigation bar's back button, and its path control is macOS only (HIG, Path controls: "Not supported in iOS, iPadOS"). The set has no `iOS` axis for this reason.

- **Do**: In an app, the back button in the top bar takes the user up a level.
- **Don't**: Breadcrumbs in an app: the back button already does this.

- **Views of one page** (a fund's overview, performance and fees): [Tabs](tabs.md), or a [Segmented control](segmented-control.md) for a few views of one set of data. The views sit side by side on one level; Breadcrumbs shows levels above the page.

- **Do**: Views of one page: Tabs switch between them, under the path.
- **Don't**: Breadcrumbs for views of one page: the views aren't levels.

- **The pages of one long list or table**: [Pagination](pagination.md), at the foot of the list, which moves between pages of the same results, all on one level. Breadcrumbs, at the top, moves up to a page above this one and never pages through a list.
- **A section the user switches between often**: the main navigation (Tab Bar, Sidebar), not Breadcrumbs, which is secondary (Carbon).
- **The pages the user opened before**: see The path.

## Anatomy

Breadcrumbs is a row of `_Breadcrumb item`s: links, then the current page (Base: parent links and the current page label; Carbon: page link and separator).

1. **Link**: a level above the page, underlined, so it reads as a link without colour. Each has a 48 Hit target.
2. **Separator**: a "/" after each link, in the label's style; not interactive and not read out (Carbon). The current page has none.
3. **Overflow**: `⋯`, the links a long path hides; it opens a [Menu](menu.md) (`iOS=False`) with them (Long paths).
4. **Current page**: the page's own name, last, in plain text: not a link.

## Placement

- **With the product's other navigation**: under the top bar, beside a Sidebar at Regular width (Base: "combined with other navigation components").

- **Do**: Top left, under the top bar and above the page title.
- **Don't**: Under the title or lower down: the user looks for it first, at the top.

## The path

- **Where the page sits, not where the user has been**: each link is a level above the page in the product's hierarchy, from the top level down (Carbon's location-based variant; Carbon, Content: "start with the highest level parent page"). A path never lists the pages the user opened before it; that's the browser's back. One kind of path across the product (Carbon, Variants). Links never show Visited.

- **Do**: Where the page sits: each link is a level above it.
- **Don't**: The pages the user opened: that's history, not where the page sits.

- **The current page is last, in plain text**: every level above it is a link, and the page itself is the `Current` item, never a link, with no separator after it (Base: "all elements are required"; Carbon, Modifiers: "always the last text listed and is not an interactive link"). A click on a link opens that page, where that level becomes the current page and the levels below it drop off (Base, Behavior).

- **Do**: The current page last, in plain text: it isn't a link.
- **Don't**: The current page as a link: it only opens the page the user is on.

## Long paths

One line, always: Breadcrumbs never wraps to a second line (Carbon, Overflow content). A path that doesn't fit collapses into the Overflow item, and only then does the current page's name cut with `…`.

- **A long path**: the first link, the Overflow item for the levels between, then the last two links and the current page (Carbon): `หน้าแรก / ⋯ / พอร์ตลงทุน / แผนลงทุน / แผนเกษียณ`. The Overflow item opens a [Menu](menu.md) (`iOS=False`) listing the hidden links in path order.

- **Do**: A long path: the first link, ⋯ for the rest, then the last two.
- **Don't**: Every link shown: the path runs off the screen.

- **Do**: On a narrow screen: ⋯, the page above, then this page.
- **Don't**: The wide-screen path on a narrow screen: it's cut off.

## Loading

- **Skeleton items** in place of the links and the current page while the page loads, so the page doesn't move when the path arrives; the last one turns its `Separator` off.

- **Do**: While the page loads, Skeleton items hold the path's place.
- **Don't**: Nothing in its place: the page jumps when the path arrives.

- The links are reached in path order with Tab and Shift-Tab and opened with Enter; the Overflow item is in the order too, the current page and the separators are not (Carbon, Behaviors and Accessibility).

## Content

What a link and the current page say. Base's Breadcrumbs page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | The page it opens, named as that page's title names it, in a word or two | กองทุน | ไปที่หน้ารวมกองทุนทั้งหมด | A path is scanned left to right as places; a link reads as where it goes (Carbon: short, reflecting the location) |
| Label | A noun for the place, never an instruction | หน้าแรก | กลับหน้าแรก | Every item is a place; a verb on one reads as a different kind of control |

- Carbon's sentence-case rule is English only: Thai has no case.
