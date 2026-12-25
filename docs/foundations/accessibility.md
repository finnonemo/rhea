# Accessibility

What a product built on v3 keeps, so that everyone can read and use it.

The standard is **WCAG 2.2 AA**.

## Contrast

| What | At least |
|---|---|
| Text, links and placeholders | 4.5:1 |
| Large text (Bold, 20 and over) in a colour made for it alone | 3:1 |
| An icon with no text, a status icon, a selected or focused state, a chart mark | 3:1 |
| Disabled, and decoration such as a hairline | no minimum |

- The `Text`, `Icon`, `Support` and `Link` tokens pass on `background-primary`, `background-secondary`, `layer-01` and `layer-02`, in all four themes; the few exceptions are in Theme issues. On any other surface, check again: on `layer-03` links and some status colours fall short in the dark themes.
- Disabled means "can't interact" and nothing else. Never put a figure or a label people must read in `text-disabled`.

## Colour is never the only cue

- A status carries an icon and text.
- A gain or a loss carries its sign.
- An error shows an icon and a message.
- A selected item shows a thicker stroke or a mark, not only another fill.
- A link inside a sentence is underlined.
- A chart has labels or a legend, and a risk level shows its number or name.

## Charts

- Name every part, with a legend or a label beside it. A line chart with five lines or more labels each line at its end.
- Marks pass 3:1 on the surface they sit on. Where one can't, show its value as text or in a table.
- Colours that touch must look different to people with colour blindness. We check each palette for the two common red-green types.
- Give the chart a name that says what it shows: "ราคา 1 ปี: จาก 10.20 เป็น 12.40 บาท เพิ่มขึ้น 21.57%".

## Text size

- Nothing is smaller than 11. Thai is 12 or larger, and 13 where it wraps.
- Text wraps when people enlarge it: up to AX5 on iOS, font scale 2.0 on Android and 200% on the web. Never cut it off where it is the only copy of the information.
- Let a control's height grow with its text. At the largest sizes, things that sit side by side stack.
- Keep the line heights of the text styles. They leave room for Thai vowels and tone marks above and below the letters.

To check in Figma, put the screen in a frame, set its `Type Dynamic` mode to `xxxLarge`, then `AX3`. Nothing may be cut off or overlap.

## Touch and keyboard

- Anything people tap has an area of 48 × 48 or more, however small it looks.
- Keyboard focus is always visible: a 2 px ring outside the control, with a 2 px gap.
- Focus follows the reading order. A sheet or an alert keeps focus inside, and gives it back to the control that opened it.
- Escape closes a sheet, an alert, a tooltip and a snackbar.
- Nothing needs a drag. A [Sliding button](../components/sliding-button.md) also confirms with a double tap in a screen reader.

## Motion

- Follow the device's reduced motion setting: use a fade, or no motion.
- Nothing means something only through motion or vibration.
- Nothing flashes more than 3 times a second.
- People can pause anything that moves on its own for more than 5 seconds.

## Screen readers

A screen reader says a control's name, what it is, and its state. Write the names in the language of the screen.

| Part | Its name | What it also says |
|---|---|---|
| [Button](../components/button.md) | Its label | Disabled, or busy while it loads |
| [Icon button](../components/icon-button.md) | You write one, since nothing shows. Name the action: "ล้างข้อความ" | Disabled, or busy |
| [Text field](../components/text-field.md), [Select](../components/select.md) | Its title, never only the placeholder | The helper text, and the error when it appears |
| [Amount field](../components/amount-field.md) | Its label | The amount with its unit in words: "10,000 บาท" |
| [PIN code](../components/pin-code.md) | Its title | "3 of 6 entered". It never reads out hidden digits |
| [Checkbox](../components/checkbox.md), [Radio](../components/radio.md), [Toggle](../components/toggle.md) | Its text, or the title of its row | Selected or not, on or off |
| [Tabs](../components/tabs.md), [Segmented control](../components/segmented-control.md) | The label | Selected, and its place: "2 of 3" |
| [Accordion](../components/accordion.md) | The title, then the summary | Expanded or collapsed |
| [Snackbar](../components/snackbar.md) | Its message, with the status as a word | It is read out when it appears, and focus stays where it was |
| [Alert](../components/alert.md), [Sheet](../components/sheet.md) | Its title | The message, in an alert |
| [Progress steps](../components/progress-steps.md) | The step's label | "เสร็จแล้ว", "กำลังดำเนินการ" or "ยังไม่ถึง" |

## Check a screen

1. Read it in Light and in Dark. Every text and icon passes the contrast above.
2. Look at it in greyscale. You can still tell a gain from a loss, an error, and what is selected.
3. Set the text to `xxxLarge`, then `AX3`, with real Thai copy. Nothing is cut off.
4. Every control has an area of 48 × 48 or more.
5. In the built product, go through it with the keyboard alone. You can always see where you are.
6. In the built product, turn on VoiceOver or TalkBack. Every control has a name that makes sense without seeing the screen.
