# System banner

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- **No connection**, or an unstable one: `Status=Error` `Action=None`. It leaves by itself when the connection is back (Uber Base, Use cases).
- **The connection is back**: `Status=Success` `Action=Close`.
- **Planned maintenance** of the whole app, before it starts: `Status=Warning` `Action=Close` (Uber Base, Use cases).
- **The app needs an update** to keep working: `Status=Warning` `Action=Chevron`, the whole bar one button that opens the store (Uber Base, Use cases).
- Rarely: it stays on every screen (Uber Base, Usage).

## When not to use

- One account's status, such as an expired KYC: a [Contextual banner](contextual-banner.md).
- The state of one page or feature: an [In-line banner](banner.md).
- Maintenance that has already stopped the app: an [Empty state](empty-state.md) over the whole page.
- Feedback on something the user just did: a [Snackbar](snackbar.md) (Uber Base, Usage).
- A promotion or a new feature: a [Message card](message-card.md) (Uber Base, Usage).

## Placement

- At the top edge of the app, edge to edge, above the Navigation bar, on every screen until it is closed or the condition ends.
- It pushes the screen down and the screen gets shorter, so a Button dock and Tab bar stay in view.
- On a phone the same fill covers the status bar: use `System banner - iPhone` or `System banner - Android`, which draw it, in place of the screen's own status bar while the banner shows. `System banner` alone is for the web and iPad.
- A Sheet and an Alert open under it: the bar stays in view above them and above the dimmed screen, on iOS and Android.
- One at a time.

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Message text, one message | What is happening, then what it means for the user; no title | ไม่มีการเชื่อมต่ออินเทอร์เน็ต ข้อมูลที่เห็นอาจไม่ใช่ข้อมูลล่าสุด | ผิดพลาด | The bar follows the user on every screen, so it has to make sense away from what they were doing |
| Message text, brief | Two lines at most, three where the copy runs long; it wraps and is never truncated | กลับมาเชื่อมต่ออินเทอร์เน็ตแล้ว | ระบบได้ทำการเชื่อมต่ออินเทอร์เน็ตของคุณกลับมาเป็นที่เรียบร้อยแล้ว และคุณสามารถใช้งานแอปต่อได้ตามปกติ | Every line pushes every screen down (Uber Base, Wrapping and truncation) |
| Message text, maintenance | The date and the time | แอปจะปิดปรับปรุงวันที่ 12 ม.ค. | แอปจะปิดปรับปรุงเร็ว ๆ นี้ | The user can plan an order around it |
| Message text, with a Chevron | Say what the tap does | อัปเดตแอปเป็นเวอร์ชันล่าสุดเพื่อใช้งานต่อ | มีเวอร์ชันใหม่ | The message is the button's name for a screen reader |
| Message text, end punctuation | No full stop, no exclamation mark, no error code | กลับมาเชื่อมต่ออินเทอร์เน็ตแล้ว | กลับมาเชื่อมต่ออินเทอร์เน็ตแล้ว! | As on a [Snackbar](snackbar.md) |
