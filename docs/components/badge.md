# Badge

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A badge tells the user that something new waits behind its host, and, for a Count, how many (Base: "Use a notification badge when users need clear, actionable information like a specific number of pending items"; HIG, Tab bars: "new or updated information in the section that warrants a person's attention"). It has two looks, which are not interchangeable (Base): a **Count**, a number in a pill, and a **Dot**, an 8 × 8 dot with no content. It is never on its own: a Tab, an Avatar, an Icon button or a List item carries it, and that host is what the user taps and what a screen reader names.

## When to use

- **New things that wait for the user**, on the host that leads to them: unread notifications on the `แจ้งเตือน` tab, orders that wait for payment (Base: "a specific number of pending items"; HIG, Notifications: "Use a badge only to show people how many unread notifications they have").
- **Sparingly**: one Badge where something waits, not one on every tab (HIG, Tab bars: "Reserve badges for critical information so you don't dilute their impact and meaning").

- **Do**: One Badge, where something waits for the user.
- **Don't**: A Badge on every tab: when everything is marked, nothing stands out.

- **Only what is new, never what is there**: how many funds the user holds, a NAV or a return is a figure in the screen's text or a [Value](value.md), and a risk level is a Display tag, never a Badge (HIG, Notifications: "Don't use a badge to convey numeric information that isn't related to notifications").

- **Do**: How many funds the user holds is a figure in the row, not a Badge.
- **Don't**: A Badge on what is there, not what is new: 5 funds held. A Badge counts only what the user hasn't seen.

## When not to use

**Badge, Display tag or Selection tag.** All three are small pills; they differ in what they hold and whether the user taps them (Base, Tag: "Tag versus badge?"; Carbon, Tag: read-only and selectable tags).

|  | Holds | Tapped | Use for |
| --- | --- | --- | --- |
| **Badge** | a count (digits, `99+`) or a dot | never; its host is | how many new things wait behind a host |
| **Display tag** | a word or two | never | a status, category or property of an item: `ใหม่`, `เสี่ยงสูง` |
| **[Selection tag](selection-tag.md)** | a word or two | yes, `Selected` on and off | a filter or a choice the user makes |

- **A word, such as `ใหม่` or "New"**: a Display tag. A Badge holds digits only (Content).

- **Do**: A word such as “ใหม่” is a Display tag: it labels the fund and nobody taps it.
- **Don't**: A word in a Badge: a Badge holds a count, digits only.

- **A filter or a choice**: a [Selection tag](selection-tag.md). A Badge has no tap target and no `Selected` state (Base: no states, no tap behaviour).

- **Do**: Filters the user taps are Selection tags; the chosen one is Selected.
- **Don't**: Badges as filters: a Badge has no tap target and no Selected state.

- **Feedback, a warning or an error**: a [Snackbar](snackbar.md), a [Contextual banner](contextual-banner.md) or the field's Helper Text. Core's Badge has one colour, so it can't say success or danger (Base's Success, Warning and Error badges are left out).
- **The only way to say something the user must know**: say it on the screen too. People can turn badges off, and a colour or a dot alone carries no meaning (HIG, Notifications: "Make sure badging isn't the only method you use to communicate essential information"; Base, Accessibility: "Do not rely on color alone").

## Anatomy

1. **Container**: a pill in `Miscellaneous/interactive`, round; 20 high for a Count, 8 × 8 for a Dot. It hugs its content: a one-digit Count is a circle, `12` and `99+` a pill (Base: "The container transitions from a circle to a pill shape automatically").
2. **Label** (`Number`, Count only): the count, in `Utility/Caption 1`, `text-inverse`.

`Content` picks the look. **Count** when the number matters to the user (orders that wait, unread messages); **Dot** when only the presence of something new matters (Base: "Avoid using hint badge when the quantity matters to the user"). A row takes the Dot only, as List item's `Unread` ([List item](list-item.md)).

- **Do**: Something new, and how many doesn't matter: a Dot, List item's Unread.
- **Don't**: A Dot on orders that wait for payment: the user needs to know how many. Use a Count.

## Placement

- **Always on a host**, which gives the tap target and the name: a Tab (`Badge`), an Avatar (`Badge`), an Icon button, or a List item (`Unread`, a Dot). Never free-standing (Base: "A standalone badge lacks a sufficient touch target and accessible context").
- **It hugs its content**, never stretched to a layout (Base: "Do not stretch the container to fill the layout").

- **Do**: The Count sits on its host, the tab: the tab gives the tap target and says what it counts.
- **Don't**: A Badge on its own: nothing to tap, and nothing says what the 3 counts.

- **Do**: On an Avatar: its Badge property, at the top end.
- **Do**: On an Icon button: at the glyph's top end; the button gives the 48 target.

## Behaviour

- **Not interactive.** The user taps the host, never the Badge; the Badge changes when the host's content does (Base: "Do not attach a tap handler to the badge. Attach it to the parent").
- **Hidden at 0**, and while the count or status is unknown or loading: no Badge is the zero state (Base: "Hide notification badge when the count is 0 or null"; "Do not show the dot until the status is confirmed").

- **Do**: Nothing new: no Badge. At 0 it hides.
- **Don't**: A Badge showing 0 signals activity that isn't there.

- **Hidden on a disabled host** (Base, States: "Hidden. Do not show on a disabled parent element").

- **Do**: A disabled tab shows no Badge.
- **Don't**: A Badge on a disabled tab: it asks for a tap that can't happen.

- **Live**: the count goes up and down with the data; the feature names when a Badge clears, by a visit or a time, before it ships (Base: "Define a dismissal condition before shipping"). A count that climbs fast stays at `99+`, or becomes a Dot.
- No motion: a count changes instantly (Motion).

## Content

The `Number` property holds the count (Base, Content):

- **Digits only**: no word, unit, sign or thousands separator.
- **Up to two digits; above 99, `99+`**. The Label never wraps.
- **Never `0`**: hide the Badge (Behaviour).
- A Dot holds nothing: the dot is the signal.

- **Do**: Above 99, “99+”: the Badge stays small, and the bell says what it counts.
- **Don't**: “1250” in a Badge: it grows wide, and nobody needs the exact count on a bell.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Number | Digits only: a count | 3 | ใหม่ | A word is a Display tag; a Badge is read as a count (Base, Tag versus badge: badges hold numbers) |
| Number | Above 99, `99+` | 99+ | 1250 | Keeps the Badge small; the exact figure doesn't help on a host (Base, Content: "For counts above 99, display “99+”") |
| Number | Never 0: hide the Badge | 1 | 0 | A zero Badge signals activity that isn't there (Base, Usage) |
