# Avatar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- For a person: a contact, an advisor, the user's own account.
- `Artwork=Image` when there is a photo, else `Initials` when there is a name, else `Icon` (Text styles).
- `Color=Neutral` with `Artwork=Icon` for a type or a step, such as an order type (Color).
- Badge on while the person or the account has something pending; the host's accessible name says what.

## When not to use

- A fund house or bank logo: a Brand mark.
- A button on its own: Avatar is not interactive, so its host (List item, Tile, an [Icon button](icon-button.md)) is the target.
- A role or a status told by colour: the colour carries no meaning.
- With no name beside it: Avatar is hidden from assistive tech.

## Placement

- In a List item's `Leading=Custom` swap: 24 (`2XSmall`) in a one-line row (12 + 24 + 12 = 48, the row's minimum), 36 (`Small`) in a two-line row, top-aligned with the title as the row's parts are ([List item](list-item.md)).
- On its own as an account entry or in a card header: 64 (`Large`).
- Only the set's sizes: never scale or reshape it.

## Content

What `Initials` reads, at 2XSmall (24) and up.

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Initials, a Thai name | The first consonant of the first and the last word (สมชาย ใจดี) | สจ | สม | Two letters of one word leave the last name out |
| Initials, a leading vowel | Skip เ แ โ ใ ไ and every tone or vowel mark (เกียรติศักดิ์ ศรีสุข) | กศ | เศ | A leading vowel is not the word's first consonant |
| Initials, a Latin name | The first letter of the first and the last word, uppercased (Kiattisak Srisuk) | KS | ks | Latin initials are uppercase at every Size |
| Initials, a mixed name | Each word keeps its own script (สมชาย Lee) | สL | SL | The name is never transliterated |
| Initials, one word | One letter (สมชาย) | ส | สช | There is no last name to take a second letter from |

- At `3XSmall` (18) a Thai name shows `Artwork=Icon`; a Latin name keeps two letters. A name with no letter left (digits, emoji) shows `Artwork=Icon` at every Size.

## Color

Don't: one colour for every person in a list.
