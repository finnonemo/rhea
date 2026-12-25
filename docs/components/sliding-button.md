# Sliding button

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Sliding button confirms an important action with a slide instead of a tap: the user drags the Handle across the track, and the action starts once it passes a threshold (Base). It is a Primary Button that asks for more intent, so that an accidental tap can't send money (Base: "a variation of our known and loved primary rectangular buttons"). One size (56) and one look on iOS and Android, mobile only (Base).

## When to use

- **Friction where a tap by mistake would cost the user**: the slide confirms intent and stops repeated taps (Base: "to introduce friction to confirm a user's intent and prevent button mashing").
- **The screen above it says what the slide does**: the amount, who gets it, the fee, so the user reads it before they slide (Carbon, Modal: describe the action and its consequences).

- **Do**: the last step of a transfer: money moves and can't be taken back.
- **Don't**: an action that is easy to undo, such as saving a setting. Use a Button.

## When not to use

- **A step that moves the flow on**, or any action that is not critical: a Primary Button in a [Button dock](button-dock.md) (Base: "If the action is not critical, a sliding button may be unnecessary and may add unnecessary complexity").

- **Do**: a step that moves the flow on: the Button dock's Primary.
- **Don't**: a Sliding button on a step that sends nothing yet.

- **Removing something**: the [Destructive flow](button.md), a confirm that says what will go, with a Primary Danger Button and a Tertiary way out. The set has no Danger look (Carbon, Modal: a danger modal for destructive or irreversible actions).

- **Do**: removing something: a confirm that says what goes, with a Primary Danger Button.
- **Don't**: a Sliding button to delete.

- **Who the user is**: a [PIN code](pin-code.md). The slide confirms the action, and the PIN code comes after it.

- **Do**: after the slide, a PIN code checks that it is really the user.
- **Don't**: a slide in place of the PIN code.

- **The web, or a screen used with a mouse or trackpad**: a [Button](button.md) (Base: a slide "with a mouse or trackpad feels unnatural").

## Anatomy

A Sliding button is a track with a Handle and a Label, all required (Base, Anatomy).

1. **Track** (`Container`): the whole control, 56 tall, full width.
2. **Handle**, with its arrow: the part the user drags. One arrow glyph only, `arrow-right` (Base, Iconography).
3. **Label**: what the slide does (Content).
4. **Indicator**: the filled share of the track, which follows the Handle.

## Placement

- **Mobile only**: iOS and Android (Base).

- **Do**: at the bottom edge, full width, where the thumb is.
- **Don't**: in the middle of the page: it scrolls away from the thumb.

## States

Five `State`s, from rest to done:

- **Enabled** at rest, **On drag** while held part-way, **Complete** once past the threshold, **Loading** while the app sends the order, then the outcome and the PIN code come from the Pattern (Motion).
- **Released short of the threshold**, it slides back to Enabled (Motion).
- **The threshold**: High (80%) by default; Low (20%) where the users may find a precise slide hard, such as older users or users with a motor disability (Base, Auto-complete thresholds).
- **Disabled** only when the action can't go ahead yet, with the reason next to it, as every button keeps ([Hierarchy](../hierarchy.md) rule 6): the user then knows the slide didn't fail (HIG, Gestures: "Indicate when a gesture isn't available").

## Without a slide

A user who can't drag still confirms:

- **With a screen reader or a switch**: the control is a plain button, and the platform's activate action (VoiceOver or TalkBack double-tap, Switch Control) confirms with no slide (Base, Specs: "use the same interaction a normal button would have").

- **Do**: without dragging: a tap on the Handle opens a confirm.
- **Don't**: the slide as the only way: a user who can't drag can't confirm.

## Content

What the Label says.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | "เลื่อนเพื่อ" and the action, never "ปัด" | เลื่อนเพื่อโอนเงิน | ปัดเพื่อโอนเงิน | "ปัด" (swipe) reads as moving between screens; "เลื่อน" (slide) says the gesture that finishes a task (Base, Content: "Slide", never "Swipe") |
| Label | Short: the verb and its object; the screen above holds the amount and who gets it | เลื่อนเพื่อโอนเงิน | เลื่อนเพื่อโอนเงิน 5,000 บาทให้สมชาย ใจดี | On a 343-wide phone the Label has 199 between the Handle and a matching inset, so this one wraps; the details belong on the screen, read before the slide (Carbon, Modal) |

- The name a screen reader says is the action alone, "ยืนยันการโอน", with no "เลื่อน": with VoiceOver on, swipes do other things (Base, Specs).
- The set's own default is English ("Slide to confirm"); the Thai goes in the screen.
