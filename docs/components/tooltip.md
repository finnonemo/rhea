# Tooltip

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A tooltip is a short, dark label that appears when the pointer rests on a control or the keyboard reaches it, and goes when they leave (Carbon: "additional information on hover or focus … nonessential guidance"). Core draws two kinds, the set's `Type`: **Icon**, which names an icon-only button, and **Definition**, which defines a term marked with a dotted underline. It holds text only, never anything to press. Web and Mac only: a phone has no hover.

## When to use

- **Name an icon-only button** on the web, in one or two words, where the glyph alone may not say what it does (Carbon, When to use: "names of controls … that lack visual labels"; Base, Usage: label icon-only buttons, web only). `Type=Icon`.

- **Do**: An icon-only button, named in one or two words when the pointer rests on it or the keyboard reaches it.

- **Define a term** in running text, a label or a table header, where an ⓘ would clutter the line (Carbon, Definition tooltip). `Type=Definition`; the term takes a dotted underline.

- **Do**: A term defined where it stands: a dotted underline, the definition on hover or focus.
- **Don't**: An ⓘ that explains opens on a tap and stays: that is a Toggletip, not a Tooltip.

## When not to use

**Tooltip or [Toggletip](toggletip.md)** (Carbon, Tooltips versus toggletips).

|  | Tooltip | Toggletip |
| --- | --- | --- |
| Opens | on hover or keyboard focus | on a click, a tap or Enter |
| Closes | when the pointer or focus leaves, or on Esc | when closed: a tap outside, its button, or Esc |
| Holds | a few words, nothing to press | a title, a description, and a Link or a Button |
| Trigger | an icon-only button, or a term | an ⓘ beside what it explains, or a term |
| A Definition term | on the web, a few words with nothing to press | a title, a Link, more than a line, or any phone |
| Platforms | web and Mac | every platform, touch included |

- **Anything to press**, a link or a button: a [Toggletip](toggletip.md). A tooltip takes no focus, so what is in it can't be reached (Carbon, When not to use: "Include interactive elements").

- **Do**: A link or a button to press: a Toggletip, which opens on a click and keeps focus in reach.
- **Don't**: A tip that sends people somewhere else: it holds nothing to press, and it closes when the pointer leaves.

- **What people need to finish the task**, such as a minimum or a required format: helper text that is always on the page, such as a [Text field](text-field.md)'s (Carbon, When not to use: "Provide critical information"; Base, Content: nothing crucial or legal).

- **Do**: What people need to finish the task, such as a minimum, stays on the page as helper text.
- **Don't**: The minimum hidden in a tip: it is gone the moment the pointer moves to the field.

- **A status or feedback** after an action: a [Snackbar](snackbar.md), or a field's helper text for an error (Base, Disclosure and Content: no status updates or feedback).

- **Do**: What just happened: a Snackbar, which shows without a hover and leaves on its own.
- **Don't**: A status in a tip: people only see it if the pointer happens to rest on the button.

- **On a phone** (iOS or Android): a labelled [Button](button.md), or a [Toggletip](toggletip.md) for an explanation. Nothing hovers, so the tip never opens (Base: icon labels and overflow text are web only, "a Labeled Button instead" on mobile). iPad with a pointer uses the system's tooltip.

- **Do**: On a phone there is no hover: a Toggletip opens on a tap and stays until it is closed.
- **Don't**: A Tooltip on a phone: nothing hovers, so the tip never opens. Name the button with a label, or use a Toggletip.

## Anatomy

1. **Trigger**: the `Icon` (an Icon button, Tertiary · Default · Small) or the `Definition` term with its dotted underline.
2. **Caret**: points at the trigger's centre; the shared `_Toggletip caret`, Style Inverse.
3. **Container**: the dark surface (`background-inverse`), radius 8, with the Label in `text-inverse`.

## Placement

- **Web and Mac only.** A screen on iOS or Android never places a Tooltip (When not to use).
- **Centred on its trigger by default**; at a screen's edge, `Alignment` Start or End so the tip opens toward the room and stays **16 or more from the edge**; a tip that would leave the screen takes the opposite `Position`. It never runs off the screen or behind other content (Carbon, Alignment and Placement; Base, Spec: margins).

- **Do**: At the screen's edge, End: the tip opens toward the room and stays 16 or more from the edge.
- **Don't**: Center at the screen's edge: the tip runs off the screen and its words are cut.

- **One at a time**: opening a second tip closes the first (Base, One tooltip at a time).

- **Do**: One tip at a time: opening the next one closes the last.
- **Don't**: Two tips open together: they cover each other and the page.

- **A definition in running text opens Top or Bottom**, leaving the words before and after the term in view; `Left` and `Right` are for a term with nothing beside it, such as a table's header (Carbon, Placement: "do not obstruct words to the left and right of the trigger word").

- **Do**: Top or Bottom: the definition leaves the words before and after the term in view.
- **Don't**: Beside the term in running text: the definition covers the rest of the sentence.

## Behaviour

- **Opens** after 100 ms of hover, and at once when the keyboard's focus reaches the trigger; **closes** 300 ms after the pointer leaves both the trigger and the tip, and at once on blur or **Esc** (Carbon, Interactions; Motion). The pointer can move onto the tip without it closing (WCAG 1.4.13, Base's Dismissal).
- A Definition opens on hover or focus only; a term that needs a click to read is a [Toggletip](toggletip.md)'s `Definition` (Carbon lets a definition open on a click; Core leaves that to Toggletip).
- It never opens on its own: no tip on a timer, no Close button (Base's unprompted tooltips are left out).

## Content

- **An icon's name**: one or two words, what the button does ("ค้นหากองทุน", "ตั้งค่า") (Carbon: "a concise one- or two-word description").
- **A definition**: a short phrase or sentence; one or two lines, three at most for a long one; it wraps, never cut (Base, Wrapping and truncation; Text styles).
- **Punctuation**: no full stop on one sentence, never `?` or `!` (Base, Punctuation). Thai takes no full stop anyway.
- **Nothing crucial**: nothing legal or that people need to finish the task (Base, Content; Carbon, When not to use).

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | An icon's name in one or two words: what it does | ค้นหากองทุน | กดปุ่มนี้เพื่อค้นหากองทุนที่คุณสนใจ | A tip read in a glance; a sentence repeats what pressing the button shows (Carbon, Content) |
| Label | No `?` or `!`, no full stop on one sentence | ตั้งค่าการแจ้งเตือน | ตั้งค่าการแจ้งเตือนได้ที่นี่! | A tip is directive and calm: a `!` shouts for a label read in passing (Base, Punctuation) |
