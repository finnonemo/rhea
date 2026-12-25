# Button dock

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Button dock keeps a screen's own actions in view: one to four Large Buttons on a surface pinned to the bottom edge, while the content scrolls under it (Base: "buttons inside a container that stay on the screen when a user scrolls"). It also goes by sticky button, fixed button, button footer and button drawer (Base). Which `Layout` it takes depends on how many actions there are and how long their labels are (Layouts). An optional Accessory row above the buttons holds what the action needs, such as the terms to agree to. Carbon has no dock. Its nearest guidance is Button's "Button groups", which this section cites as Carbon.

## When to use

- **The screen's main action, kept in view**: so the user can act at any moment without scrolling to the end of the page, and so the action stays above the fold on every phone size (Base, Usage).
- **One or two actions, at most four**: most screens need one or two (Base, Best practices). Continue in a flow, submit a form, confirm an order.
- **A Sheet's or an Alert's own actions**: their Footer and Actions are a Button dock ([Sheet](sheet.md), Anatomy 5; [Alert](alert.md), Anatomy 5). The dock's rules hold there too.

- **Do**: the main action stays in view while the page scrolls under it.
- **Don't**: the main action at the end of a long page: it is out of sight until the user scrolls down to it.

## When not to use

- **Do**: an action for one item sits beside it, as a Secondary Button; the dock keeps the screen's main action.
- **Don't**: an edit for one item put in the dock: the dock holds the screen's own actions.

- **The last step that moves money**: a [Sliding button](sliding-button.md) takes the Primary's place in the dock, full width. It counts as the screen's one Primary ([Hierarchy](../hierarchy.md) rule 1), so the dock never holds a Sliding button and a Primary Button together. Base's dock holds sliding and timed buttons as it holds Buttons (Base, Anatomy).

- **Do**: on the last step that moves money, the Sliding button takes the Primary's place in the dock.
- **Don't**: a Sliding button and a Primary Button in one dock: two main actions.

- **A screen's dock while a Sheet or an Alert is open**: the Sheet's actions go in its own Footer, and the Alert's in its own Actions. Each is a dock of its own, never the screen's dock left showing under them ([Sheet](sheet.md), "One Primary, in the Footer").
- **Actions as icons at the top of a screen**: a Toolbar. A Toolbar holds a Primary only as an Icon button or a short label (Toolbars).
- **A choice from a list of actions**: an [Action Sheet](action-sheet.md). More than four actions also means the screen needs another look (Base: "re-evaluate your user experience").
- **Navigation between sections**: a [Tab Bar](tab-bar.md), never a dock (Placement).

## Anatomy

A Button dock is a Container with up to four Buttons and an optional Accessory above them (Base, Anatomy).

1. **Container**: the surface, `Layer/layer-01` on `iOS=False`, with a top line on `Overflow`.
2. **Top spacing**: 16 above the content, on by default (Accessory, Top spacing and Overflow).
3. **Accessory**: an optional Slot, a terms Checkbox by default.
4. **Buttons**: `Button 4` and `Button 3` (Secondary), then Primary, then the bottom button (Tertiary). All are Large, and each label is the nested Button's own.

## Placement

- **No Tab Bar on a screen with a dock**: a form or a flow step opened from a section. The dock is the bottom edge's only bar (HIG: a tab bar moves between sections, it doesn't act; Base's Bottom navigation allows only modals over the tab bar).
- **On the keyboard**: when the keyboard opens, the dock rides up and sits on top of it (HIG, Virtual keyboards: the keyboard layout guide).

- **Do**: a form opened from a section: the dock is the only bar at the bottom edge.
- **Don't**: a dock above the Tab Bar: two bars stack at the bottom edge.

- **Wider than 600**: `Layout=Split`. Each button is as wide as its label, the main action sits at the trailing end, and `Button 3` and `Button 4` sit at the leading end. Padding is 24 at the sides and the gap 16 (Base, Breakpoints). Up to 600, every other `Layout` fills the width.

## Layouts

Five values of `Layout`. Pick by how many actions there are and how long their labels are:

| `Layout` | Use for |
| --- | --- |
| Stacked | the default: the Primary over the bottom button, each the full width, with `Button 3` and `Button 4` above them. Also the form `Two` and `Three` take at large text sizes, or when a label won't fit (Base: avoid side-by-side buttons on mobile) |
| Two | two actions side by side, equal halves, only when both labels fit half the width in every language |
| Three | three equal related actions in one row, a third each, all Secondary |
| One | the Primary alone |
| Split | wider than 600 (Placement) |

- **Side by side only when every label fits.** A label that fits in Thai may not fit in English, and the reverse. A label is never cut, so a long one wraps in a narrow column. Then the dock is `Stacked` (Base: labels don't localise well side by side).
- **A third is narrow.** On `Three`, each button is 109 wide at 375 and 118 at 402. After Button's 24 of padding on each side, that leaves 61 for the label at 375 and 70 at 402. "สับเปลี่ยน" is 63 wide, so it wraps at 375 and fits at 402. On a 375 phone that row is `Stacked`.

- **Do**: a label too long for half the width: the buttons stack, each the full width.
- **Don't**: side by side with a long label: it wraps in half the width.

## Number and size

- **Four buttons at most**; most screens need one or two (Base). Past four, the screen needs another look, such as a [Menu](menu.md) or an [Action Sheet](action-sheet.md) for the rarer actions (Base: "re-evaluate your user experience"). The dock keeps Base's four, where Carbon's button group stops at three.
- **All Large**, the same Size on every button, stacked or side by side (Base: large with large; [rule 2](../hierarchy.md)).

- **Do**: every button in the dock is Large; most screens need one or two, four at most.
- **Don't**: sizes mixed in one dock.

## Accessory, Top spacing and Overflow

- **Accessory**: what the action needs right before it, such as the terms the user agrees to. It is a Checkbox by default (Base: an accessory item, replaceable by custom content). Its label is real copy, never left in English.

- **Overflow**: on while content scrolls under the dock, off when nothing does. The line is decorative, so the dock's edge never relies on it alone.
- **Top spacing**: off when the content above already leaves room, to save space (Base, Customizations).
- **Focus**: each Button's own ring, outside its pill.

## Content

What the dock's buttons say. Their labels are the nested Buttons' own, so [Button, Content](button.md) holds every rule a label keeps. These rows add what the dock's places ask of them. Base's Button dock page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Primary › Label Text | A verb and its object: what the tap does on this screen | ยืนยันการโอนเงิน | ตกลง | The dock is read last, after the content; "ตกลง" doesn't say what happens (Base, Button content) |
| Secondary › Label Text | The way out: "ยกเลิก", or what is kept when the Primary itself cancels | เก็บคำสั่งซื้อไว้ | ยกเลิก | Beside a Primary that cancels, "ยกเลิก" could mean either button (Base, Button content) |
| Button 3 › Label Text | A supporting action, never a way out: a way out is the bottom button | บันทึกแบบร่าง | ย้อนกลับ | A way out on Secondary breaks rule 4, and two ways out leave the user unsure which one leaves ([Hierarchy](../hierarchy.md)) |

- Base's sentence case rules are English only: Thai has no case. Ours: no "กรุณา" and no polite particle in a label.
- A label is never cut: one that won't fit its column makes the dock `Stacked` (Layouts).
