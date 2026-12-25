# Progress steps

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

Progress steps show a process as a row or a column of named steps: which are done, which one is under way, and how many are left (Carbon: it "guides users through any linear, multistep task"; Base: "a series of milestones"). Each step is a `_Progress step` with a marker, a Step label and, where there is room, an Optional label; its `State` says where the process stands. It isn't interactive.

## When to use

- **A process with three steps or more, in a fixed order** (Base, Anatomy: "At least 3 steps"; Carbon, When to use):
  - **an order's or a request's status**: an order, a transfer, a document under review, with a date or an expected time on each step.
  - **a flow the user works through**: signup, opening an account, checkout, onboarding (Base, Usage; Carbon: long forms, checkouts, onboarding).
- The steps tell the user how far they have come and how many are left (Base, Usage; Carbon, Overview). They sit beside a flow's own Back and Next, never in place of them (Carbon, When to use).
- `Joined=True` is the one two-step case: the two ends of a closed order (cancelled, then refunded), drawn as one bar. It is an order's end state, not a flow of two steps.

- **Do**: Four steps to open an account: the user sees where they are and how many are left.
- **Don't**: Two steps: there is little to follow, and the steps take room the form needs.

## When not to use

- **Fewer than three steps**: say the step in the screen's title or its content instead (Carbon, When not to use).
- **Steps the user can take in any order**: a list, each row with its own state (a List item with a trailing label), never steps, which read as an order to follow (Carbon, When not to use).
- **A count of steps that changes as the user answers**: steps that come and go mislead; show the steps once the path is known (Carbon, When not to use).

- **Do**: Tasks the user can do in any order: a list, each row with its own state.
- **Don't**: The same tasks as steps: they read as an order the user has to follow.

**Progress bar, Progress circle, Progress steps or Allocation bar.**

- **Progress steps**: named steps the user should see one by one. A bar only counts them.
- **[Progress bar](progress-bar.md)**: one task or one amount, in a row as wide as a bar. An upload's parts have no names the user needs.
- **[Progress circle](progress-circle.md)**: a wait with no steps, centred on the surface it stands for.
- **[Allocation bar](allocation-bar.md)**: a whole split into parts (a portfolio's assets).

- **Do**: One upload: a Progress bar shows how far it has come.
- **Don't**: The same upload as steps: its parts have no names the user needs, only how far it has come.

- **Navigation**: a tappable list of steps (a wizard's menu) is out: Progress steps isn't interactive (Hit target). Moving between sections is [Tabs](tabs.md) or [Segmented control](segmented-control.md); moving between a flow's steps is its Back and Next.

## Anatomy

1. **Marker** (`Artwork`): the step's state at a glance: a number (Incomplete, Current, Disabled), a check (Completed), a cross (Error), a glyph or a dot on the smaller Artworks, a segment on `Bar` (Carbon, "Status indicator").
2. **Lines** (`Top line` and `Bottom line`, or `Line start` and `Line end`): Navy up to the step under way, grey after it (Carbon, "Active step line" and "Inactive step line").
3. **Step label**: what the step is, in one or two words (Carbon, "Label").
4. **Optional label** (on Standard): a date or an expected time; on Error, what happened and what to do; on a flow's optional step, "ไม่บังคับ" (Carbon, "Helper text").
5. **Trailing** (Vertical only): a label, a chevron, or the step's own action (Hierarchy).

## Placement

- A part of the page component, in its scrolling content, at the content column's width inside the 16 inset; never in a Toolbar, the Button dock or pinned.
- A flow's progress (signup, checkout, onboarding) is `Horizontal`, the first part of the page component, scrolling with it.
- A Sheet's content is page content: steps sit in it as in a page (Carbon places them on a full page, in a modal or a side panel).

- **Do**: The steps open the page and scroll with it; the dock holds only the action.
- **Don't**: Steps pinned in the Button dock: they crowd the action and take room from the page.

**Vertical or Horizontal**.

- **Vertical**: the full status, as its own section, three to five steps, a date or an expected time in each Optional label.
- **Horizontal**: the same steps compact, with short labels and no Optional label, directly under the screen's title or in a Tile; and a flow's progress.
- Labels in Horizontal share the row: four steps in 343 leave about 86 each, so a label over two short words wraps (Text styles).

- **Do**: An order's full status as its own section: each step has room for its date.
- **Caution**: The full status squeezed into Horizontal: the dates wrap into narrow columns. Keep Horizontal for a few short labels.

- **Which way they run**: a process under way runs down (`Vertical`), the next step under the current one; a history runs up (`Vertical reverse`), the newest step at the top and step 1 at the bottom. Horizontal runs left to right: Thai reads that way.

- **Do**: An order in progress runs down: the next step is under the current one.
- **Do**: A history runs up, in Vertical reverse: the newest step is at the top.

## Behaviour

- **Completed**: a step is done once the app has checked it: a flow's step turns Completed only when its input is valid (Carbon, Validation). **Current**: the step under way, one at a time. **Incomplete**: the steps still to come.
- **Disabled**: a step that can't be reached now (an order cancelled before it). It is still announced.
- **Success**, **Closed** and **Loading** end or wait on an order's steps.

- **Do**: The failed step says what happened and what to do; the steps after it wait.
- **Don't**: “ไม่สำเร็จ” alone: the user can't tell what went wrong or what to do next.

- **Do**: While the order's status loads, Skeleton steps show the shape to come.
- **Don't**: Every step Incomplete while it loads: it reads as an order that hasn't started.

## Content

- **Step label**: what the step is, in one or two words: a verb and a noun ("กรอกข้อมูล", "ยืนยันตัวตน"), or one word everyone knows ("ชำระเงิน"); never a vague word such as "ดำเนินการ" (Carbon, Label). The marker numbers the steps. Labels wrap, never cut.
- **Optional label**: a date or an expected time ("คาดว่า 1 ธ.ค. 2569"); on Error, what happened and what to do; on a flow's optional step, "ไม่บังคับ". It wraps under the Step label, both left-aligned (Carbon, Helper text).

- **Do**: “ขั้นที่ 2 จาก 4”: a screen reader reads it as it is written.
- **Don't**: “2/4”: a screen reader reads the slash, or skips it.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Step label | Say what the step is, in one or two words | กรอกข้อมูล | ดำเนินการ | The user should know what each step asks of them (Carbon, Label: avoid vague terms like "Processing") |
