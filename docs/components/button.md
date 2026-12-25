# Button

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Button starts an action: it submits, saves, confirms or moves a flow forward (Base). Its Label says what happens when it is tapped, even when that is only to acknowledge something (Base, Principles). Two sets carry it: `Button`, the pill, for every new nester, and `Rect button`, which stays for the screens that use it today. How loud a Button is, is its `Hierarchy`; what it means is its `Type` (Hierarchy).

## When to use

- For an action that does something on this screen or moves a flow forward. Which `Hierarchy` and `Type` it takes: Hierarchy.
- Expressive for a fixed 256 action; a full-width button is the nester's Fill (Placement).
- A leading artwork, a trailing figure or a second line: Artwork, Value and Subtitle.

## When not to use

- A destination, in or beside text: a [Link](link.md) (Base; Link). A Button does something; a Link goes somewhere (Base, Carbon).
- An action with an icon and no label: an [Icon button](icon-button.md).
- A row of figures: a List item's. A Button carries one Trailing value.
- A new set never nests `Rect button`: it stays for the screens that use it today.
- Brand anywhere but on Primary. Danger outside a destructive action: Destructive flow.

## Anatomy

A Button is a Container with a Label, and up to three optional parts beside it (Base, Anatomy; Carbon, Anatomy).

1. **Container**: the pill and its fill, with the Focus ring outside it. Its Root is the 48 hit target (Touch target).
2. **Leading Icon or Artwork**: before the Label, to reinforce what it says (Base). An artwork replaces the icon (Artwork, Value and Subtitle).
3. **Label**: required. One to three words (Content).
4. **Trailing Icon**: after the Label, for what happens next or for more options, such as a `angle-down` that opens a menu (Base).

## Placement

Icon button and Rect button keep their own Usage.

- **Where a Primary and a Secondary sit**: the Primary is in the Button dock (pinned), in a Sheet's footer or scrolling content, or at the trailing end of a top-level Toolbar (HIG: one primary action, trailing). In page content, beside a List item or inside a Tile, a Button is Secondary, never Primary (Base: "avoid using primary buttons in the middle of the page"). One Primary per screen, or per panel in a web tool with several visible panels.
- **Width and alignment**: up to 600, the button fills its container (Fill), in the dock and in a Sheet with the 16 inset. Above 600 it keeps its size (Hug) and aligns to the leading side of the content; a dock's Wide layout is [Button dock](button-dock.md). On Fill, the Label and a Leading Icon stay centred (Base, Width variants).
- **Two side by side in content**: Tertiary on the leading side, Primary on the trailing side; stacked, Primary above Tertiary (HIG Alerts; Button dock `Two`, `Split` and Stacked). Same Size on both. Base is silent on the order: this is a recommendation, not a source.

## Hierarchy

What each `Hierarchy` and `Type` is for.

Covers `Button`, `Icon button` and `Rect button`. All three have `Hierarchy` Primary · Secondary · Tertiary and `Type` Default · Brand · Danger (Inverse on Button and Icon button).

| `Hierarchy` | Use for | Don't | Label (Uber Content) | Apple role |
| --- | --- | --- | --- | --- |
| **Primary** | The one action the user is most likely to take in this context: moving forward in a flow, acknowledging and dismissing, or finishing a task. Where it sits: Placement. | Don't put two on one screen. Don't put one in the middle of scrolling content; use Secondary there. | An imperative, verb + object: "Request UberX", "Confirm price", "Try again", "Save", "Next", "Got it". No "now". | Primary (default / Return), unless the action is destructive |
| **Secondary** | Most actions. Supporting actions next to content, inline in List items and rows, and most Icon buttons, since the grey fill keeps them visible and accessible. | Not for dismissive actions. | Short, with no noun when the button sits next to its object: "Edit", not "Edit address". | Normal |
| **Tertiary** | Dismissive actions that give a way out: Cancel, Dismiss, Skip, Not now, No thanks, Go back. It pairs with a Primary as the opposite action. | Not a quiet Primary. Not an Icon button standing alone on the page. | The inverse verb of the Primary: "Keep reservation" for "Cancel reservation". Never "Cancel" when the task itself is cancelling. Never Yes / No. | Cancel, when it cancels |

### Primary

One Primary per screen, for the action the user will most likely take (Base; [rule 1](../hierarchy.md)). Not every screen needs one: a screen for reading or browsing can hold Secondary and Tertiary actions only (Carbon).

- **Do**: one Primary, for the action most people take next.
- **Don't**: two Primaries on one screen.

### Secondary

Secondary handles most actions: its grey fill keeps it visible and accessible ([rule 3](../hierarchy.md)). It sits inline with List items and other content.

- **Do**: Secondary inline with List items.
- **Caution**: a Primary in the middle of the page. Use Secondary there; the Primary is pinned at the bottom.

### Tertiary

Tertiary is for dismissive actions, the way out: not now, skip, go back ([rule 4](../hierarchy.md)).

- **Do**: a dismissive action on Tertiary.
- **Don't**: a dismissive action on Secondary.

### Destructive flow

Danger is for actions that permanently remove data ([rule 5](../hierarchy.md)). Uber's flow, and our recommendation:
1. The entry point (a row's or a screen's Delete) is **Secondary Danger**. It signals caution without being the main action.
2. A confirmation dialog or sheet follows. It says exactly what will be removed, and its final action is **Primary Danger**, paired with a Tertiary way out.
3. Apple: a destructive button never gets the default (Return) role, even when it is the likely choice. In code, Primary Danger is styled loud but is not the default button.

- **Do**: Primary Danger for the final step, after a confirmation that says what will be removed.
- **Don't**: Danger for an action that loses no data, such as logging out.

### Type with Hierarchy

| `Type` | With | Use for |
| --- | --- | --- |
| Default | all | standard actions |
| Brand | Primary only | branded moments such as a membership (Uber's OnBrand) |
| Danger | Secondary, then Primary | destructive actions: Destructive flow |
| Inverse | Primary · Secondary · Tertiary | on `background-inverse` (Snackbar) and over maps, photos and headers, where a floating, background-safe button is needed (Base's Background safe) |

- Tertiary Inverse only on `Background/background-inverse` (Snackbar), for a single quiet action or Close; Primary Inverse there for a filled call.
- Primary and Secondary Inverse are also the white buttons over maps, photos and headers; Toolbars, Tab bars and Segmented controls use them on `iOS=False`. Primary Inverse on `iOS=False` carries the effect style `Elevation/Button inverse`. In Dark both are dark grey: `Grey/90`, as `background-secondary`, and `Grey/75`, a step lighter than `background-tertiary` since `Grey` became iOS's ladder.

## Sizes

Four Sizes, by the Container's height; each of Medium and Large also has an Expressive width, a fixed 256 (Base, Sizes). Buttons that sit together take the same Size ([rule 2](../hierarchy.md); Carbon).

| `Size` | Height | Use for |
| --- | --- | --- |
| Large | 56 | high-emphasis actions and prominent calls to action (Base); ours: the Button dock and a Sheet's footer |
| Medium | 48 | the default, in content and dialogs |
| Small | 36 | compact rows, inline Secondary actions, tight layouts |
| XSmall | 28 | inline and supporting actions; the Root still gives a 48 target |

## Pairs and groups

- **Opposite actions**: Primary + Tertiary, side by side and the same `Size`, e.g. Continue order / Cancel order. The Primary may be the destructive one, as in a confirmation step.
- Never two Primaries, and never Secondary + Secondary for a main action plus its way out.
- **At most three** buttons in a group; past three, the rest go behind an overflow (Button dock's `Overflow`) (Carbon, Button groups).
- **Icons in a group**: on every button or on none (Carbon, Modifiers).

- **Do**: an opposite pair, Tertiary then Primary, at one Size.
- **Don't**: two Primaries side by side.

## Artwork, Value and Subtitle

- **Leading artwork**: turn `Artwork` on and `Leading Icon` off, then swap the artwork into `Leading artwork`. An artwork is at most 20 tall at XSmall and 24 at the other Sizes; a taller one grows the capsule. The gap to the Label is the Container's (4 · 8).
- **Subtitle**: a short second line under the Label at the same height (56 Large, 48 Medium), on Medium, Medium (Expressive), Large and Large (Expressive). Set `Subtitle` True and type it into `Subtitle Text` ("ยอดเงินคงเหลือ ฿1,250.00"). Not on XSmall or Small, Loading or Skeleton. The Subtitle takes the Label's colour, so it says what the Label's action needs, never a second action.
- **An icon** only where it says the action at a glance; most Buttons need none (Carbon, Modifiers).

## States

- **Loading**: for an action that doesn't finish at once. The button stays where it is and shows the indicator, and can't be tapped again until it finishes (Carbon, Loading). Apple allows a changed label next to the indicator ("Checkout" → "Checking out…"); that text is the nester's.
- **Disabled**: avoid it ([rule 6](../hierarchy.md)). A disabled button is hard to discover and does not explain what is missing: keep it enabled, and on tap show an error that says how to fix it. Where one must be Disabled, say why next to it (Base, Disabled buttons).
- **Focus, Hover, Active**: feedback only. They never change a button's Hierarchy. Focus shows on the keyboard's stop, as a ring outside the button.

- Loading: the button keeps its place and shows the indicator.
- **Caution**: avoid Disabled; keep the button enabled and say what is missing.
- Focus: the ring outside the button on the keyboard's stop, 2 with a 2 gap.

## Content

What a Label says.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Label | One to three words on one line that say what the button does | ยืนยันคำสั่งซื้อ | กดที่นี่เพื่อยืนยันคำสั่งซื้อกองทุนของคุณ | A label is scanned, not read; a long one wraps or is cut (Base) |
| Label | One action per button | ส่งคำสั่งซื้อ | บันทึกและส่งคำสั่งซื้อ | With two actions the user can't tell which one a tap does (Base) |
| Label | Words only: no symbol, no punctuation, no value that changes. An icon goes in `Leading Icon` or `Trailing Icon`, a figure in `Value` | ดำเนินการต่อ | ดำเนินการต่อ >> | The set has a part for each, sized and read out with the Label (Base) |
| Label, Primary | A verb and its object | ยืนยันคำสั่งซื้อ | ตกลง | "ตกลง" doesn't say what happens next where the action has a name (Base) |
| Label, Secondary | Short; no noun when the button sits beside its object | แก้ไข | แก้ไขที่อยู่จัดส่ง | The object is already beside the button (Base) |
| Label, Tertiary | The Primary's opposite, named by its own result | เก็บคำสั่งซื้อไว้ | ยกเลิก | "ยกเลิก" reads two ways when the task itself is cancelling (Base) |
| Label, a pair | Each button names its result, never a bare yes and no | เก็บคำสั่งซื้อไว้ · ยกเลิกคำสั่งซื้อ | ไม่ · ใช่ | The user reads the buttons, not the question above them (Base) |

- Base's sentence case, articles and pronouns rules are English only: Thai has no case or articles.
- Base's circle-button rules belong to [Icon button](icon-button.md).

## Touch target

Every Button is a 48 × 48 tap target, at every Size: XSmall (28) and Small (36) draw a smaller pill, and their Root overflows to 48 (Base, Touch targets; WCAG 2.2 Target size). Leave the 48 clear: two small Buttons side by side keep their Roots apart, not only their pills. Base's 28 click target for a pointer is a web build's, not the set's.
