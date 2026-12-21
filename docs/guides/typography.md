# Typography

How to use v3's text styles in a product. Every size, at each Dynamic Type level: [Typography tokens](../tokens/typography.md).

## Text styles

The typeface is Finnomena Trek. These are the sizes at Dynamic Type's default level, in px on the web and pt on iOS.

| Style | Size / line height | Weight |
|---|---|---|
| Large Title | 34 / 48 | 400 |
| Title 1 | 28 / 40 | 400 |
| Title 2 | 22 / 32 | 400 |
| Title 3 | 20 / 28 | 400 |
| Headline | 17 / 24 | 500 |
| Body | 17 / 24 | 400 |
| Callout | 16 / 24 | 400 |
| Subheadline | 15 / 24 | 400 |
| Footnote | 13 / 20 | 400 |
| Caption 1 | 12 / 18 | 400 |
| Caption 2 | 11 / 16 | 400 |

Display, Paragraph and Quotation styles are for content, such as an article or a campaign page, not for components.

## Thai

- **Keep the line heights.** They are set for Thai, whose vowels and tone marks stack above and below a consonant. A tighter line makes two lines collide.
- **Let text grow its container.** Set a minimum height and padding, never a fixed height on something that holds text.
- **Don't clip text**, outside a region that scrolls.

## Long text

An article's paragraphs, a long description or terms can take a looser line height: the same text style, with the `Leading` mode `Loose` instead of `Standard`. Body goes from 17 / 24 to 17 / 28.

| Style | Size | Standard | Loose |
|---|---|---|---|
| Large Title | 34 | 48 | 52 |
| Title 1 | 28 | 40 | 44 |
| Title 2 | 22 | 32 | 36 |
| Title 3 | 20 | 28 | 32 |
| Headline | 17 | 24 | 28 |
| Body | 17 | 24 | 28 |
| Callout | 16 | 24 | 28 |
| Subheadline | 15 | 24 | 28 |
| Footnote | 13 | 20 | 24 |
| Caption 1 | 12 | 18 | 20 |
| Caption 2 | 11 | 16 | 18 |

Loose adds 4 at every Dynamic Type level, or 2 where the size is below 13. The other styles have one line height.

- **In Figma,** select the frame that holds the text and set its `Leading` variable mode, from the Typography library, to `Loose`. Every text style inside follows. Leave everything else on `Standard`, the default.
- **In code,** set the Loose line height on the text in that container. The size, weight and letter spacing stay the same.
- **Only on a frame of long text.** Never on a whole screen, or on a frame that holds a component: a row, field or button inside would grow by 4 a line.
