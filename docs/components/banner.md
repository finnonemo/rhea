# In-line banner

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An In-line banner is a message about the state of one page or feature. It sits in the page's content, at the top or next to what it is about, and stays until the user dismisses it or the state is resolved (Base, Usage; Carbon, Inline). Its `Status` says what kind of message it is, and its `Hierarchy` says how loud it is. It can carry one action at its end: a close button, a button, or a Toggle.

**In-line banner or Contextual banner.** Both take the same Status, Hierarchy and Theme tokens, and the same rules ([Contextual banner](contextual-banner.md)). They differ in where the action goes:

- **In-line banner**: the action sits at the banner's end, beside the message. Use it with no action, a close button, a short button label or a Toggle.
- **Contextual banner**: the action takes a full line under the message. Use it for a long button label, two buttons, or a Badge on top (Base, Usage: Wrapping and truncation, "the button drops to the next line below the message").

## When to use

- The state of a page or feature, at the top of the page or in line with the content it is about. Examples: form validation, a callout in the middle of a section, a Warning, a Success, a Failure (Base, Usage).
- The status of a task the user is doing, shown in the task's flow (Carbon, Inline).
- Information that loads with the page and has to be read before an action, such as a Caution next to the Button it bears on. Carbon calls this a callout.

Pick the `Status` by what the message says, not by how loud it should be: `Hierarchy` handles loudness (Base, Usage; Carbon, Notification status).

| `Status` | Use it for | Sources |
| --- | --- | --- |
| Info | supplemental information about the state of something | Base Info; Carbon Informational |
| Success | a task completed as expected | Base, Carbon |
| Warning | the result may be undesirable or unexpected | Base, Carbon |
| Error | something failed; it can block the user until it is fixed | Base Failure; Carbon Error |

- **Do**: Warning, for a result the user may not expect.
- **Don't**: Error, for something that hasn't failed.

## When not to use

- **Short feedback after an action**, such as "คัดลอกลิงก์แล้ว": use a [Snackbar](snackbar.md). It covers the top of the screen for a moment and goes away by itself (Base, Usage: "Ephemeral feedback").

- **Do**: a Snackbar for short feedback after an action. It goes away by itself.
- **Don't**: an In-line banner for "copied". It stays on the page after the moment has passed.

- **An action whose label is long**, or two actions: use a [Contextual banner](contextual-banner.md), which gives the action a line of its own (Base, Usage: Wrapping and truncation).

- **Do**: a Contextual banner, where the long label gets a line of its own.
- **Don't**: a long label in an In-line banner, which squeezes the message.

- **An offer or a campaign**: use a [Message card](message-card.md). A banner is for the state of the page, and Base's Message card is where a campaign goes (Base, Message card: Usage).

- **Do**: a Message card for an offer or a campaign.
- **Don't**: a banner for marketing. A banner is for the state of the page.

- **A message for the whole app**, such as upcoming maintenance or a lost connection.
- **A decision the user must make before going on**: use an [Alert](alert.md), which is modal. A banner never interrupts (Base, Behavior: "presented non-modally").

## Anatomy

An In-line banner is a Container that holds a Leading icon, a Title and Description stack, and an action (Base, Anatomy; Carbon, Anatomy: Inline and Actionable).

1. **Container**: inset, rounded 16, with the Status's fill and border on Primary, and `background-primary` with `border-subtle` on Secondary.
2. **Leading icon**: the Status's glyph. It is `Artwork=Icon` (Large) or `Artwork=Badge` (3XLarge), or none. Base allows a 24 icon or a 40 badge and no illustration or photo; the set offers nothing else.
3. **Title**: a few words; a longer one wraps. `Title` off for a message that needs no title.
4. **Tag**: a Display tag after the Title, the state of the setting the banner is about.
5. **Description**: the message and its next step. It wraps.
6. **Link**: one underlined [Link](link.md) on its own line under the Description, off by default.
7. **Action**: `Action` picks one of `None`, `Icon Button` (close), `Button`, `2 Icon Buttons` or `Toggle`.

## Placement

- **In the page's scrolling content**, under the Toolbar - Top, at the beginning of the page or in line next to the content it is about. It scrolls with the page, covers nothing and is not modal. It is never an overlay and never pinned.
- **Inset**: on a phone, the screen minus 16 on each side. Wider screens take the main content's width, not the screen's. Never stretch it edge to edge: its corners and inset are what set it apart from the page (Base, Insets). Top and bottom insets may be dropped where the neighbours already space it.

- **Do**: inset 16 on each side, under the Toolbar - Top.
- **Don't**: stretched edge to edge. It no longer stands out from the page.

- **One at a time.** Several messages become one banner. A Pattern with several statuses shows a Grouped banner. Base marks stacked banners as a Caution, not a Don't.
- **A form**: its errors go in one banner, at the top of the form or at its bottom as the last part of the page component, above the Button dock. It is never inside the Button dock. The banner adds to each field's own error state; it never replaces it (Base, Use cases; Carbon, Inline placement).

- **Do**: one banner at the top of the form, with each field's own error.
- **Caution**: avoid stacking banners. Combine the messages into one.

- **With a Snackbar**: nothing changes. A Snackbar is a top overlay and covers the banner while it shows.
- **Next to a Button it bears on**: above it. A short-lived error sits nearer the field or Button that caused it than a banner that loaded with the page (Carbon, Callout placement).

## Hierarchy

This section says what each `Hierarchy` value is for. The nested buttons follow Button's rules in [Button](button.md). Apple has no banner component.

Uber's rule: a banner's Hierarchy follows "the message's severity", with "high and low-contrast color combinations" (Usage, Hierarchy). Uber's two values look different from ours. Uber's High is a solid Status fill with white text (black on Warning). Uber's Low is a light Status tint with black text. Our Primary is the light tint, and our Secondary is neutral.

- **Do**: Primary for a message the user has to act on before going on.
- **Don't**: Secondary for a blocking error. It reads like passive status.

- **Do**: Secondary for status the user can check when they want.
- **Don't**: Primary for passive status. It asks for attention that nothing needs.

### Hierarchy with Status

`Status` picks the colour and `Hierarchy` picks how loud the banner is. Uber chooses the Hierarchy by severity. The column below applies that to each Status and is a recommendation; the dismissal column is Uber's own text.

| `Status` | Uber | Uber says it is for | Dismissal (Uber) | `Hierarchy` (recommendation) |
| --- | --- | --- | --- | --- |
| Error | Failure (`Style=Negative`) | telling the user something failed, and optionally blocking them until it is fixed | stays until the user dismisses it or fixes the error | Primary |
| Warning | Warning | results may be undesirable or unexpected | stays or can be dismissed, depending on the context | Primary when the user should act before going on; Secondary when the banner only informs |
| Caution major | none | — | — | Primary |
| Caution minor | none | — | — | Secondary |
| Info | Info (`Style=Accent`) | supplemental information about a status | usually needs no action; can stay, be shown a limited number of times per session, or be dismissed | Secondary |
| Success | Success (`Style=Positive`) | a task completed as expected | usually needs no action; can stay or be dismissed | Secondary |

## Dismissal and actions

- **One action, preferably.** Base allows "up to a single action": a Secondary pill button or a Tertiary icon button. Carbon's actionable notification allows one action too. Prefer `Button` or `Icon Button`. `2 Icon Buttons` and `Toggle` stay for the screens that need them. A label too long for the banner's end goes to a [Contextual banner](contextual-banner.md) (When not to use).
- **The close button is optional.** Leave it off when the user has to read the message or act on it (Carbon, Inline dismissal). An Error stays until the user fixes it. Info and Success can be dismissed. Whether a Warning can be dismissed depends on the context (Hierarchy with Status; Base, Usage).
- **When it goes away**: a banner can stay, be shown a limited number of times per session, or go once the state that caused it is resolved (Base, Behavior). It never times out on its own: that is a Snackbar's behaviour.
- **One link at most**, on its own line under the Description. Turn `Link` on; the words are the nested Link's `Label`, which can bind a Language variable. It may sit beside a `Button` or a `Toggle`: the action acts, the link goes somewhere.
- **The link opens a page or a Sheet**, never changes something by itself: that is the action's job ([Link](link.md)).
- **Keep its words short.**
- **Its colour is set by `Hierarchy`**: the text colour on Primary's tint, `link-primary` on Secondary. Both are underlined. Leave the nested Link's `Style` as it is.
- **For a screen reader** the link is a focus stop of its own, after the message and before the action. Its label is read alone, so it says where it goes.

- **Do**: an Error stays until it is resolved, with no close button.
- **Don't**: a close button on a message the user must act on.

## Tag

Turn `Tag` on to show the state of the setting or record the banner is about, right after its name.

- One tag per banner. It is never a second status beside the banner's own `Status`.
- A Pattern sets the tag's `Color` and `Hierarchy` on the exposed Display tag, per state. The default is XSmall · Tertiary · Light Grey.
- The tag is read with the Title as one label ("ปรับพอร์ตอัตโนมัติ, ปิด") and adds no focus stop.
- Don't put an action in the tag: a Display tag is static. Use `Action=Toggle` or `Action=Button` for the action.

- **Do**: the tag names the setting's state, in a word.
- **Don't**: a second status in the tag. The banner's own Status says how it stands.

## Content

What a Title, a Description, a button label and a tag say. A Why with no source is ours.

- **Be brief**: under three lines on a phone, with a clear next step (Base, Content). Carbon's limit of two lines isn't taken: Thai runs longer than English, and Base's three is the looser of the two.
- **Keep the Title to a few words**, on one line where you can, and put the rest in the Description. A Title that doesn't fit wraps to the next line and is never cut (Base). In Figma the Title hugs its words so that a tag can follow them: when it is too long for the banner, set that Title's width to Fill.
- **Punctuation**: no full stop in Thai. Use an end mark only between two sentences, or a question mark for a question (Base, Content; Carbon: no period after a title).
- Don't rely on bold or colour inside the copy to carry meaning: a screen reader reads the banner as one string (Carbon, Title).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | What happened or what stopped, in a few words | ชำระเงินไม่สำเร็จ | เกิดข้อผิดพลาดบางอย่าง | The user scans the Title first, and an error's Title says what can't be done (Carbon, Title) |
| Description | The next step, in one or two short sentences that don't repeat the Title | ตรวจยอดเงินในบัญชี แล้วลองอีกครั้ง | การชำระเงินของคุณไม่สำเร็จ | An error must say what the user can do about it (Carbon, Body content; Base, Content: a clear next step) |
| Description, length | Under three lines on a phone | ราคา NAV อัปเดตทุกวันทำการ | ราคา NAV ที่แสดงเป็นราคาของวันทำการก่อนหน้า ซึ่งบริษัทจัดการกองทุนจะประกาศหลังตลาดปิด และอาจเปลี่ยนแปลงได้ตามประกาศของแต่ละบริษัท โดยราคาที่ใช้ซื้อขายจริงคือราคา ณ สิ้นวันทำการที่ส่งคำสั่ง ไม่ใช่ราคาที่แสดงในหน้านี้ | Enlarged text turns three lines into six; the rest belongs on the page the banner links to (Base, Content) |
| Button › Label | One or two words that say what the button does | ลองอีกครั้ง | คลิกที่นี่ | The label is read on its own by a screen reader, so it names the action (Carbon, Action button) |
| Display tag › Label | The state, in one word: not a verb | เปิด | กดเพื่อปิด | A Display tag is static: the Toggle is the action (Display tag, Content) |
