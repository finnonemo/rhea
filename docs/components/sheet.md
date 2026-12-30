# Sheet

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A sheet is a surface over the screen for a scoped task tied to what is behind it: filters, a quick edit, a short form (HIG: "a scoped task that's closely related to their current context"; Base: two surfaces at once). It has a Header with its title, a Content slot, an optional Footer holding a [Button dock](button-dock.md), and a Grabber where it changes detent. On a phone it rises from the bottom; at Regular width it is centred. It closes back to the screen it came from.

## When to use

- Filters or settings that change the screen behind it (Base, Use cases).
- A quick edit of one item from a list, or a short form (Base; HIG).
- A task in a few steps, or content long enough to scroll (Base, Usage).
- Content that may open another dialog, such as a picker (Base; Base's "Dialog versus sheet?").

## When not to use

- A confirmation, a warning or a choice of two or three: an [Alert](alert.md) (Base's "Dialog versus sheet?"; Carbon's transactional and acknowledgment modals).

- **Do**: one question and two answers: an Alert.
- **Don't**: a sheet for one question: it covers half the screen for a yes or a no.

- A message that needs no answer: a [Snackbar](snackbar.md) or a [Banner](banner.md) (Carbon, Modal versus notification).
- A list of actions: an [Action Sheet](action-sheet.md) or a [Menu](menu.md). Top-level navigation: a [Tab Bar](tab-bar.md) or a [Sidebar](sidebar.md).
- A long or complex flow, or one the user repeats often: a full screen (HIG: "For complex or prolonged user flows, consider alternatives"; Carbon: a repeated task belongs on the page).

## Anatomy

1. **Dimming Layer**: over the screen behind; off on a non-modal sheet (`Show Dimming Layer`).
2. **Grabber**: drags the sheet between detents; a tap cycles them. Its target is 96 × 48 (Hit target).
3. **Header**: a Toolbar - Top with the title, and the way out: Close on the leading side on iOS, the X on the trailing side elsewhere (Dismissing).
4. **Content**: a slot; it scrolls.
5. **Footer**: a slot for a [Button dock](button-dock.md) (`Show Footer`); it stays put.

On `iOS=False` it is Uber's: full width, flush with the bottom, 16 on the top corners (`iOS` handling).

- Close on the leading side.
- Android and web (`iOS=False`): full width, flush with the bottom; the X on the trailing side.

## Placement

- **Compact width**: `Sheet - iPhone` rises from the **bottom edge** over the Dimming Layer: Medium inset 6 from the sides and the bottom on iOS, full width elsewhere; Large the full width, 62 from the top (Android 52, iPhone SE 20) (Base: narrow sheets anchor to the bottom; HIG).
- **Regular width** (iPad, web from LG): `Sheet - iPad`, **centred** over the dimming, `min(936, W − 96)` × `min(852, H − 96)` (HIG: page or form sheet). On the web the `Modal/Bottom sheet` and `Modal/Centred sheet` variables swap the two.
- A Pattern places it as a layer over the whole screen.

- **Do**: at Regular width (iPad, web from LG): Sheet - iPad, centred over the dimming.

- **One sheet at a time.** A step that needs another sheet closes this one first, and may open it again after (HIG, Best practices).

- **Do**: one sheet at a time; a next step replaces it.
- **Don't**: a sheet over a sheet: closing one no longer returns to the screen.

## Detents

- **Medium** for a few rows, where the screen should stay in view: filters, a choice of account (HIG: progressive disclosure; Base's middle snap point, its default).
- **Large** for a form, long content or something the user writes (HIG: compose sheets open at full height; Base's expanded snap point).
- **Large (Stacked)** on iOS only, for a sheet opened from a full-screen task.
- The Grabber shows wherever the user can move between detents; it is how VoiceOver users resize the sheet (HIG; Base).

- **Do**: Medium for a few rows: the screen stays in view above it.
- **Don't**: Large for three rows: the screen behind is hidden for nothing.

## Modal and non-modal

Modal is the default: the Dimming Layer covers the screen and the user finishes or closes the sheet first. Turn `Show Dimming Layer` off only when each change in the sheet acts on the screen behind and the user needs to see it, such as a chart's period (Base, Presentation; HIG: Notes' format sheet). A non-modal sheet keeps its X.

- **Do**: non-modal (no dimming) when each pick changes the screen behind, here the chart.
- **Don't**: non-modal for a form: a tap on the screen behind leaves it half done.

## Title

Always a title: it tells the user, and a screen reader, where they are (Base, Use a title: WCAG 2.4.2; Base, Content: never remove the sheet header). On iPhone it may take two lines, then …; put the words that tell sheets apart first. On iPad it is one line. What it says is under Content.

- **Do**: a title that names what the sheet holds.
- **Don't**: no title: the user can't tell what the sheet is for.

## Dismissing

- **Always an explicit way out**: an X or Close in the Header, or Cancel in the Footer. A swipe down, a tap on the dimming and Esc close it too, but only as extras: some users never find them (Base, Dismissal).
- **Unsaved changes**: a sheet with unsaved changes always asks before it closes, on every platform and whichever way the user leaves: X or Close, Cancel, a swipe down, Esc, Back or a tap on the dimming. It asks with an [Action Sheet](action-sheet.md): discard the changes, or stay. With nothing changed it closes at once.
- Done is always paired with Close, or with Back on a later step, and never all three (HIG, iOS). On `iOS=False`, the X on the trailing side (Base: dismiss X on the right) and the action in the Footer.

- **Do**: an X in the Header closes the sheet, and asks first when there are unsaved changes.
- **Don't**: no X and no Cancel: only a swipe or a tap on the dimming closes it.

- **Do**: iOS: Close on the leading side, Done on the trailing side, so saving isn't the only way out.
- **Don't**: Done alone: saving looks like the only way out.

## Long content

The Header and the Footer stay put and only the Content scrolls; the sheet's actions go in the Footer, never at the end of the Content. Content never scrolls sideways (Carbon, Overflow content; Base: the header docks when the content scrolls).

- **Do**: the Header and the Footer stay put; only the content scrolls.
- **Don't**: the action at the end of the content: the user has to scroll to find it.

## Validation and loading

- **Check before the sheet closes.** When the Primary finds a field wrong, the sheet stays open and the field goes to Error, its message under it, saying what to fix. Check a field when the user leaves it, never before they have typed (Carbon, Validation; [Text field](text-field.md)). A failure that isn't one field's goes in a [Banner](banner.md) at the top of the Content (Carbon: an inline notification).
- **A short wait** shows Loading on the Primary; a long one covers the Content with a loading state and disables the Primary (Carbon, Loading).

- **Do**: the sheet stays open, the field in Error, its message under it.
- **Don't**: every field in Error as the sheet opens, before the user has typed.

## Content

- **Title**: what the sheet holds, in a few words: a directive ("เลือกบัญชีรับเงิน"), a status, or a confirmation. Where a button opened it, its label ("ตัวกรอง" opens "ตัวกรองกองทุน") (Carbon, Title). No final punctuation: "…" only while something is in progress, "?" only for a question the sheet answers (Base, Content).
- **Subtitle**: only where the title and the task don't say enough; one phrase, no final punctuation (Carbon, Modal description; Base).
- **Content**: only the fields and text the task needs (Carbon, Body content).
- **Buttons**: a verb for what happens, "บันทึก", "ดูผลลัพธ์", not "ตกลง" (Carbon, Buttons; [Button](button.md)).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Names what the sheet holds, in a few words | ตัวกรองกองทุน | กรุณาเลือกตัวกรองที่ท่านต้องการใช้กับรายการกองทุน | The title tells sheets apart and orients a screen reader user; a sentence is cut at two lines (Base, Content) |
| Title | "…" only while something is in progress | กำลังค้นหากองทุน… | ตัวกรองกองทุน… | An ellipsis says the app is working; on a plain title it reads as unfinished (Base, Content) |
