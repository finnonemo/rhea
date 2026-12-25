# Snackbar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Snackbar is a short message at the top of the screen that tells the user what just happened after they did something, and leaves on its own (Base; Carbon's toast). It sits on the one grey inverse surface, with an optional glyph or Loading indicator before the message and an optional action with Close after it (Anatomy). It never stops the user: they read it, or don't, and go on.

## When to use

- Feedback, an acknowledgement or a follow-up on something the user just did: an order sent, a fund added to favourites, a recommendation cancelled (Base, Use cases).
- A task that runs in the background after the user started it, as a Loading Snackbar until it lands (Behaviour).
- Only after a user action: never prompted by the system (Base).

- **Do**: feedback on what the user just did: here, a cancelled adviser recommendation.
- **Don't**: a promotion or a system message the user didn't cause. Use a banner.

## When not to use

- An error the user must fix in a form: the field's own Error state, with its message under it, or an [In-line banner](banner.md) above the form's Button (Carbon, Inline: placement on forms). A Snackbar leaves before the user has fixed anything.

- **Do**: the error sits under the field the user has to fix, and stays until it is fixed.
- **Don't**: a Snackbar for it: it leaves before the user has fixed the field.

- Something that stays true on the page, such as a closed market or a pending KYC: an [In-line banner](banner.md) or a [Contextual banner](contextual-banner.md) (Carbon's inline and callout; Base, Color: "consider using the Banner component").

- **Do**: what stays true on the page is an In-line banner, read whenever the user looks.
- **Don't**: a Snackbar for it: the message is gone in 3 seconds, and the market is still closed.

- Engagement or promotion ("ลองฟีเจอร์ใหม่"), and critical or emergency messages: a banner, or an [Alert](alert.md) when the user must answer. Some users need more time than a timed message gives (Base, Use cases; WCAG 2.2.1).
- A message the user has to act on to go on: an [Alert](alert.md). A Snackbar's action is a shortcut, never the only way (Carbon, Actionable toast: "ensure there are alternative routes").

## Anatomy

A Snackbar is a Container holding a leading glyph, the message and, with `Action=Button`, an action and Close (Base, Anatomy; Carbon, Toast and Actionable).

1. **Container**: the grey inverse surface, radius 16, Core's Floating shadow. Its height grows with the message, 24 a line.
2. **Status glyph**, or the **Loading indicator**: `Leading=Icon` or `Loading`; none at `Leading=None`.
3. **Message**: one, with no title. It wraps, with no line limit.
4. **Action**: one Tertiary Button, `Type=Inverse` (Hierarchy).
5. **Close**: with every action, since a Snackbar with an action doesn't time out.

## Placement

- **Phone** (up to 600 wide): top centre, flush under the status bar, 8 from each side, over the Navigation bar; it takes the width minus the 8 gutters (Base, Breakpoints: Narrow).
- **Wider than 600**: top centre, 16 below the Navigation bar (16 from the top edge when the screen has none), 320 to 540 wide (Base, Breakpoints: Wide, Min/max width).
- **Desktop web only** may move it to bottom centre, top left or right, or bottom left or right, 16 from the bar or screen edge; keep one position across an app (Base, Positioning overrides).
- **The bottom stays free** for the Tab bar, a Button dock and the keyboard: a screen never lifts a Snackbar over them. A Toast (v2's name for it) is this Snackbar, so it goes at the top too.

- **Do**: at the top, flush under the status bar, 8 from each side, over the Navigation bar.
- **Don't**: at the bottom, where the Button dock, the Tab bar and the keyboard sit.

## Leading and Status

- **`Leading=Icon`** with the `Status` the message reports: Success for something done, Error for something that failed, Warning for something done with a catch, Info for the rest (Carbon, Notification status). **`Leading=None`** where the message alone is clear, such as "ยกเลิกคำสั่งซื้อแล้ว" with its `เลิกทำ`. **`Leading=Loading`** while a task runs (Behaviour).
- **Grey only**: every Status is the same inverse surface and a white glyph. The glyph and the message carry the Status, never colour (Base, Color). A Status that needs colour is a banner's.
- Other glyphs, such as `trash-can` for a deletion, are the designer's text on the `Icon` layer, keeping the Status that sets the announcement.

## Action and Close

- **One action, or none** (Base, Button usage; Carbon, Actionable: only one action). Use it to undo what was just done (`เลิกทำ`), retry what failed (`ลองอีกครั้ง`), cancel a Loading task (`ยกเลิก`) or open the list it changed (`ดูรายการ`).
- **Never a button that only closes** ("ปิด", "ตกลง"): Close is already there with every action, and a Snackbar without one times out (Base, Best practices).
- **A shortcut, not the only way**: the screen keeps the way to what the action does (Carbon, Actionable toast).

- **Do**: an action that does something: undo, retry, view the list or cancel.
- **Don't**: a button that only closes it. Close is already there, and the timer does the rest.

- **An Error carries an action**, `Action=Button`, so it stays until the user acts and they can retry (Motion; Carbon, Content: "user actions are mandatory for error messages").

- **Do**: an Error carries the way on, ลองอีกครั้ง, and stays until the user acts.
- **Don't**: an Error with no action: it leaves on its timer, with nothing to retry.

## Behaviour

- **Over the content**: it sits over the screen and follows the user forward and back through navigation (Base, Behavior).
- **One at a time**: the next waits until the current one leaves (Base, Best practices).

- **Do**: one at a time: the next waits until this one leaves.
- **Don't**: stack them: they cover the screen, and the first is read over by the second.

- **Loading, then its outcome**: a Loading Snackbar stays while its task runs, and its outcome replaces it as soon as the task lands, the one case where a Snackbar doesn't wait (Base, Progress).

- **Leaves** on a swipe (phone), its action, Close or its timer (Base, Behavior). **Time on screen** is in Motion: 3 · 5 · 7 s for one, two and three lines with no action; never on a timer with one (Base, Motion and timing).
- **No haptic** from the Snackbar itself; an outcome's haptic is the Pattern's (Motion).

## Content

What the message and the action label say (Uber's rules in Thai).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Description text, specific | Name what the user just did | ส่งคำสั่งซื้อไม่สำเร็จ | ทำรายการไม่ได้ | The user knows which of their actions it is about without looking back (Base: be specific) |
| Description text, brief | One or two lines | บันทึกแผนแล้ว | ระบบได้บันทึกแผนการลงทุนของคุณเรียบร้อยแล้ว และคุณสามารถดูแผนได้ที่หน้าพอร์ต | A one-line message has 3 s on screen, a two-line one 5 s; past that it isn't read (Base: be brief) |
| Description text, declarative | It reports what happened: no question, no exclamation mark | ยกเลิกคำสั่งซื้อแล้ว | ยกเลิกคำสั่งซื้อสำเร็จแล้ว! | A Snackbar acknowledges, it doesn't ask or cheer (Base: declarative, don't exclaim) |
| Description text, end punctuation | No full stop at the end | เพิ่มกองทุนในรายการโปรดแล้ว | เพิ่มกองทุนในรายการโปรดแล้ว. | Thai has no full stop; two sentences are split by a space. Base's full stops on two sentences are for English copy |
| Action › Label Text | One or two words, a verb | เลิกทำ | ยกเลิกการทำรายการนี้ | A long label pushes the message into more lines and breaks the row at large text sizes (Base, Wrapping and truncation; Carbon: one or two words) |

- Uber's English rules for full stops and Carbon's sentence case don't carry to Thai.
