# Accordion

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An accordion is a stack of headers, each of which shows or hides the content under it (Carbon: "a vertically stacked list of headers that reveal or hide associated sections of content"; Base: "a vertical stack of collapsible panels"). Its title gives the overview, so people choose what to read; the content is one level deep (Base). It hides content, so what it hides must be something people can do without (Carbon, Overview). In Core each `Accordion` is one header and its panel; a stack is layout, one Accordion under another.

## When to use

- **Supporting details on a long screen**, grouped into sections people open one at a time: an order's type, status, payment and amounts; a fund's fees; questions and answers (Base, Use for; Carbon, When to use: "to shorten pages and reduce scrolling when content is not crucial to read in full").
- **Little room for long content**, as on a phone (Carbon, When to use; Base: "especially on mobile interfaces").

- **Do**: Supporting details in collapsed panels: the order reads at a glance, and each part opens when it is needed.

## When not to use

- **Essential information, or a blocking error**: show it on the page. An error people must act on goes in an [In-line banner](banner.md) above the panels, never inside one (Base, Don't use for: "accordions should not be used to display essential information").

- **Do**: A blocking error in a Banner on the page, above the panels: nobody can miss it.
- **Don't**: The error inside a panel: until someone opens it, the order just looks late.

- **Content most people open anyway**: show it, in [List items](list-item.md) or as the page's own text (Base: "If users need to open the majority of the accordion items, it's best not to use an accordion"; Carbon: "if a user is likely to read all of the content, then don't use an accordion").

- **Do**: The figures people came for, shown: no tap stands between them and the answer.
- **Don't**: Each figure behind a panel that everyone opens: show content most people need.

- **A row that goes to another screen**: a [List item](list-item.md) with its `angle-right` `Chevron` (Indicator).
- **Switching between views of the same content**: a [Segmented control](segmented-control.md) or [Tabs](tabs.md) (Carbon, Related).
- **Nested levels, as folders**: Core has no tree view, and an Accordion is one level deep; a deeper structure goes on screens of their own, with List items to drill in (Carbon and Base: tree view).

## Anatomy

1. **Header** (`_Accordion header`): the whole row toggles the panel.
   - An optional `Leading` glyph or artwork.
   - The title, with a `Subtitle` on `Size=Large`.
   - An optional summary `Value`, with a `Value icon`.
   - The chevron, `angle-down` collapsed and `angle-up` expanded.
2. **Content** (the SLOT): `Size=Small` List items, shown on `Expanded=True`.
3. **Bottom border**: one line under the Accordion, 16 in from each side; off on the last of a stack.

Base's minimum is a label, the expand button and a divider; the Header and the Bottom border carry all three.

## Placement

- A **vertical stack in the page's scrolling content**, at the content's width, **full-bleed** on `background-primary`, never inset in a card, a Grouped list or a Tile. On `background-secondary`, the stack first goes on a `background-primary` surface: there the header's `layer-01` row reads as a pill.

- **Do**: The stack runs full-bleed on the page background, one line under each panel.
- **Don't**: The stack boxed in a card with margins: Core's panels never sit inset in a container.

- A panel opens **below** its header, never above (Base: "An accordion must always expand information below the title, never above").

- **Do**: The panel opens below its header, and the chevron turns up.
- **Don't**: The rows above the header that opened them: people look below for what they opened.

- **The page scrolls, not the panel**: a long panel grows the page; content never scrolls inside a panel, and never sideways (Base and Carbon, Scrolling content).

- **Do**: A long panel grows the page, and the whole page scrolls.
- **Don't**: A panel with its own scroll inside the page's: half the rows hide in a box.

## Default open

- **Collapsed by default**: the screen opens short, and people open what they need (Base, Set default view to close; Carbon, States: "Accordions begin by default in the collapsed state").
- **At most the first** panel of a stack may open by default, where it holds what most people look for; **never all** of them (Base: Caution and Don't).

- **Do**: Every panel collapsed: the screen opens short and tidy, and people open what they need.
- **Don't**: Every panel open: a long page, and the panels below fall out of sight.

- **Caution**: Where one panel matters most, only the first opens by default; the rest stay collapsed.

- **One or several open**: opening one panel leaves the others as they are, so several can be open at once (Carbon, States; Base: multi-active). A product that must keep one open at a time (Base: single active) says so in its Pattern.

## Indicator

The chevron sits **at the end** of the header, on every Accordion of a screen: the title lines up with the page's other text (Carbon, Icon alignment; Base, Collapse/expand button placement). It is `angle-down` collapsed and `angle-up` expanded, pointing where the content goes. Never a `+` or `−`, and never `angle-right`, which means "go to another screen" on a List item (Base, Collapse and expand icon). A leading chevron is a tree view's, which Core doesn't have.

- **Do**: An angle-down at the end of the header: it opens here, below.
- **Don't**: An angle-right that opens rows below: it reads as going to another screen.

## Inside the panel

`Size=Small` [List items](list-item.md), `Trailing=Label` for a term and its value, `Bottom border` off on the last; never Detail rows (deprecated). A row that does nothing renders as text in code, not a button. Each row sets `Bottom border`, off on the last, as Core's third row is.

## Summary

The header's `Value` is **a few words on one line**: a status, a date, a masked card number, an amount (Base, Anatomy: a trailing label). It says what the panel holds without opening it. A date or an amount never truncates; anything longer than a line belongs in the panel. The `Value icon` carries status beside it, as `clock` for a pending order.

- **Do**: A summary of a few words beside the title: the status reads without opening the panel.
- **Don't**: A sentence as the summary: it pushes the title into a column of letters. Put the detail in the panel.

## States

- **Enabled** at rest; **Active** while pressed, the `layer-active-01` fill (Carbon Native Mobile's Active).
- **Focus**: the 2 `focus` ring inside the row, on the header the keyboard is on; Tab moves between headers, Enter or Space toggles, and Tab goes on into an open panel (Carbon, Interactions; Base, Keyboard accessibility).
- **Disabled**: a header that can't open now, greyed.
- **Skeleton**: while the screen loads, the header's bar keeps its height.
- No Hover: the Row has none, as List item.

## Content

- **Title**: a noun for what the panel holds, brief yet clear ("สถานะคำสั่ง", "ค่าธรรมเนียม"), never an instruction ("แตะเพื่อดู…") (Carbon: "as brief as possible while still being clear and descriptive"; Base: "a clear idea of what to anticipate upon expanding"; HIG, Disclosure controls: a label that says what is disclosed). It wraps, never cut (Text styles). On the web each title sits in a heading (Carbon).
- **Summary**: a few words, one line (Summary).
- **Content**: rows of a term and its value; a paragraph, where needed, in short sentences (Carbon, Body copy).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | A noun for what the panel holds, in a few words | ค่าธรรมเนียม | แตะเพื่อดูรายละเอียดค่าธรรมเนียมทั้งหมด | The title is the overview people choose from; an instruction hides what is inside (Carbon, Content; Base, Wrapping) |
| Value | A few words on one line | รอส่งคำสั่ง | คำสั่งซื้อของคุณอยู่ระหว่างรอส่งไปยังบริษัทจัดการกองทุน | One line reads at a glance; a sentence crowds the title off its line (Base, Anatomy) |
