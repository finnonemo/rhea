# Toggletip

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A toggletip explains the one thing beside it, and stays open until the user closes it (Carbon: it "reveal[s] supplemental content when a user clicks a button and remains actively open until a user dismisses it"; Base: the Popover's informational type, which opens "on demand when the user triggers [it]"). The set is the trigger and its tip: a tap on the trigger opens the tip over the screen; a tap outside, the trigger again or Esc closes it. The tip is a white surface with a caret, a Title and a Description in its `Content` Slot, and an optional Footer with a Link and a Primary Button.

## When to use

- **A term or a rule the user may not know**, beside it: "ราคา NAV", "ยกเลิกคำสั่งได้ก่อน 11.00 น." (Base, Popover: informational popovers "teach users what a feature is"; Carbon, Overview).
- **A tip that leads on**: a Link to read more, or a Primary to close it, in its Footer (Carbon, When to use: "an interactive element must be placed within the open toggletip").
- **On a phone, wherever a web page would use a Tooltip** to explain something: a phone has no hover ([Tooltip](tooltip.md)).

## When not to use

**Toggletip or Tooltip.** Both are a tip with a caret on a trigger, and both have a Definition trigger. They differ in how they open and what they hold (Carbon, "Toggletips versus tooltips").

- **[Tooltip](tooltip.md)**: opens on hover or keyboard focus and closes when the pointer or focus leaves; **web and Mac only**; text only, nothing to press; a dark tip. It names an icon-only button, or defines a term in a few words.
- **Toggletip**: opens on a tap, a click, Enter or Space and stays until closed; **every platform**; may hold a Title, a Link and a Primary; a white tip.
- **A Definition term**: on the web, a few words with nothing to press take Tooltip's; a title, a Link, more than a line, or any phone takes Toggletip's.

- **Do**: on a phone, a tap on ⓘ opens a Toggletip, and it stays until the user closes it.
- **Don't**: a Tooltip on a phone: it waits for a hover the phone doesn't have.

- **What the user must read to finish the task**: on the page, never only in a tip, as Helper Text or a [Contextual banner](contextual-banner.md) (Carbon, When to not use: critical information; Base, Tooltip: "Don't use a tooltip to convey critical information").

- **Do**: the minimum the user must meet is on the page, in the field’s Helper Text.
- **Don't**: the minimum hidden behind ⓘ: the user finds it only after an error.

- **Long content**: a [Sheet](sheet.md), opened by the Footer's Link ("ดูอัตรา") (Base, Popover: "Is the UI content really long? … Dialog, Sheet"). A tip is a few lines.

- **Do**: two lines and a Link: “ดูอัตรา” opens the rest in a Sheet.
- **Don't**: a whole article in a tip: it covers half the screen and is hard to read.

- **A form, a menu, navigation or a choice**: a [Menu](menu.md), a [Select](select.md) or a [Sheet](sheet.md).
- **Feedback after an action**: a [Snackbar](snackbar.md). **An error**: the field's Helper Text or a [Contextual banner](contextual-banner.md) (Base, Popover's decision table).
- **A tip that opens on its own**, to introduce a feature: not Core. Base's instructional popovers and unprompted tooltips are left out.

## Anatomy

1. **Trigger** (`Type`): `Standard`, an ⓘ Icon button (`circle-info`); `Icon`, an Icon button with another glyph that the tip explains; `Definition`, an underlined term in running text.
2. **Caret**: points at the trigger's centre.
3. **Surface**: `Layer/layer-01`, a 1 `border-subtle` border, radius 12 and the Floating shadow, 288 wide.
4. **Content** (Slot): a Title and a Description by default; a Pattern may put Progress steps or a Link here.
5. **Footer** (`Footer`, on): a Link and a Primary Button, `_Toggletip actions`.

- **Do**: ⓘ beside the label it explains (Type=Standard).
- **Do**: a term underlined in running text (Type=Definition): a tap on the word opens it.

## Placement

- The set is its trigger: a Pattern places the `Toggletip` instance **where the trigger goes**, beside what it explains, and the tip overflows it **over the screen**, never pushing content down. The tip meets the trigger's 48 box, 12 from the ⓘ glyph, and its caret points at the trigger's centre (24 in at Start and End).
- **Alignment keeps the tip 16 or more from the screen's edges**: Start for a trigger near the left edge, End near the right, Center otherwise (Carbon, Alignment; Base, Pointer origin). Never cut off by the screen.
- **The tip never covers its trigger**, nor the words on either side of a Definition term (Carbon, Tooltip › Placement).

- **Do**: Bottom under a row near the top: the tip opens below its trigger.
- **Do**: Top near the bottom of the screen: the tip opens above its trigger.

- **Do**: a trigger near the right edge takes Alignment=End: the tip stays on the screen.
- **Don't**: Center at the edge: the tip runs off the screen.

- **One at a time**: opening a tip closes the one open (Base, Popover: "Show one at a time"; Base, Tooltip: "One tooltip at a time").

- **Do**: one tip open; the other ⓘ waits for its tap.
- **Don't**: two tips open: they cover each other and the page.

## Behaviour

- **Opens** on a tap or a click on the trigger, or Enter or Space while it has focus. Never on hover, and never on its own (Carbon; Base: "triggered by a user tap or click").
- **Stays open** until the user closes it: no timeout (Base, Popover: "remain open until dismissed").
- **Closes** on a tap outside it, a tap on the trigger again, Esc, or the Footer's Primary (Carbon, Mouse and Keyboard).
- Focus stays on the trigger; Tab moves into the tip's Link and Button, and out of the tip closes it.
- The trigger has no Skeleton or Disabled state of its own: a Pattern leaves the trigger out when there is nothing to explain.

## Content

- **Title** (optional): names the term or the question in a few words ("ราคา NAV คืออะไร"), no "?" or "!" (Base, Tooltip: "Never use a question mark or exclamation point"). Leave it off when the Description says it all.
- **Description**: says what the term means or what the rule is, in plain words, **not the label again** (Base, Tooltip: "Avoid simply labeling the UI"). About three lines; more goes behind the Footer's Link (When not to use). It wraps, never cut (Text styles).
- **Footer**: the Primary says the user has read it ("เข้าใจแล้ว"); the Link says where it goes ("ดูอัตรา").

- **Do**: the Description says what NAV is and when it is set.
- **Don't**: a Description that repeats the label: the user learns nothing they didn't see.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Name the term in a few words, no "?" or "!" | ราคา NAV คืออะไร | ราคา NAV คืออะไร?! | A tip is calm and functional; "?" and "!" add nothing to a heading (Base, Tooltip Content) |
| Description | Say what it means, not the label again | มูลค่าทรัพย์สินสุทธิต่อหน่วย คำนวณทุกสิ้นวันทำการ | ราคา NAV ของกองทุนนี้ | A tip that repeats the label teaches nothing (Base, Tooltip Content: "Avoid simply labeling the UI") |
