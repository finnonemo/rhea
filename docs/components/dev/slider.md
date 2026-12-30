# Slider: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Sizes are in px (pt, dp). When to use a Slider, and what to write in it, is in its [usage page](../slider.md).
> The tables are generated from the design's own values.

## Choose Layout, Type and Ends

| Need | Use |
|---|---|
| One value | Layout=Single |
| A lower and an upper bound | Layout=Range |
| In a form | Type=Inset |
| A row in a settings list | Type=Full-bleed |
| Ends shown as pictures, such as a quiet and a loud speaker | Ends=Icon, with Min and Max on |
| Ends shown as figures | Ends=Text, with Min and Max on |
| A level judged by eye | continuous: no Ticks |
| A few set steps, up to 10 | stepped, with Ticks |
| A wide range where the user also needs an exact figure | Number field on |

The look depends on the platform:

| Platform | Look |
|---|---|
| Android and web, mobile web on an iPhone too | the Android and web look on this page |
| iOS app | the system's own slider (SwiftUI `Slider`, iOS 26 and later), with its own knob, ticks, motion and haptics. The iOS look on this page shows what to expect |

SwiftUI `Slider` has one thumb. For a Range on iOS, draw the iOS look on this page, and make each thumb its own adjustable element. **Open question 8**

## Anatomy

```
Header                 optional, on by default
  Title                names what it sets; wraps
  Value                the figure with its unit, at the end; one line
Rail                   at least 48 high: the touch area
  Lower field          Range with number fields only
  Min                  optional: a glyph or a figure
  Track                the whole range
    Fill               from the minimum to the thumb; Range: between the two thumbs
    Thumb              one, or two for Range
    Ticks              optional: five dots under the track
  Max                  optional: a glyph or a figure
  Number field         optional; Range: the upper one
Value pin              optional: the figure over the thumb while it is dragged
Divider                Full-bleed only, optional, under the row
```

![A Range slider, a slider with ticks, one with a number field, one with a value pin and a Full-bleed one](pictures/slider-types.png)

- The five ticks mark that a slider is stepped, whatever its number of steps. **Open question 3**
- The value pin is for a slider with no Header, on Android and web, on a Single slider. It shows while the thumb is dragged, and while the thumb has keyboard focus (**Open question 7**). It is padding 8 `--spacing-03` by 12 `--spacing-04`, a round head 8 above the thumb with a short point down.
- Ends glyphs are 24 wide. The default pair is `volume-low` and `volume-high`; change both to suit what the slider sets.
- With number fields on a Range, leave Min and Max off.

## Color

![A slider when enabled, pressed and disabled, in each look, in Light and Dark, with the tokens of the fill, the thumb, the track, the texts and the glyphs](pictures/slider-color.png)

| State | Fill, Android and web | Thumb, Android and web | Fill, iOS | Thumb, iOS | Track, both |
| --- | --- | --- | --- | --- | --- |
| **Enabled** | `--icon-primary` | `--icon-primary` | `--support-info` | `--icon-on-color` | `--layer-03` |
| **Pressed** | `--miscellaneous-interactive` | `--miscellaneous-interactive` | `--support-info` | clear glass | `--layer-03` |
| **Disabled** | `--border-disabled` | `--border-disabled` | `--border-disabled` | `--icon-on-color` | `--layer-03` |

| State | Title | Value and end texts | End glyphs | Ticks | Number field | Its figure |
| --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--text-primary` | `--text-secondary` | `--icon-secondary` | `--icon-secondary` | `--field` | `--text-primary` |
| **Pressed** | `--text-primary` | `--text-secondary` | `--icon-secondary` | `--icon-secondary` | `--field` | `--text-primary` |
| **Disabled** | `--text-disabled` | `--text-disabled` | `--icon-disabled` | `--icon-disabled` | `--field-disabled` | `--text-disabled` |

- Under each thumb's colour, fill the thumb with `--background-primary`, so that a see-through colour doesn't show the track through it. The pressed glass on iOS has no such fill.
- On a Range, only the thumb being dragged takes the Pressed thumb colour. The fill between the thumbs takes the Pressed fill colour.
- The value pin is `--background-inverse`, its text `--text-inverse`.
- A Full-bleed row is filled with `--layer-01`. Its divider is 1 high in `--border-subtle`, 16 in from each side.
- On iOS in Light, the white thumb has low contrast on the track. The Value text and the thumb's shadow help; keep both. **Open question 6**

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | all | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Value** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Min and Max texts** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Figure in the number field** | all | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value pin** | Android and web | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A slider in each look, and a Full-bleed Range with number fields: the padding, the gaps, the track, the thumb, the fields and the text styles](pictures/slider-size.png)

| Look | Track height | Thumb | Gap in the rail | Padding left, right | Touch height |
| --- | --- | --- | --- | --- | --- |
| **Android and web** | 4 `--spacing-02` | 24 × 24 | 16 `--spacing-05` | 16 `--spacing-05` | 48 |
| **iOS** | 6 | 38 × 24 | 28 | 16 `--spacing-05` | 48 |

| Type | Padding top, bottom | Header to rail | Height with the Header |
| --- | --- | --- | --- |
| **Inset** | 0 `--spacing-00` | 8 `--spacing-03` | 80 |
| **Full-bleed** | 12 `--spacing-04` | 8 `--spacing-03` | 104 |

- In px, with the token's name in code where it has one.
- The Header has 16 `--spacing-05` at each side and 8 `--spacing-03` between the Title and the Value. The component brings these 16 itself, so give it the full width of the column.
- Heights are for a one-line Title. A longer Title wraps and the slider grows.
- The number field is at least 48 × 48, padding 12 `--spacing-04` left and right, radius 8 `--radius-sm`. It grows with its figure, and the track takes the space that is left.
- A tick is 4 × 4.
- Track and thumb ends are fully round.

### Where the thumb sits

The thumb's centre is at the value's share of the track: `(value − min) / (max − min)`. At the minimum and the maximum, half of the thumb passes the track's end, into the padding. On iOS the 38 thumb passes the 16 padding by 3.

### Touch target

![The 48 high touch area of a slider in each look and of a Range slider, with the thumb boxed inside it](pictures/slider-touch.png)

- The rail is at least 48 high and all of that height over the track works, not only the drawn thumb of 24.
- On a Range, each thumb's own target is 48 × 48 round its centre. Where the two overlap, see Behaviour. **Open question 1**

## States

![Enabled, pressed, disabled and skeleton sliders in each look, in Light and Dark](pictures/slider-states.png)

| State | On the web | What happens |
|---|---|---|
| Pressed | while the thumb is held or dragged (`:active`) | Android and web: the thumb and the fill change colour. iOS: the knob turns to clear glass |
| Focus | `:focus-visible` | Android and web: a 2 ring in `--focus` round the thumb that has focus, 2 out from it (32 across). iOS draws its own |
| Disabled | `disabled` | the title, figures, glyphs, ticks and fill dim, and the thumb on Android and web. The iOS thumb stays white. No drag, tap, key or typing changes the value |
| Skeleton | no control | a 40 × 8 bar for the Title, a 16 × 8 bar for Min and Max, and the track and the value, all in `--skeleton-element`. No thumb, ticks or field |

There is no Hover look, no Read-only look and no Error look on the track. Where a value can't be changed for good, show it as text.

## Behaviour

### Drag and tap

- **Drag:** the thumb follows the finger or pointer, and the Value text changes as it moves. The drag keeps going when the finger leaves the rail, and stops at the ends.
- **Tap or click on the track:** the thumb moves to that point. On a Range, the nearer thumb moves.
- **The value used by the screen** may wait for the release, when reading it costs something, such as a search. The Value text never waits. **Open question 4**
- **Without dragging:** a single tap on the track sets the value, and the number field sets an exact one. Turn the number field on where the exact figure matters. Keys alone are not enough, because a person may use one finger or a head pointer and no keyboard.

### Steps

- **Stepped:** the value is always `min + n × step`, and the thumb jumps from step to step while dragged. Choose a step that reaches the maximum.
- **Continuous:** any point of the track. Keys still need a step: use one unit of the value, such as 1%, or a hundredth of the range. **Open question 3**

### Range

- The two thumbs never cross. A dragged thumb stops at the other one.
- They may meet at the same value. When both sit there, the first move picks the thumb: towards the minimum takes the lower, towards the maximum takes the upper. A tap below that point moves the lower thumb, above it the upper one. **Open question 1**
- A tap the same distance from both thumbs moves the lower one.
- The Value text is the lower figure, an en dash, then the upper: "฿2,000–฿8,000".

### Inside a page that scrolls

- A swipe that starts up or down on the slider scrolls the page and leaves the value alone. A sideways move drags the thumb. On the web, set `touch-action: pan-y` on the rail.
- Move the thumb for a tap when the finger lifts, not when it lands, so that the start of a scroll changes nothing.
- If the system takes the gesture away (`pointercancel`), put back the value from before it.
- **Open question 2**

### Number field

- The field and the thumb stay the same: a drag writes the field, and a typed figure moves the thumb.
- A typed figure is taken on Enter or when focus leaves the field. **Open question 5**
- A figure outside the range is an error with a message that says the limit, such as "ต้องไม่เกิน 100". Don't move it to the nearest end without saying so. On a Range, a lower figure above the upper one is the same kind of error. A drag or a key never leaves the range.
- Show the message below the slider, and set `aria-invalid="true"` on the field. **Open question 5**

### Motion and haptics

| Change | Web and Android | Reduced motion |
|---|---|---|
| The thumb follows a drag | none, it tracks the finger | the same |
| Pressed colours | 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)` | the same |
| The thumb jumps to a tap | 150 ms, the same curve | at once |

- **Haptics:** one light impact for each step crossed. A continuous slider gives one at the minimum and at the maximum only. A tap gives one when the thumb arrives.
- iOS uses the system's motion and haptics.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="range">`, or `role="slider"` | `Slider` | `Slider`, `RangeSlider` |
| Name | the Title, by `<label>` or `aria-labelledby`; with no Header, `aria-label` | the Title | the Title |
| Value | `aria-valuemin`, `aria-valuemax`, `aria-valuenow` (the input sets them from `min`, `max`, `value`) | adjustable trait | range info and `setProgress` |
| Value with its unit | `aria-valuetext`, such as "50 เปอร์เซ็นต์" or "฿2,000" | `accessibilityValue` | the state description |
| Disabled | `disabled` | dimmed | disabled |

- **What is read:** the name, the value with its unit, and "slider" or "adjustable". Set the value text whenever the bare number isn't enough: money, a percent, a level's name.
- **While it changes**, the screen reader reads the new value of the slider itself. Don't also put the Value text in a live region.
- **A screen reader adjusts it without a drag:** swipe up or down on iOS, the volume keys or swipes on Android. Each moves one step.
- **Range:** each thumb is its own slider. Name them from the Title and the end, such as "ช่วงราคา ต่ำสุด" and "ช่วงราคา สูงสุด", inside a group named by the Title. With `role="slider"`, set the lower thumb's `aria-valuemax` to the upper value, and the upper thumb's `aria-valuemin` to the lower value. With two `<input type="range">`, keep both at the full range, so that the thumbs stay in place, and stop them in code.
- Hide the ends' glyphs, the ticks and the value pin from screen readers.

### Keyboard

| Key | What happens |
|---|---|
| Tab, Shift + Tab | reaches each thumb and each field, in the order they are drawn: lower field, lower thumb, upper thumb, upper field |
| Right or Up arrow | one step up |
| Left or Down arrow | one step down |
| Page Up, Page Down | a tenth of the range up or down, at least one step |
| Home, End | the minimum, the maximum; on a Range, as far as the other thumb |

In a right-to-left language the slider is mirrored: the minimum is on the right, and Left raises the value.

### Large text

The Title wraps. The Value stays on one line and is never cut; at very large sizes it may move under the Title. The rail keeps its 48 and the thumb its size.

## Example

One way to write it, not the only one.

```html
<div class="slider">
  <label for="risk">ความเสี่ยงที่รับได้</label>
  <span aria-hidden="true">ระดับ 3</span>
  <input type="range" id="risk" min="1" max="5" step="1" value="3" aria-valuetext="ระดับ 3 จาก 5">
</div>
```

```css
.slider input { min-height: 48px; inline-size: 100%; touch-action: pan-y; }
```

A browser's own range input may move the thumb as soon as a finger lands. Test it in a scrolling page before you use it as it is.

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] A press anywhere in the 48 height over the track works.
- [ ] A single tap sets the value, with no drag.
- [ ] Scrolling the page from on top of the slider doesn't change the value.
- [ ] Arrows, Page Up, Page Down, Home and End work, and the ring shows round the thumb that has focus.
- [ ] A screen reader says the name and the value with its unit, once for each change.
- [ ] On a Range, both thumbs can be reached and moved when they sit at the same value, and they never cross.
- [ ] A typed figure out of range shows a message and isn't changed for the user.
- [ ] With reduced motion, the thumb doesn't slide to a tap.
- [ ] With text at 200%, the Title wraps and the Value is whole.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-inverse` | `Background/background-inverse` | Grey/100 `#000000` | Grey/0 `#ffffff` | Grey/0 `#ffffff` | Grey/0 `#ffffff` |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-disabled` | `Border/border-disabled` | Navy/45A `#01172b73` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-on-color` | `Icon/icon-on-color` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-01` | `Layer/layer-01` | White/100 `#ffffff` | Grey/70 `#3a3a3c` | Grey/85 `#242426` | Grey/90 `#1c1c1e` |
| `--layer-03` | `Layer/layer-03` | Navy/10 `#e6e8ea` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--support-info` | `Support/support-info` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Thumbs that meet.** The design says they never cross, not whether they may be equal or which one a press takes then. This draft lets them meet and picks by the first move. Where a range needs a gap, such as a smallest price band, set it and stop the thumbs there. It also gives each thumb of a Range a 48 × 48 target.
2. **Scrolling.** The design doesn't say how a drag and a page scroll are told apart. This draft gives up and down to the page and sideways to the slider, and jumps to a tap on release.
3. **Steps and ticks.** The design draws five ticks for any stepped slider and names no key step for a continuous one. This draft keeps five ticks evenly spaced, so where the steps aren't four equal gaps the dots don't mark them, and uses one unit or a hundredth for keys.
4. **When the value is used.** The design says the Value text follows the drag. This draft lets the screen's own work wait for the release.
5. **The typed figure.** The design doesn't say when it is taken, or draw where the error goes. This draft takes it on Enter or when focus leaves, and puts the message below the slider, as a text field's.
6. **Contrast of the iOS thumb.** The white thumb is under 3:1 on the track in Light, and on the blue fill in Dark. It is a known gap in the design.
7. **The value pin and keys.** The design shows the pin while the thumb is dragged. This draft shows it too while the thumb has keyboard focus, because with no Header there is no other figure on screen.
8. **Range on iOS.** The design says iOS uses the system's slider, which has one thumb. This draft draws a Range in the app with the iOS look.
