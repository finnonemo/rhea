# Message card

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A Message card is a short preview of a campaign, a feature or an offer that the user taps through to see more (Base, Usage). It holds a heading, an optional paragraph and button, artwork on top or at the side, and an optional dismiss. The whole card is one tap target, which usually opens a destination; the dismiss takes the card off the screen (Base, Behavior). Uber also calls it a banner ad or a campaign card.

## When to use

- **A campaign or an offer the user can take or leave**: a feature to try, a promotion or discount, a loyalty reward, a partnership, a safety or brand campaign (Base, Use for). Thai examples: `เริ่มลงทุนกองทุนแรก`, `ตั้งเป้าหมายการลงทุน`, `ชวนเพื่อนรับ 100 บาท`.
- **One card in a feed or under a section heading.** Several at once go in a row, a Carousel (Placement), never one under another down the screen: each would read as an ad, and the user skips them all.

- **Do**: one card for an offer, in the feed: the user taps it to see more, or closes it.
- **Don't**: card after card down the screen: each looks like an ad, and the user skips them all.

## When not to use

A Message card looks like a campaign, so a message about the user's own account or task is easy to skip in one ("banner blindness", Base, Usage). Which component to use:

| The screen needs | Use | Why |
| --- | --- | --- |
| a campaign, a feature or an offer the user can take or leave | **Message card** | Base, Use for |
| the state of the page or of a task: a failed payment, a form to fix, a Warning | an [In-line banner](banner.md) where the user is; a [Contextual banner](contextual-banner.md) where the message needs a line of its own for its action | Base: utility messages go in a contextual banner; Carbon, Notification: a status in the task's flow |
| short feedback after an action: saved, copied, sent | [Snackbar](snackbar.md) | Base, Don't use for: ephemeral feedback |
| something the user must answer or acknowledge before going on | [Alert](alert.md) | an Alert stops the task and needs an answer; a card can be scrolled past or closed |
| options to choose between, or content that stays: plans, payment schedules, a group of actions | [Tile](tile.md) (Selection tile or Action tile) | Carbon, Tile: options for selection, related groupings; a Message card is a single campaign |

A message for the whole app, such as upcoming maintenance or a lost connection, is neither a Message card nor a banner ([In-line banner](banner.md)): that is Base's System banner, which Core doesn't have. Maintenance that stops the app is an [Empty state](empty-state.md) over the whole page; something the user must acknowledge before going on is an [Alert](alert.md).

- **Do**: a payment that failed is the state of the page: an In-line banner, where the user is.
- **Don't**: a Message card for it: it looks like an offer, and the user may skip it as one.

- **Do**: a question the user must answer before going on: an Alert, which stops the task.
- **Don't**: a Message card for it: the user can scroll past it or close it without answering.

- **Do**: plans to pick from: Selection tiles, with one on at a time.
- **Don't**: Message cards as the options: they read as offers, and nothing shows which one is picked.

## Anatomy

1. **Container**: the card, White, Light or Dark (Styles), radius 16.
2. **Artwork**: an image on top (132 high) or at the trailing side (112 wide), filling its frame (Base, Artwork).
3. **Heading**: always shown. It names the offer (Content).
4. **Paragraph**: optional (`Layout`), one sentence of detail.
5. **Button**: optional (`Sub layout`), a short label for where the tap goes. It is the card's label, not a second target (Hierarchy).
6. **Dismiss**: optional (`Dismiss`), top right over the artwork (Dismiss).

## Placement

- **In the page's scrolling content, full width in the screen's column**, 16 from each edge on a phone, in a feed or under a [Section heading](section-heading.md) (Base, Breakpoints: compact layouts).
- **Several cards: a Carousel**, cards 16 apart, all with the same `Artwork` (Base, Carousels).

- **Do**: one card across the screen's column, 16 from each edge.
- **Don't**: two cards side by side on a phone: the text breaks into short lines.

- **Do**: cards side by side take the same artwork placement, 16 apart.
- **Don't**: artwork on top next to artwork at the side: the row looks uneven.

## Styles

Three `Style`s, by how loud the message is:

| `Style` | Use for | Button |
| --- | --- | --- |
| White | the default: a feature or an article to read, a card among the page's own content; follows the page into Dark | Tertiary or Secondary |
| Light | a nudge: a gentle reminder to take a step, such as setting a goal (CDS, nudge) | Tertiary (CDS's nudge) or the white Secondary (Base) |
| Dark | an upsell: a product, a promotion or a campaign (CDS, upsell) | Secondary (Base: the white button) |

Light and Dark keep their look in Dark mode (Base, Dark mode: don't flip a card with artwork). A campaign colour of its own is not a `Style`: the fills are Core's Accents.

## Dismiss

Turn on `Dismiss` on a card the user can turn down, such as a promotion. Tapping it takes the card off the screen (Base, Behavior); the list closes the gap (Motion). A card that stays because the user has to read it isn't a Message card (When not to use).

## States

- **Skeleton** while the screen first loads: every `Style` draws White's look, so a campaign colour never flashes before its content (Base, Preloading).

## Content

What the heading, the paragraph and the button say. Base's page has no Content tab.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Heading text | The offer in a few words: what the user gets or can do | เริ่มลงทุนกองทุนแรก | โปรโมชันพิเศษ | The heading is read first, and a screen reader reads it as the card's name (Base, Screen readers) |
| Paragraph text | One sentence: the detail or the condition | เปิดบัญชีวันนี้ รับส่วนลดค่าธรรมเนียม 50% | รับส่วนลด 50% สำหรับการซื้อครั้งแรก เงื่อนไขเป็นไปตามที่บริษัทกำหนด โปรดศึกษารายละเอียดก่อนลงทุน | The card is a preview: the terms go on the page it opens (Base, Usage) |
| Button › Label Text | A verb of a word or two: where the tap goes | เปิดบัญชี | คลิกที่นี่ | The label is read with the card's name, and the Button hugs it |

- **Keep the button's label short**: up to about 170 wide at the label size, or it runs over a trailing artwork.

- **Do**: a button label of a word or two; the heading says the rest.

- **Wrap the heading and the paragraph; never cut them.** The card grows to fit them. Base: truncation is not recommended, since people who use larger text may not be able to read the message; test long copy on a small screen.

- **Do**: the heading and the paragraph wrap, and the card grows to fit them.
- **Don't**: text cut to one line: someone using large text can't read the offer.

- Carbon's sentence case rules are English only: Thai has no case.
