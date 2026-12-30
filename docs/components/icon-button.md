# Icon button

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

An Icon button starts an action, as a [Button](button.md) does, with a glyph in place of a label (Base, Anatomy: the `IconOnly` layout, "artwork (required)"; Carbon, Anatomy: a container and an icon). It saves room where several actions sit together, in a bar or over a photo, and costs clarity: people learn a label more easily than an icon alone (Carbon, Icon only buttons, citing Wiedenbeck 1999). So a Button with a label is the default, and an Icon button is the exception (When to use). How loud it is, is its `Hierarchy`; what it means is its `Type`, as on Button ([Button](button.md)).

## When to use

Use an Icon button only when one of these holds:

- An icon-only action whose glyph people already know. Back (`arrow-left`), close (`xmark`), search, share (`share-nodes`), add (`plus`), more (`ellipsis-vertical`), favourite (`heart`) (Carbon: "standardized and recognizable without label"; HIG, Content: "associate familiar actions with familiar icons").
- **A bar holds several actions and has no room for labels**: a Toolbar, a sheet's header, the actions over a photo (Carbon: "insufficient space and multiple actions").

Otherwise use a [Button](button.md) with a label: a short label says more than an icon nobody can name (HIG, Content: "consider using text when a short label communicates more clearly"). On a phone there is no Tooltip to name a glyph (Accessible name), so a glyph that needs its name takes a Button there (Base, Tooltip: on mobile, a labelled button). This is the other side of Button's [When not to use](button.md): an action with an icon and no label is an Icon button, an action people must read is a Button.

- **Do**: A Button with a label for an action no icon names: “สับเปลี่ยน”.
- **Don't**: An icon people have to guess: arrows-rotate could mean refresh, switch or repeat.

## When not to use

- **An action people must read before they take it**, or one with no well-known glyph: a [Button](button.md) with a label.
- **A destination at the end of a row**: the row takes the tap, and its `angle-right` is the [List item](list-item.md)'s `Chevron`, not an Icon button. Nor is a tab bar item one: it is the [Tab bar](tab-bar.md)'s (Small and Rect icon buttons; Base, Secondary buttons: a single icon may "provide affordance for tapping the entire row").
- **A status**: a warning glyph that does nothing on a tap is an icon, not a button (Base, Secondary buttons).
- **Words, figures or initials in the circle**: a Button with a label; initials are an [Avatar](avatar.md)'s.
- **The last step of a destructive action**: a Button with a label on Primary Danger (Danger).
- **A menu of more actions**: [Menu](menu.md)'s trigger, the overflow `ellipsis-vertical` it pins.

- **Do**: The row takes the tap, and its angle-right is part of the row.
- **Don't**: A Secondary Icon button at the end of every row: two targets for one destination.

## Anatomy

An Icon button is a Container with one glyph, inside a Root that is the tap target (Base, Anatomy; Carbon, Anatomy: the icon centred).

1. **Container**: the Capsule, width = height, and its fill, with the Focus ring outside it.
2. **Icon**: one glyph from the Icons library, centred, its step set by `Size`.
3. **Root**: the 48 tap target at every Size; XSmall (28) and Small (36) draw a smaller Capsule inside it.

## Placement

- **In a bar**: back at the leading end, the bar's actions at the trailing end (Toolbars). **Three at most** on a bar, back and the overflow included: past that, the rest go behind `ellipsis-vertical`, which opens a [Menu](menu.md) (Carbon, Button groups: past three actions, a menu button; a toolbar for many).

- **Do**: Back at the leading end; share, then ellipsis-vertical for the rest.
- **Don't**: Five icons in one bar: the title has no room left, and each icon is a guess.

- **Over a photo, a map or a header**: Primary and Secondary Inverse, the white icon buttons; Toolbars, Tab bars and Segmented controls use them on `iOS=False` (Base, Background safe: buttons that "sit above the page surface"). In Dark both are dark grey.

- **Do**: Over a photo: Primary Inverse, white with its own shadow, stays clear.
- **Don't**: Tertiary over a photo: with no fill, the glyph is lost in the image.

- **In a row or beside a heading**: Secondary, at the row's Size (Small, or XSmall inline) (Hierarchy).

## Hierarchy

Which `Hierarchy` and `Type` an Icon button takes.

### Secondary by default

Most Icon buttons are Secondary: the grey fill shows it is a button and keeps it visible (Base, Secondary buttons: "Use secondary buttons for most icon buttons").

- **Do**: Secondary in page content: its grey fill shows it is a button.
- **Don't**: Tertiary alone on the page: a bare glyph reads as decoration, not an action.

### Tertiary inside a container

Tertiary only inside a container with its own surface: a toolbar, a navigation bar, a Snackbar, a banner, an alert, a menu, a list or table row, a Stepper's field, and the inline ⓘ beside a label. A [Sheet](sheet.md)'s Close is the exception: Secondary, grey. Tertiary Inverse only on `Background/background-inverse` (Snackbar), for Close or a quiet action; Primary Inverse there for a filled call.

- **Do**: Tertiary inside a surface that shows its edge: the banner's close.
- **Do**: The exception, a sheet's header: its Close is Secondary, grey.

### Primary

- **Do**: One Primary for the screen's main action: add, at the trailing end of the bar.
- **Don't**: A Primary on every row: none of them stands out.

### Danger

1. The entry point, a row's `trash`, is a **Secondary Danger** Icon button.
2. The confirmation that follows says what will be removed, and its last step is a **Button with a label on Primary Danger**, with a Tertiary way out. Never an Icon button there: a destructive action needs a label people read (Carbon: "Danger buttons cannot be used in an icon only form").

- **Do**: The last step names what it removes: “ลบออก” on Primary Danger, and “เก็บไว้” to keep it.
- **Don't**: A trash icon as the last destructive step: the user taps without reading what goes.

## Sizes

Five Sizes, by the Container's height; width = height. The uses are ours, after Base's Button sizes and Background safe:

| `Size` | Height | Use for |
| --- | --- | --- |
| XLarge | 64 | a floating action over content or a map |
| Large | 56 | a high-emphasis action, over a photo or header |
| Medium | 48 | the default: bars, Toolbars, content |
| Small | 36 | banners' close, compact rows, beside a heading |
| XSmall | 28 | inline in a row; the Root still gives a 48 target |

Icon buttons side by side take one Size: a different Size reads as a different rank, and Hierarchy, not Size, sets the rank (Carbon, Button sizes: "We do not recommend mixing different button sizes"; HIG, Style: "Use style — not size").

- **Do**: Icon buttons side by side take one Size.
- **Don't**: Three Sizes in one row: it looks broken, and the big one reads as the most important.

## States

- **Loading**: the Icon button keeps its place and shows the indicator in place of the glyph, and can't be tapped again until the action finishes (Carbon, Loading; Button's [States](button.md)).
- **Disabled**: avoid it ([rule 6](../hierarchy.md); Base, Disabled buttons). A disabled glyph says even less than a disabled label about what is missing.
- **Focus, Hover, Active**: feedback only; Focus shows the keyboard's stop as a ring outside the button, 2 with a 2 gap (Carbon, Keyboard: Tab, then Enter or Space). A pressed state is always drawn (HIG: "Always include a press state").

## Accessible name

Every Icon button has a name the screen reader says, since it shows none: `accessibilityLabel`, `contentDescription`, `aria-label` (Carbon, Accessibility: "annotated with a label"). It names the action, not the glyph: "ค้นหากองทุน", not "แว่นขยาย".

- **Web and Mac**: a [Tooltip](tooltip.md) `Type=Icon` shows the name on hover and keyboard focus (Carbon: "a tooltip is always required"; HIG: macOS shows a tooltip on hover; Tooltip).
- **A phone**: no hover, so no tooltip. The glyph alone must say what it does, or the action takes a Button with a label (Base, Tooltip).
- **A toggle**, such as favourite (`heart`): it announces whether it is on (`aria-pressed`, the selected trait), or its name changes with its glyph (Carbon, Accessibility: "play" / "pause").
- **The target**: 48 × 48 at every Size (Base, Touch targets; HIG's minimum is 44); leave the 48 clear between two Icon buttons side by side, as on Button ([Touch target](button.md)).

## Content

What the glyph is.

- One glyph from the Icons library (Font Awesome Sharp Solid), the step the `Size` sets; never a word, a figure, a currency or initials (Base, Content for circle buttons: one element inside; ours drops its two initials, which are an Avatar's).
- The same glyph for the same action across the app: `xmark` closes, `arrow-left` goes back.
- The glyph takes the colour its `Hierarchy` and `Type` give; never recolour it by hand (Carbon: "Do not change the color token for icon only ghost buttons").

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Icon | One glyph, no word or figure: those take a Button | share-nodes | แชร์ | The circle fits one element; a word is cut, and reads wrong in another language (Base, Content for circle buttons) |
