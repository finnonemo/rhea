# System banner

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## When to use

- The app has no connection, or an unstable one, and when the connection is back (Uber Base, Use cases).
- Planned maintenance of the whole app, before it starts (Uber Base, Use cases).
- The app needs an update to keep working (Uber Base, Use cases).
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
- On a phone the screen draws the same fill behind the status bar.
- One at a time.
