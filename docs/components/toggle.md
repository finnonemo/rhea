# Toggle

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Toggle switches one setting between on and off, and the change takes effect at once (Base, Principles; Carbon, Overview). It is a light switch: binary, immediate, a state rather than an action, and independent of every other Toggle (Base, Principles). It has two Styles, `Default` with a Title and a Detail and `Toggle only`, and two looks on its `iOS` axis (Style, Two looks).

## When to use

- A single setting or preference that is on or off and applies as soon as it is flipped, with no button to confirm it (Base; Carbon, When to use).
- A change people can undo by flipping it back, with no confirmation (Carbon).
- In a list of settings, each row's own switch (Placement).

## When not to use

- **A choice confirmed by a button**, such as agreeing to terms: a [Checkbox](checkbox.md), whose choice waits for the button. Never a Toggle and a button together (Base, Switch versus check).

  - **Do**: a Checkbox for agreeing to terms: nothing happens until the button is tapped.
  - **Don't**: a Toggle paired with a button for consent.

- **Options that aren't yes or no**: a [Segmented control](segmented-control.md), or [Radio](radio.md) buttons for a list (Base, Use for binary options; Carbon, When not to use).

  - **Do**: a Segmented control for options that aren't yes or no.
  - **Don't**: a Toggle for options that aren't yes or no.

- **A single action**, such as a download: a [Button](button.md). Turning the switch off wouldn't undo it (Base, Employ for states, not actions).

  - **Do**: a Button for a single action, such as a download.
  - **Don't**: a Toggle that runs an action: turning it off wouldn't undo the download.

- **A switch that sets other switches**: each Toggle works on its own. For a "select all", a parent [Checkbox](checkbox.md) over indented ones, whose `Indeterminate` shows a mixed set (Base, Note independent functionality).

  - **Do**: Checkboxes with a parent for a "select all".
  - **Don't**: a Toggle that turns other Toggles on or off.

- An action that needs feedback or a confirmation, such as deleting a file: a [Button](button.md) and its confirmation (Carbon).
- `Read-only` for a setting that isn't available yet: that is `Disabled` (States).

## Anatomy

A Toggle is a track with a thumb that slides along it; both are required (Base, Anatomy). `Style=Default` adds a Title above and a Detail beside it (Carbon's label text and state text).

1. **Title**: names the setting. `Style=Default` only (Content).
2. **Track**: on or off by its fill.
3. **Thumb**: at the end when on, at the start when off.
4. **Detail**: one short line beside the switch, the `Label Text` property. `Style=Default` only.

## Placement

Where it sits depends on the look, from HIG and Base:

- **iOS**: only in a list row, at its trailing end, the title at the leading end: a [List item control](list-item.md) `Trailing=Toggle`. Never a lone switch in free content; HIG puts a toggle-style button there, which Core doesn't have (HIG, iOS).
- **Android and the web** (`iOS=False`): in a list row as on iOS, or in a form as `Style=Default`, placed at Fill: it is Fixed 343 only in the set, and its Detail wraps (Base).
- **Mobile web on an iPhone** takes `iOS=False`, the Android and web look, as Base's mobile web does (Base, Examples, Narrow).
- `Toggle only` stays where its row already names it: a List item control's trailing slot, or a banner.

- **Do**: on iOS, the switch at the trailing end of a list row.
- **Don't**: on iOS, a lone switch in free content, outside a list row.

- **Do**: on Android and the web, a Style=Default Toggle in a form, at the form's width.

## Style

What Carbon's variants are for, on our `Style` axis (Carbon, Variants):

| `Style` | Shows | Use for |
| --- | --- | --- |
| Default | Title, switch, Detail | a setting in a form or a page of settings on Android and the web (Carbon's default toggle) |
| Toggle only | the switch | a row or banner that already names the setting: List item control `Trailing=Toggle`, In-line and Contextual banner `Action=Toggle` (Carbon's small toggle) |

A titled settings row in a list is a List item control `Trailing=Toggle`, not `Style=Default`.

## Two looks

No `Size` axis: one size per look (Carbon's two sizes are our two Styles). The `iOS` axis picks the look (`iOS` handling and pass-down):

- `iOS=False`, for Android and the web: Carbon's 48 × 24 track and 18 thumb, black and white.

## States

- **On and Off** (`Toggled`): the thumb moves end to end and the track fills, so colour is never the only cue (HIG).
- **Disabled**: the setting can't be changed now, for a permission, a dependency or a step still to do (Carbon). Say why and how to turn it on, in the Detail ([rule 6](../hierarchy.md)).
- **Read-only**: people can see the setting but not change it here; it stays focusable and readable (Carbon). Not for "not available yet": that is Disabled.
- **Skeleton**: while the page loads; the loaded switch's width, so nothing jumps.
- **Pressed**: feedback only.
- **Focus** (`iOS=False`): a 2 `Focus/focus` ring with a 2 gap round the track, never round the row, which stays one focus stop.

- On and Off: the thumb moves end to end, so colour is never the only cue.
- **Caution**: Disabled: say why it is off, and how to turn it on.
- Skeleton: while the setting loads, the shape of the switch.

- **Do**: Read-only for a setting people can see but not change here.
- **Don't**: Read-only for a setting that isn't available yet: that's Disabled.

## Content

What a Toggle's Title and Detail say.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Title | Names the setting, as a noun, not the action | แจ้งเตือนราคา | เปิดการแจ้งเตือนราคา | The switch is the verb: a Title with "เปิด" reads backwards when the switch is off (Carbon, Language) |
| Title | Says which setting it changes, on its own | สรุปพอร์ตรายเดือน | การตั้งค่า | People must know what they turn on before they flip it (HIG, Clearly identify the setting) |
| Label | One short line: what turning it on does | แจ้งเมื่อ NAV เปลี่ยนเกิน 5% | กดที่สวิตช์นี้เพื่อเปิดหรือปิดการแจ้งเตือนเมื่อมูลค่าหน่วยลงทุนของกองทุนเปลี่ยนแปลง | The Detail sits beside a 24 switch and wraps past one line (Carbon: state text, three words or fewer) |
| Label, Disabled | Why it is off, and how to turn it on | เปิดได้หลังยืนยันตัวตน | ไม่พร้อมใช้งาน | A Disabled switch that doesn't say why can't be fixed ([rule 6](../hierarchy.md)) |

- Carbon's state text ("On" / "Off" beside the switch) is left out: our Detail says what the setting does, and the thumb's place shows the state (HIG: in a list row the content gives the context).
- Thai has no case: no polite particle (ครับ, ค่ะ) and no "กรุณา" in a Title or Detail.
- `Toggle only` has no text of its own: the row's or banner's title names it, and is the switch's accessible name.

## Touch target

The whole `Style=Default` row is one target and one focus stop: a tap on the Title or the Detail flips the switch (Base, Behavior; Carbon, Clickable areas). `Toggle only` is a 48 × 48 target round the switch, at either look. In a List item control the row takes the tap.
