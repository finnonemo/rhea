# Progress circle

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A progress circle tells the user that something is under way and they should wait (Carbon: it "provides visual feedback indicating a process or action is in progress"; Base: a rotating circle "that indicates the status or state of completion for a process"). While the app can't tell how long it will take, a quarter arc turns (`Progress=Indeterminate`); once it knows the amount, the arc fills the ring clockwise (`Progress` 0% to 100%, Stacked only). A Label under the ring (`Layout=Stacked`) or beside it (`Layout=Inline`) says what the app is doing, and on Inline the same line says how it ended (`Status` Success or Error). It isn't interactive.

## When to use

- **A wait on a surface with nothing to show yet**: a screen, a Sheet or an image whose content is on its way, while the app fetches it or works something out (Carbon, Loading › When to use; Base, Usage: loading content, payment processing).
- **A short action's status line**: "Saving…" under a form, then "Saved", or what failed (`Layout=Inline`; Carbon, Inline loading: create, update or delete, or refreshing a small piece of data).
- **An amount, where the app knows it**: an upload of a known size centred in a Sheet fills the ring. Use the amount whenever the app knows it (Base, "Do: Clear and measurable progress"; HIG: "When possible, use a determinate progress indicator").
- **Any wait the user notices**: no lower time limit.

- **Do**: An upload of a known size: the ring fills, and the user sees how far it has come.
- **Don't**: A spinning ring for an upload the app can measure: the user can’t tell how long is left.

## When not to use

**Progress bar, Progress circle, Progress steps or Allocation bar.** All four show part of a whole; they differ in what the whole is and where they sit (Progress bar's split, restated here from [Progress bar](progress-bar.md)):

- **[Progress bar](progress-bar.md)**: one task or one amount, in a row as wide as a bar, under its label or flush on an edge.
- **Progress circle**: a wait centred on the surface it stands for (a whole screen with nothing to show yet, a Sheet, an image), or a short wait in little width (`Size=Small`, a list's load-more). Base: "bars on the edges, circles in the center"; a circle suits little horizontal space.
- **[Progress steps](progress-steps.md)**: named steps the user should see one by one (an order's status, a flow's steps).
- **[Allocation bar](allocation-bar.md)**: a whole split into parts (a portfolio's assets), in the Charts Extension.

- **Do**: One file’s download, under its row: a bar, as wide as the row.
- **Don't**: A large circle under one row: it reads as the whole screen loading.

- **Content whose shape is known**: a Skeleton, never a spinner over the whole screen when a Skeleton can show the layout (Carbon: "For full-screen loads, skeleton states are preferred", and "use skeleton states" for content shown bit by bit).

- **Do**: A list whose rows are on their way: Skeleton rows show the shape to come.
- **Don't**: A spinner where the rows’ shape is known: the screen jumps when they arrive.

- **Do**: The Button that started it shows the wait, and can’t be tapped twice.
- **Don't**: A circle beside the Button: the wait is shown apart from what started it.

- **A wait the user must act in**: a step that needs the user is a form, a Progress steps flow or a message, not a spinner (Carbon: not "if user interaction is required to proceed").
- **On a coloured fill** (a Snackbar, a filled Button): `_Loading`, whose track is drawn for colour (The boundary).

## Anatomy

1. **Ring**: a **Track**, the full circle, and an **Indicator**, a quarter arc that turns, or the share done from 12 o'clock, clockwise (Base: "Clockwise for progress").
2. **Status glyph** (Inline only): `circle-check` at Success, `circle-exclamation` at Error, in the ring's place.
3. **Label** (`Label`, on; `Label text`): what the app is doing, under the ring (Stacked) or beside it (Inline). Off only where the place says it already: a list's load-more, a card's own wait (Carbon, Inline loading › Modifiers: the icon alone "if an inline loading icon can gain context"). With it off, the host passes an accessible name.

## Placement

- **A whole screen**: centred both ways in the Content Area, between the Toolbar and the tab bar or dock, only where a Skeleton can't show the layout.
- **A Sheet**: the middle of the Sheet; **an image**: on that image.
- **A list's load-more**: centred at the list's end, `Size=Small`, `Label` off.
- **A status line** (`Layout=Inline`): under the form or beside the row it reports on, in the place of what it replaces, with the same alignment (Carbon, Inline loading › Placement).
- An action's wait in a Button or a field is `_Loading`, not this set. The Pill (a countdown) keeps its label inside it.

- **Do**: Centred in the screen: the whole screen is loading.
- **Do**: Centred in the Sheet: only the Sheet’s content is loading.

- **Do**: The next rows load: a small circle, no label, centred at the list’s end.
- **Don't**: The whole list swapped for a large circle while only more rows load: the user loses their place.

- **One circle for the whole wait**, and **one shape for one kind of wait** (Base, "Indicate the whole, not every part" and "Pick one shape and stick to it"; Carbon: "Refrain from using multiple loading indicators simultaneously"; HIG: "Don't switch from the circular style to the bar style").

- **Do**: One circle for the screen’s one wait.
- **Caution**: A circle in every card: the same wait spins in three places.

## Behaviour

- **It shows while the work runs and goes when it ends** (Base; HIG: progress indicators are transient). The content, an Empty state, a success message or the error takes its place (Base, States). On Inline, the same line turns to Success or Error (Carbon, Inline loading › States); Success may stay, or go after a moment when the host moves on (Carbon: 1.5 seconds); Error stays and says what to do.
- **Never left turning**: a wait that failed shows the error, not a spinner that never stops.
- **Spin, then the amount**: a wait that first has to work out its size starts Indeterminate and becomes the same ring, filling, once the amount is known (Base, "Indeterminate to determinate"; HIG). The ring fills at the task's pace and never goes back; even out the pace of a long task (Base; HIG).
- **Keep it moving**: the arc never stops while the work runs, so the app doesn't seem frozen (Base; HIG). Under Reduce Motion it keeps turning (Motion).
- **What it waits on can't be used twice**: the Button that started an Inline wait is disabled until it ends (Carbon, Interactions); what the wait doesn't touch stays usable.
- **Stopping**: where stopping does no harm, a Pattern adds a Cancel; where it loses work, the Pattern asks first (HIG). Not the set's.

- **Do**: While it saves: a line under the form says what it is doing.
- **Do**: When it’s done: the same line says it’s saved.

- **Do**: The save failed: the line says so, and what to do.
- **Don't**: The save failed, but the circle keeps turning: the user waits for nothing.

- **Do**: First, while the app works out the size: the ring spins, and says what it is doing.
- **Do**: Then, once the size is known: the same ring fills.

## Content

- **Say what is happening**, in a few words, with "กำลัง…" ("กำลังตรวจสอบข้อมูลของคุณ…", "กำลังส่งคำสั่งซื้อ…"), never a vague "กำลังโหลด…" or "กำลังดำเนินการ…" (Base: "Matching with a driver..." not "Loading..."; HIG: "Avoid vague terms like loading").
- **Short, on one line** at the default text size (Base: "Labels must be very short and not wrap"). The Label still wraps at large text sizes and is never cut (Text styles).
- **No number while the length is unknown** (Base: "Don't include numbers"). When the wait runs long, change the Label: say so and thank the user ("ใช้เวลานานกว่าปกติ ขอบคุณที่รอ") (Base, "If the process is stalled, escalate"; HIG).
- **An amount**: a percent ("อัปโหลดแล้ว 50%") or a count in words ("ส่งแล้ว 2 จาก 4 ไฟล์"), **never a slash** (Base, Content).
- **Success and Error text** (Inline): what happened ("บันทึกแล้ว"), and for an error, what to do ("บันทึกไม่สำเร็จ ลองอีกครั้ง") (Carbon, Inline loading › Content).

- **Do**: The label says what the app is doing: the user knows what they wait for.
- **Don't**: “Loading…” says nothing: the user can’t tell what the wait is for.

- **Do**: The wait runs long: a new line says so, and thanks the user.
- **Don't**: A time the app can’t know: when it passes, the user stops trusting it.

- **Do**: “2 จาก 4”: a screen reader reads it as it is written.
- **Don't**: “2/4”: a screen reader reads the slash, or skips it.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | Say what the app is doing | กำลังตรวจสอบข้อมูลของคุณ… | กำลังโหลด… | The user should know what they wait for (Base, Content; HIG: avoid vague terms like loading) |
| Label | An amount in words, never a slash | ส่งแล้ว 2 จาก 4 ไฟล์ | ส่งแล้ว 2/4 | Screen readers don't read the slash (Base, Content) |
