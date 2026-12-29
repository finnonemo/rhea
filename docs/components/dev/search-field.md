# Search field: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. Web and Android look, in px (dp on Android). When to use a Search field, and what to write in it, is in its [usage page](../search-field.md).
> The tables are generated from the design's own values.

On iOS the look differs: a Liquid Glass capsule with no stroke, and the same heights and text colours. Use the system's search field there. Behaviour and Accessibility below apply to it too.

## Anatomy

```
Label                        optional, off by default: only in a form
Field                        the box
  Magnifier                  always
  Value or Placeholder       one line
  Clear or spinner           Clear: while the user edits some text. Spinner: while results load
Helper text                  optional, off by default
```

## Color

![Six states in Light and Dark, with the tokens of the fill, the stroke, the value, the magnifier and Clear](pictures/search-field-color.png)

| State | Field fill | Field stroke | Label | Value | Placeholder | Helper text | Magnifier | At the right end |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Enabled** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | `--icon-secondary` | nothing |
| **Pressed** | `--field-hover` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | `--icon-secondary` | nothing |
| **Focus** | `--field` | `--focus`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | `--icon-secondary` | nothing |
| **Active** | `--background-primary` | `--border-strong`, 3 | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | `--icon-secondary` | Clear, `--icon-primary` |
| **Loading** | `--field` | none | `--text-secondary` | `--text-primary` | `--text-placeholder` | `--text-helper` | `--icon-secondary` | spinner |
| **Disabled** | `--field-disabled` | none | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--text-disabled` | `--icon-disabled` | nothing |

- The design draws no Clear in Focus. This draft shows it there too when there is text. **Open question 2**
- The number after a stroke is its width. Draw the stroke so that it doesn't move the text, for example as an inset `box-shadow`.
- **Icons** are Font Awesome Sharp Solid: `magnifying-glass` and, for Clear, `circle-xmark`.
- **Skeleton**, while the screen first loads: the box alone, in `--skeleton-element`. No icon, text, label or helper text.
- **Spinner**: a quarter arc in `--miscellaneous-interactive` on a ring in `--border-on-color`, one turn a second. At 24 the ring is 20 across and 3 thick; at 20 it is 15 and 2.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Label** | Large | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Label** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Label** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Value, placeholder** | Large | Body | 17 / 1.0625 | 24 / 1.5 | 400 |
| **Value, placeholder** | Medium | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Value, placeholder** | Small | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Helper text** | All | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![A Large field with a Label: 56 high, 8 under the Label, 16 at each side and between its parts, with the magnifier first and Clear last](pictures/search-field-structure.png)

![Large, Medium and Small: 56, 48 and 36 high, with 16 at each side](pictures/search-field-size.png)

![A Small field, 36 high, at the top of a tap target 48 high](pictures/search-field-touch.png)

| Size | Field min height | Tap target, at least | Padding left, right | Gap inside | Radius | Magnifier and Clear | Spinner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Large** | 56 `--sizing-control-large` | 56 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 17 | 24 |
| **Medium** | 48 `--sizing-control-medium` | 48 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |
| **Small** | 36 `--sizing-control-small` | 48 | 16 `--spacing-05` | 16 `--spacing-05` | 8 `--radius-sm` | 15 | 20 |

- In px, with the token's name in code where it has one.
- 8 between the Label, the Field and the helper text. The field fills its column's width.
- Heights are minimums. The field grows when the user enlarges text; never fix its height.
- A tap anywhere in the tap target focuses the input. On Small, the design puts the extra 12 below the field.
- Medium is the default: a toolbar or above a list. Large is for a screen whose one task is the search. Small is for a table's toolbar and other dense places.
- The value and the placeholder stay on one line and end in "…". While the user edits, a long value scrolls; it never runs under Clear.
- Give Clear a hit area 48 wide and 48 high round the icon, without changing the look. **Open question 1**

## States

![The field in each state in Light and Dark, empty and with text](pictures/search-field-states.png)

The box holds the input and the Clear button. So the state sits on the input, and the box takes its look from it: `.field:has(input:focus)` and so on. Don't use `:focus-within` or a plain `.field:active` for the look.

| State | On the input | When |
|---|---|---|
| Enabled | default | |
| Pressed | `:active` | while the pointer or finger is down on the input |
| Active | `:focus`, reached by a click or a tap | while the user edits |
| Focus | `:focus`, reached from the keyboard | while the user edits, after moving to the field with the Tab key |
| Loading | `aria-busy="true"` | the results take more than a moment |
| Disabled | `disabled` | the search can't be used now |
| Skeleton | no input | while the screen first loads |

There is no Error, Success, Warning or Read-only state.

**Telling Focus from Active on the web:** CSS alone can't, because `:focus-visible` matches an input however it was reached. Remember the last input in script: a Tab key press sets `data-input="keyboard"` on the page's root, a `pointerdown` sets `data-input="pointer"`. Active is the default, so a field still shows it is in use if the script doesn't run.

Loading keeps the look of focus: a focused field keeps its Active or Focus fill and stroke while the spinner shows. **Open question 6**

## Behaviour

- A stroke or fill changes in 70 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`, and Clear fades in the same way. With reduced motion, Clear shows at once.

### Typing and results

- The list under the field narrows as the user types. There is no Search button.
- When the search opens a results page instead, it runs on Enter or the keyboard's search key. Use `inputmode="search"` or the platform's search action.
- On focus, before the user types, show their recent searches. The first character replaces them with matches.
- While new results load, keep the old list. The spinner takes Clear's place. The user can go on typing, and only the answer to the newest text is shown.
- When nothing matches, show an empty state that names the query and offers a way on. Never leave the space blank.

### Clear

- Clear shows from the first character, while focus is in the field or on Clear. It hides when the field is empty or loses focus. **Open question 2**
- A press empties the field, puts focus back in the input and shows the list as it was before typing.
- A press must not take focus or close the keyboard on the way.
- If Clear has focus when the spinner takes its place, move focus to the input.
- **Esc** empties the field too.
- Hide the browser's own clear button: `input::-webkit-search-cancel-button { appearance: none; }`.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Element | `<input type="search">` in a `<search>` or `role="search"` | the system search field | `SearchView`, or a `TextField` with the search action |
| Name | the Label; with none, an `aria-label` that says what is searched | the same, as the accessibility label | the same, as the content description |
| Clear | `<button type="button">` with an `aria-label` | a button, "Clear text" | a button with a content description |
| Helper text | `aria-describedby` | hint | read after the name |
| Keyboard | Tab: input, then Clear. Enter searches, Esc empties | | |
| Disabled | out of the Tab order | announced as dimmed | announced as disabled |

- The placeholder is never the name, even when its words are the same.
- Hide the magnifier and the spinner from a screen reader.
- **Say what was found.** After the list changes, put the number of results, or that there are none, in a polite live region (`role="status"`). Say it when the user pauses, not at each character, and don't move focus. **Open question 3**
- When Clear has keyboard focus, draw a 2 ring in `--focus` round its icon, with a 2 gap. **Open question 4**

## Example

One way to write it, not the only one.

```html
<form role="search">
  <div class="field">
    <span class="icon icon-magnifying-glass" aria-hidden="true"></span>
    <input type="search" name="q" autocomplete="off"
           aria-label="ค้นหากองทุนและหุ้น" placeholder="ค้นหากองทุน หุ้น">
    <button type="button" aria-label="ล้างข้อความ" hidden>
      <span class="icon icon-circle-xmark" aria-hidden="true"></span>
    </button>
  </div>
  <p role="status"></p>
</form>
```

## Check your build

- [ ] Every colour comes from a token in the table above, with no hex in the component.
- [ ] Only one clear button shows, yours and not the browser's.
- [ ] The Tab key reaches Clear, and Clear puts focus back in the input.
- [ ] Esc empties the field.
- [ ] A screen reader names the field and says how many results there are.
- [ ] A Small field takes a tap anywhere in 48 of height.
- [ ] A slow, older answer never replaces a newer one.
- [ ] With text at 200%, nothing is cut except a long value or placeholder.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--background-primary` | `Background/background-primary` | Grey/0 `#ffffff` | Grey/75 `#333335` | Grey/95 `#161618` | Grey/100 `#000000` |
| `--border-on-color` | `Border/border-on-color` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` | Black/5A `#0000000d` |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--field` | `Field/field` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--field-disabled` | `Field/field-disabled` | Navy/5A `#01172b0d` | Black/8A `#00000014` | White/3A `#ffffff08` | White/3A `#ffffff08` |
| `--field-hover` | `Field/field-hover` | Navy/12A `#01172b1f` | Black/30A `#0000004d` | White/15A `#ffffff26` | White/15A `#ffffff26` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--miscellaneous-interactive` | `Miscellaneous/interactive` | Indigo/75 `#5251ed` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--skeleton-element` | `Skeleton/skeleton-element` | Navy/15 `#d9dcdf` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-helper` | `Text/text-helper` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-placeholder` | `Text/text-placeholder` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **Clear's hit area.** The design gives Clear no target of its own. This draft gives it 48 × 48.
2. **Clear in keyboard focus.** The design draws Clear while the user edits after a click or a tap, and not in the Focus state. This draft shows it there too, or the keyboard could not reach it.
3. **Reading out the results.** The design doesn't say. This draft reads the number of results after a pause in typing.
4. **Clear's focus look.** The design has none. This draft adds a ring round the icon.
5. **Hover.** The design has no hover look, so this draft shows no change on hover.
6. **Loading while focused.** The design draws Loading with the resting look only. This draft keeps the focused look, so the user can see where they are typing.
