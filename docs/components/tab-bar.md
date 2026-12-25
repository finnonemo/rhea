# Tab Bar

> For the web and Android look. "Base" is [Uber Base](https://base.uber.com), "Carbon" is [IBM's Carbon](https://carbondesignsystem.com) and "HIG" is [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines): where a rule comes from.

## Overview

A tab bar moves between an app's top-level sections, one tap from any screen (Base; HIG). It stays on screen in every section and keeps each section where the user left it. The set draws it three ways by `Layout`: along the bottom of a phone, along the top on iPad, and as the rail of iPhone Duo's side bar; and two looks by `iOS`.

## When to use

- **The app's top-level destinations** at Compact width: หน้าหลัก, ตลาด, ข้อความ, พอร์ต, แจ้งเตือน, each a section with its own screens (Base, Usage: "a small number of global, high-level categories"; HIG).
- `Layout=Bottom` on a phone; `Top` on iPad; `Rail` on iPhone Duo (Placement).

## When not to use

**Tab Bar, Tabs or Segmented control.** All three switch what the user sees; they differ in how far (as [Tabs](tabs.md) and [Segmented control](segmented-control.md) say it):

- **Tab Bar**: the app's destinations. Each is a section with its own screens, and the bar stays on every one of them.
- **[Tabs](tabs.md)**: one screen's peer sections, such as a fund's ภาพรวม, ผลตอบแทน and เอกสาร, under the Toolbar - Top (Base: "Don't use the bottom navigation to split up your content. Use the Tabs component instead").
- **[Segmented control](segmented-control.md)**: the unit, period or view of one thing, such as บาท · หน่วย, in the page.

- **Do**: A fund’s sections are Tabs under the Toolbar; the Tab Bar keeps the app’s destinations, ตลาด selected.
- **Don't**: The fund’s sections in a Tab Bar: it takes the place of the app’s destinations.

- **Actions**: a button in the Toolbar - Top or in the page. A tab leads to a section and never acts on the screen; ซื้อ, ขาย or แชร์ are not tabs (HIG: "Use a tab bar to support navigation, not to provide actions").

- **Do**: Share acts on this screen, so it is a button in the Toolbar; the Tab Bar only moves between sections.
- **Don't**: ซื้อ, ขาย and แชร์ in the Tab Bar: they act on the screen and lead nowhere.

- **At Regular width on web** (MD and wider): a [Sidebar](sidebar.md) (HIG: a sidebar for an app with a complex structure).
- **On a screen with a Button dock**: it has no Tab Bar.
- **More than five destinations**: the rest go inside a section, or a Sidebar where there is one; never a sixth tab or a More tab (HIG: "Avoid overflow tabs"; Base's overflow tab is left out).

## Placement

- `Bottom` (SM, up to 600): fixed to the bottom edge, always visible, absolute over `Screen`, with the 96 spacer under the content. Only a modal goes above it, and the keyboard covers it (Base, Placement; HIG).
- `Top` on iPad: the top of the screen. `Rail` on iPhone Duo: the side bar.
- Wider than 600 on web the layout shows a Sidebar instead. The bar has no wide variant (Base's Wide variant is left out).
- A Snackbar sits at the top over the Toolbar - Top, never over this bar.
- **On every screen of a section**, not only its first: a screen deeper in พอร์ต keeps the bar, with พอร์ต selected (HIG: "If you hide the tab bar, people can forget which area of the app they’re in").

- **Do**: A screen deeper in พอร์ต keeps the bar, with พอร์ต still selected.
- **Don't**: The bar hidden on a section’s inner screen: the user loses where they are.

## Tabs

- **Three to five destinations** (Base, Usage: "3 to 5 equally sized tabs"; HIG: fewer tabs are easier). `Items=2` only with `Type=Search Role`: one destination and Search. Two destinations alone don't make a tab bar: the second goes in the screen.

- **Do**: Three to five destinations, each a section people open often.
- **Don't**: Two destinations with Type=Default: put the second one in the screen.

- **Every tab stays**, even when its section is empty or not ready: the section says why. A tab is never hidden or disabled (HIG: "Don’t disable or hide tab bar buttons, even when their content is unavailable"). The set has no Disabled state (Carbon's is left out).

- **Do**: ข้อความ keeps its tab when there is nothing in it; the screen says why.
- **Don't**: ข้อความ’s tab removed while it is empty: the bar changes from screen to screen.

- **Search** is its own button at the trailing end, `Type=Search Role`, never a tab among the destinations (HIG, iOS: "a dedicated search tab at the trailing end").

- **Do**: Search as its own button at the trailing end: Type=Search Role.
- **Don't**: Search as a tab in the middle of the destinations.

- **Icons**: a filled glyph on every tab, with its Title under it (HIG: "Prefer filled symbols"; "Include tab labels"). The set draws `fa-sharp fa-solid`; Rail hides the Title but keeps it as the tab's name.
- **Badge**: Base and HIG put a badge on a tab for something new that needs the user.

## Behaviour

- **One tab selected**: the section on screen. A tap on another tab selects it (Base, Anatomy: "one active tab").
- **A tap on the selected tab** brings its section back to its top (Base, Behavior).
- **Each section keeps its place**: its screens and its scroll position stay as the user left them when they come back (Base; HIG: "preserving the current navigation state within each section").
- **Minimized** (`Minimized=True`): as the content scrolls down the bar shrinks to the selected tab and Search; a tap on it or a scroll to the top brings it back (HIG, iOS).

- **Do**: One tab selected: the section on screen.
- **Don't**: Two tabs selected: the user can’t tell which section they are in.

- **Do**: At the top of the content the bar is whole.
- **Do**: Scrolling down minimizes it to the selected tab and Search; a tap or a scroll to the top brings it back.

## Looks

- **Do**: Android and web: the Surface, layer-01 (Platform Android and Web, iOS=False).

## Content

| Part | Rule | Do | Don't | Why |
| --- | --- | --- | --- | --- |
| Item 5 › Title | A noun for the section, not a verb | แจ้งเตือน | ดูแจ้งเตือน | A tab names where it leads (HIG: the label describes "the type of content or functionality the tab contains"); a verb reads as an action (When not to use) |
