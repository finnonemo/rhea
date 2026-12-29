# Toggle: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Toggle, and what to write in it, is in its [usage page](../toggle.md).
> The tables are generated from the design's own values.

## Choose a Style and a look

| Need | Use |
|---|---|
| A setting in a form or a page of settings, with its own words | `Style=Default`: Title, switch and Detail |
| A row or a banner that already names the setting | `Style=Toggle only`: the switch alone |

The look depends on the platform:

| Platform | Look |
|---|---|
| Android and web, mobile web on an iPhone too | the one this page draws |
| iOS app | the system's own switch (`UISwitch`, SwiftUI `Toggle`), with its own green, focus and motion. Don't draw one |

On iOS a switch sits only in a list row, at its trailing end, with the title at the leading end.

## Anatomy

```
Title                  Default only, optional: names the setting
Switch                 a track with a thumb: at the end when on, at the start when off
Detail                 Default only, optional: one short line beside the switch
```

## Color

![The switch on and off when enabled, on when disabled and off when read-only, in Light and Dark, with the tokens of the track, the thumb and the texts](pictures/toggle-color.png)

| State | Track, on | Track, off | Track outline | Thumb | Title | Detail |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--layer-selected-inverse` | `--miscellaneous-toggle-off` | none | `--icon-inverse` | `--text-secondary` | `--text-primary` |
| **Pressed** | `--layer-selected-inverse` | `--miscellaneous-toggle-off` | none | `--icon-inverse` | `--text-secondary` | `--text-primary` |
| **Disabled** | `--button-disabled` | `--button-disabled` | none | `--icon-on-color-disabled` | `--text-disabled` | `--text-disabled` |
| **Read-only** | none | none | `--border-subtle` | `--icon-primary` | `--text-secondary` | `--text-primary` |

- These are the Android and web colours. On iOS the system switch brings its own.
- Don't write "On" or "Off" beside the switch: the thumb's place shows the state.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Default | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Detail** | Default | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Default Toggle and a switch alone, each in the Android and web look and in the iOS look: the height, the gaps, the track, the thumb and the text styles](pictures/toggle-size.png)

![The touch targets: the whole Default row, and 48 high round a switch alone](pictures/toggle-touch.png)

| Look | Track | Thumb | Thumb to track edge | Radius |
| --- | --- | --- | --- | --- |
| **Android and web** | 48 × 24 | 18 × 18 | 3 | round |
| **iOS** | 64 × 28 | 38 × 24 | 2 `--spacing-01` | round |

- **Default:** the Title, then 8 (`--spacing-03`), then a row with the switch, 8 and the Detail. The switch sits in a row 28 high.
- It takes the width of its container. The Title and Detail wrap and are never cut; the switch keeps its size and stays at the top.
- **Touch target:** at least 48 high. Default: the whole Title, switch and Detail. Toggle only: 48 × 48 round the Android and web switch, 64 × 48 round the iOS one.

## States

![On and off when enabled, pressed, disabled, read-only and as a skeleton, in Light and Dark](pictures/toggle-states.png)

| State | On the web | What happens |
|---|---|---|
| On, off | `aria-checked="true"`, `"false"` | the thumb moves to the other end and the track changes colour |
| Pressed | `:active` | Android and web: no change of look. iOS: the system's own |
| Focus | `:focus-visible` | a 2 ring in `--focus` round the track, with a 2 gap. It goes round the track only, never the row. iOS draws its own |
| Disabled | `disabled` | the track, thumb and texts dim, and it keeps its value. Say why in the Detail, and how to turn it on |
| Read-only | `aria-readonly="true"` | an outline track, 1 wide, with no fill. It can be focused and read, and a tap changes nothing |
| Skeleton | no text | Android and web: an 18 circle and a 22 × 8 bar, 48 × 28 in all. iOS: a 64 × 28 capsule. Both in `--skeleton-element` |

On iOS, see **Open question 3** for Read-only.

Read-only is for a setting people can see but not change here. A setting that isn't available yet is Disabled.

## Behaviour

- A tap on the switch, the Title or the Detail flips it, and the change takes effect at once. There is no Save button.
- For a choice that waits for a button, such as agreeing to terms, use a Checkbox.
- While the setting loads, show the Skeleton, which is as wide as the switch, so nothing jumps.
- **If the change can't be saved**, move the switch back and say what happened. **Open question 1**
- Android and web: the thumb and track change in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion the thumb jumps and the track fades.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<button type="button" role="switch">` | `UISwitch` | `Role.Switch` |
| Name | the Title, from `aria-labelledby`; the Detail when there is no Title | the same | the same |
| Detail | `aria-describedby` | hint | read after the name |
| State | `aria-checked` | value, on or off | checked |

- **One stop:** the row is one target and takes one focus.
- **What is read:** the name, the role and the state. The words are the screen reader's own.
- **Keep the name the same** when the switch flips.
- **Toggle only** has no words of its own: take the name from the title of the row or banner it is in.
- **Keyboard:** Tab reaches the switch, Space and Enter flip it. A `<button>` does both. **Open question 2**

## Example

One way to write it, not the only one.

```html
<div class="toggle">
  <label for="alerts" id="alerts-title">แจ้งเตือนราคา</label>
  <button type="button" role="switch" id="alerts" aria-checked="true" aria-labelledby="alerts-title" aria-describedby="alerts-detail"></button>
  <label for="alerts" id="alerts-detail">สรุปให้ทุกวัน</label>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A tap on the Title or the Detail flips the switch.
- [ ] Space and Enter flip it; the ring shows for the keyboard and not for a mouse.
- [ ] A screen reader says "switch", the name and on or off.
- [ ] A read-only switch can be focused and doesn't change.
- [ ] A long Thai Title and Detail wrap, and nothing is cut with text at 200%.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--button-disabled` | `Button/button-disabled` | Navy/10A `#01172b1a` | Black/18A `#0000002e` | White/10A `#ffffff1a` | White/10A `#ffffff1a` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-inverse` | `Icon/icon-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--icon-on-color-disabled` | `Icon/icon-on-color-disabled` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--layer-selected-inverse` | `Layer/layer-selected-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--miscellaneous-toggle-off` | `Miscellaneous/toggle-off` | Grey/50 `#7c7c80` | Grey/45 `#8e8e93` | Grey/50 `#7c7c80` | Grey/50 `#7c7c80` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Saving.** The design has no look for a change being saved or one that failed. This draft moves the switch at once, and if saving fails moves it back and shows a message.
2. **Keys.** The design doesn't name them. This draft uses Space and Enter, as a button does.
3. **Read-only on iOS.** The design draws an outline look for it, and the system switch has none. This draft keeps the system switch, lets a tap change nothing, and says in the Detail that it can't be changed here.
