# Section heading: specifications

> **Draft, for review.** Build it with any framework: this page fixes what the user sees and what a screen reader says, not your code. The look is the same on web, iOS and Android, in px (pt, dp). When to use a Section heading, and what to write in it, is in its [usage page](../section-heading.md).
> The tables are generated from the design's own values.

## Choose the look and the level

These are two choices. Make each on its own.

**Hierarchy** is how loud the heading looks:

| Hierarchy | Use it for |
|---|---|
| Primary | the heading of a main section of a screen |
| Secondary | a section one step below a Primary one |
| Tertiary | a quiet heading: a long run of similar groups, such as settings |

**The heading level** (`<h2>` to `<h6>` on the web) is yours to choose, from the page's outline. It never follows from Hierarchy: a Tertiary heading can be an `<h2>`.

Give headings of one kind the same Hierarchy.

## Anatomy

```
Section heading
  Title              wraps, never cut
  Description        optional, under the Title; wraps
  Trailing part      optional, at most one: Link, Disclosure, Image or Icon button

Column labels        a different row: labels over the columns of a list, with no Title
```

| Trailing | What it is |
|---|---|
| None | the texts only |
| Link | a [Link](link.md), Primary Medium: one short action on the group, such as to see all of it |
| Disclosure | the group's current value and `angle-right` |
| Image | a picture that belongs to the group |
| Button | an [Icon button](icon-button.md), Secondary Small: one action on the group |
| Column labels | labels over the columns of the rows below |

## Color

![Section headings with a Description, Tertiary, with a Link, with a Disclosure and as Column labels, in Light and Dark, with the token of each part](pictures/section-heading-color.png)

| Part | Token |
| --- | --- |
| **Title**, Primary and Secondary | `--text-primary` |
| **Title**, Tertiary | `--text-secondary` |
| **Description** | `--text-secondary` |
| **Column label** | `--text-secondary` |
| **Link**: text, arrow | `--text-primary`, `--icon-primary` |
| **Disclosure**: Detail | `--text-secondary` |
| **Disclosure**: `angle-right` | `--icon-secondary` |
| **Icon button**: circle, icon | `--button-secondary`, `--icon-primary` |

- The heading has no fill and no line: the page shows through.
- The Link and the Icon button have their own states, on their own pages.

## Typography

| Element | Size | Text style | Font size, px / rem | Line height, px / rem | Weight |
| --- | --- | --- | --- | --- | --- |
| **Title** | Primary | Title 2 | 22 / 1.375 | 32 / 2 | 700 |
| **Title** | Secondary | Title 3 | 20 / 1.25 | 28 / 1.75 | 700 |
| **Title** | Tertiary | Headline | 17 / 1.0625 | 24 / 1.5 | 500 |
| **Description** | every Hierarchy | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Column label** | every Hierarchy | Footnote | 13 / 0.8125 | 20 / 1.25 | 400 |
| **Link** | every Hierarchy | Subheadline | 15 / 0.9375 | 24 / 1.5 | 400 |
| **Detail** | every Hierarchy | Body | 17 / 1.0625 | 24 / 1.5 | 400 |

- The typeface is Finnomena Trek. Use rem in code, so that text follows the reader's own size.

## Structure and size

![Section headings in each Hierarchy, with a Description, with each trailing part and as Column labels, with the height, the padding, the gap and the title's text style](pictures/section-heading-size.png)

Height in px, with a one-line Title and no Description:

| Trailing | Primary | Secondary | Tertiary | Padding top, bottom |
| --- | --- | --- | --- | --- |
| **None** | 64 | 60 | 56 | 24, 8 |
| **Link** | 64 | 64 | 64 | 16, 0 |
| **Column labels** | 52 | 52 | 52 | 24, 8 |
| **Disclosure** | 48 | 44 | 40 | 16, 0 |
| **Image** | 64 | 64 | 64 | 16, 0 |
| **Button** | 64 | 64 | 64 | 16, 0 |

| Part | Size |
| --- | --- |
| **Padding**, left and right | 16 `--spacing-05` |
| **Gap** between the texts and the trailing part | 16 `--spacing-05` |
| **Title to Description** | 0 |
| **Gap** between column labels, and between a Detail and its arrow | 8 `--spacing-03` |
| **Column label over figures**, width | 92 |
| **Link** | 48 high, with its arrow |
| **Icon button** | a 36 circle in a 48 × 48 target |
| **Disclosure arrow** | 17 |
| **Image** | 48 × 48, radius 8 |

- In px, with the token's name in code where it has one.
- **The height is a minimum:** the heading grows when a text wraps or the user enlarges it.
- With None and Column labels, the parts line up at the bottom. With the others, they are centred on each other.
- With Link, Disclosure, Image and Button there is 16 above and nothing below. With None and Column labels there is 24 above and 8 below.
- A Description adds its own lines.
- The heading is as wide as the group it names: the full width on a phone. Its text starts 16 in, as a [List item](list-item.md)'s does.
- It sits on top of its group, with no space of its own under it.
- The texts take the width that is left beside the trailing part. Keep a Link to a word or two.
- **At the largest text sizes**, when the Title gets too narrow to read, put the trailing part under the texts. **Open question 4**

### Column labels

- Each label sits over its column: aligned to the start over names, and to the end over figures.
- The first label takes the width that is left. A label over figures is as wide as the figures under it, 92 as drawn.
- Labels wrap, never cut.

### Touch targets

![A heading with a Link and one with an Icon button, each with its 48 high target](pictures/section-heading-touch.png)

## Behaviour

- The heading itself does nothing: no press, no focus, no states.
- Only the trailing part takes a press: the Link, the Disclosure or the Icon button.
- A Disclosure opens a page about the group. Make its target at least 48 high. It may reach into the space around it. **Open question 1**
- While the rows below load, the heading shows its real words. It has no Skeleton.
- It has no motion of its own.

## Accessibility

| | Web | iOS | Android |
|---|---|---|---|
| Title | `<h2>` to `<h6>` | header trait | `heading()` |
| Description | a `<p>` after the heading | text after the header | text after the heading |
| Link | `<a href>` | link | link |
| Disclosure | `<a href>` to the page. **Open question 1** | button | `Role.Button` |
| Icon button | `<button aria-label>` | button with a label | content description |
| Image | `alt=""`, unless it says something the Title doesn't | hidden | no description |

- **The heading element holds only the Title.** The Description and the trailing part are beside it, not inside it.
- **A trailing action has a name that makes sense on its own.** A screen reader can list all links away from their headings, so "See all" three times tells the user nothing.
  - Link: keep the words on screen and add the group, such as "ดูทั้งหมด กองทุนแนะนำ".
  - Disclosure: the Title and the Detail, such as "แผนลงทุน รายเดือน".
  - Icon button: the action and the group, such as "เพิ่มกองทุนในรายการที่ติดตาม". **Open question 2**
- **Order:** the Title, the Description, then the trailing part. Tab stops only on the trailing part.
- **Column labels are not a heading.** For rows of figures, use a table with these as its column headers. If the rows are a list, put the column's name in the name of each figure. **Open question 3**

## Example

One way to write it, not the only one.

```html
<div class="section-heading">
  <div>
    <h2 id="funds-title">กองทุนแนะนำ</h2>
  </div>
  <a id="funds-all" class="link" href="/funds" aria-labelledby="funds-all funds-title">ดูทั้งหมด</a>
</div>
```

## Check your build

- [ ] Every colour comes from a token in the tables above, with no hex in the component.
- [ ] The heading level fits the page's outline, and changing Hierarchy doesn't change it.
- [ ] A screen reader's list of headings shows the Title alone, with no "See all" in it.
- [ ] Its list of links and buttons makes sense with no headings around it.
- [ ] Tab skips the heading and stops on the trailing part.
- [ ] Each target is at least 48 high.
- [ ] A long Thai title wraps, and with text at 200% nothing is cut.
- [ ] It reads well in Light and in every dark theme you ship.

## Tokens on this page

| In code | In Figma | Light | Ash | Onyx | Dark |
| --- | --- | --- | --- | --- | --- |
| `--button-secondary` | `Button/button-secondary` | Navy/10A `#01172b1a` | Black/25A `#00000040` | White/12A `#ffffff1f` | White/12A `#ffffff1f` |
| `--icon-primary` | `Icon/icon-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--icon-secondary` | `Icon/icon-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |
| `--text-primary` | `Text/text-primary` | Black/85A `#000000d9` | White/100 `#ffffff` | White/100 `#ffffff` | White/100 `#ffffff` |
| `--text-secondary` | `Text/text-secondary` | Black/65A `#000000a6` | White/70A `#ffffffb2` | White/65A `#ffffffa6` | White/65A `#ffffffa6` |

## Open questions

The proposals are this draft's. Each needs the design owner's word.

1. **Disclosure.** The design doesn't draw its target or its Focus ring. Proposed: a link to a page, with a target at least 48 high and the ring of a [Link](link.md). If it opens rows on the same screen instead, it is a button with `aria-expanded`.
2. **Trailing names.** The design gives the words on screen, not the longer name. Proposed, as above.
3. **Column labels for a screen reader.** The design doesn't settle how each figure gets its column's name. Proposed, as above.
4. **Very large text.** Proposed: when the Title gets too narrow to read, put the trailing part under the texts.
