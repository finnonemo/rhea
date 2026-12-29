# Migrating from v1

The guide for a product team moving from v1 straight to v3, without stopping at v2. The token tables are generated from the [tokens](../../foundations/tokens/README.md).

## Overview

v1 to v3 is two steps of change in one move:

- **v1 to v2** renamed most colour tokens to `[element]-[role]-[order]-[state]` (`order-buy` became `text-buy`, `accent-blue` became `text-accent-blue`), added Icon, Link, Field and Layer tokens, and renamed the type scale (`Headline 1` became `large-title-01`).
- **v2 to v3** moved to Carbon's names and Apple's text styles, folded several tokens into one, dropped the `*-on-color-*` variants, and added Domain, Risk and Chart colours. See [Migrating from v2](from-v2.md) for that step alone.

There are no v1 values on record, so this page can't say whether a colour changed: treat every renamed token as a visual change and check the screen. v1 had no palette, spacing, sizing, radius or breakpoint tokens on record either, so those are all NEW.

The Components collections, a component's own sizes and paddings, are not in these tables. [Not in these tables](#not-in-these-tables) lists everything left out, and why.

### The four themes

v3's Theme has four modes: **Light**, **Ash** (mid grey), **Onyx** (dark grey) and **Dark** (black). A token has the same name in all four; only what it aliases changes.

- **Ship the ones your product needs.** Light alone is fine, and so is Light with one dark theme. Theme colour concept says what each is for.
- **The tables below read Light / Dark.** For Ash or Onyx, take the same token's alias from its column in [Theme tokens](../../foundations/tokens/theme.md) and [Chart tokens](../../foundations/tokens/chart.md). Don't work it out from Dark: Ash's fields and secondary buttons are darker than the surface they sit on, and many data colours take their own step.
- **Did you copy v3's colours before 26 December 2026?** Copy the Primitives and the Theme and chart tokens again, together. No name changed, but the `Grey` steps have new values, matched to iOS, and some tokens moved to another step. Light changes too: `background-secondary` was `#f2f2f2` and is now `#f2f2f7`.
- **A token can't fix what doesn't use one.** Look for hard-coded colours, custom views, images and banners, and colours an API sends, in every theme you ship.

### How to read the tables

One row per v3 token, with the v1 token or tokens it replaces, its name in code, its value, and a Status. Starting from a name in your code? **Find your v1 token** lists every v1 name A to Z with where it goes.

| Status | Meaning | What to do |
|---|---|---|
| **NO CHANGE** | Same name. | Nothing to rename; check the screen. |
| **UPDATED** | The role is the same; the name changed. | Rename. |
| **SPLIT** | One v1 token became several v3 tokens (v1's `text-primary` is `text-primary` and `icon-primary`). | Pick the v3 token by role. |
| **MERGED** | Several v1 tokens became this one. | Replace each with this token. |
| **NEW** | No v1 counterpart. | Create it in your theme. |

VALUE CHANGED isn't used here, since v1 has no values on record. A v1 token no v3 token takes is in **Removed v1 tokens**, with what to use instead.

### Find the old names in your code

Download [`token-scan.mjs`](../../../tools/token-scan.mjs) at the root of your repository and run it there, with Node 18 or later. It skips itself; don't commit it.

```bash
curl -fO https://raw.githubusercontent.com/finnonemo/rhea/main/tools/token-scan.mjs
node token-scan.mjs . --from v1
```

It prints one line per use: the file and line, the v1 name, and its v3 token and status. It changes nothing. A token used by its hex isn't found.

### Components

Finnomena DS v3 has components in Figma, not a code package. A designer swaps the component in the Figma file; a developer updates the product's own component to the v3 spec, with the tokens below.

This guide doesn't list v1 components. If yours has the same name in v2, the [v2 component tables](from-v2.md#components) give its v3 component.

These v3 components are already deprecated (🚫) and shouldn't be adopted:

| Deprecated | Use instead |
|---|---|
| 🚫 Detail row | List item, with no action |
| 🚫 Grouped list | List items stacked on the page, or Menu |
| 🚫 Navigation | Tab Bar (Bottom, Rail, Top) and Sidebar |
| 🚫 Top navigation bar | Toolbar - Top, `iOS=False` |

<!-- generated: never edited by hand -->

## Summary

Every product-facing v3 token, one row each, with its value. **NEW** is a token your product has to create: 990 in all. What is left out, and why: [Not in these tables](#not-in-these-tables).

| Section | v3 tokens | NO CHANGE | UPDATED | SPLIT | MERGED | NEW |
|---|---|---|---|---|---|---|
| Primitives | 319 | 0 | 0 | 0 | 0 | 319 |
| Color | 190 | 16 | 40 | 27 | 7 | 100 |
| Button, Tag, Banner and Notification | 296 | 14 | 4 | 0 | 0 | 278 |
| Typography | 18 | 0 | 8 | 0 | 1 | 9 |
| Spacing, Sizing and Radius | 34 | 0 | 0 | 0 | 0 | 34 |
| Breakpoint and Layout | 137 | 0 | 0 | 0 | 0 | 137 |
| Chart | 120 | 4 | 3 | 0 | 0 | 113 |
| **All** | 1114 | 34 | 55 | 27 | 8 | 990 |

### Names in code

The v3 token is the Figma variable's path (`Text/text-primary`). The **CSS variable** column is the name to give it in code: the path's last part when that says its group (`--text-primary`, `--layer-01`), else the whole path (`--accent-green-100`).

### Rename order

A find-and-replace in the wrong order renames some names twice: these v3 names are another v1 name. Rename the first of each pair before the second, or rename through a temporary name. A v1 name with several v3 tokens is not a find-and-replace: pick each use by role.

| First | Then |
|---|---|
| `Title 1` → `Title 3` | `Headline 2` → `Title 1` |
| `Caption 1` → `Footnote` | `Caption 2` → `Caption 1` |

## Primitives

All values: [Color tokens](../../foundations/tokens/color.md).

Create these first: a Theme token aliases a Primitive and never holds a colour itself, so `--text-primary` is `var(--black-85a)`, not a hex. A product still binds the Theme token. Listed are the steps a Theme or a chart token uses; the palette has more.

v1 has no palette on record, so every step is NEW.

| v3 token | CSS variable | v1 token | Status | Value | Note |
|---|---|---|---|---|---|
| `Black/100` | `--black-100` | – | **NEW** | `#000000` |  |
| `Black/85A` | `--black-85a` | – | **NEW** | `#000000d9` |  |
| `Black/65A` | `--black-65a` | – | **NEW** | `#000000a6` |  |
| `Black/50A` | `--black-50a` | – | **NEW** | `#00000080` |  |
| `Black/45A` | `--black-45a` | – | **NEW** | `#00000073` |  |
| `Black/30A` | `--black-30a` | – | **NEW** | `#0000004d` |  |
| `Black/25A` | `--black-25a` | – | **NEW** | `#00000040` |  |
| `Black/20A` | `--black-20a` | – | **NEW** | `#00000033` |  |
| `Black/18A` | `--black-18a` | – | **NEW** | `#0000002e` |  |
| `Black/15A` | `--black-15a` | – | **NEW** | `#00000026` |  |
| `Black/12A` | `--black-12a` | – | **NEW** | `#0000001f` |  |
| `Black/8A` | `--black-8a` | – | **NEW** | `#00000014` |  |
| `Black/5A` | `--black-5a` | – | **NEW** | `#0000000d` |  |
| `White/0` | `--white-0` | – | **NEW** | `#ffffff00` |  |
| `White/100` | `--white-100` | – | **NEW** | `#ffffff` |  |
| `White/70A` | `--white-70a` | – | **NEW** | `#ffffffb2` |  |
| `White/65A` | `--white-65a` | – | **NEW** | `#ffffffa6` |  |
| `White/45A` | `--white-45a` | – | **NEW** | `#ffffff73` |  |
| `White/25A` | `--white-25a` | – | **NEW** | `#ffffff40` |  |
| `White/18A` | `--white-18a` | – | **NEW** | `#ffffff2e` |  |
| `White/15A` | `--white-15a` | – | **NEW** | `#ffffff26` |  |
| `White/12A` | `--white-12a` | – | **NEW** | `#ffffff1f` |  |
| `White/10A` | `--white-10a` | – | **NEW** | `#ffffff1a` |  |
| `White/8A` | `--white-8a` | – | **NEW** | `#ffffff14` |  |
| `White/5A` | `--white-5a` | – | **NEW** | `#ffffff0d` |  |
| `White/3A` | `--white-3a` | – | **NEW** | `#ffffff08` |  |
| `Grey/0` | `--grey-0` | – | **NEW** | `#ffffff` |  |
| `Grey/5` | `--grey-5` | – | **NEW** | `#f2f2f7` |  |
| `Grey/10` | `--grey-10` | – | **NEW** | `#e5e5ea` |  |
| `Grey/15` | `--grey-15` | – | **NEW** | `#d9d9de` |  |
| `Grey/40` | `--grey-40` | – | **NEW** | `#99999e` |  |
| `Grey/45` | `--grey-45` | – | **NEW** | `#8e8e93` |  |
| `Grey/50` | `--grey-50` | – | **NEW** | `#7c7c80` |  |
| `Grey/55` | `--grey-55` | – | **NEW** | `#636366` |  |
| `Grey/60` | `--grey-60` | – | **NEW** | `#545456` |  |
| `Grey/65` | `--grey-65` | – | **NEW** | `#48484a` |  |
| `Grey/70` | `--grey-70` | – | **NEW** | `#3a3a3c` |  |
| `Grey/75` | `--grey-75` | – | **NEW** | `#333335` |  |
| `Grey/80` | `--grey-80` | – | **NEW** | `#2c2c2e` |  |
| `Grey/85` | `--grey-85` | – | **NEW** | `#242426` |  |
| `Grey/90` | `--grey-90` | – | **NEW** | `#1c1c1e` |  |
| `Grey/95` | `--grey-95` | – | **NEW** | `#161618` |  |
| `Grey/100` | `--grey-100` | – | **NEW** | `#000000` |  |
| `Yellow/5` | `--yellow-5` | – | **NEW** | `#fefff5` |  |
| `Yellow/10` | `--yellow-10` | – | **NEW** | `#fefeec` |  |
| `Yellow/15` | `--yellow-15` | – | **NEW** | `#fdfee2` |  |
| `Yellow/25` | `--yellow-25` | – | **NEW** | `#fcfece` |  |
| `Yellow/50` | `--yellow-50` | – | **NEW** | `#f9fc9e` |  |
| `Yellow/75` | `--yellow-75` | – | **NEW** | `#f5fb6d` |  |
| `Yellow/85` | `--yellow-85` | – | **NEW** | `#f4fa59` |  |
| `Yellow/100` | `--yellow-100` | – | **NEW** | `#f2f93c` |  |
| `Yellow/115` | `--yellow-115` | – | **NEW** | `#eff80f` |  |
| `Yellow/120` | `--yellow-120` | – | **NEW** | `#e7f007` |  |
| `Yellow/125` | `--yellow-125` | – | **NEW** | `#d9e107` |  |
| `Yellow/130` | `--yellow-130` | – | **NEW** | `#cad206` |  |
| `Yellow/135` | `--yellow-135` | – | **NEW** | `#bcc306` |  |
| `Yellow/140` | `--yellow-140` | – | **NEW** | `#adb406` |  |
| `Yellow/145` | `--yellow-145` | – | **NEW** | `#9fa505` |  |
| `Yellow/150` | `--yellow-150` | – | **NEW** | `#919605` |  |
| `Yellow/155` | `--yellow-155` | – | **NEW** | `#828704` |  |
| `Yellow/160` | `--yellow-160` | – | **NEW** | `#747804` |  |
| `Yellow/165` | `--yellow-165` | – | **NEW** | `#656903` |  |
| `Yellow/175` | `--yellow-175` | – | **NEW** | `#484b02` |  |
| `Yellow/185` | `--yellow-185` | – | **NEW** | `#2b2d01` |  |
| `Yellow/25A` | `--yellow-25a` | – | **NEW** | `#f2f93c40` |  |
| `Yellow/18A` | `--yellow-18a` | – | **NEW** | `#f2f93c2e` |  |
| `Yellow/12A` | `--yellow-12a` | – | **NEW** | `#f2f93c1f` |  |
| `Yellow/0A` | `--yellow-0a` | – | **NEW** | `#f2f93c00` |  |
| `Navy/3` | `--navy-3` | – | **NEW** | `#f7f8f9` |  |
| `Navy/5` | `--navy-5` | – | **NEW** | `#f2f3f4` |  |
| `Navy/8` | `--navy-8` | – | **NEW** | `#ebecee` |  |
| `Navy/10` | `--navy-10` | – | **NEW** | `#e6e8ea` |  |
| `Navy/15` | `--navy-15` | – | **NEW** | `#d9dcdf` |  |
| `Navy/25` | `--navy-25` | – | **NEW** | `#c0c5ca` |  |
| `Navy/35` | `--navy-35` | – | **NEW** | `#a6aeb5` |  |
| `Navy/40` | `--navy-40` | – | **NEW** | `#99a2aa` |  |
| `Navy/50` | `--navy-50` | – | **NEW** | `#808b95` |  |
| `Navy/55` | `--navy-55` | – | **NEW** | `#737f8a` |  |
| `Navy/60` | `--navy-60` | – | **NEW** | `#677480` |  |
| `Navy/65` | `--navy-65` | – | **NEW** | `#5a6875` |  |
| `Navy/70` | `--navy-70` | – | **NEW** | `#4d5d6b` |  |
| `Navy/75` | `--navy-75` | – | **NEW** | `#415160` |  |
| `Navy/80` | `--navy-80` | – | **NEW** | `#344555` |  |
| `Navy/90` | `--navy-90` | – | **NEW** | `#1a2e40` |  |
| `Navy/95` | `--navy-95` | – | **NEW** | `#0e2336` |  |
| `Navy/100` | `--navy-100` | – | **NEW** | `#01172b` |  |
| `Navy/115` | `--navy-115` | – | **NEW** | `#011425` |  |
| `Navy/150` | `--navy-150` | – | **NEW** | `#000b16` |  |
| `Navy/160` | `--navy-160` | – | **NEW** | `#000911` |  |
| `Navy/45A` | `--navy-45a` | – | **NEW** | `#01172b73` |  |
| `Navy/25A` | `--navy-25a` | – | **NEW** | `#01172b40` |  |
| `Navy/15A` | `--navy-15a` | – | **NEW** | `#01172b26` |  |
| `Navy/12A` | `--navy-12a` | – | **NEW** | `#01172b1f` |  |
| `Navy/10A` | `--navy-10a` | – | **NEW** | `#01172b1a` |  |
| `Navy/8A` | `--navy-8a` | – | **NEW** | `#01172b14` |  |
| `Navy/5A` | `--navy-5a` | – | **NEW** | `#01172b0d` |  |
| `Navy/0A` | `--navy-0a` | – | **NEW** | `#01172b00` |  |
| `Light Grey/5` | `--light-grey-5` | – | **NEW** | `#fbfcfc` |  |
| `Light Grey/10` | `--light-grey-10` | – | **NEW** | `#f6f9fa` |  |
| `Light Grey/25` | `--light-grey-25` | – | **NEW** | `#e9eff2` |  |
| `Light Grey/30` | `--light-grey-30` | – | **NEW** | `#e4ecf0` |  |
| `Light Grey/50` | `--light-grey-50` | – | **NEW** | `#d3dfe6` |  |
| `Light Grey/75` | `--light-grey-75` | – | **NEW** | `#bccfd9` |  |
| `Light Grey/100` | `--light-grey-100` | – | **NEW** | `#a6bfcc` |  |
| `Light Grey/150` | `--light-grey-150` | – | **NEW** | `#436476` |  |
| `Light Grey/160` | `--light-grey-160` | – | **NEW** | `#36505e` |  |
| `Light Grey/25A` | `--light-grey-25a` | – | **NEW** | `#a6bfcc40` |  |
| `Light Grey/18A` | `--light-grey-18a` | – | **NEW** | `#a6bfcc2e` |  |
| `Light Grey/15A` | `--light-grey-15a` | – | **NEW** | `#a6bfcc26` |  |
| `Light Grey/12A` | `--light-grey-12a` | – | **NEW** | `#a6bfcc1f` |  |
| `Light Grey/8A` | `--light-grey-8a` | – | **NEW** | `#a6bfcc14` |  |
| `Green/5` | `--green-5` | – | **NEW** | `#f2fef8` |  |
| `Green/10` | `--green-10` | – | **NEW** | `#e6fdf0` |  |
| `Green/15` | `--green-15` | – | **NEW** | `#d9fbe9` |  |
| `Green/20` | `--green-20` | – | **NEW** | `#ccfae1` |  |
| `Green/25` | `--green-25` | – | **NEW** | `#bff9da` |  |
| `Green/30` | `--green-30` | – | **NEW** | `#b3f8d3` |  |
| `Green/40` | `--green-40` | – | **NEW** | `#99f5c4` |  |
| `Green/50` | `--green-50` | – | **NEW** | `#80f3b5` |  |
| `Green/60` | `--green-60` | – | **NEW** | `#66f1a6` |  |
| `Green/65` | `--green-65` | – | **NEW** | `#59ef9f` |  |
| `Green/70` | `--green-70` | – | **NEW** | `#4dee97` |  |
| `Green/75` | `--green-75` | – | **NEW** | `#40ed90` |  |
| `Green/90` | `--green-90` | – | **NEW** | `#19e97a` |  |
| `Green/100` | `--green-100` | – | **NEW** | `#00e76b` |  |
| `Green/105` | `--green-105` | – | **NEW** | `#00db66` |  |
| `Green/110` | `--green-110` | – | **NEW** | `#00d060` |  |
| `Green/115` | `--green-115` | – | **NEW** | `#00c45b` |  |
| `Green/120` | `--green-120` | – | **NEW** | `#00b956` |  |
| `Green/125` | `--green-125` | – | **NEW** | `#00ad50` |  |
| `Green/130` | `--green-130` | – | **NEW** | `#00a24b` |  |
| `Green/135` | `--green-135` | – | **NEW** | `#009646` |  |
| `Green/140` | `--green-140` | – | **NEW** | `#008b40` |  |
| `Green/145` | `--green-145` | – | **NEW** | `#007f3b` |  |
| `Green/150` | `--green-150` | – | **NEW** | `#007435` |  |
| `Green/155` | `--green-155` | – | **NEW** | `#006830` |  |
| `Green/160` | `--green-160` | – | **NEW** | `#005c2b` |  |
| `Green/165` | `--green-165` | – | **NEW** | `#005125` |  |
| `Green/175` | `--green-175` | – | **NEW** | `#003a1b` |  |
| `Green/25A` | `--green-25a` | – | **NEW** | `#00e76b40` |  |
| `Green/18A` | `--green-18a` | – | **NEW** | `#00e76b2e` |  |
| `Green/15A` | `--green-15a` | – | **NEW** | `#00e76b26` |  |
| `Green/12A` | `--green-12a` | – | **NEW** | `#00e76b1f` |  |
| `Green/0A` | `--green-0a` | – | **NEW** | `#00e76b00` |  |
| `Blue/5` | `--blue-5` | – | **NEW** | `#f6fdff` |  |
| `Blue/10` | `--blue-10` | – | **NEW** | `#eefaff` |  |
| `Blue/15` | `--blue-15` | – | **NEW** | `#e5f8ff` |  |
| `Blue/25` | `--blue-25` | – | **NEW** | `#d3f3ff` |  |
| `Blue/45` | `--blue-45` | – | **NEW** | `#b0e9ff` |  |
| `Blue/50` | `--blue-50` | – | **NEW** | `#a8e7ff` |  |
| `Blue/60` | `--blue-60` | – | **NEW** | `#96e2ff` |  |
| `Blue/65` | `--blue-65` | – | **NEW** | `#8de0ff` |  |
| `Blue/75` | `--blue-75` | – | **NEW** | `#7cdbff` |  |
| `Blue/85` | `--blue-85` | – | **NEW** | `#6ad6ff` |  |
| `Blue/95` | `--blue-95` | – | **NEW** | `#59d1ff` |  |
| `Blue/100` | `--blue-100` | – | **NEW** | `#50cfff` |  |
| `Blue/115` | `--blue-115` | – | **NEW** | `#1ec1ff` |  |
| `Blue/120` | `--blue-120` | – | **NEW** | `#0dbdff` |  |
| `Blue/125` | `--blue-125` | – | **NEW** | `#00b6fb` |  |
| `Blue/130` | `--blue-130` | – | **NEW** | `#00aaeb` |  |
| `Blue/135` | `--blue-135` | – | **NEW** | `#009eda` |  |
| `Blue/140` | `--blue-140` | – | **NEW** | `#0092c9` |  |
| `Blue/150` | `--blue-150` | – | **NEW** | `#007aa8` |  |
| `Blue/155` | `--blue-155` | – | **NEW** | `#006d97` |  |
| `Blue/160` | `--blue-160` | – | **NEW** | `#006186` |  |
| `Blue/175` | `--blue-175` | – | **NEW** | `#003d54` |  |
| `Blue/180` | `--blue-180` | – | **NEW** | `#003143` |  |
| `Blue/190` | `--blue-190` | – | **NEW** | `#001821` |  |
| `Blue/25A` | `--blue-25a` | – | **NEW** | `#50cfff40` |  |
| `Blue/18A` | `--blue-18a` | – | **NEW** | `#50cfff2e` |  |
| `Blue/12A` | `--blue-12a` | – | **NEW** | `#50cfff1f` |  |
| `Blue/0A` | `--blue-0a` | – | **NEW** | `#50cfff00` |  |
| `Purple/5` | `--purple-5` | – | **NEW** | `#fbf6fc` |  |
| `Purple/10` | `--purple-10` | – | **NEW** | `#f7edf9` |  |
| `Purple/15` | `--purple-15` | – | **NEW** | `#f2e3f6` |  |
| `Purple/25` | `--purple-25` | – | **NEW** | `#ead1f0` |  |
| `Purple/40` | `--purple-40` | – | **NEW** | `#ddb5e7` |  |
| `Purple/45` | `--purple-45` | – | **NEW** | `#d9ace4` |  |
| `Purple/50` | `--purple-50` | – | **NEW** | `#d5a3e1` |  |
| `Purple/55` | `--purple-55` | – | **NEW** | `#d099de` |  |
| `Purple/60` | `--purple-60` | – | **NEW** | `#cc90db` |  |
| `Purple/65` | `--purple-65` | – | **NEW** | `#c887d8` |  |
| `Purple/70` | `--purple-70` | – | **NEW** | `#c47ed5` |  |
| `Purple/75` | `--purple-75` | – | **NEW** | `#bf74d2` |  |
| `Purple/80` | `--purple-80` | – | **NEW** | `#bb6bcf` |  |
| `Purple/85` | `--purple-85` | – | **NEW** | `#b762cc` |  |
| `Purple/90` | `--purple-90` | – | **NEW** | `#b359c9` |  |
| `Purple/100` | `--purple-100` | – | **NEW** | `#aa46c3` |  |
| `Purple/115` | `--purple-115` | – | **NEW** | `#9337aa` |  |
| `Purple/120` | `--purple-120` | – | **NEW** | `#8a34a0` |  |
| `Purple/130` | `--purple-130` | – | **NEW** | `#792d8c` |  |
| `Purple/25A` | `--purple-25a` | – | **NEW** | `#aa46c340` |  |
| `Purple/18A` | `--purple-18a` | – | **NEW** | `#aa46c32e` |  |
| `Purple/15A` | `--purple-15a` | – | **NEW** | `#aa46c326` |  |
| `Purple/12A` | `--purple-12a` | – | **NEW** | `#aa46c31f` |  |
| `Purple/0A` | `--purple-0a` | – | **NEW** | `#aa46c300` |  |
| `Red/5` | `--red-5` | – | **NEW** | `#fff5f5` |  |
| `Red/8` | `--red-8` | – | **NEW** | `#feefef` |  |
| `Red/10` | `--red-10` | – | **NEW** | `#feebeb` |  |
| `Red/15` | `--red-15` | – | **NEW** | `#fee0e0` |  |
| `Red/20` | `--red-20` | – | **NEW** | `#fdd6d6` |  |
| `Red/25` | `--red-25` | – | **NEW** | `#fdcccc` |  |
| `Red/35` | `--red-35` | – | **NEW** | `#fcb7b7` |  |
| `Red/40` | `--red-40` | – | **NEW** | `#fcadad` |  |
| `Red/45` | `--red-45` | – | **NEW** | `#fba3a3` |  |
| `Red/50` | `--red-50` | – | **NEW** | `#fb9999` |  |
| `Red/55` | `--red-55` | – | **NEW** | `#fb8e8e` |  |
| `Red/60` | `--red-60` | – | **NEW** | `#fa8484` |  |
| `Red/70` | `--red-70` | – | **NEW** | `#f97070` |  |
| `Red/75` | `--red-75` | – | **NEW** | `#f96565` |  |
| `Red/85` | `--red-85` | – | **NEW** | `#f85151` |  |
| `Red/90` | `--red-90` | – | **NEW** | `#f84747` |  |
| `Red/95` | `--red-95` | – | **NEW** | `#f73c3c` |  |
| `Red/100` | `--red-100` | – | **NEW** | `#f73232` |  |
| `Red/110` | `--red-110` | – | **NEW** | `#f61515` |  |
| `Red/115` | `--red-115` | – | **NEW** | `#f30909` |  |
| `Red/120` | `--red-120` | – | **NEW** | `#e50909` |  |
| `Red/125` | `--red-125` | – | **NEW** | `#d60808` |  |
| `Red/130` | `--red-130` | – | **NEW** | `#c80808` |  |
| `Red/135` | `--red-135` | – | **NEW** | `#ba0707` |  |
| `Red/140` | `--red-140` | – | **NEW** | `#ac0707` |  |
| `Red/145` | `--red-145` | – | **NEW** | `#9d0606` |  |
| `Red/160` | `--red-160` | – | **NEW** | `#720404` |  |
| `Red/170` | `--red-170` | – | **NEW** | `#560303` |  |
| `Red/25A` | `--red-25a` | – | **NEW** | `#f7323240` |  |
| `Red/18A` | `--red-18a` | – | **NEW** | `#f732322e` |  |
| `Red/15A` | `--red-15a` | – | **NEW** | `#f7323226` |  |
| `Red/12A` | `--red-12a` | – | **NEW** | `#f732321f` |  |
| `Red/0A` | `--red-0a` | – | **NEW** | `#f7323200` |  |
| `Orange/5` | `--orange-5` | – | **NEW** | `#fef7f3` |  |
| `Orange/10` | `--orange-10` | – | **NEW** | `#fef0e8` |  |
| `Orange/15` | `--orange-15` | – | **NEW** | `#fde8dc` |  |
| `Orange/25` | `--orange-25` | – | **NEW** | `#fcd8c4` |  |
| `Orange/45` | `--orange-45` | – | **NEW** | `#f9b995` |  |
| `Orange/50` | `--orange-50` | – | **NEW** | `#f9b28a` |  |
| `Orange/55` | `--orange-55` | – | **NEW** | `#f8aa7e` |  |
| `Orange/60` | `--orange-60` | – | **NEW** | `#f7a272` |  |
| `Orange/65` | `--orange-65` | – | **NEW** | `#f79a66` |  |
| `Orange/75` | `--orange-75` | – | **NEW** | `#f58b4f` |  |
| `Orange/80` | `--orange-80` | – | **NEW** | `#f58343` |  |
| `Orange/85` | `--orange-85` | – | **NEW** | `#f47b37` |  |
| `Orange/90` | `--orange-90` | – | **NEW** | `#f3742b` |  |
| `Orange/100` | `--orange-100` | – | **NEW** | `#f26414` |  |
| `Orange/105` | `--orange-105` | – | **NEW** | `#ec5d0d` |  |
| `Orange/115` | `--orange-115` | – | **NEW** | `#d3540c` |  |
| `Orange/120` | `--orange-120` | – | **NEW** | `#c74f0b` |  |
| `Orange/125` | `--orange-125` | – | **NEW** | `#ba4a0a` |  |
| `Orange/130` | `--orange-130` | – | **NEW** | `#ae450a` |  |
| `Orange/145` | `--orange-145` | – | **NEW** | `#893608` |  |
| `Orange/25A` | `--orange-25a` | – | **NEW** | `#f2641440` |  |
| `Orange/18A` | `--orange-18a` | – | **NEW** | `#f264142e` |  |
| `Orange/15A` | `--orange-15a` | – | **NEW** | `#f2641426` |  |
| `Orange/12A` | `--orange-12a` | – | **NEW** | `#f264141f` |  |
| `Orange/0A` | `--orange-0a` | – | **NEW** | `#f2641400` |  |
| `Indigo/0` | `--indigo-0` | – | **NEW** | `#ffffff` |  |
| `Indigo/3` | `--indigo-3` | – | **NEW** | `#f8f8fe` |  |
| `Indigo/5` | `--indigo-5` | – | **NEW** | `#f3f3fe` |  |
| `Indigo/10` | `--indigo-10` | – | **NEW** | `#e8e8fd` |  |
| `Indigo/12` | `--indigo-12` | – | **NEW** | `#e3e3fc` |  |
| `Indigo/15` | `--indigo-15` | – | **NEW** | `#dcdcfb` |  |
| `Indigo/18` | `--indigo-18` | – | **NEW** | `#d5d5fb` |  |
| `Indigo/20` | `--indigo-20` | – | **NEW** | `#d1d1fa` |  |
| `Indigo/25` | `--indigo-25` | – | **NEW** | `#c5c5f9` |  |
| `Indigo/30` | `--indigo-30` | – | **NEW** | `#bab9f8` |  |
| `Indigo/35` | `--indigo-35` | – | **NEW** | `#aeaef7` |  |
| `Indigo/40` | `--indigo-40` | – | **NEW** | `#a3a2f5` |  |
| `Indigo/45` | `--indigo-45` | – | **NEW** | `#9797f4` |  |
| `Indigo/50` | `--indigo-50` | – | **NEW** | `#8c8bf3` |  |
| `Indigo/55` | `--indigo-55` | – | **NEW** | `#807ff2` |  |
| `Indigo/60` | `--indigo-60` | – | **NEW** | `#7474f1` |  |
| `Indigo/65` | `--indigo-65` | – | **NEW** | `#6968ef` |  |
| `Indigo/70` | `--indigo-70` | – | **NEW** | `#5d5dee` |  |
| `Indigo/75` | `--indigo-75` | – | **NEW** | `#5251ed` |  |
| `Indigo/85` | `--indigo-85` | – | **NEW** | `#3b3aeb` |  |
| `Indigo/90` | `--indigo-90` | – | **NEW** | `#2f2ee9` |  |
| `Indigo/100` | `--indigo-100` | – | **NEW** | `#1817e7` |  |
| `Indigo/115` | `--indigo-115` | – | **NEW** | `#1414c4` |  |
| `Indigo/130` | `--indigo-130` | – | **NEW** | `#1110a2` |  |
| `Indigo/150` | `--indigo-150` | – | **NEW** | `#0c0c74` |  |
| `Indigo/170` | `--indigo-170` | – | **NEW** | `#070745` |  |
| `Indigo/40A` | `--indigo-40a` | – | **NEW** | `#1817e766` |  |
| `Indigo/30A` | `--indigo-30a` | – | **NEW** | `#1817e74d` |  |
| `Indigo/25A` | `--indigo-25a` | – | **NEW** | `#1817e740` |  |
| `Indigo/20A` | `--indigo-20a` | – | **NEW** | `#1817e733` |  |
| `Indigo/10A` | `--indigo-10a` | – | **NEW** | `#1817e71a` |  |
| `Indigo/0A` | `--indigo-0a` | – | **NEW** | `#1817e700` |  |
| `Violet/5` | `--violet-5` | – | **NEW** | `#f8f6fc` |  |
| `Violet/8` | `--violet-8` | – | **NEW** | `#f3f0fa` |  |
| `Violet/20` | `--violet-20` | – | **NEW** | `#e1daf3` |  |
| `Violet/35` | `--violet-35` | – | **NEW** | `#cbbeea` |  |
| `Violet/50` | `--violet-50` | – | **NEW** | `#b5a3e1` |  |
| `Violet/55` | `--violet-55` | – | **NEW** | `#ae99de` |  |
| `Violet/65` | `--violet-65` | – | **NEW** | `#9f87d8` |  |
| `Violet/75` | `--violet-75` | – | **NEW** | `#9074d2` |  |
| `Violet/90` | `--violet-90` | – | **NEW** | `#7a59c9` |  |
| `Violet/100` | `--violet-100` | – | **NEW** | `#6b46c3` |  |
| `Violet/105` | `--violet-105` | – | **NEW** | `#643ebe` |  |
| `Violet/135` | `--violet-135` | – | **NEW** | `#442a82` |  |
| `Violet/155` | `--violet-155` | – | **NEW** | `#2f1d5a` |  |
| `Violet/175` | `--violet-175` | – | **NEW** | `#1a1032` |  |
| `Teal/15` | `--teal-15` | – | **NEW** | `#e3f6f1` |  |
| `Teal/40` | `--teal-40` | – | **NEW** | `#b5e7db` |  |
| `Teal/75` | `--teal-75` | – | **NEW** | `#74d2bb` |  |
| `Teal/100` | `--teal-100` | – | **NEW** | `#46c3a4` |  |
| `Teal/105` | `--teal-105` | – | **NEW** | `#3ebe9e` |  |
| `Teal/120` | `--teal-120` | – | **NEW** | `#34a085` |  |
| `Teal/130` | `--teal-130` | – | **NEW** | `#2d8c75` |  |
| `Teal/140` | `--teal-140` | – | **NEW** | `#277864` |  |
| `Teal/155` | `--teal-155` | – | **NEW** | `#1d5a4b` |  |
| `Teal/170` | `--teal-170` | – | **NEW** | `#133c32` |  |
| `Teal/180` | `--teal-180` | – | **NEW** | `#0d2821` |  |
| `Teal/185` | `--teal-185` | – | **NEW** | `#0a1e19` |  |
| `Magenta/30` | `--magenta-30` | – | **NEW** | `#fdc2df` |  |
| `Magenta/55` | `--magenta-55` | – | **NEW** | `#fb8ec4` |  |
| `Magenta/90` | `--magenta-90` | – | **NEW** | `#f8479f` |  |
| `Magenta/100` | `--magenta-100` | – | **NEW** | `#f73294` |  |
| `Magenta/105` | `--magenta-105` | – | **NEW** | `#f6248d` |  |
| `Magenta/130` | `--magenta-130` | – | **NEW** | `#c80867` |  |
| `Magenta/145` | `--magenta-145` | – | **NEW** | `#9d0651` |  |

## Color

All values: [Theme tokens](../../foundations/tokens/theme.md).

**Aliases** is what the token points to in Light / Dark, and the next column the colour that gives. Set the alias in code, not the colour. Ash and Onyx are on the Theme tokens page.

| v3 token | CSS variable | v1 token | Status | Aliases | Light / Dark | Note |
|---|---|---|---|---|---|---|
| `Text/text-primary` | `--text-primary` | `text-primary` | **SPLIT** | `Black/85A / White/100` | `#000000d9 / #ffffff` |  |
| `Text/text-secondary` | `--text-secondary` | `text-secondary` | **SPLIT** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` |  |
| `Text/text-placeholder` | `--text-placeholder` | `text-placeholder` | **SPLIT** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` |  |
| `Text/text-on-color` | `--text-on-color` | `text-on-color` | **SPLIT** | `White/100 / White/100` | `#ffffff / #ffffff` |  |
| `Text/text-on-color-disabled` | `--text-on-color-disabled` | `text-on-color-disabled` | **NO CHANGE** | `White/45A / White/45A` | `#ffffff73 / #ffffff73` |  |
| `Text/text-on-brand` | `--text-on-brand` | – | **NEW** | `Black/85A / Black/85A` | `#000000d9 / #000000d9` | Text on `button-brand` and `background-brand`. v2 used `text/primary` there. |
| `Text/text-helper` | `--text-helper` | `text-helper` | **SPLIT** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` |  |
| `Text/text-positive` | `--text-positive` | `text-positive`, `order-buy` | **MERGED** | `Green/155 / Green/105` | `#006830 / #00db66` | Buy colours are positive in v3. |
| `Text/text-negative` | `--text-negative` | `text-negative`, `order-sell` | **MERGED** | `Red/145 / Red/45` | `#9d0606 / #fba3a3` | Error and sell text are negative in v3; an error message's icon takes `icon-negative`. |
| `Text/text-inverse` | `--text-inverse` | `text-on-color` | **SPLIT** | `White/100 / Black/85A` | `#ffffff / #000000d9` |  |
| `Text/text-disabled` | `--text-disabled` | `text-disabled` | **SPLIT** | `Black/45A / White/45A` | `#00000073 / #ffffff73` |  |
| `Text/text-inverse-disabled` | `--text-inverse-disabled` | – | **NEW** | `White/45A / Black/45A` | `#ffffff73 / #00000073` |  |
| `Text/text-tertiary` | `--text-tertiary` | – | **NEW** | `Black/20A / White/25A` | `#00000033 / #ffffff40` |  |
| `Icon/icon-primary` | `--icon-primary` | `text-primary` | **SPLIT** | `Black/85A / White/100` | `#000000d9 / #ffffff` |  |
| `Icon/icon-secondary` | `--icon-secondary` | `text-secondary`, `text-placeholder`, `text-helper` | **MERGED** | `Black/65A / White/65A` | `#000000a6 / #ffffffa6` |  |
| `Icon/icon-on-color` | `--icon-on-color` | `text-on-color` | **SPLIT** | `White/100 / White/100` | `#ffffff / #ffffff` |  |
| `Icon/icon-on-color-disabled` | `--icon-on-color-disabled` | `text-on-color` | **SPLIT** | `White/45A / White/45A` | `#ffffff73 / #ffffff73` |  |
| `Icon/icon-on-brand` | `--icon-on-brand` | – | **NEW** | `Black/85A / Black/85A` | `#000000d9 / #000000d9` |  |
| `Icon/icon-positive` | `--icon-positive` | `order-buy` | **SPLIT** | `Green/155 / Green/105` | `#006830 / #00db66` |  |
| `Icon/icon-warning` | `--icon-warning` | – | **NEW** | `Orange/115 / Orange/90` | `#d3540c / #f3742b` |  |
| `Icon/icon-negative` | `--icon-negative` | `text-negative`, `order-sell` | **MERGED** | `Red/145 / Red/45` | `#9d0606 / #fba3a3` |  |
| `Icon/icon-inverse` | `--icon-inverse` | `text-on-color` | **SPLIT** | `White/100 / Black/85A` | `#ffffff / #000000d9` |  |
| `Icon/icon-disabled` | `--icon-disabled` | `text-disabled` | **SPLIT** | `Black/45A / White/45A` | `#00000073 / #ffffff73` |  |
| `Icon/icon-inverse-disabled` | `--icon-inverse-disabled` | – | **NEW** | `White/45A / Black/45A` | `#ffffff73 / #00000073` |  |
| `Icon/icon-tertiary` | `--icon-tertiary` | – | **NEW** | `Black/20A / White/25A` | `#00000033 / #ffffff40` |  |
| `Field/field` | `--field` | `surface` | **UPDATED** | `Navy/10A / White/12A` | `#01172b1a / #ffffff1f` | One field fill on every layer, not one per layer. |
| `Field/field-hover` | `--field-hover` | `surface-hover`, `surface-active` | **MERGED** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` |  |
| `Field/field-disabled` | `--field-disabled` | – | **NEW** | `Navy/5A / White/3A` | `#01172b0d / #ffffff08` |  |
| `Border/border-subtle` | `--border-subtle` | `border` | **SPLIT** | `Black/12A / White/18A` | `#0000001f / #ffffff2e` |  |
| `Border/border-on-color` | `--border-on-color` | – | **NEW** | `Black/5A / Black/5A` | `#0000000d / #0000000d` |  |
| `Border/border-subtle-selected` | `--border-subtle-selected` | `border-active` | **SPLIT** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Border/border-strong` | `--border-strong` | `border-active` | **SPLIT** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Border/border-tile` | `--border-tile` | `border` | **SPLIT** | `Navy/5A / White/5A` | `#01172b0d / #ffffff0d` |  |
| `Border/border-interactive` | `--border-interactive` | `accent-indigo` | **SPLIT** | `Indigo/75 / Indigo/50` | `#5251ed / #8c8bf3` |  |
| `Border/border-inverse` | `--border-inverse` | – | **NEW** | `White/100 / Black/100` | `#ffffff / #000000` |  |
| `Border/border-disabled` | `--border-disabled` | `border-disabled` | **NO CHANGE** | `Navy/45A / White/45A` | `#01172b73 / #ffffff73` |  |
| `Support/support-success` | `--support-success` | `support-success` | **NO CHANGE** | `Green/135 / Green/115` | `#009646 / #00c45b` |  |
| `Support/support-warning` | `--support-warning` | `support-warning` | **NO CHANGE** | `Orange/115 / Orange/90` | `#d3540c / #f3742b` |  |
| `Support/support-error` | `--support-error` | `support-error` | **NO CHANGE** | `Red/125 / Red/115` | `#d60808 / #f30909` |  |
| `Support/support-info` | `--support-info` | `support-info` | **NO CHANGE** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` |  |
| `Support/support-caution-major` | `--support-caution-major` | `support-caution-major` | **NO CHANGE** | `Navy/150 / Navy/35` | `#000b16 / #a6aeb5` |  |
| `Support/support-caution-minor` | `--support-caution-minor` | `support-caution-minor` | **NO CHANGE** | `Navy/100 / Navy/50` | `#01172b / #808b95` |  |
| `Support/support-undefined` | `--support-undefined` | `support-undefined` | **NO CHANGE** | `Violet/100 / Purple/75` | `#6b46c3 / #bf74d2` |  |
| `Focus/focus` | `--focus` | `accent-indigo` | **SPLIT** | `Indigo/65 / Indigo/55` | `#6968ef / #807ff2` |  |
| `Focus/focus-inset` | `--focus-inset` | – | **NEW** | `White/100 / Black/100` | `#ffffff / #000000` |  |
| `Focus/focus-inverse` | `--focus-inverse` | – | **NEW** | `White/100 / Black/100` | `#ffffff / #000000` |  |
| `Status/status-primary` | `--status-primary` | – | **NEW** | `Green/125 / White/100` | `#00ad50 / #ffffff` | Status dots and badges. Each `status-*` aliases its `support-*` token. |
| `Status/status-success` | `--status-success` | – | **NEW** | `support-success / support-success` | `#009646 / #00c45b` |  |
| `Status/status-warning` | `--status-warning` | – | **NEW** | `support-warning / support-warning` | `#d3540c / #f3742b` |  |
| `Status/status-error` | `--status-error` | – | **NEW** | `support-error / support-error` | `#d60808 / #f30909` |  |
| `Status/status-info` | `--status-info` | – | **NEW** | `support-info / support-info` | `#1817e7 / #8c8bf3` |  |
| `Status/status-caution-major` | `--status-caution-major` | – | **NEW** | `support-caution-major / support-caution-major` | `#000b16 / #a6aeb5` |  |
| `Status/status-caution-minor` | `--status-caution-minor` | – | **NEW** | `support-caution-minor / support-caution-minor` | `#01172b / #808b95` |  |
| `Skeleton/skeleton-element` | `--skeleton-element` | `layer-selected-hover` | **SPLIT** | `Navy/15 / Grey/70` | `#d9dcdf / #3a3a3c` |  |
| `Skeleton/skeleton-background` | `--skeleton-background` | `layer-selected` | **SPLIT** | `Navy/10 / Grey/80` | `#e6e8ea / #2c2c2e` |  |
| `Skeleton/skeleton-element-inverse` | `--skeleton-element-inverse` | – | **NEW** | `Grey/75 / Navy/15` | `#333335 / #d9dcdf` |  |
| `Miscellaneous/highlight` | `--miscellaneous-highlight` | `text-hightlight` | **UPDATED** | `Indigo/10A / Indigo/25A` | `#1817e71a / #1817e740` |  |
| `Miscellaneous/interactive` | `--miscellaneous-interactive` | `text-highlight`, `order-switch` | **MERGED** | `Indigo/75 / Indigo/50` | `#5251ed / #8c8bf3` | For a highlight, an interactive icon or a mark that isn't a link; a link is `Link/link-primary`. |
| `Miscellaneous/overlay` | `--miscellaneous-overlay` | `miscellaneous-overlay` | **NO CHANGE** | `Black/20A / Black/50A` | `#00000033 / #00000080` |  |
| `Miscellaneous/toggle-off` | `--miscellaneous-toggle-off` | `toggle-off` | **NO CHANGE** | `Grey/50 / Grey/50` | `#7c7c80 / #7c7c80` |  |
| `Miscellaneous/segmented-control-selected` | `--miscellaneous-segmented-control-selected` | – | **NEW** | `White/100 / White/25A` | `#ffffff / #ffffff40` |  |
| `Link/link-primary` | `--link-primary` | `text-highlight`, `order-switch` | **MERGED** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` | For a link: a highlight that isn't one is `Miscellaneous/interactive`. v3's link is indigo, v2's `link/highlight`. v2's navy `link/primary` has no v3 token: a navy link is `text-primary` underlined. |
| `Link/link-primary-hover` | `--link-primary-hover` | `text-highlight` | **SPLIT** | `Indigo/115 / Indigo/20` | `#1414c4 / #d1d1fa` |  |
| `Link/link-inverse` | `--link-inverse` | `text-on-color` | **SPLIT** | `Indigo/50 / Indigo/100` | `#8c8bf3 / #1817e7` |  |
| `Link/link-secondary` | `--link-secondary` | `link-secondary` | **NO CHANGE** | `Indigo/115 / Indigo/20` | `#1414c4 / #d1d1fa` |  |
| `Link/link-visited` | `--link-visited` | `link-visited` | **NO CHANGE** | `Violet/100 / Purple/70` | `#6b46c3 / #c47ed5` |  |
| `Layer/layer-01` | `--layer-01` | `layer-enabled` | **UPDATED** | `White/100 / Grey/90` | `#ffffff / #1c1c1e` |  |
| `Layer/layer-02` | `--layer-02` | – | **NEW** | `Navy/5 / Grey/80` | `#f2f3f4 / #2c2c2e` |  |
| `Layer/layer-03` | `--layer-03` | – | **NEW** | `Navy/10 / Grey/70` | `#e6e8ea / #3a3a3c` |  |
| `Layer/layer-hover-01` | `--layer-hover-01` | `layer-hover` | **UPDATED** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` |  |
| `Layer/layer-hover-02` | `--layer-hover-02` | – | **NEW** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` |  |
| `Layer/layer-hover-03` | `--layer-hover-03` | – | **NEW** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` |  |
| `Layer/layer-active-01` | `--layer-active-01` | `layer-active` | **UPDATED** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-active-02` | `--layer-active-02` | – | **NEW** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-active-03` | `--layer-active-03` | – | **NEW** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-selected-01` | `--layer-selected-01` | `layer-selected` | **SPLIT** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-selected-02` | `--layer-selected-02` | – | **NEW** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-selected-03` | `--layer-selected-03` | – | **NEW** | `Navy/8A / White/12A` | `#01172b14 / #ffffff1f` |  |
| `Layer/layer-selected-hover-01` | `--layer-selected-hover-01` | `layer-selected-hover` | **SPLIT** | `Navy/8A / White/8A` | `#01172b14 / #ffffff14` |  |
| `Layer/layer-selected-hover-02` | `--layer-selected-hover-02` | – | **NEW** | `Navy/10A / White/15A` | `#01172b1a / #ffffff26` |  |
| `Layer/layer-selected-hover-03` | `--layer-selected-hover-03` | – | **NEW** | `Navy/10A / White/15A` | `#01172b1a / #ffffff26` |  |
| `Layer/layer-selected-inverse` | `--layer-selected-inverse` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Layer/layer-selected-disabled` | `--layer-selected-disabled` | – | **NEW** | `Navy/15A / White/15A` | `#01172b26 / #ffffff26` |  |
| `Background/background-primary` | `--background-primary` | `background-primary` | **NO CHANGE** | `Grey/0 / Grey/100` | `#ffffff / #000000` |  |
| `Background/background-secondary` | `--background-secondary` | `background-secondary` | **NO CHANGE** | `Grey/5 / Grey/90` | `#f2f2f7 / #1c1c1e` |  |
| `Background/background-tertiary` | `--background-tertiary` | `background-tertiary` | **NO CHANGE** | `Grey/0 / Grey/80` | `#ffffff / #2c2c2e` |  |
| `Background/background-inverse` | `--background-inverse` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Background/background-brand` | `--background-brand` | `background-yellow-100` | **SPLIT** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Background/background-grouped` | `--background-grouped` | – | **NEW** | `Grey/5 / Grey/100` | `#f2f2f7 / #000000` |  |
| `Accent/Yellow/25` | `--accent-yellow-25` | `background-yellow-25` | **UPDATED** | `Yellow/25 / Yellow/25` | `#fcfece / #fcfece` |  |
| `Accent/Yellow/50` | `--accent-yellow-50` | `background-yellow-50` | **UPDATED** | `Yellow/50 / Yellow/50` | `#f9fc9e / #f9fc9e` |  |
| `Accent/Yellow/75` | `--accent-yellow-75` | `background-yellow-75` | **UPDATED** | `Yellow/75 / Yellow/75` | `#f5fb6d / #f5fb6d` |  |
| `Accent/Yellow/100` | `--accent-yellow-100` | `background-yellow-100` | **SPLIT** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Accent/Navy/25` | `--accent-navy-25` | `background-navy-25` | **UPDATED** | `Navy/25 / Navy/25` | `#c0c5ca / #c0c5ca` |  |
| `Accent/Navy/50` | `--accent-navy-50` | `background-navy-50` | **UPDATED** | `Navy/50 / Navy/50` | `#808b95 / #808b95` |  |
| `Accent/Navy/75` | `--accent-navy-75` | `background-navy-75` | **UPDATED** | `Navy/75 / Navy/75` | `#415160 / #415160` |  |
| `Accent/Navy/100` | `--accent-navy-100` | `background-navy-100` | **UPDATED** | `Navy/100 / Navy/100` | `#01172b / #01172b` |  |
| `Accent/Light Grey/25` | `--accent-light-grey-25` | `background-gray-25` | **UPDATED** | `Light Grey/25 / Light Grey/25` | `#e9eff2 / #e9eff2` |  |
| `Accent/Light Grey/50` | `--accent-light-grey-50` | `background-gray-50` | **UPDATED** | `Light Grey/50 / Light Grey/50` | `#d3dfe6 / #d3dfe6` |  |
| `Accent/Light Grey/75` | `--accent-light-grey-75` | `background-gray-75` | **UPDATED** | `Light Grey/75 / Light Grey/75` | `#bccfd9 / #bccfd9` |  |
| `Accent/Light Grey/100` | `--accent-light-grey-100` | `background-gray-100` | **UPDATED** | `Light Grey/100 / Light Grey/100` | `#a6bfcc / #a6bfcc` |  |
| `Accent/Green/25` | `--accent-green-25` | `background-green-25` | **UPDATED** | `Green/25 / Green/25` | `#bff9da / #bff9da` |  |
| `Accent/Green/50` | `--accent-green-50` | `background-green-50` | **UPDATED** | `Green/50 / Green/50` | `#80f3b5 / #80f3b5` |  |
| `Accent/Green/75` | `--accent-green-75` | `background-green-75` | **UPDATED** | `Green/75 / Green/75` | `#40ed90 / #40ed90` |  |
| `Accent/Green/100` | `--accent-green-100` | `background-green-100` | **UPDATED** | `Green/100 / Green/100` | `#00e76b / #00e76b` |  |
| `Accent/Blue/25` | `--accent-blue-25` | `background-blue-25` | **UPDATED** | `Blue/25 / Blue/25` | `#d3f3ff / #d3f3ff` |  |
| `Accent/Blue/50` | `--accent-blue-50` | `background-blue-50` | **UPDATED** | `Blue/50 / Blue/50` | `#a8e7ff / #a8e7ff` |  |
| `Accent/Blue/75` | `--accent-blue-75` | `background-blue-75` | **UPDATED** | `Blue/75 / Blue/75` | `#7cdbff / #7cdbff` |  |
| `Accent/Blue/100` | `--accent-blue-100` | `background-blue-100` | **UPDATED** | `Blue/100 / Blue/100` | `#50cfff / #50cfff` |  |
| `Accent/Purple/25` | `--accent-purple-25` | `background-purple-25` | **UPDATED** | `Purple/25 / Purple/25` | `#ead1f0 / #ead1f0` |  |
| `Accent/Purple/50` | `--accent-purple-50` | `background-purple-50` | **UPDATED** | `Purple/50 / Purple/50` | `#d5a3e1 / #d5a3e1` |  |
| `Accent/Purple/75` | `--accent-purple-75` | `background-purple-75` | **UPDATED** | `Purple/75 / Purple/75` | `#bf74d2 / #bf74d2` |  |
| `Accent/Purple/100` | `--accent-purple-100` | `background-purple-100` | **UPDATED** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Accent/Red/25` | `--accent-red-25` | `background-red-25` | **UPDATED** | `Red/25 / Red/25` | `#fdcccc / #fdcccc` |  |
| `Accent/Red/50` | `--accent-red-50` | `background-red-50` | **UPDATED** | `Red/50 / Red/50` | `#fb9999 / #fb9999` |  |
| `Accent/Red/75` | `--accent-red-75` | `background-red-75` | **UPDATED** | `Red/75 / Red/75` | `#f96565 / #f96565` |  |
| `Accent/Red/100` | `--accent-red-100` | `background-red-100` | **UPDATED** | `Red/100 / Red/100` | `#f73232 / #f73232` |  |
| `Accent/Orange/25` | `--accent-orange-25` | `background-orange-25` | **UPDATED** | `Orange/25 / Orange/25` | `#fcd8c4 / #fcd8c4` |  |
| `Accent/Orange/50` | `--accent-orange-50` | `background-orange-50` | **UPDATED** | `Orange/50 / Orange/50` | `#f9b28a / #f9b28a` |  |
| `Accent/Orange/75` | `--accent-orange-75` | `background-orange-75` | **UPDATED** | `Orange/75 / Orange/75` | `#f58b4f / #f58b4f` |  |
| `Accent/Orange/100` | `--accent-orange-100` | `background-orange-100` | **UPDATED** | `Orange/100 / Orange/100` | `#f26414 / #f26414` |  |
| `Domain/Super sector/Cyclical/basic-materials` | `--domain-super-sector-cyclical-basic-materials` | – | **NEW** | `Purple/80 / Purple/60` | `#bb6bcf / #cc90db` |  |
| `Domain/Super sector/Cyclical/consumer-cyclical` | `--domain-super-sector-cyclical-consumer-cyclical` | – | **NEW** | `Purple/120 / Purple/100` | `#8a34a0 / #aa46c3` |  |
| `Domain/Super sector/Cyclical/financial-services` | `--domain-super-sector-cyclical-financial-services` | – | **NEW** | `Purple/75 / Purple/55` | `#bf74d2 / #d099de` |  |
| `Domain/Super sector/Cyclical/real-estate` | `--domain-super-sector-cyclical-real-estate` | – | **NEW** | `Purple/115 / Purple/90` | `#9337aa / #b359c9` |  |
| `Domain/Super sector/Sensitive/consumer-services` | `--domain-super-sector-sensitive-consumer-services` | – | **NEW** | `Blue/140 / Blue/100` | `#0092c9 / #50cfff` |  |
| `Domain/Super sector/Sensitive/energy` | `--domain-super-sector-sensitive-energy` | – | **NEW** | `Blue/160 / Blue/140` | `#006186 / #0092c9` |  |
| `Domain/Super sector/Sensitive/industrials` | `--domain-super-sector-sensitive-industrials` | – | **NEW** | `Blue/135 / Blue/75` | `#009eda / #7cdbff` |  |
| `Domain/Super sector/Sensitive/technology` | `--domain-super-sector-sensitive-technology` | – | **NEW** | `Blue/155 / Blue/130` | `#006d97 / #00aaeb` |  |
| `Domain/Super sector/Defensive/consumer-defensive` | `--domain-super-sector-defensive-consumer-defensive` | – | **NEW** | `Green/135 / Green/100` | `#009646 / #00e76b` |  |
| `Domain/Super sector/Defensive/healthcare` | `--domain-super-sector-defensive-healthcare` | – | **NEW** | `Green/165 / Green/125` | `#005125 / #00ad50` |  |
| `Domain/Super sector/Defensive/utilities` | `--domain-super-sector-defensive-utilities` | – | **NEW** | `Green/130 / Green/75` | `#00a24b / #40ed90` |  |
| `Domain/Super sector/Defensive/medical` | `--domain-super-sector-defensive-medical` | – | **NEW** | `Green/155 / Green/120` | `#006830 / #00b956` |  |
| `Domain/Asset allocation/equity` | `--domain-asset-allocation-equity` | – | **NEW** | `Orange/100 / Orange/100` | `#f26414 / #f26414` |  |
| `Domain/Asset allocation/fixed-income` | `--domain-asset-allocation-fixed-income` | – | **NEW** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Domain/Asset allocation/gold` | `--domain-asset-allocation-gold` | – | **NEW** | `Yellow/150 / Yellow/85` | `#919605 / #f4fa59` |  |
| `Domain/Asset allocation/cash` | `--domain-asset-allocation-cash` | – | **NEW** | `Green/155 / Green/125` | `#006830 / #00ad50` |  |
| `Domain/Asset allocation/government-bond` | `--domain-asset-allocation-government-bond` | – | **NEW** | `Blue/135 / Blue/100` | `#009eda / #50cfff` |  |
| `Domain/Asset allocation/unit-trust` | `--domain-asset-allocation-unit-trust` | – | **NEW** | `Yellow/130 / Yellow/100` | `#cad206 / #f2f93c` |  |
| `Domain/Asset allocation/derivatives` | `--domain-asset-allocation-derivatives` | – | **NEW** | `Red/145 / Red/100` | `#9d0606 / #f73232` |  |
| `Domain/Asset allocation/warrant` | `--domain-asset-allocation-warrant` | – | **NEW** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Domain/Asset allocation/miscellaneous` | `--domain-asset-allocation-miscellaneous` | – | **NEW** | `Navy/50 / Grey/40` | `#808b95 / #99999e` |  |
| `Domain/Multi-asset/equity` | `--domain-multi-asset-equity` | – | **NEW** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Domain/Multi-asset/thai-equity` | `--domain-multi-asset-thai-equity` | – | **NEW** | `Indigo/100 / Indigo/75` | `#1817e7 / #5251ed` |  |
| `Domain/Multi-asset/gold` | `--domain-multi-asset-gold` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` |  |
| `Domain/Multi-asset/cash` | `--domain-multi-asset-cash` | – | **NEW** | `Green/150 / Green/110` | `#007435 / #00d060` |  |
| `Domain/Multi-asset/mutual-fund` | `--domain-multi-asset-mutual-fund` | – | **NEW** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Domain/Multi-asset/tax-saving` | `--domain-multi-asset-tax-saving` | – | **NEW** | `Blue/135 / Blue/100` | `#009eda / #50cfff` |  |
| `Domain/Multi-asset/esavings` | `--domain-multi-asset-esavings` | – | **NEW** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Domain/Multi-asset/cryptocurrency` | `--domain-multi-asset-cryptocurrency` | – | **NEW** | `Red/135 / Red/110` | `#ba0707 / #f61515` |  |
| `Domain/Multi-asset/crowdfunding` | `--domain-multi-asset-crowdfunding` | – | **NEW** | `Red/100 / Red/100` | `#f73232 / #f73232` |  |
| `Domain/Multi-asset/p2p-lending` | `--domain-multi-asset-p2p-lending` | – | **NEW** | `Orange/100 / Orange/100` | `#f26414 / #f26414` |  |
| `Domain/Mutual fund/equity` | `--domain-mutual-fund-equity` | – | **NEW** | `Purple/100 / Purple/100` | `#aa46c3 / #aa46c3` |  |
| `Domain/Mutual fund/fixed-income` | `--domain-mutual-fund-fixed-income` | – | **NEW** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Domain/Mutual fund/balanced` | `--domain-mutual-fund-balanced` | – | **NEW** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Domain/Mutual fund/reits` | `--domain-mutual-fund-reits` | – | **NEW** | `Blue/135 / Blue/100` | `#009eda / #50cfff` |  |
| `Domain/Mutual fund/commodities` | `--domain-mutual-fund-commodities` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` |  |
| `Domain/Tax saving/ssf` | `--domain-tax-saving-ssf` | `element-ssf` | **UPDATED** | `Blue/135 / Blue/100` | `#009eda / #50cfff` | v2 dropped v1's tax-saving colours; v3 brings them back as a Domain set. |
| `Domain/Tax saving/rmf` | `--domain-tax-saving-rmf` | `element-rmf` | **UPDATED** | `Purple/115 / Purple/100` | `#9337aa / #aa46c3` |  |
| `Domain/Tax saving/thaiesg` | `--domain-tax-saving-thaiesg` | `element-tesg` | **UPDATED** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Domain/Tax saving/thaiesgx` | `--domain-tax-saving-thaiesgx` | `element-tesgx` | **UPDATED** | `Green/135 / Green/110` | `#009646 / #00d060` |  |
| `Domain/Tax saving/ltf` | `--domain-tax-saving-ltf` | – | **NEW** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Risk/Suitability/suitability-01` | `--suitability-01` | – | **NEW** | `Green/130 / Green/130` | `#00a24b / #00a24b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-02` | `--suitability-02` | – | **NEW** | `Green/100 / Green/100` | `#00e76b / #00e76b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-03` | `--suitability-03` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-04` | `--suitability-04` | – | **NEW** | `Orange/100 / Orange/75` | `#f26414 / #f58b4f` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Suitability/suitability-05` | `--suitability-05` | – | **NEW** | `Red/130 / Red/100` | `#c80808 / #f73232` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-01` | `--fund-risk-01` | – | **NEW** | `Green/155 / Green/145` | `#006830 / #007f3b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-02` | `--fund-risk-02` | – | **NEW** | `Green/130 / Green/125` | `#00a24b / #00ad50` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-03` | `--fund-risk-03` | – | **NEW** | `Green/115 / Green/105` | `#00c45b / #00db66` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-04` | `--fund-risk-04` | – | **NEW** | `Green/100 / Green/50` | `#00e76b / #80f3b5` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-05` | `--fund-risk-05` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-06` | `--fund-risk-06` | – | **NEW** | `Orange/90 / Orange/60` | `#f3742b / #f7a272` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-07` | `--fund-risk-07` | – | **NEW** | `Orange/120 / Orange/100` | `#c74f0b / #f26414` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Fund/fund-risk-08` | `--fund-risk-08` | – | **NEW** | `Red/130 / Red/125` | `#c80808 / #d60808` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aaa` | `--credit-aaa` | – | **NEW** | `Green/155 / Green/145` | `#006830 / #007f3b` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa-plus` | `--credit-aa-plus` | – | **NEW** | `Green/145 / Green/135` | `#007f3b / #009646` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa` | `--credit-aa` | – | **NEW** | `Green/130 / Green/125` | `#00a24b / #00ad50` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-aa-minus` | `--credit-aa-minus` | – | **NEW** | `Green/115 / Green/110` | `#00c45b / #00d060` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a-plus` | `--credit-a-plus` | – | **NEW** | `Green/100 / Green/90` | `#00e76b / #19e97a` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a` | `--credit-a` | – | **NEW** | `Green/50 / Green/50` | `#80f3b5 / #80f3b5` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-a-minus` | `--credit-a-minus` | – | **NEW** | `Yellow/120 / Yellow/100` | `#e7f007 / #f2f93c` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb-plus` | `--credit-bbb-plus` | – | **NEW** | `Orange/65 / Orange/45` | `#f79a66 / #f9b995` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb` | `--credit-bbb` | – | **NEW** | `Orange/100 / Orange/75` | `#f26414 / #f58b4f` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-bbb-minus` | `--credit-bbb-minus` | – | **NEW** | `Orange/125 / Orange/105` | `#ba4a0a / #ec5d0d` | A risk gauge or mark fill, always shown with the level's number or name. |
| `Risk/Credit rating/credit-other` | `--credit-other` | – | **NEW** | `Navy/25 / Grey/50` | `#c0c5ca / #7c7c80` | A risk gauge or mark fill, always shown with the level's number or name. |
| `System banner/Info/background` | `--system-banner-info-background` | – | **NEW** | `Indigo/100 / Indigo/50` | `#1817e7 / #8c8bf3` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Success/background` | `--system-banner-success-background` | – | **NEW** | `Green/145 / Green/115` | `#007f3b / #00c45b` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Warning/background` | `--system-banner-warning-background` | – | **NEW** | `Orange/125 / Orange/90` | `#ba4a0a / #f3742b` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |
| `System banner/Error/background` | `--system-banner-error-background` | – | **NEW** | `Red/125 / Red/90` | `#d60808 / #f84747` | The solid fill of a System banner, under `text-inverse` and `icon-inverse`. No other component takes it. |

## Button, Tag, Banner and Notification

All values: [Theme tokens](../../foundations/tokens/theme.md).

Theme tokens one component uses. Take them when you build that component in code; nothing else binds them, with one exception.

v1 had no tokens for tags: they were drawn from shared colours such as `background-navy-5` and `text-disabled`. Replace those uses with the tag's own token.

| v3 token | CSS variable | v1 token | Status | Aliases | Light / Dark | Note |
|---|---|---|---|---|---|---|
| `Notification/notification-success-background` | `--notification-success-background` | `notification-success-background` | **NO CHANGE** | `Green/10 / Green/15A` | `#e6fdf0 / #00e76b26` |  |
| `Notification/support-success-border` | `--notification-support-success-border` | – | **NEW** | `Green/10 / Green/15A` | `#e6fdf0 / #00e76b26` |  |
| `Notification/notification-warning-background` | `--notification-warning-background` | `notification-warning-background` | **NO CHANGE** | `Orange/5 / Orange/15A` | `#fef7f3 / #f2641426` |  |
| `Notification/support-warning-border` | `--notification-support-warning-border` | – | **NEW** | `Orange/5 / Orange/15A` | `#fef7f3 / #f2641426` |  |
| `Notification/notification-error-background` | `--notification-error-background` | `notification-error-background` | **NO CHANGE** | `Red/5 / Red/15A` | `#fff5f5 / #f7323226` |  |
| `Notification/support-error-border` | `--notification-support-error-border` | – | **NEW** | `Red/5 / Red/15A` | `#fff5f5 / #f7323226` |  |
| `Notification/notification-info-background` | `--notification-info-background` | `notification-info-background` | **NO CHANGE** | `Indigo/5 / Indigo/25A` | `#f3f3fe / #1817e740` | Indigo, as v2's advise was; v2's info was Navy (`#f2f3f4`). |
| `Notification/support-info-border` | `--notification-support-info-border` | – | **NEW** | `Indigo/5 / Indigo/25A` | `#f3f3fe / #1817e740` |  |
| `Notification/notification-caution-major-background` | `--notification-caution-major-background` | – | **NEW** | `Navy/8 / Light Grey/15A` | `#ebecee / #a6bfcc26` |  |
| `Notification/support-caution-major-border` | `--notification-support-caution-major-border` | – | **NEW** | `Navy/8 / Light Grey/15A` | `#ebecee / #a6bfcc26` |  |
| `Notification/notification-caution-minor-background` | `--notification-caution-minor-background` | – | **NEW** | `Navy/3 / Light Grey/8A` | `#f7f8f9 / #a6bfcc14` |  |
| `Notification/support-caution-minor-border` | `--notification-support-caution-minor-border` | – | **NEW** | `Navy/3 / Light Grey/8A` | `#f7f8f9 / #a6bfcc14` |  |
| `Notification/notification-undefined-background` | `--notification-undefined-background` | `support-notification-undefined-background` | **UPDATED** | `Violet/5 / Purple/15A` | `#f8f6fc / #aa46c326` | Violet and purple, as `support-undefined`; v1's was grey. |
| `Button/button-primary` | `--button-primary` | `button-primary` | **NO CHANGE** | `Navy/100 / Navy/75` | `#01172b / #415160` |  |
| `Button/button-primary-hover` | `--button-primary-hover` | `button-primary-hover` | **NO CHANGE** | `Navy/90 / Navy/65` | `#1a2e40 / #5a6875` |  |
| `Button/button-primary-active` | `--button-primary-active` | `button-primary-active` | **NO CHANGE** | `Navy/80 / Navy/65` | `#344555 / #5a6875` |  |
| `Button/button-secondary` | `--button-secondary` | `button-secondary` | **NO CHANGE** | `Navy/10A / White/12A` | `#01172b1a / #ffffff1f` |  |
| `Button/button-secondary-hover` | `--button-secondary-hover` | `button-secondary-hover` | **NO CHANGE** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` |  |
| `Button/button-secondary-active` | `--button-secondary-active` | `button-secondary-active` | **NO CHANGE** | `Navy/15A / White/15A` | `#01172b26 / #ffffff26` |  |
| `Button/button-tertiary` | `--button-tertiary` | – | **NEW** | `Navy/0A / White/0` | `#01172b00 / #ffffff00` |  |
| `Button/button-tertiary-hover` | `--button-tertiary-hover` | – | **NEW** | `Navy/8A / White/8A` | `#01172b14 / #ffffff14` |  |
| `Button/button-tertiary-active` | `--button-tertiary-active` | – | **NEW** | `Navy/10A / White/10A` | `#01172b1a / #ffffff1a` |  |
| `Button/button-highlight` | `--button-highlight` | `button-brand` | **UPDATED** | `Yellow/100 / Yellow/125` | `#f2f93c / #d9e107` |  |
| `Button/button-highlight-hover` | `--button-highlight-hover` | `button-brand-hover` | **UPDATED** | `Yellow/85 / Yellow/85` | `#f4fa59 / #f4fa59` |  |
| `Button/button-highlight-active` | `--button-highlight-active` | `button-brand-active` | **UPDATED** | `Yellow/75 / Yellow/75` | `#f5fb6d / #f5fb6d` |  |
| `Button/button-danger` | `--button-danger` | `button-danger` | **NO CHANGE** | `Red/125 / Red/125` | `#d60808 / #d60808` |  |
| `Button/button-danger-hover` | `--button-danger-hover` | `button-danger-hover` | **NO CHANGE** | `Red/135 / Red/135` | `#ba0707 / #ba0707` |  |
| `Button/button-danger-active` | `--button-danger-active` | `button-danger-active` | **NO CHANGE** | `Red/145 / Red/145` | `#9d0606 / #9d0606` |  |
| `Button/button-disabled` | `--button-disabled` | `button-disabled` | **NO CHANGE** | `Navy/10A / White/10A` | `#01172b1a / #ffffff1a` |  |
| `Button/button-tertiary-inverse-hover` | `--button-tertiary-inverse-hover` | – | **NEW** | `White/12A / Navy/12A` | `#ffffff1f / #01172b1f` |  |
| `Button/button-tertiary-inverse-active` | `--button-tertiary-inverse-active` | – | **NEW** | `White/15A / Navy/15A` | `#ffffff26 / #01172b26` |  |
| `Button/button-inverse` | `--button-inverse` | – | **NEW** | `Grey/0 / Grey/90` | `#ffffff / #1c1c1e` | On a fill that inverts with the mode. |
| `Button/button-inverse-hover` | `--button-inverse-hover` | – | **NEW** | `Grey/10 / Grey/85` | `#e5e5ea / #242426` |  |
| `Button/button-inverse-active` | `--button-inverse-active` | – | **NEW** | `Grey/15 / Grey/75` | `#d9d9de / #333335` |  |
| `Button/button-inverse-disabled` | `--button-inverse-disabled` | – | **NEW** | `White/10A / Navy/10A` | `#ffffff1a / #01172b1a` |  |
| `Button/button-secondary-inverse` | `--button-secondary-inverse` | – | **NEW** | `Grey/0 / Grey/75` | `#ffffff / #333335` | Solid in v3; v2's let the fill through. |
| `Button/button-secondary-inverse-hover` | `--button-secondary-inverse-hover` | – | **NEW** | `Grey/10 / Grey/70` | `#e5e5ea / #3a3a3c` |  |
| `Button/button-secondary-inverse-active` | `--button-secondary-inverse-active` | – | **NEW** | `Grey/15 / Grey/70` | `#d9d9de / #3a3a3c` |  |
| `Tag/White/Primary/background` | `--tag-white-primary-background` | – | **NEW** | `Navy/25 / Navy/25` | `#c0c5ca / #c0c5ca` |  |
| `Tag/White/Primary/background-hover` | `--tag-white-primary-background-hover` | – | **NEW** | `Navy/35 / Navy/35` | `#a6aeb5 / #a6aeb5` |  |
| `Tag/White/Primary/background-disabled` | `--tag-white-primary-background-disabled` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/White/Primary/border` | `--tag-white-primary-border` | – | **NEW** | `Grey/100 / Grey/50` | `#000000 / #7c7c80` |  |
| `Tag/White/Primary/border-disabled` | `--tag-white-primary-border-disabled` | – | **NEW** | `Tag/White/Primary/background-disabled / Tag/White/Primary/background-disabled` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/White/Primary/color` | `--tag-white-primary-color` | – | **NEW** | `Navy/100 / Navy/100` | `#01172b / #01172b` |  |
| `Tag/White/Primary/color-disabled` | `--tag-white-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/White/Secondary/background` | `--tag-white-secondary-background` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/White/Secondary/background-hover` | `--tag-white-secondary-background-hover` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/White/Secondary/background-disabled` | `--tag-white-secondary-background-disabled` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/White/Secondary/border` | `--tag-white-secondary-border` | – | **NEW** | `Tag/White/Secondary/color / Tag/White/Secondary/color` | `#01172b / #ffffff` |  |
| `Tag/White/Secondary/border-disabled` | `--tag-white-secondary-border-disabled` | – | **NEW** | `Tag/White/Secondary/background-disabled / Tag/White/Secondary/background-disabled` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/White/Secondary/color` | `--tag-white-secondary-color` | – | **NEW** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Tag/White/Secondary/color-disabled` | `--tag-white-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/White/Tertiary/background` | `--tag-white-tertiary-background` | – | **NEW** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` |  |
| `Tag/White/Tertiary/background-hover` | `--tag-white-tertiary-background-hover` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/White/Tertiary/background-disabled` | `--tag-white-tertiary-background-disabled` | – | **NEW** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/White/Tertiary/border` | `--tag-white-tertiary-border` | – | **NEW** | `Navy/15 / Light Grey/25A` | `#d9dcdf / #a6bfcc40` |  |
| `Tag/White/Tertiary/border-disabled` | `--tag-white-tertiary-border-disabled` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/White/Tertiary/color` | `--tag-white-tertiary-color` | – | **NEW** | `Navy/65 / White/100` | `#5a6875 / #ffffff` |  |
| `Tag/White/Tertiary/color-disabled` | `--tag-white-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Yellow/Primary/background` | `--tag-yellow-primary-background` | – | **NEW** | `Yellow/100 / Yellow/100` | `#f2f93c / #f2f93c` |  |
| `Tag/Yellow/Primary/background-hover` | `--tag-yellow-primary-background-hover` | – | **NEW** | `Yellow/115 / Yellow/115` | `#eff80f / #eff80f` |  |
| `Tag/Yellow/Primary/background-disabled` | `--tag-yellow-primary-background-disabled` | – | **NEW** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` |  |
| `Tag/Yellow/Primary/border` | `--tag-yellow-primary-border` | – | **NEW** | `Grey/100 / Yellow/160` | `#000000 / #747804` |  |
| `Tag/Yellow/Primary/border-disabled` | `--tag-yellow-primary-border-disabled` | – | **NEW** | `Tag/Yellow/Primary/background-disabled / Tag/Yellow/Primary/background-disabled` | `#fefff5 / #f2f93c1f` |  |
| `Tag/Yellow/Primary/color` | `--tag-yellow-primary-color` | – | **NEW** | `Yellow/185 / Yellow/185` | `#2b2d01 / #2b2d01` |  |
| `Tag/Yellow/Primary/color-disabled` | `--tag-yellow-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Yellow/Secondary/background` | `--tag-yellow-secondary-background` | – | **NEW** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` |  |
| `Tag/Yellow/Secondary/background-hover` | `--tag-yellow-secondary-background-hover` | – | **NEW** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` |  |
| `Tag/Yellow/Secondary/background-disabled` | `--tag-yellow-secondary-background-disabled` | – | **NEW** | `Yellow/5 / Yellow/12A` | `#fefff5 / #f2f93c1f` |  |
| `Tag/Yellow/Secondary/border` | `--tag-yellow-secondary-border` | – | **NEW** | `Tag/Yellow/Secondary/color / Tag/Yellow/Secondary/color` | `#747804 / #f2f93c` |  |
| `Tag/Yellow/Secondary/border-disabled` | `--tag-yellow-secondary-border-disabled` | – | **NEW** | `Tag/Yellow/Secondary/background-disabled / Tag/Yellow/Secondary/background-disabled` | `#fefff5 / #f2f93c1f` |  |
| `Tag/Yellow/Secondary/color` | `--tag-yellow-secondary-color` | – | **NEW** | `Yellow/160 / Yellow/100` | `#747804 / #f2f93c` |  |
| `Tag/Yellow/Secondary/color-disabled` | `--tag-yellow-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Yellow/Tertiary/background` | `--tag-yellow-tertiary-background` | – | **NEW** | `Yellow/0A / Yellow/0A` | `#f2f93c00 / #f2f93c00` |  |
| `Tag/Yellow/Tertiary/background-hover` | `--tag-yellow-tertiary-background-hover` | – | **NEW** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` |  |
| `Tag/Yellow/Tertiary/background-disabled` | `--tag-yellow-tertiary-background-disabled` | – | **NEW** | `Yellow/0A / Yellow/0A` | `#f2f93c00 / #f2f93c00` |  |
| `Tag/Yellow/Tertiary/border` | `--tag-yellow-tertiary-border` | – | **NEW** | `Yellow/15 / Yellow/25A` | `#fdfee2 / #f2f93c40` |  |
| `Tag/Yellow/Tertiary/border-disabled` | `--tag-yellow-tertiary-border-disabled` | – | **NEW** | `Yellow/10 / Yellow/18A` | `#fefeec / #f2f93c2e` |  |
| `Tag/Yellow/Tertiary/color` | `--tag-yellow-tertiary-color` | – | **NEW** | `Yellow/185 / Yellow/100` | `#2b2d01 / #f2f93c` |  |
| `Tag/Yellow/Tertiary/color-disabled` | `--tag-yellow-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Navy/Primary/background` | `--tag-navy-primary-background` | – | **NEW** | `Navy/100 / Navy/100` | `#01172b / #01172b` |  |
| `Tag/Navy/Primary/background-hover` | `--tag-navy-primary-background-hover` | – | **NEW** | `Navy/115 / Navy/115` | `#011425 / #011425` |  |
| `Tag/Navy/Primary/background-disabled` | `--tag-navy-primary-background-disabled` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/Navy/Primary/border` | `--tag-navy-primary-border` | – | **NEW** | `Navy/55 / Grey/0` | `#737f8a / #ffffff` |  |
| `Tag/Navy/Primary/border-disabled` | `--tag-navy-primary-border-disabled` | – | **NEW** | `Tag/Navy/Primary/background-disabled / Tag/Navy/Primary/background-disabled` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/Navy/Primary/color` | `--tag-navy-primary-color` | – | **NEW** | `Navy/10 / Navy/10` | `#e6e8ea / #e6e8ea` |  |
| `Tag/Navy/Primary/color-disabled` | `--tag-navy-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Navy/Secondary/background` | `--tag-navy-secondary-background` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/Navy/Secondary/background-hover` | `--tag-navy-secondary-background-hover` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/Navy/Secondary/background-disabled` | `--tag-navy-secondary-background-disabled` | – | **NEW** | `Navy/5 / Light Grey/12A` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/Navy/Secondary/border` | `--tag-navy-secondary-border` | – | **NEW** | `Tag/Navy/Secondary/color / Tag/Navy/Secondary/color` | `#000911 / #c0c5ca` |  |
| `Tag/Navy/Secondary/border-disabled` | `--tag-navy-secondary-border-disabled` | – | **NEW** | `Tag/Navy/Secondary/background-disabled / Tag/Navy/Secondary/background-disabled` | `#f2f3f4 / #a6bfcc1f` |  |
| `Tag/Navy/Secondary/color` | `--tag-navy-secondary-color` | – | **NEW** | `Navy/160 / Navy/25` | `#000911 / #c0c5ca` |  |
| `Tag/Navy/Secondary/color-disabled` | `--tag-navy-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Navy/Tertiary/background` | `--tag-navy-tertiary-background` | – | **NEW** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` |  |
| `Tag/Navy/Tertiary/background-hover` | `--tag-navy-tertiary-background-hover` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/Navy/Tertiary/background-disabled` | `--tag-navy-tertiary-background-disabled` | – | **NEW** | `Navy/0A / Navy/0A` | `#01172b00 / #01172b00` |  |
| `Tag/Navy/Tertiary/border` | `--tag-navy-tertiary-border` | – | **NEW** | `Navy/15 / Light Grey/25A` | `#d9dcdf / #a6bfcc40` |  |
| `Tag/Navy/Tertiary/border-disabled` | `--tag-navy-tertiary-border-disabled` | – | **NEW** | `Navy/10 / Light Grey/18A` | `#e6e8ea / #a6bfcc2e` |  |
| `Tag/Navy/Tertiary/color` | `--tag-navy-tertiary-color` | – | **NEW** | `Navy/150 / Navy/25` | `#000b16 / #c0c5ca` |  |
| `Tag/Navy/Tertiary/color-disabled` | `--tag-navy-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Light Grey/Primary/background` | `--tag-light-grey-primary-background` | – | **NEW** | `Light Grey/150 / Light Grey/150` | `#436476 / #436476` |  |
| `Tag/Light Grey/Primary/background-hover` | `--tag-light-grey-primary-background-hover` | – | **NEW** | `Light Grey/160 / Light Grey/160` | `#36505e / #36505e` |  |
| `Tag/Light Grey/Primary/background-disabled` | `--tag-light-grey-primary-background-disabled` | – | **NEW** | `Light Grey/5 / White/12A` | `#fbfcfc / #ffffff1f` |  |
| `Tag/Light Grey/Primary/border` | `--tag-light-grey-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Light Grey/Primary/border-disabled` | `--tag-light-grey-primary-border-disabled` | – | **NEW** | `Tag/Light Grey/Primary/background-disabled / Tag/Light Grey/Primary/background-disabled` | `#fbfcfc / #ffffff1f` |  |
| `Tag/Light Grey/Primary/color` | `--tag-light-grey-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Light Grey/Primary/color-disabled` | `--tag-light-grey-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Light Grey/Secondary/background` | `--tag-light-grey-secondary-background` | – | **NEW** | `Grey/5 / White/12A` | `#f2f2f7 / #ffffff1f` |  |
| `Tag/Light Grey/Secondary/background-hover` | `--tag-light-grey-secondary-background-hover` | – | **NEW** | `Grey/10 / White/18A` | `#e5e5ea / #ffffff2e` |  |
| `Tag/Light Grey/Secondary/background-disabled` | `--tag-light-grey-secondary-background-disabled` | – | **NEW** | `Light Grey/5 / White/12A` | `#fbfcfc / #ffffff1f` |  |
| `Tag/Light Grey/Secondary/border` | `--tag-light-grey-secondary-border` | – | **NEW** | `Tag/Light Grey/Secondary/color / Tag/Light Grey/Secondary/color` | `#436476 / #bccfd9` |  |
| `Tag/Light Grey/Secondary/border-disabled` | `--tag-light-grey-secondary-border-disabled` | – | **NEW** | `Tag/Light Grey/Secondary/background-disabled / Tag/Light Grey/Secondary/background-disabled` | `#fbfcfc / #ffffff1f` |  |
| `Tag/Light Grey/Secondary/color` | `--tag-light-grey-secondary-color` | – | **NEW** | `Light Grey/150 / Light Grey/75` | `#436476 / #bccfd9` |  |
| `Tag/Light Grey/Secondary/color-disabled` | `--tag-light-grey-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Light Grey/Tertiary/background` | `--tag-light-grey-tertiary-background` | – | **NEW** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/Light Grey/Tertiary/background-hover` | `--tag-light-grey-tertiary-background-hover` | – | **NEW** | `Grey/10 / White/18A` | `#e5e5ea / #ffffff2e` |  |
| `Tag/Light Grey/Tertiary/background-disabled` | `--tag-light-grey-tertiary-background-disabled` | – | **NEW** | `White/0 / White/0` | `#ffffff00 / #ffffff00` |  |
| `Tag/Light Grey/Tertiary/border` | `--tag-light-grey-tertiary-border` | – | **NEW** | `Grey/15 / White/25A` | `#d9d9de / #ffffff40` |  |
| `Tag/Light Grey/Tertiary/border-disabled` | `--tag-light-grey-tertiary-border-disabled` | – | **NEW** | `Light Grey/10 / White/18A` | `#f6f9fa / #ffffff2e` |  |
| `Tag/Light Grey/Tertiary/color` | `--tag-light-grey-tertiary-color` | – | **NEW** | `Light Grey/150 / Light Grey/75` | `#436476 / #bccfd9` |  |
| `Tag/Light Grey/Tertiary/color-disabled` | `--tag-light-grey-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Green/Primary/background` | `--tag-green-primary-background` | – | **NEW** | `Green/150 / Green/150` | `#007435 / #007435` |  |
| `Tag/Green/Primary/background-hover` | `--tag-green-primary-background-hover` | – | **NEW** | `Green/155 / Green/155` | `#006830 / #006830` |  |
| `Tag/Green/Primary/background-disabled` | `--tag-green-primary-background-disabled` | – | **NEW** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` |  |
| `Tag/Green/Primary/border` | `--tag-green-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Green/Primary/border-disabled` | `--tag-green-primary-border-disabled` | – | **NEW** | `Tag/Green/Primary/background-disabled / Tag/Green/Primary/background-disabled` | `#f2fef8 / #00e76b1f` |  |
| `Tag/Green/Primary/color` | `--tag-green-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Green/Primary/color-disabled` | `--tag-green-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Green/Secondary/background` | `--tag-green-secondary-background` | – | **NEW** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` |  |
| `Tag/Green/Secondary/background-hover` | `--tag-green-secondary-background-hover` | – | **NEW** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` |  |
| `Tag/Green/Secondary/background-disabled` | `--tag-green-secondary-background-disabled` | – | **NEW** | `Green/5 / Green/12A` | `#f2fef8 / #00e76b1f` |  |
| `Tag/Green/Secondary/border` | `--tag-green-secondary-border` | – | **NEW** | `Tag/Green/Secondary/color / Tag/Green/Secondary/color` | `#007435 / #00d060` |  |
| `Tag/Green/Secondary/border-disabled` | `--tag-green-secondary-border-disabled` | – | **NEW** | `Tag/Green/Secondary/background-disabled / Tag/Green/Secondary/background-disabled` | `#f2fef8 / #00e76b1f` |  |
| `Tag/Green/Secondary/color` | `--tag-green-secondary-color` | – | **NEW** | `Green/150 / Green/110` | `#007435 / #00d060` |  |
| `Tag/Green/Secondary/color-disabled` | `--tag-green-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Green/Tertiary/background` | `--tag-green-tertiary-background` | – | **NEW** | `Green/0A / Green/0A` | `#00e76b00 / #00e76b00` |  |
| `Tag/Green/Tertiary/background-hover` | `--tag-green-tertiary-background-hover` | – | **NEW** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` |  |
| `Tag/Green/Tertiary/background-disabled` | `--tag-green-tertiary-background-disabled` | – | **NEW** | `Green/0A / Green/0A` | `#00e76b00 / #00e76b00` |  |
| `Tag/Green/Tertiary/border` | `--tag-green-tertiary-border` | – | **NEW** | `Green/15 / Green/25A` | `#d9fbe9 / #00e76b40` |  |
| `Tag/Green/Tertiary/border-disabled` | `--tag-green-tertiary-border-disabled` | – | **NEW** | `Green/10 / Green/18A` | `#e6fdf0 / #00e76b2e` |  |
| `Tag/Green/Tertiary/color` | `--tag-green-tertiary-color` | – | **NEW** | `Green/150 / Green/110` | `#007435 / #00d060` |  |
| `Tag/Green/Tertiary/color-disabled` | `--tag-green-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Blue/Primary/background` | `--tag-blue-primary-background` | – | **NEW** | `Blue/155 / Blue/155` | `#006d97 / #006d97` |  |
| `Tag/Blue/Primary/background-hover` | `--tag-blue-primary-background-hover` | – | **NEW** | `Blue/160 / Blue/160` | `#006186 / #006186` |  |
| `Tag/Blue/Primary/background-disabled` | `--tag-blue-primary-background-disabled` | – | **NEW** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` |  |
| `Tag/Blue/Primary/border` | `--tag-blue-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Blue/Primary/border-disabled` | `--tag-blue-primary-border-disabled` | – | **NEW** | `Tag/Blue/Primary/background-disabled / Tag/Blue/Primary/background-disabled` | `#f6fdff / #50cfff1f` |  |
| `Tag/Blue/Primary/color` | `--tag-blue-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Blue/Primary/color-disabled` | `--tag-blue-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Blue/Secondary/background` | `--tag-blue-secondary-background` | – | **NEW** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` |  |
| `Tag/Blue/Secondary/background-hover` | `--tag-blue-secondary-background-hover` | – | **NEW** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` |  |
| `Tag/Blue/Secondary/background-disabled` | `--tag-blue-secondary-background-disabled` | – | **NEW** | `Blue/5 / Blue/12A` | `#f6fdff / #50cfff1f` |  |
| `Tag/Blue/Secondary/border` | `--tag-blue-secondary-border` | – | **NEW** | `Tag/Blue/Secondary/color / Tag/Blue/Secondary/color` | `#006d97 / #0dbdff` |  |
| `Tag/Blue/Secondary/border-disabled` | `--tag-blue-secondary-border-disabled` | – | **NEW** | `Tag/Blue/Secondary/background-disabled / Tag/Blue/Secondary/background-disabled` | `#f6fdff / #50cfff1f` |  |
| `Tag/Blue/Secondary/color` | `--tag-blue-secondary-color` | – | **NEW** | `Blue/155 / Blue/120` | `#006d97 / #0dbdff` |  |
| `Tag/Blue/Secondary/color-disabled` | `--tag-blue-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Blue/Tertiary/background` | `--tag-blue-tertiary-background` | – | **NEW** | `Blue/0A / Blue/0A` | `#50cfff00 / #50cfff00` |  |
| `Tag/Blue/Tertiary/background-hover` | `--tag-blue-tertiary-background-hover` | – | **NEW** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` |  |
| `Tag/Blue/Tertiary/background-disabled` | `--tag-blue-tertiary-background-disabled` | – | **NEW** | `Blue/0A / Blue/0A` | `#50cfff00 / #50cfff00` |  |
| `Tag/Blue/Tertiary/border` | `--tag-blue-tertiary-border` | – | **NEW** | `Blue/15 / Blue/25A` | `#e5f8ff / #50cfff40` |  |
| `Tag/Blue/Tertiary/border-disabled` | `--tag-blue-tertiary-border-disabled` | – | **NEW** | `Blue/10 / Blue/18A` | `#eefaff / #50cfff2e` |  |
| `Tag/Blue/Tertiary/color` | `--tag-blue-tertiary-color` | – | **NEW** | `Blue/155 / Blue/120` | `#006d97 / #0dbdff` |  |
| `Tag/Blue/Tertiary/color-disabled` | `--tag-blue-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Purple/Primary/background` | `--tag-purple-primary-background` | – | **NEW** | `Purple/120 / Purple/120` | `#8a34a0 / #8a34a0` |  |
| `Tag/Purple/Primary/background-hover` | `--tag-purple-primary-background-hover` | – | **NEW** | `Purple/130 / Purple/130` | `#792d8c / #792d8c` |  |
| `Tag/Purple/Primary/background-disabled` | `--tag-purple-primary-background-disabled` | – | **NEW** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` |  |
| `Tag/Purple/Primary/border` | `--tag-purple-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Purple/Primary/border-disabled` | `--tag-purple-primary-border-disabled` | – | **NEW** | `Tag/Purple/Primary/background-disabled / Tag/Purple/Primary/background-disabled` | `#fbf6fc / #aa46c31f` |  |
| `Tag/Purple/Primary/color` | `--tag-purple-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Purple/Primary/color-disabled` | `--tag-purple-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Purple/Secondary/background` | `--tag-purple-secondary-background` | – | **NEW** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` |  |
| `Tag/Purple/Secondary/background-hover` | `--tag-purple-secondary-background-hover` | – | **NEW** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` |  |
| `Tag/Purple/Secondary/background-disabled` | `--tag-purple-secondary-background-disabled` | – | **NEW** | `Purple/5 / Purple/12A` | `#fbf6fc / #aa46c31f` |  |
| `Tag/Purple/Secondary/border` | `--tag-purple-secondary-border` | – | **NEW** | `Tag/Purple/Secondary/color / Tag/Purple/Secondary/color` | `#8a34a0 / #cc90db` |  |
| `Tag/Purple/Secondary/border-disabled` | `--tag-purple-secondary-border-disabled` | – | **NEW** | `Tag/Purple/Secondary/background-disabled / Tag/Purple/Secondary/background-disabled` | `#fbf6fc / #aa46c31f` |  |
| `Tag/Purple/Secondary/color` | `--tag-purple-secondary-color` | – | **NEW** | `Purple/120 / Purple/60` | `#8a34a0 / #cc90db` |  |
| `Tag/Purple/Secondary/color-disabled` | `--tag-purple-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Purple/Tertiary/background` | `--tag-purple-tertiary-background` | – | **NEW** | `Purple/0A / Purple/0A` | `#aa46c300 / #aa46c300` |  |
| `Tag/Purple/Tertiary/background-hover` | `--tag-purple-tertiary-background-hover` | – | **NEW** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` |  |
| `Tag/Purple/Tertiary/background-disabled` | `--tag-purple-tertiary-background-disabled` | – | **NEW** | `Purple/0A / Purple/0A` | `#aa46c300 / #aa46c300` |  |
| `Tag/Purple/Tertiary/border` | `--tag-purple-tertiary-border` | – | **NEW** | `Purple/15 / Purple/25A` | `#f2e3f6 / #aa46c340` |  |
| `Tag/Purple/Tertiary/border-disabled` | `--tag-purple-tertiary-border-disabled` | – | **NEW** | `Purple/10 / Purple/18A` | `#f7edf9 / #aa46c32e` |  |
| `Tag/Purple/Tertiary/color` | `--tag-purple-tertiary-color` | – | **NEW** | `Purple/120 / Purple/60` | `#8a34a0 / #cc90db` |  |
| `Tag/Purple/Tertiary/color-disabled` | `--tag-purple-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Red/Primary/background` | `--tag-red-primary-background` | – | **NEW** | `Red/135 / Red/135` | `#ba0707 / #ba0707` |  |
| `Tag/Red/Primary/background-hover` | `--tag-red-primary-background-hover` | – | **NEW** | `Red/145 / Red/145` | `#9d0606 / #9d0606` |  |
| `Tag/Red/Primary/background-disabled` | `--tag-red-primary-background-disabled` | – | **NEW** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` |  |
| `Tag/Red/Primary/border` | `--tag-red-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Red/Primary/border-disabled` | `--tag-red-primary-border-disabled` | – | **NEW** | `Tag/Red/Primary/background-disabled / Tag/Red/Primary/background-disabled` | `#fff5f5 / #f732321f` |  |
| `Tag/Red/Primary/color` | `--tag-red-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Red/Primary/color-disabled` | `--tag-red-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Red/Secondary/background` | `--tag-red-secondary-background` | – | **NEW** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` |  |
| `Tag/Red/Secondary/background-hover` | `--tag-red-secondary-background-hover` | – | **NEW** | `Red/10 / Red/18A` | `#feebeb / #f732322e` |  |
| `Tag/Red/Secondary/background-disabled` | `--tag-red-secondary-background-disabled` | – | **NEW** | `Red/5 / Red/12A` | `#fff5f5 / #f732321f` |  |
| `Tag/Red/Secondary/border` | `--tag-red-secondary-border` | – | **NEW** | `Tag/Red/Secondary/color / Tag/Red/Secondary/color` | `#ba0707 / #f97070` |  |
| `Tag/Red/Secondary/border-disabled` | `--tag-red-secondary-border-disabled` | – | **NEW** | `Tag/Red/Secondary/background-disabled / Tag/Red/Secondary/background-disabled` | `#fff5f5 / #f732321f` |  |
| `Tag/Red/Secondary/color` | `--tag-red-secondary-color` | – | **NEW** | `Red/135 / Red/70` | `#ba0707 / #f97070` |  |
| `Tag/Red/Secondary/color-disabled` | `--tag-red-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Red/Tertiary/background` | `--tag-red-tertiary-background` | – | **NEW** | `Red/0A / Red/0A` | `#f7323200 / #f7323200` |  |
| `Tag/Red/Tertiary/background-hover` | `--tag-red-tertiary-background-hover` | – | **NEW** | `Red/10 / Red/18A` | `#feebeb / #f732322e` |  |
| `Tag/Red/Tertiary/background-disabled` | `--tag-red-tertiary-background-disabled` | – | **NEW** | `Red/0A / Red/0A` | `#f7323200 / #f7323200` |  |
| `Tag/Red/Tertiary/border` | `--tag-red-tertiary-border` | – | **NEW** | `Red/15 / Red/25A` | `#fee0e0 / #f7323240` |  |
| `Tag/Red/Tertiary/border-disabled` | `--tag-red-tertiary-border-disabled` | – | **NEW** | `Red/10 / Red/18A` | `#feebeb / #f732322e` |  |
| `Tag/Red/Tertiary/color` | `--tag-red-tertiary-color` | – | **NEW** | `Red/135 / Red/70` | `#ba0707 / #f97070` |  |
| `Tag/Red/Tertiary/color-disabled` | `--tag-red-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Orange/Primary/background` | `--tag-orange-primary-background` | – | **NEW** | `Orange/130 / Orange/130` | `#ae450a / #ae450a` |  |
| `Tag/Orange/Primary/background-hover` | `--tag-orange-primary-background-hover` | – | **NEW** | `Orange/145 / Orange/145` | `#893608 / #893608` |  |
| `Tag/Orange/Primary/background-disabled` | `--tag-orange-primary-background-disabled` | – | **NEW** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` |  |
| `Tag/Orange/Primary/border` | `--tag-orange-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Orange/Primary/border-disabled` | `--tag-orange-primary-border-disabled` | – | **NEW** | `Tag/Orange/Primary/background-disabled / Tag/Orange/Primary/background-disabled` | `#fef7f3 / #f264141f` |  |
| `Tag/Orange/Primary/color` | `--tag-orange-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Orange/Primary/color-disabled` | `--tag-orange-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Orange/Secondary/background` | `--tag-orange-secondary-background` | – | **NEW** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` |  |
| `Tag/Orange/Secondary/background-hover` | `--tag-orange-secondary-background-hover` | – | **NEW** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` |  |
| `Tag/Orange/Secondary/background-disabled` | `--tag-orange-secondary-background-disabled` | – | **NEW** | `Orange/5 / Orange/12A` | `#fef7f3 / #f264141f` |  |
| `Tag/Orange/Secondary/border` | `--tag-orange-secondary-border` | – | **NEW** | `Tag/Orange/Secondary/color / Tag/Orange/Secondary/color` | `#ae450a / #f58b4f` |  |
| `Tag/Orange/Secondary/border-disabled` | `--tag-orange-secondary-border-disabled` | – | **NEW** | `Tag/Orange/Secondary/background-disabled / Tag/Orange/Secondary/background-disabled` | `#fef7f3 / #f264141f` |  |
| `Tag/Orange/Secondary/color` | `--tag-orange-secondary-color` | – | **NEW** | `Orange/130 / Orange/75` | `#ae450a / #f58b4f` |  |
| `Tag/Orange/Secondary/color-disabled` | `--tag-orange-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Orange/Tertiary/background` | `--tag-orange-tertiary-background` | – | **NEW** | `Orange/0A / Orange/0A` | `#f2641400 / #f2641400` |  |
| `Tag/Orange/Tertiary/background-hover` | `--tag-orange-tertiary-background-hover` | – | **NEW** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` |  |
| `Tag/Orange/Tertiary/background-disabled` | `--tag-orange-tertiary-background-disabled` | – | **NEW** | `Orange/0A / Orange/0A` | `#f2641400 / #f2641400` |  |
| `Tag/Orange/Tertiary/border` | `--tag-orange-tertiary-border` | – | **NEW** | `Orange/15 / Orange/25A` | `#fde8dc / #f2641440` |  |
| `Tag/Orange/Tertiary/border-disabled` | `--tag-orange-tertiary-border-disabled` | – | **NEW** | `Orange/10 / Orange/18A` | `#fef0e8 / #f264142e` |  |
| `Tag/Orange/Tertiary/color` | `--tag-orange-tertiary-color` | – | **NEW** | `Orange/130 / Orange/75` | `#ae450a / #f58b4f` |  |
| `Tag/Orange/Tertiary/color-disabled` | `--tag-orange-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Indigo/Primary/background` | `--tag-indigo-primary-background` | – | **NEW** | `Indigo/85 / Indigo/85` | `#3b3aeb / #3b3aeb` |  |
| `Tag/Indigo/Primary/background-hover` | `--tag-indigo-primary-background-hover` | – | **NEW** | `Indigo/100 / Indigo/100` | `#1817e7 / #1817e7` |  |
| `Tag/Indigo/Primary/background-disabled` | `--tag-indigo-primary-background-disabled` | – | **NEW** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` |  |
| `Tag/Indigo/Primary/border` | `--tag-indigo-primary-border` | – | **NEW** | `Grey/100 / Grey/0` | `#000000 / #ffffff` |  |
| `Tag/Indigo/Primary/border-disabled` | `--tag-indigo-primary-border-disabled` | – | **NEW** | `Tag/Indigo/Primary/background-disabled / Tag/Indigo/Primary/background-disabled` | `#f3f3fe / #1817e733` |  |
| `Tag/Indigo/Primary/color` | `--tag-indigo-primary-color` | – | **NEW** | `text-on-color / text-on-color` | `#ffffff / #ffffff` |  |
| `Tag/Indigo/Primary/color-disabled` | `--tag-indigo-primary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Indigo/Secondary/background` | `--tag-indigo-secondary-background` | – | **NEW** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` |  |
| `Tag/Indigo/Secondary/background-hover` | `--tag-indigo-secondary-background-hover` | – | **NEW** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` |  |
| `Tag/Indigo/Secondary/background-disabled` | `--tag-indigo-secondary-background-disabled` | – | **NEW** | `Indigo/5 / Indigo/20A` | `#f3f3fe / #1817e733` |  |
| `Tag/Indigo/Secondary/border` | `--tag-indigo-secondary-border` | – | **NEW** | `Tag/Indigo/Secondary/color / Tag/Indigo/Secondary/color` | `#3b3aeb / #9797f4` |  |
| `Tag/Indigo/Secondary/border-disabled` | `--tag-indigo-secondary-border-disabled` | – | **NEW** | `Tag/Indigo/Secondary/background-disabled / Tag/Indigo/Secondary/background-disabled` | `#f3f3fe / #1817e733` |  |
| `Tag/Indigo/Secondary/color` | `--tag-indigo-secondary-color` | – | **NEW** | `Indigo/85 / Indigo/45` | `#3b3aeb / #9797f4` |  |
| `Tag/Indigo/Secondary/color-disabled` | `--tag-indigo-secondary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Tag/Indigo/Tertiary/background` | `--tag-indigo-tertiary-background` | – | **NEW** | `Indigo/0A / Indigo/0A` | `#1817e700 / #1817e700` |  |
| `Tag/Indigo/Tertiary/background-hover` | `--tag-indigo-tertiary-background-hover` | – | **NEW** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` |  |
| `Tag/Indigo/Tertiary/background-disabled` | `--tag-indigo-tertiary-background-disabled` | – | **NEW** | `Indigo/0A / Indigo/0A` | `#1817e700 / #1817e700` |  |
| `Tag/Indigo/Tertiary/border` | `--tag-indigo-tertiary-border` | – | **NEW** | `Indigo/15 / Indigo/40A` | `#dcdcfb / #1817e766` |  |
| `Tag/Indigo/Tertiary/border-disabled` | `--tag-indigo-tertiary-border-disabled` | – | **NEW** | `Indigo/10 / Indigo/30A` | `#e8e8fd / #1817e74d` |  |
| `Tag/Indigo/Tertiary/color` | `--tag-indigo-tertiary-color` | – | **NEW** | `Indigo/85 / Indigo/45` | `#3b3aeb / #9797f4` |  |
| `Tag/Indigo/Tertiary/color-disabled` | `--tag-indigo-tertiary-color-disabled` | – | **NEW** | `text-disabled / text-disabled` | `#00000073 / #ffffff73` |  |
| `Banner/Success/Primary/background` | `--banner-success-primary-background` | – | **NEW** | `notification-success-background / notification-success-background` | `#e6fdf0 / #00e76b26` |  |
| `Banner/Success/Primary/border` | `--banner-success-primary-border` | – | **NEW** | `notification-success-background / Green/0A` | `#e6fdf0 / #00e76b00` |  |
| `Banner/Success/Primary/text` | `--banner-success-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Primary/icon` | `--banner-success-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Secondary/background` | `--banner-success-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Success/Secondary/border` | `--banner-success-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Success/Secondary/text` | `--banner-success-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Success/Secondary/icon` | `--banner-success-secondary-icon` | – | **NEW** | `support-success / support-success` | `#009646 / #00c45b` |  |
| `Banner/Warning/Primary/background` | `--banner-warning-primary-background` | – | **NEW** | `notification-warning-background / notification-warning-background` | `#fef7f3 / #f2641426` |  |
| `Banner/Warning/Primary/border` | `--banner-warning-primary-border` | – | **NEW** | `notification-warning-background / Orange/0A` | `#fef7f3 / #f2641400` |  |
| `Banner/Warning/Primary/text` | `--banner-warning-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Primary/icon` | `--banner-warning-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Secondary/background` | `--banner-warning-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Warning/Secondary/border` | `--banner-warning-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Warning/Secondary/text` | `--banner-warning-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Warning/Secondary/icon` | `--banner-warning-secondary-icon` | – | **NEW** | `support-warning / support-warning` | `#d3540c / #f3742b` |  |
| `Banner/Error/Primary/background` | `--banner-error-primary-background` | – | **NEW** | `notification-error-background / notification-error-background` | `#fff5f5 / #f7323226` |  |
| `Banner/Error/Primary/border` | `--banner-error-primary-border` | – | **NEW** | `notification-error-background / Red/0A` | `#fff5f5 / #f7323200` |  |
| `Banner/Error/Primary/text` | `--banner-error-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Primary/icon` | `--banner-error-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Secondary/background` | `--banner-error-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Error/Secondary/border` | `--banner-error-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Error/Secondary/text` | `--banner-error-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Error/Secondary/icon` | `--banner-error-secondary-icon` | – | **NEW** | `support-error / support-error` | `#d60808 / #f30909` |  |
| `Banner/Info/Primary/background` | `--banner-info-primary-background` | – | **NEW** | `notification-info-background / notification-info-background` | `#f3f3fe / #1817e740` |  |
| `Banner/Info/Primary/border` | `--banner-info-primary-border` | – | **NEW** | `notification-info-background / Indigo/0A` | `#f3f3fe / #1817e700` |  |
| `Banner/Info/Primary/text` | `--banner-info-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Primary/icon` | `--banner-info-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Secondary/background` | `--banner-info-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Info/Secondary/border` | `--banner-info-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Info/Secondary/text` | `--banner-info-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Info/Secondary/icon` | `--banner-info-secondary-icon` | – | **NEW** | `support-info / support-info` | `#1817e7 / #8c8bf3` |  |
| `Banner/Caution major/Primary/background` | `--banner-caution-major-primary-background` | – | **NEW** | `notification-caution-major-background / notification-caution-major-background` | `#ebecee / #a6bfcc26` |  |
| `Banner/Caution major/Primary/border` | `--banner-caution-major-primary-border` | – | **NEW** | `notification-caution-major-background / White/0` | `#ebecee / #ffffff00` |  |
| `Banner/Caution major/Primary/text` | `--banner-caution-major-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Primary/icon` | `--banner-caution-major-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Secondary/background` | `--banner-caution-major-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Caution major/Secondary/border` | `--banner-caution-major-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Caution major/Secondary/text` | `--banner-caution-major-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution major/Secondary/icon` | `--banner-caution-major-secondary-icon` | – | **NEW** | `support-caution-major / support-caution-major` | `#000b16 / #a6aeb5` |  |
| `Banner/Caution minor/Primary/background` | `--banner-caution-minor-primary-background` | – | **NEW** | `notification-caution-minor-background / notification-caution-minor-background` | `#f7f8f9 / #a6bfcc14` |  |
| `Banner/Caution minor/Primary/border` | `--banner-caution-minor-primary-border` | – | **NEW** | `notification-caution-minor-background / White/0` | `#f7f8f9 / #ffffff00` |  |
| `Banner/Caution minor/Primary/text` | `--banner-caution-minor-primary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Primary/icon` | `--banner-caution-minor-primary-icon` | – | **NEW** | `icon-primary / icon-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Secondary/background` | `--banner-caution-minor-secondary-background` | – | **NEW** | `background-primary / background-primary` | `#ffffff / #000000` |  |
| `Banner/Caution minor/Secondary/border` | `--banner-caution-minor-secondary-border` | – | **NEW** | `border-subtle / border-subtle` | `#0000001f / #ffffff2e` |  |
| `Banner/Caution minor/Secondary/text` | `--banner-caution-minor-secondary-text` | – | **NEW** | `text-primary / text-primary` | `#000000d9 / #ffffff` |  |
| `Banner/Caution minor/Secondary/icon` | `--banner-caution-minor-secondary-icon` | – | **NEW** | `Navy/150 / support-caution-minor` | `#000b16 / #808b95` |  |

## Typography

All values: [Typography tokens](../../foundations/tokens/typography.md).

v3 has a second, looser line height for long text, such as an article or terms: the `Leading` mode `Loose`. The table gives `Standard`, the one to use everywhere else; the Loose values are on the page linked above.

| v3 token | v1 token | Status | Size / line height, weight | Note |
|---|---|---|---|---|
| `Large Title` | `Headline 1` | **UPDATED** | `34 / 48, 400 Regular` |  |
| `Title 1` | `Headline 2` | **UPDATED** | `28 / 40, 400 Regular` |  |
| `Title 2` | – | **NEW** | `22 / 32, 400 Regular` | v2's `title-02` is new in v2; v1's Headline 3 went with v2's old title-02. |
| `Title 3` | `Title 1` | **UPDATED** | `20 / 28, 400 Regular` |  |
| `Headline` | `Title 2` | **UPDATED** | `17 / 24, 500 Medium` |  |
| `Body` | `Body 1` | **UPDATED** | `17 / 24, 400 Regular` |  |
| `Subheadline` | `Label 2`, `Body 2` | **MERGED** | `15 / 24, 400 Regular` | v2's smaller body and its label both become this one style. The label was 500 Medium in v2: check each one. |
| `Callout` | `Label 1` | **UPDATED** | `16 / 24, 400 Regular` |  |
| `Footnote` | `Caption 1` | **UPDATED** | `13 / 20, 400 Regular` |  |
| `Caption 1` | `Caption 2` | **UPDATED** | `12 / 18, 400 Regular` |  |
| `Caption 2` | – | **NEW** | `11 / 16, 400 Regular` |  |
| `Display 1` | – | **NEW** | `92 / 102, 400 Regular` |  |
| `Display 2` | – | **NEW** | `60 / 70, 400 Regular` |  |
| `Display 3` | – | **NEW** | `54 / 64, 700 Bold` |  |
| `Paragraph` | – | **NEW** | `28 / 36, 400 Regular` |  |
| `Quotation 1` | – | **NEW** | `42 / 50, 400 Regular` |  |
| `Quotation 2` | – | **NEW** | `24 / 30, 400 Regular` |  |
| `Code` | – | **NEW** | `12 / 18` |  |

## Spacing, Sizing and Radius

All values: [Scale & Layout tokens](../../foundations/tokens/scale.md).

| v3 token | CSS variable | v1 token | Status | Value | Note |
|---|---|---|---|---|---|
| `Spacing/spacing-00` | `--spacing-00` | – | **NEW** | `0 px` |  |
| `Spacing/spacing-01` | `--spacing-01` | – | **NEW** | `2 px` |  |
| `Spacing/spacing-02` | `--spacing-02` | – | **NEW** | `4 px` |  |
| `Spacing/spacing-03` | `--spacing-03` | – | **NEW** | `8 px` |  |
| `Spacing/spacing-04` | `--spacing-04` | – | **NEW** | `12 px` |  |
| `Spacing/spacing-05` | `--spacing-05` | – | **NEW** | `16 px` |  |
| `Spacing/spacing-06` | `--spacing-06` | – | **NEW** | `24 px` |  |
| `Spacing/spacing-07` | `--spacing-07` | – | **NEW** | `32 px` |  |
| `Spacing/spacing-08` | `--spacing-08` | – | **NEW** | `40 px` |  |
| `Spacing/spacing-09` | `--spacing-09` | – | **NEW** | `48 px` |  |
| `Spacing/spacing-10` | `--spacing-10` | – | **NEW** | `64 px` |  |
| `Spacing/spacing-11` | `--spacing-11` | – | **NEW** | `80 px` |  |
| `Spacing/spacing-12` | `--spacing-12` | – | **NEW** | `96 px` |  |
| `Spacing/spacing-13` | `--spacing-13` | – | **NEW** | `160 px` |  |
| `Sizing/control-xsmall` | `--sizing-control-xsmall` | – | **NEW** | `28 px` | v2 kept control heights in its Button collection, a component's. |
| `Sizing/control-small` | `--sizing-control-small` | – | **NEW** | `36 px` |  |
| `Sizing/control-medium` | `--sizing-control-medium` | – | **NEW** | `48 px` |  |
| `Sizing/control-large` | `--sizing-control-large` | – | **NEW** | `56 px` |  |
| `Sizing/control-xlarge` | `--sizing-control-xlarge` | – | **NEW** | `64 px` |  |
| `Sizing/hit-target` | `--sizing-hit-target` | – | **NEW** | `48 px` |  |
| `Sizing/stroke-default` | `--sizing-stroke-default` | – | **NEW** | `1 px` |  |
| `Sizing/stroke-selected` | `--sizing-stroke-selected` | – | **NEW** | `2 px` |  |
| `Sizing/stroke-field` | `--sizing-stroke-field` | – | **NEW** | `3 px` |  |
| `Sizing/focus-ring` | `--sizing-focus-ring` | – | **NEW** | `2 px` |  |
| `Radius/None (radius-0)` | `--radius-0` | – | **NEW** | `0 px` |  |
| `Radius/4px (radius-xs)` | `--radius-xs` | – | **NEW** | `4 px` |  |
| `Radius/8px (radius-sm)` | `--radius-sm` | – | **NEW** | `8 px` |  |
| `Radius/12px (radius-md)` | `--radius-md` | – | **NEW** | `12 px` |  |
| `Radius/16px (radius-lg)` | `--radius-lg` | – | **NEW** | `16 px` |  |
| `Radius/24px (radius-xl)` | `--radius-xl` | – | **NEW** | `24 px` |  |
| `Radius/32px (radius-2xl)` | `--radius-2xl` | – | **NEW** | `32 px` |  |
| `Radius/40px (radius-3xl)` | `--radius-3xl` | – | **NEW** | `40 px` |  |
| `Radius/48px (radius-4xl)` | `--radius-4xl` | – | **NEW** | `48 px` |  |
| `Radius/Round (radius-round)` | `--radius-round` | – | **NEW** | `200 px` |  |

## Breakpoint and Layout

All values: [Scale & Layout tokens](../../foundations/tokens/scale.md).

A frame binds `Layout/*`. Its mode is the layout (Simple, Detailed, Content, Immersive, Multi-column), and it reads that layout's `Breakpoint/*` value at the current width. In code, put the `Breakpoint/*` values in media queries; a CSS variable can't be used in the query itself.

v1 has no breakpoints on record.

### Layout

| v3 token | CSS variable | v1 token | Status | Reads | Note |
|---|---|---|---|---|---|
| `Layout/Gutter` | `--layout-gutter` | – | **NEW** | `Breakpoint/<layout>/Gutter` |  |
| `Layout/End margins` | `--layout-end-margins` | – | **NEW** | `Breakpoint/<layout>/End margins` | One margin for both sides, with or without a sidebar. |
| `Layout/Columns` | `--layout-columns` | – | **NEW** | `Breakpoint/<layout>/Columns` |  |
| `Layout/Viewport size` | `--layout-viewport-size` | – | **NEW** | `Breakpoint/<layout>/Viewport size` |  |
| `Layout/Viewport min-width` | `--layout-viewport-min-width` | – | **NEW** | `Breakpoint/<layout>/Viewport min-width` |  |
| `Layout/Viewport max-width` | `--layout-viewport-max-width` | – | **NEW** | `Breakpoint/<layout>/Viewport max-width` |  |
| `Layout/Sidebar View width` | `--layout-sidebar-view-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar View width` |  |
| `Layout/Sidebar View min-width` | `--layout-sidebar-view-min-width` | – | **NEW** | `Breakpoint/<layout>/SidebarView min-width`; `Multi-column Layout/Sidebar View min-width` | The nearest role: v2's left aside is v3's Sidebar. v2's widths were 256, 72, 72 and 288. |
| `Layout/Sidebar min-width` | `--layout-sidebar-min-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar min-width` |  |
| `Layout/Sidebar View max-width` | `--layout-sidebar-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar View max-width` |  |
| `Layout/Sidebar max-width` | `--layout-sidebar-max-width` | – | **NEW** | `Breakpoint/<layout>/Sidebar max-width`; `Detailed Layout/Sidebar View max-width` |  |
| `Layout/Content View width` | `--layout-content-view-width` | – | **NEW** | `Breakpoint/<layout>/Content View width` |  |
| `Layout/Content View min-width` | `--layout-content-view-min-width` | – | **NEW** | `Breakpoint/<layout>/Content View min-width` |  |
| `Layout/Content min-width` | `--layout-content-min-width` | – | **NEW** | `Breakpoint/<layout>/Content min-width` |  |
| `Layout/Content View max-width` | `--layout-content-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Content View max-width` |  |
| `Layout/Content max-width` | `--layout-content-max-width` | – | **NEW** | `Breakpoint/<layout>/Content max-width` |  |
| `Layout/Inspector View width` | `--layout-inspector-view-width` | – | **NEW** | `Breakpoint/<layout>/Inspector View width` |  |
| `Layout/Inspector View min-width` | `--layout-inspector-view-min-width` | – | **NEW** | `Breakpoint/<layout>/Inspector View min-width` | The nearest role: v2's right aside is v3's Inspector. v2's widths were 256, 256, 320 and 336. |
| `Layout/Inspector min-width` | `--layout-inspector-min-width` | – | **NEW** | `Breakpoint/<layout>/Inspector min-width` |  |
| `Layout/Inspector View max-width` | `--layout-inspector-view-max-width` | – | **NEW** | `Breakpoint/<layout>/Inspector View max-width` |  |
| `Layout/Inspector max-width` | `--layout-inspector-max-width` | – | **NEW** | `Breakpoint/<layout>/Inspector max-width` |  |
| `Layout/Breakpoint` | `--layout-breakpoint` | – | **NEW** | `Breakpoint/<layout>/Breakpoint` |  |
| `Layout/Readable max-width` | `--layout-readable-max-width` | – | **NEW** | Simple `700 px`, Detailed `980 px`, Content `960 px`, Immersive `980 px`, Multi-column `980 px` |  |

### Breakpoint

| v3 token | CSS variable | v1 token | Status | SM | MD | LG | XL | XXL | XXXL | MAX | Note |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `Breakpoint/Simple Layout/Gutter` | `--breakpoint-simple-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Simple Layout/End margins` | `--breakpoint-simple-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Simple Layout/Columns` | `--breakpoint-simple-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Simple Layout/Viewport size` | `--breakpoint-simple-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Simple Layout/Viewport min-width` | `--breakpoint-simple-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Simple Layout/Viewport max-width` | `--breakpoint-simple-layout-viewport-max-width` | – | **NEW** | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Simple Layout/Sidebar View width` | `--breakpoint-simple-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/SidebarView min-width` | `--breakpoint-simple-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Simple Layout/Sidebar min-width` | `--breakpoint-simple-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Simple Layout/Sidebar View max-width` | `--breakpoint-simple-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Simple Layout/Sidebar max-width` | `--breakpoint-simple-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Simple Layout/Content View width` | `--breakpoint-simple-layout-content-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Simple Layout/Content View min-width` | `--breakpoint-simple-layout-content-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Content min-width` | `--breakpoint-simple-layout-content-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Content View max-width` | `--breakpoint-simple-layout-content-view-max-width` | – | **NEW** | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Simple Layout/Content max-width` | `--breakpoint-simple-layout-content-max-width` | – | **NEW** | 3840 | 980 | 980 | 980 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Simple Layout/Inspector View width` | `--breakpoint-simple-layout-inspector-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Simple Layout/Inspector View min-width` | `--breakpoint-simple-layout-inspector-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Inspector min-width` | `--breakpoint-simple-layout-inspector-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Simple Layout/Inspector View max-width` | `--breakpoint-simple-layout-inspector-view-max-width` | – | **NEW** | 3840 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Simple Layout/Inspector max-width` | `--breakpoint-simple-layout-inspector-max-width` | – | **NEW** | 3840 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Simple Layout/Breakpoint` | `--breakpoint-simple-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |  |
| `Breakpoint/Detailed Layout/Gutter` | `--breakpoint-detailed-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Detailed Layout/End margins` | `--breakpoint-detailed-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Detailed Layout/Columns` | `--breakpoint-detailed-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Detailed Layout/Viewport size` | `--breakpoint-detailed-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Detailed Layout/Viewport min-width` | `--breakpoint-detailed-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Detailed Layout/Viewport max-width` | `--breakpoint-detailed-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Detailed Layout/Sidebar View width` | `--breakpoint-detailed-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Sidebar min-width` | `--breakpoint-detailed-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Detailed Layout/SidebarView min-width` | `--breakpoint-detailed-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Detailed Layout/Sidebar View max-width` | `--breakpoint-detailed-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Sidebar max-width` | `--breakpoint-detailed-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Detailed Layout/Content View width` | `--breakpoint-detailed-layout-content-view-width` | – | **NEW** | 320 | 320 | 360 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Detailed Layout/Content View min-width` | `--breakpoint-detailed-layout-content-view-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Content min-width` | `--breakpoint-detailed-layout-content-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Content View max-width` | `--breakpoint-detailed-layout-content-view-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Detailed Layout/Content max-width` | `--breakpoint-detailed-layout-content-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Detailed Layout/Inspector View width` | `--breakpoint-detailed-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Detailed Layout/Inspector View min-width` | `--breakpoint-detailed-layout-inspector-view-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Inspector min-width` | `--breakpoint-detailed-layout-inspector-min-width` | – | **NEW** | 320 | 218 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Detailed Layout/Inspector View max-width` | `--breakpoint-detailed-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Detailed Layout/Inspector max-width` | `--breakpoint-detailed-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Detailed Layout/Breakpoint` | `--breakpoint-detailed-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Content Layout/Gutter` | `--breakpoint-content-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Content Layout/End margins` | `--breakpoint-content-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Content Layout/Columns` | `--breakpoint-content-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Content Layout/Viewport size` | `--breakpoint-content-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Content Layout/Viewport min-width` | `--breakpoint-content-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Content Layout/Viewport max-width` | `--breakpoint-content-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Content Layout/Sidebar View width` | `--breakpoint-content-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/SidebarView min-width` | `--breakpoint-content-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Content Layout/Sidebar min-width` | `--breakpoint-content-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Content Layout/Sidebar View max-width` | `--breakpoint-content-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Content Layout/Sidebar max-width` | `--breakpoint-content-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Content Layout/Content View width` | `--content-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Content Layout/Content View min-width` | `--content-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Content min-width` | `--content-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Content View max-width` | `--content-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Content Layout/Content max-width` | `--content-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Content Layout/Inspector View width` | `--breakpoint-content-layout-inspector-view-width` | – | **NEW** | 320 | 320 | 360 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Content Layout/Inspector View min-width` | `--breakpoint-content-layout-inspector-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Inspector min-width` | `--breakpoint-content-layout-inspector-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Content Layout/Inspector View max-width` | `--breakpoint-content-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Content Layout/Inspector max-width` | `--breakpoint-content-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Content Layout/Breakpoint` | `--breakpoint-content-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |  |
| `Breakpoint/Immersive Layout/Gutter` | `--breakpoint-immersive-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Immersive Layout/End margins` | `--breakpoint-immersive-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Immersive Layout/Columns` | `--breakpoint-immersive-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Immersive Layout/Viewport size` | `--breakpoint-immersive-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Immersive Layout/Viewport min-width` | `--breakpoint-immersive-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Immersive Layout/Viewport max-width` | `--breakpoint-immersive-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Immersive Layout/Sidebar View width` | `--breakpoint-immersive-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Sidebar min-width` | `--breakpoint-immersive-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Immersive Layout/SidebarView min-width` | `--breakpoint-immersive-layout-sidebarview-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Immersive Layout/Sidebar View max-width` | `--breakpoint-immersive-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Immersive Layout/Sidebar max-width` | `--breakpoint-immersive-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Immersive Layout/Content View width` | `--breakpoint-immersive-layout-content-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Immersive Layout/Content View min-width` | `--breakpoint-immersive-layout-content-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Content min-width` | `--breakpoint-immersive-layout-content-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Content View max-width` | `--breakpoint-immersive-layout-content-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Immersive Layout/Content max-width` | `--breakpoint-immersive-layout-content-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1440 | 1440 |  |
| `Breakpoint/Immersive Layout/Inspector View width` | `--breakpoint-immersive-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Immersive Layout/Inspector View min-width` | `--breakpoint-immersive-layout-inspector-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Inspector min-width` | `--breakpoint-immersive-layout-inspector-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Immersive Layout/Inspector View max-width` | `--breakpoint-immersive-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Immersive Layout/Inspector max-width` | `--breakpoint-immersive-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Immersive Layout/Breakpoint` | `--breakpoint-immersive-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Multi-column Layout/Gutter` | `--breakpoint-multi-column-layout-gutter` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Multi-column Layout/End margins` | `--breakpoint-multi-column-layout-end-margins` | – | **NEW** | 16 | 16 | 16 | 16 | 16 | 24 | 24 |  |
| `Breakpoint/Multi-column Layout/Columns` | `--breakpoint-multi-column-layout-columns` | – | **NEW** | 4 | 8 | 12 | 12 | 12 | 12 | 12 |  |
| `Breakpoint/Multi-column Layout/Viewport size` | `--breakpoint-multi-column-layout-viewport-size` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Multi-column Layout/Viewport min-width` | `--breakpoint-multi-column-layout-viewport-min-width` | – | **NEW** | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |  |
| `Breakpoint/Multi-column Layout/Viewport max-width` | `--breakpoint-multi-column-layout-viewport-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |  |
| `Breakpoint/Multi-column Layout/Sidebar View width` | `--breakpoint-multi-column-layout-sidebar-view-width` | – | **NEW** | 0 | 64 | 64 | 240 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Sidebar min-width` | `--breakpoint-multi-column-layout-sidebar-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Multi-column Layout/Sidebar View min-width` | `--breakpoint-multi-column-layout-sidebar-view-min-width` | – | **NEW** | 0 | 64 | 64 | 64 | 64 | 64 | 64 |  |
| `Breakpoint/Multi-column Layout/Sidebar View max-width` | `--breakpoint-multi-column-layout-sidebar-view-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Multi-column Layout/Sidebar max-width` | `--breakpoint-multi-column-layout-sidebar-max-width` | – | **NEW** | 0 | 64 | 360 | 360 | 360 | 360 | 360 |  |
| `Breakpoint/Multi-column Layout/Content View width` | `--breakpoint-multi-column-layout-content-view-width` | – | **NEW** | 320 | 320 | 320 | 360 | 360 | 400 | 560 |  |
| `Breakpoint/Multi-column Layout/Content View min-width` | `--breakpoint-multi-column-layout-content-view-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Content min-width` | `--breakpoint-multi-column-layout-content-min-width` | – | **NEW** | 320 | 320 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Content View max-width` | `--breakpoint-multi-column-layout-content-view-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Multi-column Layout/Content max-width` | `--breakpoint-multi-column-layout-content-max-width` | – | **NEW** | 499 | 640 | 640 | 640 | 640 | 640 | 640 |  |
| `Breakpoint/Multi-column Layout/Inspector View width` | `--breakpoint-multi-column-layout-inspector-view-width` | – | **NEW** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |  |
| `Breakpoint/Multi-column Layout/Inspector View min-width` | `--breakpoint-multi-column-layout-inspector-view-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Inspector min-width` | `--breakpoint-multi-column-layout-inspector-min-width` | – | **NEW** | 320 | 436 | 320 | 320 | 320 | 320 | 320 |  |
| `Breakpoint/Multi-column Layout/Inspector View max-width` | `--breakpoint-multi-column-layout-inspector-view-max-width` | – | **NEW** | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |  |
| `Breakpoint/Multi-column Layout/Inspector max-width` | `--breakpoint-multi-column-layout-inspector-max-width` | – | **NEW** | 499 | 980 | 980 | 980 | 980 | 980 | 980 |  |
| `Breakpoint/Multi-column Layout/Breakpoint` | `--breakpoint-multi-column-layout-breakpoint` | – | **NEW** | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |  |
| `Breakpoint/Modal/Extra Small/Width` | `--breakpoint-modal-extra-small-width` | – | **NEW** | 320 | 500 | 360 | 360 | 360 | 360 | 360 | v2's `Extra Small` Modal mode, 360 at its widest too. |
| `Breakpoint/Modal/Small/Width` | `--breakpoint-modal-small-width` | – | **NEW** | 320 | 500 | 480 | 480 | 480 | 480 | 480 | v2's `Small` Modal mode, 480 at its widest too. |
| `Breakpoint/Modal/Medium/Width` | `--breakpoint-modal-medium-width` | – | **NEW** | 320 | 500 | 600 | 600 | 600 | 600 | 600 | v2's `Medium` Modal mode, 600 at its widest too. |
| `Breakpoint/Modal/Large/Width` | `--breakpoint-modal-large-width` | – | **NEW** | 320 | 500 | 720 | 720 | 720 | 720 | 720 | v2's `Large` Modal mode, 720 at its widest too. |

## Chart

All values: [Chart tokens](../../foundations/tokens/chart.md).

`Chart/*`, `Mutual fund/*` and `Dividend/*` read Light / Dark; their Ash and Onyx are on the Chart tokens page. `Categorical/*`, `Diverging/*` and `Monochromatic/*` read Option 1 / Option 2 and so on, in Light; where one takes a `chart-line-*` colour, its Dark is that token's Dark.

| v3 token | CSS variable | v1 token | Status | Aliases | Value per mode | Note |
|---|---|---|---|---|---|---|
| `Chart/chart-axis` | `--chart-axis` | – | **NEW** | `Navy/25A / White/25A` | `#01172b40 / #ffffff40` |  |
| `Chart/chart-band-downside` | `--chart-band-downside` | – | **NEW** | `Green/110 / Green/145` | `#00d060 / #007f3b` |  |
| `Chart/chart-band-normal` | `--chart-band-normal` | – | **NEW** | `Green/60 / Green/160` | `#66f1a6 / #005c2b` |  |
| `Chart/chart-band-upside` | `--chart-band-upside` | – | **NEW** | `Green/20 / Green/175` | `#ccfae1 / #003a1b` |  |
| `Chart/chart-empty` | `--chart-empty` | `chart-empty` | **NO CHANGE** | `Navy/8 / Grey/75` | `#ebecee / #333335` |  |
| `Chart/chart-gridline` | `--chart-gridline` | – | **NEW** | `Navy/12A / White/15A` | `#01172b1f / #ffffff26` |  |
| `Chart/chart-gridline-subtle` | `--chart-gridline-subtle` | – | **NEW** | `Navy/5A / White/8A` | `#01172b0d / #ffffff14` |  |
| `Chart/chart-line-01` | `--chart-line-01` | – | **NEW** | `Violet/105 / Violet/65` | `#643ebe / #9f87d8` | The same place in the order, a new colour. |
| `Chart/chart-line-02` | `--chart-line-02` | – | **NEW** | `Blue/135 / Blue/95` | `#009eda / #59d1ff` | The same place in the order, a new colour. |
| `Chart/chart-line-03` | `--chart-line-03` | – | **NEW** | `Teal/155 / Teal/120` | `#1d5a4b / #34a085` | The same place in the order, a new colour. |
| `Chart/chart-line-04` | `--chart-line-04` | – | **NEW** | `Magenta/145 / Magenta/130` | `#9d0651 / #c80867` | The same place in the order, a new colour. |
| `Chart/chart-line-05` | `--chart-line-05` | – | **NEW** | `Red/85 / Red/45` | `#f85151 / #fba3a3` | The same place in the order, a new colour. |
| `Chart/chart-line-06` | `--chart-line-06` | – | **NEW** | `Red/170 / Red/85` | `#560303 / #f85151` | The same place in the order, a new colour. |
| `Chart/chart-line-07` | `--chart-line-07` | – | **NEW** | `Green/145 / Green/40` | `#007f3b / #99f5c4` | The same place in the order, a new colour. |
| `Chart/chart-line-08` | `--chart-line-08` | – | **NEW** | `Indigo/130 / Indigo/70` | `#1110a2 / #5d5dee` | The same place in the order, a new colour. |
| `Chart/chart-line-09` | `--chart-line-09` | – | **NEW** | `Magenta/90 / Magenta/55` | `#f8479f / #fb8ec4` | The same place in the order, a new colour. |
| `Chart/chart-line-10` | `--chart-line-10` | – | **NEW** | `Yellow/150 / Yellow/135` | `#919605 / #bcc306` | The same place in the order, a new colour. |
| `Chart/chart-median` | `--chart-median` | – | **NEW** | `Navy/100 / White/100` | `#01172b / #ffffff` |  |
| `Chart/chart-negative` | `--chart-negative` | – | **NEW** | `Red/125 / Red/115` | `#d60808 / #f30909` |  |
| `Chart/chart-negative-area` | `--chart-negative-area` | – | **NEW** | `Red/15A / Red/25A` | `#f7323226 / #f7323240` |  |
| `Chart/chart-neutral` | `--chart-neutral` | – | **NEW** | `Navy/55 / Grey/50` | `#737f8a / #7c7c80` |  |
| `Chart/chart-not-classified` | `--chart-not-classified` | `chart-not-classified` | **NO CHANGE** | `Navy/25 / Grey/55` | `#c0c5ca / #636366` |  |
| `Chart/chart-other` | `--chart-other` | `chart-miscellaneous` | **UPDATED** | `Navy/50 / Grey/40` | `#808b95 / #99999e` |  |
| `Chart/chart-positive` | `--chart-positive` | – | **NEW** | `Green/135 / Green/115` | `#009646 / #00c45b` |  |
| `Chart/chart-positive-area` | `--chart-positive-area` | – | **NEW** | `Green/15A / Green/25A` | `#00e76b26 / #00e76b40` |  |
| `Chart/chart-tax-saving-ltf` | `--chart-tax-saving-ltf` | – | **NEW** | `Navy/100 / Navy/60` | `#01172b / #677480` |  |
| `Chart/chart-tax-saving-rmf` | `--chart-tax-saving-rmf` | `chart-tax-saving-rmf` | **NO CHANGE** | `Purple/115 / Purple/100` | `#9337aa / #aa46c3` |  |
| `Chart/chart-tax-saving-ssf` | `--chart-tax-saving-ssf` | `chart-tax-saving-ssf` | **NO CHANGE** | `Blue/135 / Blue/100` | `#009eda / #50cfff` |  |
| `Chart/chart-tax-saving-thaiesg` | `--chart-tax-saving-thaiesg` | `chart-tax-saving-tesg` | **UPDATED** | `Green/130 / Green/100` | `#00a24b / #00e76b` |  |
| `Chart/chart-tax-saving-thaiesgx` | `--chart-tax-saving-thaiesgx` | `chart-tax-saving-tesgx` | **UPDATED** | `Green/155 / Green/130` | `#006830 / #00a24b` |  |
| `Mutual fund/balanced/01` | `--mutual-fund-balanced-01` | – | **NEW** | `Navy/160 / Navy/60` | `#000911 / #677480` |  |
| `Mutual fund/balanced/02` | `--mutual-fund-balanced-02` | – | **NEW** | `Navy/100 / Navy/50` | `#01172b / #808b95` |  |
| `Mutual fund/balanced/03` | `--mutual-fund-balanced-03` | – | **NEW** | `Navy/90 / Navy/25` | `#1a2e40 / #c0c5ca` |  |
| `Mutual fund/balanced/04` | `--mutual-fund-balanced-04` | – | **NEW** | `Navy/80 / Navy/15` | `#344555 / #d9dcdf` |  |
| `Mutual fund/balanced/05` | `--mutual-fund-balanced-05` | – | **NEW** | `Navy/65 / Navy/8` | `#5a6875 / #ebecee` |  |
| `Mutual fund/commodities/01` | `--mutual-fund-commodities-01` | – | **NEW** | `Yellow/185 / Yellow/160` | `#2b2d01 / #747804` |  |
| `Mutual fund/commodities/02` | `--mutual-fund-commodities-02` | – | **NEW** | `Yellow/175 / Yellow/145` | `#484b02 / #9fa505` |  |
| `Mutual fund/commodities/03` | `--mutual-fund-commodities-03` | – | **NEW** | `Yellow/165 / Yellow/130` | `#656903 / #cad206` |  |
| `Mutual fund/commodities/04` | `--mutual-fund-commodities-04` | – | **NEW** | `Yellow/155 / Yellow/100` | `#828704 / #f2f93c` |  |
| `Mutual fund/commodities/05` | `--mutual-fund-commodities-05` | – | **NEW** | `Yellow/150 / Yellow/25` | `#919605 / #fcfece` |  |
| `Mutual fund/equity/01` | `--mutual-fund-equity-01` | – | **NEW** | `Purple/130 / Purple/100` | `#792d8c / #aa46c3` |  |
| `Mutual fund/equity/02` | `--mutual-fund-equity-02` | – | **NEW** | `Purple/115 / Purple/90` | `#9337aa / #b359c9` |  |
| `Mutual fund/equity/03` | `--mutual-fund-equity-03` | – | **NEW** | `Purple/100 / Purple/75` | `#aa46c3 / #bf74d2` |  |
| `Mutual fund/equity/04` | `--mutual-fund-equity-04` | – | **NEW** | `Purple/90 / Purple/60` | `#b359c9 / #cc90db` |  |
| `Mutual fund/equity/05` | `--mutual-fund-equity-05` | – | **NEW** | `Purple/75 / Purple/50` | `#bf74d2 / #d5a3e1` |  |
| `Mutual fund/fixed-income/01` | `--mutual-fund-fixed-income-01` | – | **NEW** | `Green/165 / Green/140` | `#005125 / #008b40` |  |
| `Mutual fund/fixed-income/02` | `--mutual-fund-fixed-income-02` | – | **NEW** | `Green/155 / Green/130` | `#006830 / #00a24b` |  |
| `Mutual fund/fixed-income/03` | `--mutual-fund-fixed-income-03` | – | **NEW** | `Green/150 / Green/115` | `#007435 / #00c45b` |  |
| `Mutual fund/fixed-income/04` | `--mutual-fund-fixed-income-04` | – | **NEW** | `Green/140 / Green/100` | `#008b40 / #00e76b` |  |
| `Mutual fund/fixed-income/05` | `--mutual-fund-fixed-income-05` | – | **NEW** | `Green/130 / Green/50` | `#00a24b / #80f3b5` |  |
| `Mutual fund/reits/01` | `--mutual-fund-reits-01` | – | **NEW** | `Blue/160 / Blue/150` | `#006186 / #007aa8` |  |
| `Mutual fund/reits/02` | `--mutual-fund-reits-02` | – | **NEW** | `Blue/155 / Blue/140` | `#006d97 / #0092c9` |  |
| `Mutual fund/reits/03` | `--mutual-fund-reits-03` | – | **NEW** | `Blue/150 / Blue/130` | `#007aa8 / #00aaeb` |  |
| `Mutual fund/reits/04` | `--mutual-fund-reits-04` | – | **NEW** | `Blue/140 / Blue/100` | `#0092c9 / #50cfff` |  |
| `Mutual fund/reits/05` | `--mutual-fund-reits-05` | – | **NEW** | `Blue/135 / Blue/50` | `#009eda / #a8e7ff` |  |
| `Dividend/payout/01` | `--dividend-payout-01` | – | **NEW** | `Indigo/25 / Indigo/3` | `#c5c5f9 / #f8f8fe` |  |
| `Dividend/payout/02` | `--dividend-payout-02` | – | **NEW** | `Indigo/40 / Indigo/18` | `#a3a2f5 / #d5d5fb` |  |
| `Dividend/payout/03` | `--dividend-payout-03` | – | **NEW** | `Indigo/60 / Indigo/35` | `#7474f1 / #aeaef7` |  |
| `Dividend/payout/04` | `--dividend-payout-04` | – | **NEW** | `Indigo/85 / Indigo/50` | `#3b3aeb / #8c8bf3` |  |
| `Dividend/payout/05` | `--dividend-payout-05` | – | **NEW** | `Indigo/130 / Indigo/65` | `#1110a2 / #6968ef` |  |
| `Dividend/payout/none` | `--dividend-payout-none` | – | **NEW** | `Navy/8 / Grey/75` | `#ebecee / #333335` |  |
| `Categorical/1-color group/01` | `--categorical-1-color-group-01` | – | **NEW** | `Violet/105 / Indigo/130 / Teal/155 / Blue/135 / White/100` | `#643ebe / #1110a2 / #1d5a4b / #009eda / #ffffff` |  |
| `Categorical/2-color group/01` | `--categorical-2-color-group-01` | – | **NEW** | `Violet/105 / Indigo/55 / Magenta/145 / Blue/135 / Teal/120` | `#643ebe / #807ff2 / #9d0651 / #009eda / #34a085` |  |
| `Categorical/2-color group/02` | `--categorical-2-color-group-02` | – | **NEW** | `Teal/120 / Red/170 / Red/170 / Teal/155 / Indigo/130` | `#34a085 / #560303 / #560303 / #1d5a4b / #1110a2` |  |
| `Categorical/3-color group/01` | `--categorical-3-color-group-01` | – | **NEW** | `Indigo/55 / Magenta/145 / Indigo/55 / Magenta/90 / Navy/95` | `#807ff2 / #9d0651 / #807ff2 / #f8479f / #0e2336` |  |
| `Categorical/3-color group/02` | `--categorical-3-color-group-02` | – | **NEW** | `Teal/155 / Red/85 / Teal/155 / Blue/135 / Violet/105` | `#1d5a4b / #f85151 / #1d5a4b / #009eda / #643ebe` |  |
| `Categorical/3-color group/03` | `--categorical-3-color-group-03` | – | **NEW** | `Magenta/145 / Red/170 / Indigo/130 / Violet/105 / Teal/120` | `#9d0651 / #560303 / #1110a2 / #643ebe / #34a085` |  |
| `Categorical/4-color group/01` | `--categorical-4-color-group-01` | – | **NEW** | `Magenta/145 / Violet/105 / Teal/120 / White/100 / White/100` | `#9d0651 / #643ebe / #34a085 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/02` | `--categorical-4-color-group-02` | – | **NEW** | `Red/85 / Navy/95 / Indigo/130 / White/100 / White/100` | `#f85151 / #0e2336 / #1110a2 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/03` | `--categorical-4-color-group-03` | – | **NEW** | `Red/170 / Teal/120 / Indigo/55 / White/100 / White/100` | `#560303 / #34a085 / #807ff2 / #ffffff / #ffffff` |  |
| `Categorical/4-color group/04` | `--categorical-4-color-group-04` | – | **NEW** | `Indigo/55 / Magenta/90 / Magenta/145 / White/100 / White/100` | `#807ff2 / #f8479f / #9d0651 / #ffffff / #ffffff` |  |
| `Categorical/5-color group/01` | `--categorical-5-color-group-01` | – | **NEW** | `Violet/105 / Indigo/130 / White/100 / White/100 / White/100` | `#643ebe / #1110a2 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/02` | `--categorical-5-color-group-02` | – | **NEW** | `Blue/135 / Teal/120 / White/100 / White/100 / White/100` | `#009eda / #34a085 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/03` | `--categorical-5-color-group-03` | – | **NEW** | `Teal/155 / Magenta/145 / White/100 / White/100 / White/100` | `#1d5a4b / #9d0651 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/04` | `--categorical-5-color-group-04` | – | **NEW** | `Magenta/145 / Red/170 / White/100 / White/100 / White/100` | `#9d0651 / #560303 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/5-color group/05` | `--categorical-5-color-group-05` | – | **NEW** | `Red/170 / Indigo/55 / White/100 / White/100 / White/100` | `#560303 / #807ff2 / #ffffff / #ffffff / #ffffff` |  |
| `Categorical/Full/01` | `--categorical-full-01` | – | **NEW** | `chart-line-01 / White/100 / White/100 / White/100 / White/100` | `#643ebe / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/02` | `--categorical-full-02` | – | **NEW** | `chart-line-02 / White/100 / White/100 / White/100 / White/100` | `#009eda / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/03` | `--categorical-full-03` | – | **NEW** | `chart-line-03 / White/100 / White/100 / White/100 / White/100` | `#1d5a4b / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/04` | `--categorical-full-04` | – | **NEW** | `chart-line-04 / White/100 / White/100 / White/100 / White/100` | `#9d0651 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/05` | `--categorical-full-05` | – | **NEW** | `chart-line-05 / White/100 / White/100 / White/100 / White/100` | `#f85151 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/06` | `--categorical-full-06` | – | **NEW** | `chart-line-06 / White/100 / White/100 / White/100 / White/100` | `#560303 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/07` | `--categorical-full-07` | – | **NEW** | `chart-line-07 / White/100 / White/100 / White/100 / White/100` | `#007f3b / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/08` | `--categorical-full-08` | – | **NEW** | `chart-line-08 / White/100 / White/100 / White/100 / White/100` | `#1110a2 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/09` | `--categorical-full-09` | – | **NEW** | `chart-line-09 / White/100 / White/100 / White/100 / White/100` | `#f8479f / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/10` | `--categorical-full-10` | – | **NEW** | `chart-line-10 / White/100 / White/100 / White/100 / White/100` | `#919605 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/11` | `--categorical-full-11` | – | **NEW** | `Teal/120 / White/100 / White/100 / White/100 / White/100` | `#34a085 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/12` | `--categorical-full-12` | – | **NEW** | `Navy/95 / White/100 / White/100 / White/100 / White/100` | `#0e2336 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/13` | `--categorical-full-13` | – | **NEW** | `Orange/145 / White/100 / White/100 / White/100 / White/100` | `#893608 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Categorical/Full/14` | `--categorical-full-14` | – | **NEW** | `Indigo/55 / White/100 / White/100 / White/100 / White/100` | `#807ff2 / #ffffff / #ffffff / #ffffff / #ffffff` | The same place in the order, a new colour. |
| `Diverging/01` | `--diverging-01` | – | **NEW** | `Red/160 / Violet/135` | `#720404 / #442a82` |  |
| `Diverging/02` | `--diverging-02` | – | **NEW** | `Red/140 / Violet/105` | `#ac0707 / #643ebe` |  |
| `Diverging/03` | `--diverging-03` | – | **NEW** | `Red/125 / Violet/90` | `#d60808 / #7a59c9` |  |
| `Diverging/04` | `--diverging-04` | – | **NEW** | `Red/85 / Violet/75` | `#f85151 / #9074d2` |  |
| `Diverging/05` | `--diverging-05` | – | **NEW** | `Red/60 / Violet/55` | `#fa8484 / #ae99de` |  |
| `Diverging/06` | `--diverging-06` | – | **NEW** | `Red/35 / Violet/35` | `#fcb7b7 / #cbbeea` |  |
| `Diverging/07` | `--diverging-07` | – | **NEW** | `Red/20 / Violet/20` | `#fdd6d6 / #e1daf3` |  |
| `Diverging/08` | `--diverging-08` | – | **NEW** | `Red/8 / Violet/8` | `#feefef / #f3f0fa` |  |
| `Diverging/09` | `--diverging-09` | – | **NEW** | `Blue/15 / Teal/15` | `#e5f8ff / #e3f6f1` |  |
| `Diverging/10` | `--diverging-10` | – | **NEW** | `Blue/45 / Teal/40` | `#b0e9ff / #b5e7db` |  |
| `Diverging/11` | `--diverging-11` | – | **NEW** | `Blue/85 / Teal/75` | `#6ad6ff / #74d2bb` |  |
| `Diverging/12` | `--diverging-12` | – | **NEW** | `Blue/125 / Teal/105` | `#00b6fb / #3ebe9e` |  |
| `Diverging/13` | `--diverging-13` | – | **NEW** | `Blue/135 / Teal/120` | `#009eda / #34a085` |  |
| `Diverging/14` | `--diverging-14` | – | **NEW** | `Blue/150 / Teal/140` | `#007aa8 / #277864` |  |
| `Diverging/15` | `--diverging-15` | – | **NEW** | `Blue/160 / Teal/155` | `#006186 / #1d5a4b` |  |
| `Diverging/16` | `--diverging-16` | – | **NEW** | `Blue/175 / Teal/170` | `#003d54 / #133c32` |  |
| `Monochromatic/01` | `--monochromatic-01` | – | **NEW** | `Indigo/5 / Violet/8 / Blue/15 / Teal/15` | `#f3f3fe / #f3f0fa / #e5f8ff / #e3f6f1` |  |
| `Monochromatic/02` | `--monochromatic-02` | – | **NEW** | `Indigo/15 / Violet/20 / Blue/45 / Teal/40` | `#dcdcfb / #e1daf3 / #b0e9ff / #b5e7db` |  |
| `Monochromatic/03` | `--monochromatic-03` | – | **NEW** | `Indigo/25 / Violet/35 / Blue/85 / Teal/75` | `#c5c5f9 / #cbbeea / #6ad6ff / #74d2bb` |  |
| `Monochromatic/04` | `--monochromatic-04` | – | **NEW** | `Indigo/40 / Violet/55 / Blue/125 / Teal/105` | `#a3a2f5 / #ae99de / #00b6fb / #3ebe9e` |  |
| `Monochromatic/05` | `--monochromatic-05` | – | **NEW** | `Indigo/60 / Violet/75 / Blue/135 / Teal/120` | `#7474f1 / #9074d2 / #009eda / #34a085` |  |
| `Monochromatic/06` | `--monochromatic-06` | – | **NEW** | `Indigo/75 / Violet/90 / Blue/150 / Teal/140` | `#5251ed / #7a59c9 / #007aa8 / #277864` |  |
| `Monochromatic/07` | `--monochromatic-07` | – | **NEW** | `Indigo/90 / Violet/105 / Blue/160 / Teal/155` | `#2f2ee9 / #643ebe / #006186 / #1d5a4b` |  |
| `Monochromatic/08` | `--monochromatic-08` | – | **NEW** | `Indigo/130 / Violet/135 / Blue/175 / Teal/170` | `#1110a2 / #442a82 / #003d54 / #133c32` |  |
| `Monochromatic/09` | `--monochromatic-09` | – | **NEW** | `Indigo/150 / Violet/155 / Blue/180 / Teal/180` | `#0c0c74 / #2f1d5a / #003143 / #0d2821` |  |
| `Monochromatic/10` | `--monochromatic-10` | – | **NEW** | `Indigo/170 / Violet/175 / Blue/190 / Teal/185` | `#070745 / #1a1032 / #001821 / #0a1e19` |  |
| `Alert/01` | `--alert-01` | – | **NEW** | `Red/125` | `#d60808` |  |
| `Alert/02` | `--alert-02` | – | **NEW** | `Orange/80` | `#f58343` |  |
| `Alert/03` | `--alert-03` | – | **NEW** | `Yellow/130` | `#cad206` |  |
| `Alert/04` | `--alert-04` | – | **NEW** | `Green/145` | `#007f3b` |  |

## Find your v1 token

Every v1 token a v3 token takes, A to Z, and where it goes. One in Removed is in the next table.

| v1 token | v3 token | How to pick |
|---|---|---|
| `accent-indigo` | `Border/border-interactive`, `Focus/focus` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `background-blue-25` | `Accent/Blue/25` |  |
| `background-blue-50` | `Accent/Blue/50` |  |
| `background-blue-75` | `Accent/Blue/75` |  |
| `background-blue-100` | `Accent/Blue/100` |  |
| `background-gray-25` | `Accent/Light Grey/25` |  |
| `background-gray-50` | `Accent/Light Grey/50` |  |
| `background-gray-75` | `Accent/Light Grey/75` |  |
| `background-gray-100` | `Accent/Light Grey/100` |  |
| `background-green-25` | `Accent/Green/25` |  |
| `background-green-50` | `Accent/Green/50` |  |
| `background-green-75` | `Accent/Green/75` |  |
| `background-green-100` | `Accent/Green/100` |  |
| `background-navy-25` | `Accent/Navy/25` |  |
| `background-navy-50` | `Accent/Navy/50` |  |
| `background-navy-75` | `Accent/Navy/75` |  |
| `background-navy-100` | `Accent/Navy/100` |  |
| `background-orange-25` | `Accent/Orange/25` |  |
| `background-orange-50` | `Accent/Orange/50` |  |
| `background-orange-75` | `Accent/Orange/75` |  |
| `background-orange-100` | `Accent/Orange/100` |  |
| `background-primary` | `Background/background-primary` |  |
| `background-purple-25` | `Accent/Purple/25` |  |
| `background-purple-50` | `Accent/Purple/50` |  |
| `background-purple-75` | `Accent/Purple/75` |  |
| `background-purple-100` | `Accent/Purple/100` |  |
| `background-red-25` | `Accent/Red/25` |  |
| `background-red-50` | `Accent/Red/50` |  |
| `background-red-75` | `Accent/Red/75` |  |
| `background-red-100` | `Accent/Red/100` |  |
| `background-secondary` | `Background/background-secondary` |  |
| `background-tertiary` | `Background/background-tertiary` |  |
| `background-yellow-25` | `Accent/Yellow/25` |  |
| `background-yellow-50` | `Accent/Yellow/50` |  |
| `background-yellow-75` | `Accent/Yellow/75` |  |
| `background-yellow-100` | `Background/background-brand`, `Accent/Yellow/100` |  |
| `Body 1` | `Body` |  |
| `Body 2` | `Subheadline` |  |
| `border` | `Border/border-subtle`, `Border/border-tile` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `border-active` | `Border/border-subtle-selected`, `Border/border-strong` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `border-disabled` | `Border/border-disabled` |  |
| `button-brand` | `Button/button-highlight` |  |
| `button-brand-active` | `Button/button-highlight-active` |  |
| `button-brand-hover` | `Button/button-highlight-hover` |  |
| `button-danger` | `Button/button-danger` |  |
| `button-danger-active` | `Button/button-danger-active` |  |
| `button-danger-hover` | `Button/button-danger-hover` |  |
| `button-disabled` | `Button/button-disabled` |  |
| `button-primary` | `Button/button-primary` |  |
| `button-primary-active` | `Button/button-primary-active` |  |
| `button-primary-hover` | `Button/button-primary-hover` |  |
| `button-secondary` | `Button/button-secondary` |  |
| `button-secondary-active` | `Button/button-secondary-active` |  |
| `button-secondary-hover` | `Button/button-secondary-hover` |  |
| `Caption 1` | `Footnote` |  |
| `Caption 2` | `Caption 1` |  |
| `chart-empty` | `Chart/chart-empty` |  |
| `chart-miscellaneous` | `Chart/chart-other` |  |
| `chart-not-classified` | `Chart/chart-not-classified` |  |
| `chart-tax-saving-rmf` | `Chart/chart-tax-saving-rmf` |  |
| `chart-tax-saving-ssf` | `Chart/chart-tax-saving-ssf` |  |
| `chart-tax-saving-tesg` | `Chart/chart-tax-saving-thaiesg` |  |
| `chart-tax-saving-tesgx` | `Chart/chart-tax-saving-thaiesgx` |  |
| `element-rmf` | `Domain/Tax saving/rmf` |  |
| `element-ssf` | `Domain/Tax saving/ssf` |  |
| `element-tesg` | `Domain/Tax saving/thaiesg` |  |
| `element-tesgx` | `Domain/Tax saving/thaiesgx` |  |
| `Headline 1` | `Large Title` |  |
| `Headline 2` | `Title 1` |  |
| `Label 1` | `Callout` |  |
| `Label 2` | `Subheadline` |  |
| `layer-active` | `Layer/layer-active-01` |  |
| `layer-enabled` | `Layer/layer-01` |  |
| `layer-hover` | `Layer/layer-hover-01` |  |
| `layer-selected` | `Skeleton/skeleton-background`, `Layer/layer-selected-01` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `layer-selected-hover` | `Skeleton/skeleton-element`, `Layer/layer-selected-hover-01` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `link-secondary` | `Link/link-secondary` |  |
| `link-visited` | `Link/link-visited` |  |
| `miscellaneous-overlay` | `Miscellaneous/overlay` |  |
| `notification-error-background` | `Notification/notification-error-background` |  |
| `notification-info-background` | `Notification/notification-info-background` |  |
| `notification-success-background` | `Notification/notification-success-background` |  |
| `notification-warning-background` | `Notification/notification-warning-background` |  |
| `order-buy` | `Text/text-positive`, `Icon/icon-positive` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `order-sell` | `Text/text-negative`, `Icon/icon-negative` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `order-switch` | `Miscellaneous/interactive`, `Link/link-primary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `support-caution-major` | `Support/support-caution-major` |  |
| `support-caution-minor` | `Support/support-caution-minor` |  |
| `support-error` | `Support/support-error` |  |
| `support-info` | `Support/support-info` |  |
| `support-notification-undefined-background` | `Notification/notification-undefined-background` |  |
| `support-success` | `Support/support-success` |  |
| `support-undefined` | `Support/support-undefined` |  |
| `support-warning` | `Support/support-warning` |  |
| `surface` | `Field/field` |  |
| `surface-active` | `Field/field-hover` |  |
| `surface-hover` | `Field/field-hover` |  |
| `text-disabled` | `Text/text-disabled`, `Icon/icon-disabled` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-helper` | `Text/text-helper`, `Icon/icon-secondary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-highlight` | `Miscellaneous/interactive`, `Link/link-primary`, `Link/link-primary-hover` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-hightlight` | `Miscellaneous/highlight` |  |
| `text-negative` | `Text/text-negative`, `Icon/icon-negative` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-on-color` | `Text/text-on-color`, `Text/text-inverse`, `Icon/icon-on-color`, `Icon/icon-on-color-disabled`, `Icon/icon-inverse`, `Link/link-inverse` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-on-color-disabled` | `Text/text-on-color-disabled` |  |
| `text-placeholder` | `Text/text-placeholder`, `Icon/icon-secondary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-positive` | `Text/text-positive` |  |
| `text-primary` | `Text/text-primary`, `Icon/icon-primary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `text-secondary` | `Text/text-secondary`, `Icon/icon-secondary` | Pick by what it colours: `Text/` for text, `Icon/` for an icon, `Link/` for a link, `Miscellaneous/interactive` for a highlight that isn't a link, `Border/` for a line, `Layer/` or `Background/` for a fill; `*-inverse` on a dark fill, `*-on-color` on a colour fill. |
| `Title 1` | `Title 3` |  |
| `Title 2` | `Headline` |  |
| `toggle-off` | `Miscellaneous/toggle-off` |  |

## Removed v1 tokens

v1 tokens no v3 token takes, and what to use instead.

| v1 token | Use instead |
|---|---|
| `text-on-color-positive` | `text-on-color` |
| `text-on-color-negative` | `text-on-color` |
| `text-information` | `text-helper`, or `text-disabled` for a disabled look |
| `order-*-on-color` (3 tokens) | `text-on-color` |
| `order-*-background` (3 tokens) | `Accent/*` 25 of the same hue |
| `accent-gray` | `text-secondary` for text, `icon-secondary` for an icon. Only for its hue: `Tag/Light Grey/Tertiary/color` (`--tag-light-grey-tertiary-color`, `#436476 / #bccfd9`). A fill takes `Accent/Light Grey/*`, a category colour takes its `Domain/*` token |
| `gray-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-green` | By meaning, a gain or a success: `text-positive` for text, `icon-positive` for an icon. Only for its hue: `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`). A fill takes `Accent/Green/*`, a category colour takes its `Domain/*` token |
| `green-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-dark-green` | By meaning, a gain or a success: `text-positive` for text, `icon-positive` for an icon. Only for its hue: `Tag/Green/Tertiary/color` (`--tag-green-tertiary-color`, `#007435 / #00d060`). A fill takes `Accent/Green/*`, a category colour takes its `Domain/*` token |
| `dark-green-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-orange` | A warning icon: `icon-warning`. Text, or an icon only for its hue: `Tag/Orange/Tertiary/color` (`--tag-orange-tertiary-color`, `#ae450a / #f58b4f`). A fill takes `Accent/Orange/*`, a category colour takes its `Domain/*` token |
| `orange-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-red` | By meaning, a loss or an error: `text-negative` for text, `icon-negative` for an icon. Only for its hue: `Tag/Red/Tertiary/color` (`--tag-red-tertiary-color`, `#ba0707 / #f97070`). A fill takes `Accent/Red/*`, a category colour takes its `Domain/*` token |
| `red-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-blue` | Text or an icon: `Tag/Blue/Tertiary/color` (`--tag-blue-tertiary-color`, `#006d97 / #0dbdff`). A fill takes `Accent/Blue/*`, a category colour takes its `Domain/*` token |
| `blue-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `accent-purple` | Text or an icon: `Tag/Purple/Tertiary/color` (`--tag-purple-tertiary-color`, `#8a34a0 / #cc90db`). A fill takes `Accent/Purple/*`, a category colour takes its `Domain/*` token |
| `purple-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `indigo-on-color` | `text-on-color` for text, `icon-on-color` for an icon (one strength on colour in v3) |
| `link-primary` | `text-primary`, underlined (v3's `link-primary` is v2's indigo `link/highlight`) |
| `link-primary-hover` | none: v3 has no navy link hover. v1's navy link is `text-primary` underlined in v3; v3's `link-primary-hover` is the indigo link's hover, a different colour |
| `link-secondary-hover` | `link-primary-hover` |
| `button-border` | none: v3 has no button separator. A line elsewhere is `border-subtle` |
| `visualization-performance-neutral-*` (9 tokens) | `Chart/chart-neutral` |
| `support-*-on-color` (8 tokens) | the `support-*` token of the same status |
| `support-notification-*-background` (6 tokens) | the `notification-*-background` of the same status |
| `support-brand` | `background-brand` |
| `support-notification-brand-background` | none: v3 has no brand notification |
| `border-hover` | `border-strong` |
| `border-error` | `support-error` |
| `surface-error` | `field`, with `support-error` on its border |
| `background-navy-10` | `layer-03` |
| `background-*-5` (7 tokens) | `Accent/*` 25 of the same hue |
| `background-teal-*` (4 tokens) | no teal accent in v3 |
| `toggle-on` | the Toggle component |
| `miscellaneous-separator-non-opaque` | `border-subtle` |
| `miscellaneous-separator-opaque` | `border-subtle` |
| `rating-*` (4 tokens) | a `Risk/*` token, if the rating is a risk level |
| `element-*-on-color` (4 tokens) | `text-on-color` |
| `element-miscellaneous` | `text-secondary` |
| `visualization-performance-positive-*` (9 tokens) | `Chart/chart-positive` or `chart-positive-area` |
| `visualization-performance-negative-*` (9 tokens) | `Chart/chart-negative` or `chart-negative-area` |
| `Headline 3` | none: deprecated in v2 |
| `Title 3` | none: deprecated in v2. v3's `Title 3` is v1's Title 1 |

## Not in these tables

These v3 collections have no rows:

| v3 collection | Why |
|---|---|
| Components (Core and Charts) | A component's own sizes and paddings. They come with the component's spec |
| Theme: `Figma`, `Mode`, `Transparent` | Helpers for drawing in Figma |
| Safe area, Presentation, Platform, iOS UI Kit | Modes a Figma frame is set to. In code the device or the system gives the value |
| Type Primitives, Type Scale, Type Dynamic, Type Emphasis, Leading, Letter Spacing, Font Family, Font Weight, Language | What a text style is made of. Use the text style; the values are on [Typography tokens](../../foundations/tokens/typography.md) |
| Primitives no Theme or chart token uses | Nothing to migrate to. All of them are on [Color tokens](../../foundations/tokens/color.md) |

<!-- /generated -->

## FAQ

### Do we have to move to v2 first?

No. Go straight to v3 with this page; v2 is only the bridge its tables were traced through.

### Why move to v3?

v3 follows Carbon's token structure and Apple's sizes, gives every Theme colour a value for each of [four themes](#the-four-themes), covers the product's data colours (Domain, Risk, Chart, including v1's tax-saving colours, which v2 dropped).

### Can v1 and v3 run side by side?

Screen by screen, yes. Don't mix them inside one component.

### Is there an end-of-support date for v1 or v2?

No date has been announced. Neither gets new tokens or components.

### In what order should we migrate?

1. Primitives, so the Theme has something to alias.
2. Theme colour tokens (this page's Color table), each set to its alias, in each theme you ship.
3. Text styles.
4. Spacing, Sizing and Radius.
5. Breakpoints and layout.
6. Each component, with its Button, Tag, Banner or Notification tokens; then charts.
7. Remove the v1 tokens and the deprecated components nothing uses any more.

### What does NEW mean for our code?

The token has no v1 counterpart, so your product's theme doesn't have it yet. Add it to your theme under the name in its **CSS variable** column, set to the **Aliases** in its row: `--text-primary: var(--black-85a)`. A row with no Aliases column holds the value itself.

### A v1 token I use is in Removed. What now?

Use the replacement its row names.

### Do we need dark mode?

No. A product that ships Light only can still adopt v3. Every Theme and Chart token also has a value for three dark themes, Ash, Onyx and Dark, so what is drawn with tokens follows the theme you turn on. Hard-coded colours, images, and colours sent by an API do not: check those screen by screen. Which theme to pick, and other dark theme questions, are in Theme colour concept.

### Where are the values?

In each row of the tables above. Every token of a kind is on its own page: [Color](../../foundations/tokens/color.md) (the Primitives palette), [Theme](../../foundations/tokens/theme.md), [Typography](../../foundations/tokens/typography.md), [Scale & Layout](../../foundations/tokens/scale.md) and [Chart](../../foundations/tokens/chart.md).

### Who do I ask?

[An issue on `finnonemo/rhea`](https://github.com/finnonemo/rhea/issues). It is public: leave out product plans, customer data and screenshots of unreleased work.
