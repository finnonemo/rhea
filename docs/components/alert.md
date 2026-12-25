# Alert

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Alert is a small window centred over the screen that stops the user to ask one question or confirm one action, with two or three buttons (HIG, Alerts; Carbon, Modal; Base, Dialog). It is modal: the screen behind is dimmed and can't be used until the user answers. `iOS=False` is the Android and web dialog, the same tree on `Layer/layer-01` (`iOS` handling). Because it interrupts, use it sparingly: an alert that comes too often teaches people to dismiss it unread (HIG; Base, Use sparingly).

## When to use

- **Confirm an action the user started** that is uncommon and can't be undone, saying what happens: removing a bank account, stopping a plan (HIG; Carbon, Confirm a user decision; Base, Confirmations).
- **Ask what the system needs to go on**, such as a name for a new portfolio, in one short step (Carbon, Require an immediate response).
- **Tell the user something critical about their task right now** that they must act on or acknowledge: an account locked after too many PIN tries (Carbon, Notify the user of urgent information; Base, Alerts and errors).
- The user starts it: an alert follows a tap, not the app opening. An alert the system raises is only for a condition the user must know about now (Base, Let users initiate; Carbon, Trigger; HIG: avoid an alert when the app starts).

- **Do**: confirm an action the user takes rarely and can't undo.
- **Don't**: an alert for a common action the user can undo: act at once and offer Undo in a Snackbar.

## When not to use

Which overlay to use (HIG: Alerts, Action sheets; Base, Dialog versus sheet?):

| The screen needs | Use | Why |
| --- | --- | --- |
| one question, a confirmation, or a critical message, with 2–3 buttons | **Alert** | short, centred, needs an answer |
| choices that follow an action the user just took ("ออกจากหน้านี้?": บันทึกเป็นร่าง, ทิ้ง, ยกเลิก) | [Action Sheet](action-sheet.md) | HIG: an action sheet, not an alert, for choices about an intentional action; it rises from the bottom |
| a form, more than a short paragraph, scrolling, several steps, or the screen behind kept in view | [Sheet](sheet.md) (`Sheet - iPad` at Regular width) | Base: a sheet for more content, for referencing the surface behind and for several steps |
| news the user only needs to see: saved, sent, copied | [Snackbar](snackbar.md) | HIG: avoid an alert that is informative but not actionable; Carbon: a toast for non-critical messages |
| a condition of the page that stays until fixed, such as a form to correct | a [Banner](banner.md) on the page | HIG: an indicator people can choose to learn more |
| a condition of the whole app, such as no connection | nothing in Core: not a banner ([In-line banner](banner.md)) | Base's System banner, which Core doesn't have |
| a list of actions from a button | [Menu](menu.md) | an alert isn't a menu |

- **Do**: a Snackbar for news the user only needs to see.
- **Don't**: an alert that asks nothing: it stops the user for news they can't act on.

- **Do**: choices that follow an action the user started go in an Action Sheet, from the bottom.
- **Don't**: the same choices in an Alert: an Alert asks one question, it doesn't offer a menu.

## Anatomy

An Alert is a container with a Title, an optional Message, up to two Text fields and its actions (HIG, Anatomy; Carbon: header, body, footer; Base: heading, content, button dock).

1. 300 wide on every screen.
2. **Title**: required. What the alert asks or says (Content).
3. **Message**: optional (`Show Message`). Only what the Title leaves out.
4. **Text fields**: optional (`Show Text Field`, `Second Field`): Core [Text field](text-field.md)s, only when the answer is typed.
5. **Actions**: a [Button dock](button-dock.md), Side-by-Side or Stacked (`Button Layout`).

## Placement

- **Centred** on the screen, both looks, over the `Miscellaneous/overlay` scrim, at every width: iPhone, iPad, Android and web (at Regular width, centred in the `Screen`). Never at the bottom of the screen and never inset like a Sheet.
- A Pattern places it as a sibling layer over the whole screen. The scrim covers everything behind, the navigation bars too.
- **One at a time.** Don't open an alert from an alert; close the first before the next (Text fields and errors; Base, Display one at a time).

- **Do**: centred over the scrim, on every screen and in both looks.
- **Don't**: at the bottom like a Sheet: an Alert sits centred, never docked or inset.

## Actions

- **Two or three.** Two opposing answers side by side: the Dismiss leading, the Preferred trailing (HIG; Carbon, Two buttons; Base, Confirmations). A third action, an `Other`, goes Stacked: Other, Preferred, then Dismiss, the dock's order (Base's button dock). More than three is an [Action Sheet](action-sheet.md) (HIG: up to three buttons).
- **Stacked when a label won't fit.** Side by side, each button has 82 for its label; two labels that don't fit go Stacked, and at large text sizes iOS stacks them itself.
- **Acknowledgment**: when the user only needs to acknowledge, the alert has one button, "ตกลง", and no Dismiss: two buttons that do the same read as a choice (Base, Acknowledgment and dismiss; Carbon, Acknowledgment modal; HIG: "OK" only in an alert that informs).
- **Loading**: while the Preferred's action runs, the Preferred shows Button's `State=Loading` and the alert stays open; it closes when the action is done (Carbon, Loading).

- **Do**: Stacked when a label won't fit half the width, or for a third action.
- **Don't**: side by side with long labels: they wrap in narrow columns.

## Dismissal

- **Always an explicit way out**: the Tertiary Dismiss, or in an acknowledgment the one "ตกลง" (Base, Dismissal: a text button is required). The Preferred answers and closes the alert.
- **Esc, Back and iOS's escape gesture are the Dismiss**: they close the alert without doing anything (HIG, Provide alternative ways to cancel; Carbon; Base, supplemental dismissal).
- **A tap on the scrim does nothing**: an alert needs an answer (Base: turn off overlay dismissal for critical decisions).
- **No close X**: an alert always has a labelled Dismiss, and the X doesn't say whether anything is saved (Base, Don't provide an X instead of a "cancel" button).

## Text fields and errors

- **A field only when the answer is typed** and it resolves the situation, such as a portfolio's name or a password (HIG; Base, Configuration). Up to two; more is a [Sheet](sheet.md).
- **Validate inside the alert**: when the Preferred is tapped and an entry is wrong, the alert stays open and the field shows its Error state with a message saying what to do (Carbon, Validation; Base, Validate inline). Never a second alert to report it.

- **Do**: show the error in the field, inside the alert, so the user fixes it there.
- **Don't**: a second alert over the first: one alert at a time.

## Content

What the Title, the Message and the buttons say. Be direct and neutral, and don't hide how serious a problem is (HIG).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | A question that leads with the action to confirm, or what happened; never "คุณแน่ใจหรือไม่?" | ลบบัญชีธนาคารนี้? | คุณแน่ใจหรือไม่? | The Title alone tells the user what they answer; "Are you sure?" says nothing (Base; HIG: a title that describes the situation, not "Error") |
| Message | Only what the Title leaves out, usually what will happen; never the Title again | กสิกรไทย •• 1234 จะไม่ใช้รับเงินอีก | คุณกำลังจะลบบัญชีธนาคารนี้ | A message that repeats the Title is one more line to read before answering (Base; HIG: informative text only if it adds value) |
| Actions › Primary › Label, the Preferred | A verb for what happens, one or two words, matching the Title | ลบบัญชี | ตกลง | "ตกลง" can mean "do it" or "I understand"; the verb says which (HIG; Carbon: avoid Done or OK) |
| Actions › Secondary › Label, the Dismiss | "ยกเลิก", or what is kept when the alert is about cancelling something | เก็บแผนไว้ | ยกเลิก | Beside a Preferred that cancels, "ยกเลิก" could mean either button (Base: don't use Cancel when the dialog is about cancelling) |

- Base's and HIG's capitalisation rules are English only: Thai has no case.
- Don't explain the buttons in the Message: if the Title and the labels are clear, they say it (HIG).
