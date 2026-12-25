# Empty state

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Empty state fills a region that has no content to show: a page, a section of a page, a sheet or a list. It says why the region is empty and what the user can do next, so they keep going rather than wonder whether the app has failed (Base: "keep the user moving confidently forward"; Carbon: "keep a user informed, supported, and on a productive path"). It holds an optional glyph (`Artwork`), a title, a description and an optional Button. Each case in a product (first use, nothing found, 403, 4xx, 5xx, Maintenance) is a Pattern component over one Empty state (`<Context> Empty state / <Case>`), not a new variant.

## When to use

When the content has loaded and there is none to show (Base, Use cases; Carbon, When to use):

- **First use, nothing yet**: a list with no orders, no notifications. Say what will show here and how to start ("ยังไม่มีคำสั่งซื้อ", "ซื้อกองทุน").
- **Done or cleared**: every item handled, an inbox read. Say so, and what comes next.
- **The user's action found nothing**: a search or a filter with no results. Help them change it ("ล้างการค้นหา").
- **Something is wrong**: no access (403), a failed load (4xx, 5xx), Maintenance while it runs. Say what happened and what helps (Behaviour).

- **Do**: An empty list says what will show here, and how to start.
- **Don't**: A blank page: the user can't tell whether it is empty, still loading or broken.

## When not to use

**Empty state, Skeleton, a banner, a Snackbar or an Alert.** An Empty state *replaces* a region's content; the others sit beside it, over it, or stand in for it while it loads.

| The screen needs | Use | Why |
| --- | --- | --- |
| a region with no content to show, after it has loaded | **Empty state** | it takes the content's place and says why it's empty (Base; Carbon) |
| content that is still loading | Skeleton (the host's rows, `State=Skeleton`) | an Empty state before the data arrives tells the user they have nothing |
| a condition or notice about content that is still there: a closed market, a pending KYC | an [In-line banner](banner.md), or a [Contextual banner](contextual-banner.md) for a longer action | a banner is for the state of the page, and sits beside its content |
| a message for the whole app: maintenance coming tonight, a lost connection | nothing in Core: not an Empty state, and not a banner ([In-line banner](banner.md)) | Base: don't use an empty state for system messaging ("System maintenance coming up"); it is Base's System banner, which Core doesn't have |
| feedback after an action: saved, added, copied | a [Snackbar](snackbar.md) | Base: don't use an empty state for feedback messaging ("Your address was saved to Favorites") |
| a decision the user must make before going on | an [Alert](alert.md) | an Empty state never interrupts; an Alert is modal |

- **Do**: While the funds load, the rows show Skeleton.
- **Don't**: An Empty state before the data has come back: the user reads that they hold nothing.

- **Do**: Feedback after an action is a Snackbar: the list stays where it was.
- **Don't**: An Empty state for feedback: it takes away the list the user was working in.

- **Do**: A notice about content that is still there is an In-line banner above it.
- **Don't**: An Empty state for a notice: it hides the funds, which are all still there.

## Anatomy

1. **Artwork** (optional, `Artwork`): one Font Awesome glyph in `icon-primary`, swapped by its `Artwork text`. It relates to the case and is decorative for assistive tech (Carbon).
2. **Title** (required): why the region is empty, or what to do (Content).
3. **Description** (Large and Medium): what will show here and how to get it.
4. **Button** (optional, `Button`): the one next step, Secondary (Hierarchy).

The smallest Empty state is a title and a description (Base, Anatomy). `Size` follows the region it fills, not the screen's width: **Large** a page, **Medium** a section of a page or a sheet, **Small** an inline row with the title only.

- **Do**: Large fills a page that has nothing to show.
- **Do**: Medium fills a section of a page or a sheet; Small, a single row.

## Placement

- **In the empty region itself, centred both ways** (Base: "Empty state messages sit centered in their container"). On a phone it fills the width, 36 in from each side; a web Pattern caps it at Base's 472 or 536. The Empty state doesn't centre itself vertically: the host does.
- **It replaces what would have shown, whole**: a list's Section heading, column labels and footer go with it, and search results with none are replaced, not headed by "ผลการค้นหา". A screen reader then reaches the message first, not an empty list (Carbon, Best practices).

- **Do**: No results: the Empty state takes the list’s place, heading and all.
- **Don't**: The list’s heading left above the message: a screen reader reads an empty list before the news.

- **Several empty regions on one screen** (a dashboard's sections): each turns `Artwork` off, so the glyphs don't repeat and the screen doesn't read as broken (Carbon, Best practices: "an empty state that uses just text may be preferable").

- **Do**: Several empty sections on one screen: each turns its artwork off.
- **Caution**: Artwork in every section repeats, and the screen reads as if it had failed.

## Behaviour

- **After loading, never during it.** The region shows Skeleton while it loads; when the load comes back empty, the Empty state replaces it. Base's fade from a Progress circle is the host screen's transition: the component has no motion of its own (Motion).
- **Not interactive** except its Button; the Focus ring is the Button's.

- **Do**: No access: it says why, and the one step that opens the page.
- **Don't**: A dead end: it says the page is closed, not why or what to do.

## Content

- **Title**: one line that says why the region is empty or what to do; not a question, not a bare label ("ไม่มีข้อมูล"); a command is fine if it isn't pushy (Base, Headline).
- **Description**: one or two short sentences on what will show here and how; it adds to the title and never repeats it (Base, Body text; Carbon: "Be specific about what will be available").
- **Button**: a verb and its object ("ซื้อกองทุน", not "กองทุน"); one action, the most important (Carbon: "Don't cover multiple options"). With no next step, a way back ("กลับหน้าหลัก") or no Button (Base, CTA: "words of acknowledgement or navigation"; Base's "OK" and "Got it" aren't taken: a Button only when there's a clear next step).
- **Plain words**: no error codes and no product terms the user doesn't know yet; only what this region is about (Carbon).
- The tone is calm: for an error, respectful and never a joke (Carbon); for a first use or a cleared list, warm (Base, Welcoming).

- **Do**: A failed load says what happened in plain words, and offers to try again.
- **Don't**: An error code and no way on: the user can’t tell what happened or what to do.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title text | Why it's empty, not a bare label | ยังไม่มีคำสั่งซื้อ | ไม่มีข้อมูล | A label says nothing the user can act on (Base, Headline: "Avoid robotic-sounding phrases") |
| Title text | A statement, not a question | ยังไม่ได้ติดตามกองทุน | ติดตามกองทุนหรือยัง? | Base, Headline: "avoid using a question" |
| Description text | What will show here; never the title again | เมื่อซื้อกองทุนแล้ว คำสั่งซื้อจะแสดงที่นี่ | คุณยังไม่มีคำสั่งซื้อ | The second line is where the user learns what to do (Base, Body text: "Avoid repeating what's in the headline") |
| Button › Label Text | A verb and its object | ซื้อกองทุน | กองทุน | The label says what happens on a tap (Base, CTA: "Create a profile (not 'Profile')") |
