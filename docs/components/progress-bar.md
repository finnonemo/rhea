# Progress bar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A progress bar shows how far a task has come: a track that fills from the leading edge as the task runs (Carbon: it "provides feedback on the status and duration of a process"; Base: "a graphical representation of progress over time"). It shows an amount (`Progress` 0% to 100%) or, while the amount is not known yet, a moving segment (`Indeterminate`). A Label names the task, a Value gives the amount, and a line under the track says what is happening, or how it ended (`Status` Success or Error). It isn't interactive.

## When to use

- **A task that takes a while and can be measured**: an upload, a download, a report being made, an order being sent (Carbon, When to use; Base, Determinate). Use the amount whenever the app knows it (Base: "Do use a determinate progress bar … when indicating known and measurable progress"; HIG: "When possible, use a determinate progress indicator").
- **Progress toward a goal**: a savings goal, a count of documents ("฿10,000 จาก ฿20,000", "2 จาก 4") (Base, Content: "Track progress toward a goal"). It may hold still between visits (Base, Behavior). Carbon leaves goals and storage out; Base's rule is taken.
- **A labelled wait whose length isn't known yet**, over about 5 seconds, in a row as wide as a bar: `Progress=Indeterminate` (Carbon: under 5 seconds is a loading indicator).

- **Do**: An upload of a known size: the bar fills, and the user sees how far it has come.
- **Don't**: Indeterminate for an amount the app knows: the user can't tell how long is left.

## When not to use

**Progress bar, Progress circle, Progress steps or Allocation bar.** All four show part of a whole; they differ in what the whole is and where they sit:

- **Progress bar**: one task or one amount, in a row as wide as a bar, under its label or flush on an edge.
- **[Progress circle](progress-circle.md)**: a wait centred on the surface it stands for (a whole screen with nothing to show yet, a Sheet, an image), or a short wait in little width (`Size=Small`, a list's load-more). Base: "bars on the edges, circles in the center"; a circle suits little horizontal space.
- **[Progress steps](progress-steps.md)**: named steps the user should see one by one (an order's status, a flow's steps). A bar only counts them.
- **[Allocation bar](allocation-bar.md)**: a whole split into parts (a portfolio's assets).

- **Do**: A wait for a whole screen with nothing yet to show: a Progress circle, centred.
- **Don't**: A bar in the middle of an empty screen: a bar belongs on an edge or under its label.

- **Do**: An order's named steps: Progress steps show which are done and which comes next.
- **Don't**: The same steps as a bar: the user sees how far, but not which step the order is at.

- **Do**: One amount toward one goal: how much is saved, and how much is left.
- **Don't**: A portfolio split as three bars: each reads as a task. A split of a whole is an Allocation bar.

- **Do**: A list whose rows are on their way: Skeleton rows show the shape to come.
- **Don't**: A loading bar over an empty list: the screen jumps when the rows arrive.

## Anatomy

1. **Label** (`Label`, on; `Label text`): names the task, above the track. Off only where the host names it: a flush bar, or a bar under a Tile's title.
2. **Value** (`Value text`): the amount, at the row's end; hidden at Indeterminate.
3. **Status glyph**: `circle-check` at Success, `circle-exclamation` at Error.
4. **Track** and **Indicator**: the indicator fills from the leading edge, its length the share done; at Indeterminate a **Segment** moves along the track.
5. **Message** (`Helper`, on at Active): `Helper text` at Active, `Success text` or `Error text` at the end.

## Placement

- **Inline**, under its label in the content, in a Tile or under a List item: one task or amount. The default. Inside a Tile, `Label` is off when the Tile's title names it.
- **Flush on an edge**, `Label` off: on the screen's top edge under the Toolbar, the whole page is loading; on a Sheet header's bottom edge, that Sheet's content; on a card's or an image's edge, that card or image. These are a Pattern's: the set has no edge variant.
- **Width**: the bar fills the container it is in, inside the 16 inset on a phone (Base, Breakpoints); at Regular width it keeps to the content column (Carbon: six columns at most).
- `Alignment`: `Default` on a page, in a card or a Sheet; `Indent` only in a container whose edges the bar meets; `Inline` in a dense row such as a table's (Carbon, Text alignment).

- **Do**: Flush under the Toolbar, no label: the whole page is loading.
- **Do**: Under its label in the content: one task, this upload.

- **One shape for one kind of wait**, and **one bar for the whole, not one for every part** (Base, "Pick one shape and stick to it", "Indicate the whole, not every part"; HIG: "Don't switch from the circular style to the bar style").

- **Do**: Two files, one bar for the whole upload: one shape, and one place to look.
- **Don't**: A bar for one file and a circle for the next: the same wait in two shapes.

## Behaviour

- **Determinate fills, and never goes back**: the indicator moves at the task's pace, from 0% to 100%, and never decreases or resets (Carbon). Even out the pace of a long task so it doesn't seem stuck (Base; HIG).
- **Indeterminate, then the amount**: a task that first has to work out its size starts Indeterminate and becomes the same bar, filling, once the amount is known (Base; Carbon, Transitions; HIG). The Label stays; the Helper text says what is happening.
- **How it ends**: Success fills the bar green with `circle-check` and its message; Error fills it red with `circle-exclamation` and says what to do (Carbon, Statuses). Never leave a failed task at its last amount. The bar may then stay as a record, or go and let the content, a message or the error take its place (Base, Behavior; Carbon).
- **The rest stays usable**: what the task doesn't touch stays usable while the bar runs; inside a container, only the part the task affects waits (Carbon, Interactions).
- **Stopping**: where stopping does no harm, a Pattern adds a Cancel beside it; where it loses work, the Pattern asks first (HIG). Not the set's.

- **Do**: The upload failed: the bar turns red, fills, and says what to do.
- **Don't**: A failed upload left at 75%: the user waits for a bar that will never fill.

- **Do**: First, while the app works out the size: Indeterminate, with what it is doing.
- **Do**: Then, once the size is known: the same bar fills, and the label stays.

## Content

- **Label**: says what the task is, in a few words ("ดาวน์โหลดรายงานภาษี", "กำลังส่งคำสั่งซื้อ…"), never a vague "กำลังโหลด…" (Base, "Explain why"; HIG). It wraps, never cut (Text styles). It doesn't change while the bar runs (Carbon); what changes goes in the Helper text.
- **Value**: a percent ("50%"), a count or an amount in words: "2 จาก 4", "฿10,000 จาก ฿20,000", **never a slash** (Base, Content: screen readers don't read "/").
- **Helper text**: what is happening now ("กำลังเตรียมไฟล์…", "1.2 จาก 4.8 MB"), a time to finish where the app knows it ("เสร็จภายใน 2 นาที"), or a calmer line when the wait runs long ("ยังทำงานอยู่ ขอบคุณที่รอ") (Base). At Indeterminate it holds no number (Base, "Don't include numbers").
- **Success and Error text**: what happened, and for an error, what to do ("อัปโหลดไม่สำเร็จ ลองอีกครั้ง") (Carbon: an error must say the problem in its message).

- **Do**: The label says what the app is doing: the user knows what they wait for.
- **Don't**: “Loading…” says nothing: the user can’t tell what the wait is for.

- **Do**: “2 จาก 4”: a screen reader reads it as it is written.
- **Don't**: “2/4”: a screen reader reads the slash, or skips it.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | Say what the task is, in a few words | อัปโหลดบัตรประชาชน | กำลังโหลด… | The user should know what they wait for (Base, Explain why; HIG: avoid vague terms like loading) |
| Value | A count in words, never a slash | 2 จาก 4 | 2/4 | Screen readers don't read the slash (Base, Content) |
