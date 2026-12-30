# Action Sheet

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Action Sheet is a short list of choices that rises from the bottom of the screen after the user starts an action, asking how to go on with it: leaving an unfinished order, discarding a draft, adding a document (HIG, Action sheets: "a modal view that presents choices related to an action people initiate"). It is modal: the screen behind is dimmed until the user picks a choice or Cancel. Each choice is a full-width Core [Button](button.md) in the `Actions` Slot, under a Title and an optional Message, with a Tertiary Cancel last. `iOS=False` is the Android and web bottom sheet on `Layer/layer-01`, the same tree and sizes (`iOS` handling). It interrupts, so use it sparingly (HIG; Base, Dialog: Use sparingly for critical tasks; Carbon, Modal: Overview).

## When to use

- **Choices about an action the user just started**, beyond yes or no: leaving an unfinished order (save it as a draft, or discard it), adding a document (take a photo, pick from the library, pick a file) (HIG, Best practices: Mail's cancel-a-draft; Carbon's maintainer note: an Action sheet for app-related choices).
- **Changes that would be lost**: closing a [Sheet](sheet.md) with unsaved changes, in any way, asks first in an Action Sheet ([Sheet](sheet.md); HIG asks it for a swipe).
- **The user starts it**: it follows a tap, never the app opening or a screen loading (Base, Dialog: Let users initiate; Carbon, Modal: Trigger, "not system generated"; HIG: people expect it "when they perform an action").

- **Do**: The user taps back on an unfinished order: the choices about leaving it come up in an Action Sheet.
- **Don't**: An Action Sheet the app opens by itself as the screen loads: the user did nothing that asks for a choice.

## When not to use

Which overlay to use, as [Alert](alert.md) and [Menu](menu.md) draw the line (HIG: Action sheets, Alerts, Menus; Base, Dialog versus sheet?).

| The screen needs | Use | Why |
| --- | --- | --- |
| choices about an action the user just started: save, discard, or keep going | **Action Sheet** | HIG: an action sheet, not an alert or a menu, for choices about an intentional action |
| one question or a confirmation, answered by two or three buttons, centred | [Alert](alert.md) | an alert asks one question; it doesn't offer a set of choices |
| actions or a view setting the user opens from a button (⋮, ⋯, sort) | [Menu](menu.md) | HIG: "people expect a menu to appear when they choose to reveal it" |
| a value a form keeps, or a filter | [Select](select.md) | the field shows the choice once the list closes |
| more than four choices, a list to search, a form or several steps | [Sheet](sheet.md), with [List items](list-item.md) or a [Search field](search-field.md) | HIG: avoid letting an action sheet scroll; Base: a sheet for more content |
| news the user only needs to see | [Snackbar](snackbar.md) | nothing to choose (Carbon, Modal versus notification) |

- **Do**: Actions the user opens from ⋮: a Menu, opened from its button.
- **Don't**: The same actions in an Action Sheet from ⋮: people expect a menu when they open one.

## Anatomy

An Action Sheet is a container with a Title, an optional Message, its choices and a Cancel (HIG; Carbon's `Action sheet`: header, rows, Cancel).

1. `Layer/layer-01`, radius 16, with the Floating shadow on `iOS=False`; 300 wide.
2. **Title**: what the choice is about (Content).
3. **Message**: optional (`Show message`), only where the Title and the action leave something out.
4. **Actions**: a Slot of Core Buttons, one per choice, full width.
5. **Cancel**: a Tertiary Button, last (`Show Cancel`, its label on the instance).

Both looks share the tree, the sizes and the Buttons; only the surface differs.

- **Do**: Android and web (iOS=False): layer-01, radius 16, the Floating shadow. Same parts, same sizes.

## Placement

- At **Compact width** it slides up from the **bottom edge** over the dimming, hugging its content, within the thumb's reach (Base, Dialog: narrow viewports place it at the bottom, "easier to reach with the thumb"). Never centred like an [Alert](alert.md).
- On **iPad** the same choices sit in a **popover anchored to the control** that opened them ([Popover](popover.md)), `Show Cancel` off, since a tap outside cancels (HIG, Pull-down buttons).
- A Pattern places it as a sibling layer over the whole screen. **One at a time**: a choice that needs another question closes the sheet first (Base, Dialog: Display one at a time).

- **Do**: At the bottom over the scrim, in reach of the thumb, Cancel last.
- **Don't**: Centred like an Alert: the choices sit out of the thumb's reach and read as one question.

## Choices

- **Two to four choices besides Cancel**, all in view: the sheet hugs its content and never scrolls (HIG: "Avoid letting an action sheet scroll"; watchOS: four buttons at most with Cancel; Base, Sheet: a fixed sheet hugs its content and doesn't scroll). More choices, or a list of items such as funds, go in a [Sheet](sheet.md) with [List items](list-item.md).
- **One Button per choice**, its label a verb for what happens (Content); an icon only through the Button's own `Leading Icon`, and then on every choice or none.

- **Do**: Two to four choices besides Cancel, all in view.
- **Don't**: Twelve funds in an Action Sheet: it runs past the screen and has to scroll. A long list is a Sheet with List items.

## Cancel and dismissal

- **Always a Cancel on a phone** (`Show Cancel` on), last and Tertiary: the way out the user can see (HIG: Cancel at the bottom; Base, Sheet and Dialog: an explicit text button is required, the overlay and Esc are supplemental). Its label may say what the user goes back to ("ซื้อต่อ", "แก้ไขต่อ") (Base: "Cancel" buttons have many names). `Show Cancel` goes off only in the iPad popover (Placement).
- **A tap on the scrim, a swipe down, Esc, Back and iOS's escape gesture are Cancel**: they close the sheet and do nothing. A choice closes the sheet as it runs.
- **No close X**: Cancel says what happens; an X doesn't (Base, Dialog: don't provide an X instead of a "cancel" button).

- **Do**: Cancel last, Tertiary: the way out the user can see.
- **Don't**: No Cancel on a phone: a tap on the scrim or a swipe is a way out the user has to know.

## Content

What the Title, the Message and the Buttons say. Uber Base has no Action sheet page and so no Content tab of its own.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | What the choice is about, short enough for one line; a question, since the user answers it | ทิ้งความเห็นนี้? | คุณต้องการทำอย่างไรกับความเห็นที่เขียนไว้แต่ยังไม่ได้ส่ง? | A long title is hard to read at a glance and may wrap or scroll (HIG: titles short enough for a single line; Base, Sheet: one sentence or phrase, "?" only where the user can answer) |
| Message | Only what the Title and the action leave out, usually what happens next; never the Title again | ความเห็นที่ลบแล้วจะกู้คืนไม่ได้ | คุณกำลังจะทิ้งความเห็นนี้ | The title and the action the user just took usually say enough (HIG: "Provide a message only if necessary"; Carbon: a description only when the purpose isn't clear) |
| Delete › Label Text, a choice | A verb for what happens, naming the thing it acts on | ลบความเห็น | ตกลง | "ตกลง" doesn't say which choice it is; the verb does (Carbon: active words, not Done or OK) |
| Cancel › Label Text, the way out | "ยกเลิก", or what the user goes back to when the Title is about cancelling | ทำรายการต่อ | ยกเลิก | Beside a choice that cancels, "ยกเลิก" could mean either button (Base: "Cancel" buttons have many names; [Alert](alert.md)'s Dismiss row) |

- HIG's and Base's capitalisation rules are English only: Thai has no case.
