# Popover

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A popover presents a small view beside the control that opened it, over the page, without leaving it (Carbon: "a layer that appears above page content to provide additional information, context, or actions without leaving the current view"; HIG: "a transient view that appears above other content when people click or tap a control"). The set is the view's surface: an Arrow that points at the control, and a `Content` Slot the Pattern fills with the view, a heading and its controls (a Radio group, a Select, a Link and a Primary). It opens on a tap, a click, Enter or Space on its control, and closes on a tap outside, the control again or Esc.

## When to use

- **A few related choices beside their control**, at iPad's regular width and on web desktop: a filter, or a sort with options (HIG; Carbon, When to use). The user changes a short setting and goes back to the page (HIG: "a small amount of information or functionality … a few related tasks"; Carbon: interactive elements, links and buttons).
- **Content that needs room only for a moment**: a popover saves the space a side panel would take (HIG: "Consider using popovers when you want more room for content").

**Regular width only.**

- **Do**: On iPhone, the same filter in a Sheet: the whole form has room, and the Sheet says where it came from.
- **Don't**: A popover on iPhone: no room beside its control, and the page behind is still crowded. iPhone shows the view as a Sheet.

## When not to use

**Popover, Toggletip, Tooltip, Menu or Sheet.** All five open from a control and sit over the page. They differ in what they hold:

|  | Opens on | Holds | Use it for |
| --- | --- | --- | --- |
| [Tooltip](tooltip.md) | hover or keyboard focus, web and Mac | one line, nothing to press, a dark tip | the name of an icon-only button, or a term in a few words |
| [Toggletip](toggletip.md) | a tap, a click, Enter or Space, every width | a Title, a Description, one Link and one Primary | explaining the one thing beside it |
| [Menu](menu.md) | its button | a list of actions or a view setting | doing something, one row each |
| **Popover** | a tap, a click, Enter or Space, Regular width | a view: a heading and controls | changing a few related things beside their control |
| [Sheet](sheet.md) | an action | a whole task, at every width | a long form, several steps, and the iPhone case |

- **To explain a term or a rule**: a [Toggletip](toggletip.md). A popover presents a view the user works in, not an explanation (Toggletip and Popover).

- **Do**: To explain a term, a Toggletip: the ⓘ beside it opens a short tip.
- **Don't**: A popover that only explains: a Popover presents a view the user works in.

- **A list of actions**: a [Menu](menu.md), one row each (Carbon, Menu buttons: "Overflow versus popover"; [Menu](menu.md) sends many or complex inputs here). On iPad the system shows an [Action Sheet](action-sheet.md)'s choices in a popover of its own (Action Sheet): that is the Action Sheet's presentation, not this set filled with buttons.

- **Do**: Actions for the fund, from “⋯”: a Menu, one row each.
- **Don't**: The same actions as buttons in a popover: a list of actions is a Menu.

- **A warning or a decision that stops the user**: an [Alert](alert.md). The user can miss a popover or close it by accident (HIG: "Avoid using a popover to show a warning"). **An error**: the field's Helper Text or a [Contextual banner](contextual-banner.md); **feedback** after an action: a [Snackbar](snackbar.md) (Base, "Tooltip versus popover and dialog").

- **Do**: Before the plan stops, an Alert: it waits for the user’s answer.
- **Don't**: The warning in a popover: a tap outside closes it, and the user may miss it.

- **A long form, several steps or a flow**: a [Sheet](sheet.md) at every width, or a page of its own. Keep a popover to a few related choices, only as big as its content (HIG: "Avoid making a popover too big"; Base: "Is the UI content really long? … Dialog, Sheet"; Carbon: past four columns, a modal).

- **Do**: A few related choices and one Primary: the popover stays small, beside its control.
- **Don't**: A long form in a popover runs past the screen: a long task takes a Sheet or a page of its own.

- **A popover inside a popover**: never; a control inside a popover that needs more opens its own list (a Select's) or leads to a Sheet (Carbon, When not to use and Nesting; HIG: "Never show a cascade or hierarchy of popovers").

## Anatomy

1. **Control** (the Pattern's): the Button or Icon button that opens it. Not in the set.
2. **Arrow**: points at the control's centre, on the `Edge` side (the kit's 12 places).
3. **Surface**: 352 wide, its height the content's. `iOS=False`: `Layer/layer-01`, a 1 `border-subtle` border, radius 12 and `Elevation/Floating`.
4. **Content** (Slot, padding 16): the view. A heading, then its controls; a Link and one Primary at the end when the view applies something.

## Placement

- **Always anchored to the control it describes, never over it** (Base: "always anchored to a parent view"; HIG: "doesn't cover the element that revealed it"). The **Arrow points at the control's centre**, and its tip sits **8** (`spacing-03`) from the control, so the Surface sits 21 from it (the Arrow is the kit's 13).

- **Do**: The arrow points at the centre of “ตัวกรอง”, and the popover opens 8 below it.
- **Don't**: Placed anywhere: it covers its own button, and the arrow points at nothing.

- **16 from the screen's edges**, its width at most the viewport less 32 (Base, Sizing). **`Edge` picks the side that keeps it on the screen**: `Top (…)` below a control near the top, `Bottom (…)` above one near the bottom, `Trailing (…)` to the left of a control at the right edge, `Leading (…)` to the right of one at the left edge (Base: Leading and Trailing positions on wide viewports; Carbon: aligned "to keep the container from bleeding off the page").

- **Do**: A control at the right edge takes Edge=Trailing: the popover opens to its left, 16 or more inside the screen.
- **Don't**: Edge=Top (Center) at the right edge: the popover runs off the screen.

- **One at a time, never a cascade; over it only an Alert** (HIG; Base: "Show one at a time"; Carbon: "Only one popover can appear at a time"). A tap on another control that opens a popover closes the open one and opens its own, in one tap (HIG).

- **Do**: One popover open. A tap on “เรียงตาม” closes it first, then opens its own.
- **Don't**: Two popovers open at once: they cover each other and the page.

## Behaviour

- **Opens** on a tap or a click on its control, or Enter or Space while the control has focus. Never on hover, and never on its own (Base: "triggered by a user tap or click"; Carbon, Keyboard).
- **Stays open** until the user closes it or applies it: no timeout.
- **Closes** on a tap outside it, a tap on its control again, Esc, or its Primary. A view where the user picks several things stays open until one of those (HIG).
- **Keeps the user's work** when a tap outside closes it: what they changed is kept, not thrown away; only an explicit Cancel discards it (HIG: "Always save work when automatically closing a nonmodal popover").
- **Non-modal**: the page behind stays visible and a tap outside reaches it; Tab out of the popover closes it (Base, Non-modal: "To close, hit Esc or Tab out").
- **Resizes smoothly**: a view that grows (a choice shows more fields) animates to its new height rather than closing and opening again (HIG).

## Content

None: the Popover draws no text of its own; its heading and controls are the Pattern's, in the Slot. The rules for what a Pattern writes there:

- **A heading names the task** in a few words ("ตัวกรองกองทุน"), then the controls. Copy names the task, never the component: not "Popover", in the view or in help text (HIG: "Avoid using the word popover in help documentation"; Base, Accessibility: VoiceOver says "popup").
- **Short enough to need no scroll.** If a Pattern must scroll, the body scrolls vertically and the heading and the Primary stay put; never scroll sideways or let content bleed off the page (Carbon, Overflow content).

- **Do**: A heading names the task, “ตัวกรองกองทุน”, and the controls follow.
- **Don't**: Copy that names the component: “Popover” means nothing to the user. Name the task.
