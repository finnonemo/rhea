# Progress steps: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use Progress steps, and what to write in them, is in its [usage page](../progress-steps.md).
> The tables are generated from the design's own values, except the sizes of the Medium and Small icons and the whole-step heights, which were read in the design file.

Progress steps show a process as named steps in a fixed order: which are done, which one is under way and which are still to come. **It is an ordered list, not tabs and not a menu.** A tap on a step changes nothing, and the arrow keys do nothing. To switch between sections, use [Tabs](tabs.md).

## Choose Direction, Size and Artwork

| Need | Use |
|---|---|
| The full status of an order or a request, with dates | Vertical: step 1 at the top |
| A history with the newest step first | Vertical reverse: step 1 at the bottom |
| A form of several screens, or a short status in a card, with short labels | Horizontal: left to right |
| Fewer lines | Size Compact: no Optional label |

| Artwork | Looks like | Direction | Size |
|---|---|---|---|
| Large, the default | a 36 circle with a number or an icon | all | Standard only |
| Medium, Small, X small | an icon or a dot | all | both |
| None | the line alone | all | both |
| Bar | one segment of a bar | Horizontal only | both |

- Every step in one list has the same Direction, Size and Artwork. The one exception: in an X small list the current step is Small, so it stands out.
- Use three steps or more. **Joined** is a Bar of two steps with no gap, for the two ends of a closed order, for example cancelled and refunded.

| Artwork | Drawn as | Size | Text beside or under it |
| --- | --- | --- | --- |
| **Large** | a filled circle with a number or an icon | 36 `--sizing-control-small` | Vertical, Horizontal |
| **Medium** | an icon, 17 | 24 | Vertical, Horizontal |
| **Small** | an icon, 13 | 20 | Vertical, Horizontal |
| **X small** | a dot | 10 | Vertical, Horizontal |
| **None** | the line alone | line 2 | Vertical, Horizontal |
| **Bar** | one segment of a bar | height 8, Compact 4 | Horizontal only |

## Anatomy

```
List                       the steps, in order
  Step                     full width (Vertical), or an equal share of it (Horizontal)
    Line before            not on the first step
    Marker                 number or icon; or a dot, a bar segment, or nothing
    Line after             not on the last step
    Step label             wraps, never cut
    Optional label         a date, an expected time, or what went wrong
    Detail                 optional, more about the current step
    Trailing               Vertical only, optional: a label, a chevron or buttons
    Divider                Vertical Standard only
```

## Color

![One step with a numbered marker in each of the nine states, in Light and Dark, with the tokens of the marker, its content, the label and the two lines](pictures/progress-steps-color.png)

**Large marker and labels**

| State | Marker fill | In the marker | Its colour | Step label | Optional label |
| --- | --- | --- | --- | --- | --- |
| **Incomplete** | `--layer-03` | the step number | `--text-secondary` | `--text-primary` | `--text-secondary` |
| **Current** | `--border-strong` | the step number | `--text-inverse` | `--text-primary` | `--text-secondary` |
| **Completed** | `--border-strong` | `check` | `--icon-inverse` | `--text-primary` | `--text-secondary` |
| **Error** | `--support-error` | `xmark` | `--icon-inverse` | `--text-primary` | `--text-secondary` |
| **Disabled** | `--layer-03` | the step number | `--text-disabled` | `--text-disabled` | `--text-disabled` |
| **Skeleton** | `--skeleton-background` | empty | none | no text | no text |
| **Success** | `--support-success` | `check` | `--icon-inverse` | `--text-primary` | `--text-secondary` |
| **Closed** | `--border-strong` | `minus` | `--icon-inverse` | `--text-primary` | `--text-secondary` |
| **Loading** | `--border-strong` | `spinner` | `--icon-inverse` | `--text-primary` | `--text-secondary` |

**Medium, Small and X small**

| State | Medium and Small: icon | Icon colour | X small: dot |
| --- | --- | --- | --- |
| **Incomplete** | `circle` | `--icon-secondary` | `--icon-secondary` |
| **Current** | `circle-dot` | `--border-strong` | `--border-strong` |
| **Completed** | `circle-check` | `--border-strong` | `--border-strong` |
| **Error** | `circle-xmark` | `--support-error` | `--support-error` |
| **Disabled** | `circle` | `--icon-disabled` | `--icon-disabled` |
| **Skeleton** | `circle` | `--skeleton-background` | `--skeleton-background` |
| **Success** | `circle-check` | `--support-success` | `--support-success` |
| **Closed** | `circle-minus` | `--border-strong` | `--border-strong` |
| **Loading** | `spinner` | `--border-strong` | `--border-strong` |

**Bar**

| State | Track | Filled | Fill colour |
| --- | --- | --- | --- |
| **Incomplete** | `--layer-03` | none | none |
| **Current** | `--layer-03` | 50% | `--support-info` |
| **Completed** | `--layer-03` | 100% | `--support-info` |
| **Error** | `--layer-03` | 100% | `--support-error` |
| **Disabled** | `--layer-03` | none | none |
| **Skeleton** | `--skeleton-background` | none | none |
| **Success** | `--layer-03` | 100% | `--support-success` |
| **Closed** | `--layer-03` | 100% | `--border-strong` |
| **Loading** | `--layer-03` | a light that moves across | `--support-info` |

**Lines**

| State | Line before the step | Line after the step |
| --- | --- | --- |
| **Incomplete** | `--layer-03` | `--layer-03` |
| **Current** | `--border-strong` | `--layer-03` |
| **Completed** | `--border-strong` | `--border-strong` |
| **Error** | `--border-strong` | `--layer-03` |
| **Disabled** | `--layer-03` | `--layer-03` |
| **Skeleton** | `--layer-03` | `--layer-03` |
| **Success** | `--border-strong` | `--border-strong` |
| **Closed** | `--border-strong` | `--border-strong` |
| **Loading** | `--border-strong` | `--layer-03` |

- "Before" is the side toward the previous step: above in Vertical, below in Vertical reverse, left in Horizontal.
- The steps have no fill: the surface shows through.
- The Vertical Standard Divider is 1 high in `--border-subtle`. It starts where the text starts and runs to the step's edge, under every step, the last one too.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Step label** | Vertical | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Step label** | Horizontal | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Optional label** | Vertical | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Optional label** | Horizontal | Caption 1 | 12 / 0.75 | 18 / 1.125 | 400 |
| **Number in the marker** | Large | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Detail** | all | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Trailing label** | Vertical | Callout | 16 / 1 | 24 / 1.5 | 400 |
| **Trailing paragraph** | Vertical | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.
- Horizontal text is centred under its marker. With Bar it is aligned left.

## Structure and size

![A Vertical Standard step, a Vertical Compact step, a Horizontal step and a Horizontal Bar step, with their heights, padding, gaps and text styles](pictures/progress-steps-size.png)

**Vertical and Vertical reverse**

| Size | Min height | Marker column | Text padding top, bottom | Step label to Optional label | Padding right |
| --- | --- | --- | --- | --- | --- |
| **Standard** | 56; 84 with an Optional label | 64 `--spacing-10` | 16 `--spacing-05` | 4 `--spacing-02` | 16 `--spacing-05` |
| **Compact** | 48 | 64 `--spacing-10` | 12 `--spacing-04` | no Optional label | 16 `--spacing-05` |

- The line is 2 `--spacing-01` wide, in the middle of the marker column, and runs from step to step with no gap. It stops at the marker's box, so a Medium or Small icon, which doesn't fill its box, shows a small gap.
- The height is a minimum: a step grows with its text, and the lines grow with it.

**Horizontal**

| Size | Marker to text | Between steps | Line |
| --- | --- | --- | --- |
| **Standard** | 8 `--spacing-03` | 0: the lines meet | 2 `--spacing-01` |
| **Compact** | 4 `--spacing-02` | 0: the lines meet | 2 `--spacing-01` |
| **Bar**, both sizes | 8 `--spacing-03`, Compact 4 `--spacing-02` | 8 `--spacing-03` | none |

- The steps share the width equally. Each line fills the space from its marker to the edge of its step.

![Four steps in Vertical, in Vertical reverse, in Horizontal at 343 wide, and as a Horizontal Bar whose longer labels wrap](pictures/progress-steps-structure.png)

### Narrow screens and large text

- A label wraps. It is never cut and never shown with an ellipsis.
- At 343 wide, each of four Horizontal steps has about 86. Keep labels to one or two short words.
- When a Horizontal label would break inside a word, or the user's text size makes the row hard to read, draw the same steps Vertical. The list, its order and what is read stay the same. **Open question 1**
- The design draws the Large marker at 36. Size the marker and its number in rem, so that they grow together. **Open question 2**

## Which parts can be pressed

The marker, the lines and the labels can't be pressed and take no focus. Only the Trailing part can hold a control.

![A current step with each kind of Trailing part: a label, a chevron, a label with a chevron, two icon buttons and a button](pictures/progress-steps-trailing.png)

| Trailing | What it is | Pressed |
|---|---|---|
| Label | a value and a second line, as text | no |
| Button | a Secondary, Small [Button](button.md) | the button only |
| Icon buttons | up to two Secondary, Small [Icon buttons](icon-button.md) | each button |
| Chevron, Disclosure (label and chevron) | a sign that the step opens something | the whole step, as one link or button. **Open question 3** |

- The chevron is in `--icon-secondary`. A Disabled step's buttons are disabled too.
- Trailing is for Vertical. Vertical reverse and Horizontal have none.

## States

![Medium, X small and Bar steps in each of the nine states, in Light and Dark](pictures/progress-steps-states.png)

Your app sets a step's state. The user doesn't.

| State | Meaning | Large marker | Also set |
|---|---|---|---|
| **Incomplete** | still to come | number, light fill | |
| **Current** | under way, one step only | number, strong fill | `aria-current="step"` |
| **Completed** | done and checked by your app | check | |
| **Error** | it failed | cross | say what happened and what to do in the Optional label |
| **Disabled** | can't be reached now | number, dim number and labels | |
| **Success** | the process ended well | check, green | |
| **Closed** | the process ended by a cancel or a refund | minus | |
| **Loading** | waiting on this step | spinner | `aria-current="step"` |
| **Skeleton** | the status is loading | empty circle, a bar of 80 × 8 for the text | `aria-busy="true"` on the list |

- There is no Hover, pressed or focus look for a step.
- A list that failed to load is the screen's error message with a retry, not Error steps.

### Telling the states apart without colour

| Artwork | What tells them apart | Where only colour or lightness does |
|---|---|---|
| Large | number, check, cross, minus, spinner | Current and Incomplete differ by a strong or light fill; Disabled is a dimmer Incomplete; Success and Completed are both a check |
| Medium, Small | icon shapes | Incomplete and Disabled are the same circle; Success and Completed are both a circle with a check |
| X small, None | nothing but colour and the lines | every state; the Small current step of X small is the one help |
| Bar | how much is filled: none, half or all | Completed, Error, Success and Closed are all full; Incomplete and Disabled are the same empty track, with only the label dimmer |

Don't depend on colour. Every step carries its state in words for a screen reader, and an Error step also shows words. With X small, None or Bar, name the current step or any failure in text near the list. **Open question 4**

## Behaviour

- One step is Current or Loading at a time, or none once the process has ended.
- Mark a form's step Completed only after its input is valid. A wrong field says so in its own message.
- After an Error step, the later steps stay Incomplete.
- A marker or line that changes colour takes 150 ms, `cubic-bezier(0.2, 0, 0.38, 0.9)`. With reduced motion, it changes at once. The spinner and the Loading bar's light stop too.

### When the step changes

The design doesn't say what is announced or where focus goes. This draft: **Open question 5**

| Change | Focus | Announced |
|---|---|---|
| The user presses Next or Back, and a new screen shows | to the screen's heading | the heading, which includes the count: "ขั้นที่ 2 จาก 4 ยืนยันตัวตน" |
| A status changes while the user watches | stays where it is | one polite message: the step's label and its new state |
| A failure | stays; after a form is sent, goes to the error message or the wrong field | the error message |

- Keep the live region (`role="status"`) on the page from the start and change only its text. Don't make the whole list live.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| List | `<ol role="list">` with an `aria-label` | a list container | a list, with `CollectionInfo` |
| Step | `<li>` | static text, one stop | a list item, one stop |
| Current | `aria-current="step"` | in the state words | in the state words |
| State | hidden text | in the value | in the state description |
| Marker, lines, Divider | `aria-hidden="true"` | hidden | hidden |

- **What is read:** the place, the label, the state, then the Optional label: "ขั้นที่ 2 จาก 4, ยืนยันตัวตน, กำลังดำเนินการ, ใช้เวลา 5 นาที". **Open question 6**
- **State words:** Completed "เสร็จแล้ว", Current "กำลังดำเนินการ", Incomplete "ยังไม่ถึง", Error "ไม่สำเร็จ", Disabled "ไม่พร้อมใช้งาน". This draft adds Success "สำเร็จ", Closed "ปิดรายการ" and Loading "กำลังประมวลผล".
- Read a Disabled step too: it tells the user a step they will not reach.
- **Skeleton:** say "กำลังโหลด" once for the list, not for each step.
- **Vertical reverse:** keep the steps in the code from step 1, and reverse only how they are drawn (`flex-direction: column-reverse`). A screen reader then reads step 1 first. **Open question 7**
- `role="list"` keeps the list in browsers that drop it when you remove the numbers with CSS.

## Example

One way to write it, not the only one.

```html
<ol class="progress-steps" role="list" aria-label="การเปิดบัญชี">
  <li class="step is-completed">
    <span class="marker" aria-hidden="true">✓</span>
    <span class="visually-hidden">ขั้นที่ 1 จาก 3,</span>
    <span class="label">กรอกข้อมูล</span>
    <span class="visually-hidden">, เสร็จแล้ว</span>
  </li>
  <li class="step is-current" aria-current="step">
    <span class="marker" aria-hidden="true">2</span>
    <span class="visually-hidden">ขั้นที่ 2 จาก 3,</span>
    <span class="label">ยืนยันตัวตน</span>
    <span class="visually-hidden">, กำลังดำเนินการ</span>
  </li>
  <li class="step is-incomplete">
    <span class="marker" aria-hidden="true">3</span>
    <span class="visually-hidden">ขั้นที่ 3 จาก 3,</span>
    <span class="label">เปิดบัญชี</span>
    <span class="visually-hidden">, ยังไม่ถึง</span>
  </li>
</ol>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] It is a list: a screen reader says each step's place, label and state.
- [ ] Only one step has `aria-current="step"`.
- [ ] Tab skips the steps and reaches only the Trailing controls.
- [ ] Turn the screen grey: the current step and any failure can still be found.
- [ ] A long Thai label wraps and is never cut.
- [ ] With text at 200%, no label breaks inside a word and no number leaves its marker.
- [ ] Going to the next screen moves focus to its heading.
- [ ] With reduced motion, nothing moves.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--border-strong` | `Border/border-strong` | Navy/100 `#01172b` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--border-subtle` | `Border/border-subtle` | Black/12A `#0000001f` | White/18A `#ffffff2e` | White/18A `#ffffff2e` | White/18A `#ffffff2e` |
| `--focus` | `Focus/focus` | Indigo/65 `#6968ef` | Indigo/40 `#a3a2f5` | Indigo/55 `#807ff2` | Indigo/55 `#807ff2` |
| `--icon-disabled` | `Icon/icon-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--icon-inverse` | `Icon/icon-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--layer-03` | `Layer/layer-03` | Navy/10 `#e6e8ea` | Grey/60 `#545456` | Grey/70 `#3a3a3c` | Grey/70 `#3a3a3c` |
| `--skeleton-background` | `Skeleton/skeleton-background` | Navy/10 `#e6e8ea` | Grey/65 `#48484a` | Grey/80 `#2c2c2e` | Grey/80 `#2c2c2e` |
| `--support-error` | `Support/support-error` | Red/125 `#d60808` | Red/75 `#f96565` | Red/110 `#f61515` | Red/115 `#f30909` |
| `--support-info` | `Support/support-info` | Indigo/100 `#1817e7` | Indigo/30 `#bab9f8` | Indigo/45 `#9797f4` | Indigo/50 `#8c8bf3` |
| `--support-success` | `Support/support-success` | Green/135 `#009646` | Green/115 `#00c45b` | Green/115 `#00c45b` | Green/115 `#00c45b` |
| `--text-disabled` | `Text/text-disabled` | Black/45A `#00000073` | White/45A `#ffffff73` | White/45A `#ffffff73` | White/45A `#ffffff73` |
| `--text-inverse` | `Text/text-inverse` | White/100 `#ffffff` | Black/85A `#000000d9` | Black/85A `#000000d9` | Black/85A `#000000d9` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

1. **When Horizontal becomes Vertical.** The design says labels wrap, but not what to do when the row gets too narrow. This draft changes to Vertical when a label would break inside a word.
2. **The Large marker at large text.** It is drawn at a fixed 36. This draft grows it with the text.
3. **A step with a chevron.** The design draws the chevron but no pressed or focus look, and says the steps aren't interactive. This draft makes the whole step one link or button, with a 2 ring in `--focus` just inside it.
4. **States told apart by colour alone.** See the table above. This draft adds words. A heavier Step label on the current step, or a different icon for Success, would fix more of it in the design.
5. **Announcement and focus on a change of step.** The design has no rule. The table under "When the step changes" is this draft's.
6. **The count in what is read.** The design lets the list give the order and doesn't read the number. This draft adds "ขั้นที่ 2 จาก 4" as hidden text, because not every screen reader says a list item's place. Check that yours doesn't say it twice. The new state words are this draft's too.
7. **Vertical reverse and reading order.** The screen reads bottom to top and the code from step 1. This draft keeps the code order, which also moves Tab through any buttons from the bottom up.
