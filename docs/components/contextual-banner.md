# Contextual banner

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Contextual banner is a message about the state of one page or feature, with its action on a line of its own under the message (Base, Usage: Wrapping and truncation, "the button drops to the next line below the message"; Base, Specs: Alt layout; Carbon, Actionable: "on mobile screens the action button wraps under the body content"). It takes In-line banner's `Status`, `Hierarchy` and Theme tokens, and the same rules ([In-line banner](banner.md)). It stays until the user dismisses it or the state is resolved, and it never interrupts (Base, Behavior).

Which component to use:

| The screen needs | Use | Why |
| --- | --- | --- |
| the state of a page or task, with an action whose label is long, two actions, a Badge on top, or a Toggle under a long message | **Contextual banner** | Base, Usage: the button drops below the message; Carbon, Actionable on mobile |
| the same message with no action, a close button, or a short label at its end | [In-line banner](banner.md) | the action fits beside the message |
| short feedback after an action: saved, copied, sent | [Snackbar](snackbar.md) | Base, Usage: "Ephemeral feedback" |
| a question the user must answer before going on | [Alert](alert.md) | Base, Behavior: a banner is "presented non-modally"; Carbon, Notification: a modal for what needs a response |

## When to use

- The state of a page or feature, or of a task the user is doing, where the next step needs more room than the end of the banner gives: a long button label, two next steps, or a Badge on top (Base, Usage and Specs: Alt layout; Carbon, Actionable). Examples: finish identity checks before buying, a failed identity check with "ถ่ายรูปบัตรใหม่", a setting the message is about.
- Pick the `Status` by what the message says, as in [In-line banner](banner.md): Info, Success, Warning, Error, and the two Cautions.

- **Do**: a long button label gets a line of its own, under the message.
- **Don't**: in an In-line banner, the same label squeezes the message.

## When not to use

- **A short action, a close button or no action**: use an [In-line banner](banner.md). Its action sits at the end, beside the message, and the banner stays short.

- **Do**: a short label fits at the end of an In-line banner.
- **Don't**: a Contextual banner gives one short word a whole line.

- **Short feedback after an action**, such as "คัดลอกลิงก์แล้ว": use a [Snackbar](snackbar.md). It goes away by itself (Base, Usage: "Ephemeral feedback").

- **Do**: a Snackbar for short feedback after an action: it goes away by itself.
- **Don't**: a banner for "copied": it stays on the page after the moment has passed.

- **An offer or a campaign**: use a [Message card](message-card.md). A banner is for the state of the page; Base's Message card is where a campaign goes, and it sends utility messages to "a contextual Banner" (Base, Message card: Usage). CDS's promotional contextual banner isn't taken.

- **Do**: a Message card for an offer or a campaign.
- **Don't**: a banner for an offer: a banner is for the state of the page.

- **A question the user must answer before going on**: use an [Alert](alert.md). A banner scrolls with the page and can be passed by; two buttons in it don't make it a question (Base, Behavior).

- **Do**: an Alert for a question the user must answer before going on.
- **Don't**: a banner for it: the user can scroll past without answering.

- **A message for the whole app**, such as upcoming maintenance: Base's System banner, which Core doesn't have.

## Anatomy

A Contextual banner is a Container that holds a Leading icon, then a Content column with the Title and Description over the Action (Base, Anatomy and Specs: Alt layout; Carbon, Anatomy: Actionable).

1. **Container**: inset, rounded 16, with the Status's fill and border on Primary, and `background-primary` with `border-subtle` on Secondary.
2. **Leading icon**: the Status's glyph, `Artwork=Icon` (Large, beside the text) or `Artwork=Badge` (3XLarge, on top), or none. Base allows a 24 icon or a 40 badge and no illustration or photo.
3. **Title**: what happened. `Title` off for a message that needs no title.
4. **Description**: the message and its next step. It wraps.
5. **Link**: one underlined [Link](link.md) on its own line under the Description, off by default.
6. **Action**, 8 under the text (Base, Specs: Alt layout): `Action` picks one of `None`, `Icon Button` (close, top right), `Button`, `2 Buttons` (stacked, full width) or `Toggle`.

## Placement

- **In the page's scrolling content**, under the Toolbar - Top, at the beginning of the page or next to the content it is about. It scrolls with the page, covers nothing and is not modal. It is never an overlay, never pinned, and never inside the Button dock.
- **Inset**: on a phone, the screen minus 16 on each side; wider, the main content's width. Never edge to edge (Base, Insets).

- **Do**: inset 16 on each side, under the Toolbar - Top.
- **Don't**: stretched edge to edge, it no longer stands out from the page.

- **One at a time.** Several messages become one banner.
- **A form**: its errors go in one banner, at the top of the form or at its bottom above the Button dock. It adds to each field's own error state; it never replaces it (Base, Use cases; Carbon, Inline placement).

- **Do**: one banner at the top of the form, with each field's own error.
- **Caution**: avoid stacking banners: combine the messages into one.

- Core has no System banner (Base's global message) either.

## Hierarchy

This section says what each `Hierarchy` value is for. The nested buttons follow Button's rules in [Button](button.md). Apple has no banner component.

The two banners share their Theme tokens, so a value means the same in both. In-line banner's tables apply here: [Hierarchy](banner.md), and [Hierarchy with Status](banner.md) for which Status takes which value (a recommendation).

| `Hierarchy` | Use for | Don't | Uber | Apple |
| --- | --- | --- | --- | --- |
| **Primary** | Recommendation: a message the user has to notice or act on, such as an error or a blocking warning. | Don't use it for promotion or passive status. Don't stack it with other banners (Uber: one at a time). | Low (the same look); Uber's High has no match | none (Feedback) |
| **Secondary** | Recommendation: passive status, or a step the user may take when they want, such as turning on a setting. An offer or a campaign is a [Message card](message-card.md). | Don't use it for an error that blocks the user. | none | none (Feedback) |

- **Do**: Primary for a message the user has to act on before going on.
- **Don't**: Secondary for a blocking error: it reads like passive status.

- **Do**: Secondary for a step the user may take, such as turning on a setting.
- **Don't**: Primary for an optional step: it asks for attention nothing needs.

## Dismissal and actions

- **One action, preferably.** Base allows "up to a single action", a Secondary pill button or a Tertiary icon button, and Carbon's actionable notification allows one (Carbon, Actionable). Prefer `Button` or `Icon Button`.
- **The close button is optional.** `Action` takes one value, so a banner with a button has no close button. Leave the close off when the user has to read the message or act on it (Carbon, Inline dismissal). An Error stays until the user fixes it; Info and Success can be dismissed; a Warning depends on the context (Base, Usage; [In-line banner](banner.md)).
- **When it goes away**: a banner can stay, be shown a limited number of times per session, or go once the state that caused it is resolved (Base, Behavior). It never times out on its own: that is a Snackbar's behaviour.
- **One link at most**, on its own line under the Description. Turn `Link` on; the words are the nested Link's `Label`, which can bind a Language variable.
- **The link opens a page or a Sheet**, never changes something by itself: that is the action's job ([Link](link.md)).
- **Keep its words short.** A Link never wraps: a phrase of four or five words runs past the banner at the largest text sizes.
- **Its colour is set by `Hierarchy`**: the text colour on Primary's tint, `link-primary` on Secondary. Both are underlined. Leave the nested Link's `Style` as it is.
- **For a screen reader** the link is a focus stop of its own, after the message and before the action. Its label is read alone, so it says where it goes.

- **Do**: a failure stays until it is resolved: an action, no close button.
- **Don't**: a close button on a message the user must act on.

- **Do**: two buttons: each one says what it does.
- **Don't**: OK and Cancel: neither says what happens.

## Content

What a Title, a Description and a button label say. A Why with no source is ours.

- **Be brief**: under three lines on a phone, with a clear next step (Base, Content).
- **Punctuation**: no full stop in Thai. Use an end mark only between two sentences, or a question mark for a question (Base, Content; Carbon: no period after a title).
- Don't rely on bold or colour inside the copy to carry meaning: a screen reader reads the banner as one string (Carbon, Title).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | What happened or what stopped, in a few words | ยืนยันตัวตนไม่สำเร็จ | เกิดข้อผิดพลาดบางอย่าง | The user scans the Title first, and an error's Title says what can't be done (Carbon, Title) |
| Description | The next step, in one or two short sentences that don't repeat the Title | ถ่ายรูปบัตรประชาชนใหม่ให้เห็นชัด | การยืนยันตัวตนของคุณไม่สำเร็จ | An error must say what the user can do about it (Carbon, Body content; Base, Content: a clear next step) |
| Description, length | Under three lines on a phone | ราคา NAV อัปเดตทุกวันทำการ | ราคา NAV ที่แสดงเป็นราคาของวันทำการก่อนหน้า ซึ่งบริษัทจัดการกองทุนจะประกาศหลังตลาดปิด และอาจเปลี่ยนแปลงได้ตามประกาศของแต่ละบริษัท โดยราคาที่ใช้ซื้อขายจริงคือราคา ณ สิ้นวันทำการที่ส่งคำสั่ง | Enlarged text turns three lines into six; the rest belongs on the page the button opens (Base, Content) |
| Button › Label | Says what the button does, in a few words. It has a line of its own, so it can be longer than an In-line banner's, but never a sentence | ยืนยันตัวตนตอนนี้ | คลิกที่นี่ | The label is read on its own by a screen reader, so it names the action (Carbon, Action button) |
| Button 2 › Label | The second next step, named for what it does: never "ยกเลิก" beside "ตกลง" | อัปโหลดรูปจากเครื่อง | ยกเลิก | Two buttons that say what they do need no Title to make sense (Carbon, Action button) |
