# Link

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A link is text that takes the user somewhere: another screen, a document, a site, a place further down the page, or an app for an email or a phone number (Base, Usage: "A link is text that navigates to another location"; Carbon, Overview). It stands on its own after the content it concerns, or ends a sentence as an underlined phrase. It is lighter than a Button, and too many of them clutter a screen (Carbon, Overview). On a phone, most actions are Buttons; a Link is for the places a screen points to (Base: links are "common in web contexts but less common in mobile").

## When to use

- **To go somewhere**: another screen in the app, a document such as a fund's prospectus, another site, a place on the same page, or an email or phone number that opens its app (Carbon, When to use; Base, Use cases).
- **Standalone** under the content it concerns: "ดูกองทุนทั้งหมด" under a list, "ดูเงื่อนไขโปรโมชัน" under an offer (Placement).
- **Inline**, at the end of the sentence it belongs to: "…ถือว่าคุณได้อ่านและยอมรับ ข้อกำหนดและเงื่อนไขการใช้บริการ" (Anatomy).
- **Inside another set** that leads somewhere: a Section heading's or List item's trailing "ดูทั้งหมด", a Toggletip's Footer ("ดูอัตรา").

## When not to use

**Link or Button.** A Link goes somewhere and does nothing else. A [Button](button.md) does something (it buys, saves, confirms, sends, cancels, or opens a Sheet or a Menu), even when a new screen follows (Base, "Link versus button?"; Carbon, When not to use).

- **Do**: A Link goes to the prospectus; the Button buys the fund.
- **Don't**: The screen's action as a Link: it reads as a page to open, not a purchase.

- **A tap that changes something** (an order, a setting, the data on screen): a [Button](button.md). A tap that cancels an order is a Button ("ยกเลิกคำสั่งซื้อ"); a Link may lead to the page where the user cancels, or to the cancellation policy (Base: "use a button, instead of a link, for an action like cancelling a task").

- **Do**: The tap that cancels the order is a Button; a Link only leads to the policy.
- **Don't**: A Link that cancels the order on the tap: it reads as a page to open.

- **An image or a card that leads somewhere**: a [Tile](tile.md) or a [List item](list-item.md), whose whole area is the target (Carbon: "Do not use images as links").
- **A Link that only looks like one**: a Link never stands in for a Button to look quieter. A quiet action is a Tertiary Button ([Button](button.md)).

## Anatomy

1. **Label** (`Label`): the words that name where it goes (Content).
2. **Trailing icon** (`Trailing icon`): `arrow-right`, on a standalone Link that opens another page; never on an inline one.
3. **Container**: the 8-radius box that takes Hover's and Active's fill and the Focus ring, centred in the 48 Root.

- **Standalone**: on its own line after the content it concerns; no underline; may take the arrow.
- **Inline**: the words that end a sentence, on the line under it; **underlined** (Cmd+U on the instance's `Link` layer, the approved override; when the label binds a variable, apply the text style `Body/Subheadline underline` to that layer instead, since binding the words drops a Cmd+U underline); no icon. Core's Link can't sit inside a line of text, so a Link is never in the middle of a sentence: write the sentence so the link ends it, or put the link under the paragraph (Base: links inside sentences are hard to translate and for screen readers to navigate).

- **Do**: Standalone: on its own line after the content it concerns, plain, with an arrow when it opens a page.
- **Do**: Inline: the words that end the sentence, underlined, no icon.

- **Underlined, not colour alone**: an inline link is underlined, so people who can't tell its colour still see it (Base: "color differences alone are not sufficient"; Carbon, Inline). Breadcrumbs underlines its links too.

- **Do**: An inline link is underlined, so it reads as a link without its colour.
- **Don't**: Colour alone sets it apart: people who can't tell the colours miss it.

- **The arrow is standalone only**: `Trailing icon` on where a standalone Link opens another page; off where it sits in a row or a path (a Section heading's, a List item's, Breadcrumbs'), and always off inline (Carbon: inline links "should not be paired with icons").

- **Do**: The arrow on a standalone Link that opens another page.
- **Don't**: An arrow on an inline link: it splits the sentence it ends.

## Placement

- **Standalone at a row's or a Section heading's trailing end, or at the start of its block under the content it concerns** (a terms link in a footer, a cancel link under an order's status).
- **Never in the Button dock or a Toolbar, and never the screen's Primary**. The dock holds Buttons; a Link there competes with the action.
- **Few links** on a screen, and one at the end of a sentence at most (Carbon, Overview and Placement: inline links "should be used sparingly").

- **Do**: At the start of its block, under the content it concerns; the dock holds the Button.
- **Don't**: A Link in the Button dock, beside the Primary: it competes with the action.

- **Size follows the text** (Carbon, Sizing).
  - an inline link takes the size of the sentence it ends: `Size=Large` under Body, `Medium` under Subheadline, `Small` under a Footnote.
  - a standalone Link takes the screen's body size, `Medium` by default; a nesting set pins its own (Section heading's `Medium`, Toggletip's `Large`).

- **Do**: An inline link takes its text's size: Small under a Footnote.
- **Don't**: A Large link under a Footnote: it shouts louder than the text it belongs to.

## Behaviour

- **Opens** on a tap or a click anywhere on the label or its arrow, or Enter while it has focus. It goes to its destination: a new screen, a place on this one, a document, a site, or the app for an email or a phone number (Base, Behavior; Carbon, Interactions).
- **States**: Enabled, Hover (a fill on Primary, a darker ink on Highlight), Focus (the ring), Active, Visited, Disabled. The 48 Root is the touch target at every Size.
- **Visited is off by default**: use it only where knowing what was opened helps the task, such as a fund's documents the user must read before investing (Carbon, Visited style: "should be used sparingly").
- **Disabled** only while the destination is there but not open yet (Carbon, States: "temporarily inactive or unavailable").

- **Caution**: Visited only where knowing what was opened helps the task, as with a fund's documents.

## Content

- **Say where it goes**: the label names the destination, so it makes sense read alone, as a screen reader may list it ("ดูหนังสือชี้ชวน", not "คลิกที่นี่").
- **One wording per destination**: two Links on a screen never share words and go to different places; "ดูเพิ่มเติม" twice is two unknowns (Carbon: "Avoid using the same link text for different destinations").
- **Short**: a few words, starting with what the user does there ("ดู", "อ่าน"). A label is one line and never cut (Text styles), so a long one runs past its column.

- **Do**: Each Link names its own destination.
- **Don't**: Two “ดูเพิ่มเติม” that go to different places.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | Name the destination | ดูหนังสือชี้ชวน | คลิกที่นี่ | Read alone, as a screen reader may list it, "คลิกที่นี่" says nothing (Carbon, Content and Accessibility) |
| Label | A few words, one line | ดูค่าธรรมเนียมทั้งหมด | คลิกเพื่อดูรายละเอียดค่าธรรมเนียมทั้งหมด | A label is one line and never cut, so a long one runs past its column (Carbon: "not excessively long") |
