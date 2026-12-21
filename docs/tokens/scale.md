# Scale & Layout tokens

<!-- generated: never edited by hand -->

Spacing, Sizing and Radius are the scales a component and a layout bind; Breakpoint, Layout, Safe area and Presentation are the variable modes a frame sets.

## Spacing

| Token | px |
|---|---|
| `spacing-00` | 0 |
| `spacing-01` | 2 |
| `spacing-02` | 4 |
| `spacing-03` | 8 |
| `spacing-04` | 12 |
| `spacing-05` | 16 |
| `spacing-06` | 24 |
| `spacing-07` | 32 |
| `spacing-08` | 40 |
| `spacing-09` | 48 |
| `spacing-10` | 64 |
| `spacing-11` | 80 |
| `spacing-12` | 96 |
| `spacing-13` | 160 |

## Sizing

| Token | px |
|---|---|
| `control-xsmall` | 28 |
| `control-small` | 36 |
| `control-medium` | 48 |
| `control-large` | 56 |
| `control-xlarge` | 64 |
| `hit-target` | 48 |
| `stroke-default` | 1 |
| `stroke-selected` | 2 |
| `stroke-field` | 3 |
| `focus-ring` | 2 |

## Radius

| Token | px |
|---|---|
| `None (radius-0)` | 0 |
| `4px (radius-xs)` | 4 |
| `8px (radius-sm)` | 8 |
| `12px (radius-md)` | 12 |
| `16px (radius-lg)` | 16 |
| `24px (radius-xl)` | 24 |
| `32px (radius-2xl)` | 32 |
| `40px (radius-3xl)` | 40 |
| `48px (radius-4xl)` | 48 |
| `Round (radius-round)` | 200 |

## Breakpoint

| Variable | sm_320px | md_500px | lg_988px | xl_1080px | xxl_1272px | xxxl_1440px | max_1920px |
|---|---|---|---|---|---|---|---|
| `Simple Layout/Gutter` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Simple Layout/End margins` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Simple Layout/Columns` | 4 | 8 | 12 | 12 | 12 | 12 | 12 |
| `Simple Layout/Viewport size` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Simple Layout/Viewport min-width` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Simple Layout/Viewport max-width` | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Simple Layout/Sidebar View width` | 0 | 64 | 64 | 240 | 320 | 320 | 320 |
| `Simple Layout/SidebarView min-width` | 0 | 64 | 64 | 64 | 64 | 64 | 64 |
| `Simple Layout/Sidebar min-width` | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} |
| `Simple Layout/Sidebar View max-width` | 0 | 64 | 360 | 360 | 360 | 360 | 360 |
| `Simple Layout/Sidebar max-width` | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} |
| `Simple Layout/Content View width` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Simple Layout/Content View min-width` | 320 | 436 | 320 | 320 | 320 | 320 | 320 |
| `Simple Layout/Content min-width` | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} |
| `Simple Layout/Content View max-width` | 3840 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Simple Layout/Content max-width` | 3840 | 980 | 980 | 980 | 1439 | 1440 | 1440 |
| `Simple Layout/Inspector View width` | 320 | 320 | 320 | 360 | 360 | 400 | 560 |
| `Simple Layout/Inspector View min-width` | 320 | 320 | 320 | 320 | 320 | 320 | 320 |
| `Simple Layout/Inspector min-width` | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} |
| `Simple Layout/Inspector View max-width` | 3840 | 640 | 640 | 640 | 640 | 640 | 640 |
| `Simple Layout/Inspector max-width` | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} |
| `Simple Layout/Breakpoint` | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |
| `Detailed Layout/Gutter` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Detailed Layout/End margins` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Detailed Layout/Columns` | 4 | 8 | 12 | 12 | 12 | 12 | 12 |
| `Detailed Layout/Viewport size` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Detailed Layout/Viewport min-width` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Detailed Layout/Viewport max-width` | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Detailed Layout/Sidebar View width` | 0 | 64 | 64 | 240 | 320 | 360 | 360 |
| `Detailed Layout/Sidebar min-width` | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} |
| `Detailed Layout/SidebarView min-width` | 0 | 64 | 64 | 64 | 64 | 64 | 64 |
| `Detailed Layout/Sidebar View max-width` | 0 | 64 | 360 | 360 | 360 | 360 | 360 |
| `Detailed Layout/Sidebar max-width` | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} |
| `Detailed Layout/Content View width` | 320 | 320 | 360 | 360 | 360 | 400 | 560 |
| `Detailed Layout/Content View min-width` | 320 | 218 | 320 | 320 | 320 | 320 | 320 |
| `Detailed Layout/Content min-width` | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} |
| `Detailed Layout/Content View max-width` | 499 | 640 | 640 | 640 | 640 | 640 | 640 |
| `Detailed Layout/Content max-width` | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} |
| `Detailed Layout/Inspector View width` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Detailed Layout/Inspector View min-width` | 320 | 218 | 320 | 320 | 320 | 320 | 320 |
| `Detailed Layout/Inspector min-width` | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} |
| `Detailed Layout/Inspector View max-width` | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |
| `Detailed Layout/Inspector max-width` | 499 | 980 | 980 | 980 | 980 | 980 | 980 |
| `Detailed Layout/Breakpoint` | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |
| `Content Layout/Gutter` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Content Layout/End margins` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Content Layout/Columns` | 4 | 8 | 12 | 12 | 12 | 12 | 12 |
| `Content Layout/Viewport size` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Content Layout/Viewport min-width` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Content Layout/Viewport max-width` | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Content Layout/Sidebar View width` | 0 | 64 | 64 | 240 | 320 | 320 | 320 |
| `Content Layout/SidebarView min-width` | 0 | 64 | 64 | 64 | 64 | 64 | 64 |
| `Content Layout/Sidebar min-width` | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} |
| `Content Layout/Sidebar View max-width` | 0 | 64 | 360 | 360 | 360 | 360 | 360 |
| `Content Layout/Sidebar max-width` | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} |
| `Content Layout/Content View width` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Content Layout/Content View min-width` | 320 | 436 | 320 | 320 | 320 | 320 | 320 |
| `Content Layout/Content min-width` | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} |
| `Content Layout/Content View max-width` | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |
| `Content Layout/Content max-width` | 499 | 980 | 980 | 980 | 980 | 980 | 980 |
| `Content Layout/Inspector View width` | 320 | 320 | 360 | 360 | 360 | 400 | 560 |
| `Content Layout/Inspector View min-width` | 320 | 320 | 320 | 320 | 320 | 320 | 320 |
| `Content Layout/Inspector min-width` | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} |
| `Content Layout/Inspector View max-width` | 499 | 987 | 640 | 640 | 640 | 640 | 640 |
| `Content Layout/Inspector max-width` | {Inspector View max-width} | 980 | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} | {Inspector View max-width} |
| `Content Layout/Breakpoint` | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | XXXL (1440px) | Max (1920px) |
| `Immersive Layout/Gutter` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Immersive Layout/End margins` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Immersive Layout/Columns` | 4 | 8 | 12 | 12 | 12 | 12 | 12 |
| `Immersive Layout/Viewport size` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Immersive Layout/Viewport min-width` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Immersive Layout/Viewport max-width` | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Immersive Layout/Sidebar View width` | 0 | 64 | 64 | 240 | 320 | 320 | 320 |
| `Immersive Layout/Sidebar min-width` | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} |
| `Immersive Layout/SidebarView min-width` | 0 | 64 | 64 | 64 | 64 | 64 | 64 |
| `Immersive Layout/Sidebar View max-width` | 0 | 64 | 360 | 360 | 360 | 360 | 360 |
| `Immersive Layout/Sidebar max-width` | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} |
| `Immersive Layout/Content View width` | 320 | 320 | 320 | 360 | 360 | 400 | 560 |
| `Immersive Layout/Content View min-width` | 320 | 320 | 320 | 320 | 320 | 320 | 320 |
| `Immersive Layout/Content min-width` | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} |
| `Immersive Layout/Content View max-width` | 499 | 987 | 1079 | 1271 | 1439 | 1440 | 1440 |
| `Immersive Layout/Content max-width` | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} |
| `Immersive Layout/Inspector View width` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Immersive Layout/Inspector View min-width` | 320 | 436 | 320 | 320 | 320 | 320 | 320 |
| `Immersive Layout/Inspector min-width` | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} |
| `Immersive Layout/Inspector View max-width` | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |
| `Immersive Layout/Inspector max-width` | 499 | 980 | 980 | 980 | 980 | 980 | 980 |
| `Immersive Layout/Breakpoint` | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |
| `Multi-column Layout/Gutter` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Multi-column Layout/End margins` | 16 | 16 | 16 | 16 | 16 | 24 | 24 |
| `Multi-column Layout/Columns` | 4 | 8 | 12 | 12 | 12 | 12 | 12 |
| `Multi-column Layout/Viewport size` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Multi-column Layout/Viewport min-width` | 320 | 500 | 988 | 1080 | 1272 | 1440 | 1920 |
| `Multi-column Layout/Viewport max-width` | 499 | 987 | 1079 | 1271 | 1439 | 1919 | 3840 |
| `Multi-column Layout/Sidebar View width` | 0 | 64 | 64 | 240 | 320 | 320 | 320 |
| `Multi-column Layout/Sidebar min-width` | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} | {Sidebar View min-width} |
| `Multi-column Layout/Sidebar View min-width` | 0 | 64 | 64 | 64 | 64 | 64 | 64 |
| `Multi-column Layout/Sidebar View max-width` | 0 | 64 | 360 | 360 | 360 | 360 | 360 |
| `Multi-column Layout/Sidebar max-width` | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} | {Sidebar View max-width} |
| `Multi-column Layout/Content View width` | 320 | 320 | 320 | 360 | 360 | 400 | 560 |
| `Multi-column Layout/Content View min-width` | 320 | 320 | 320 | 320 | 320 | 320 | 320 |
| `Multi-column Layout/Content min-width` | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} | {Content View min-width} |
| `Multi-column Layout/Content View max-width` | 499 | 640 | 640 | 640 | 640 | 640 | 640 |
| `Multi-column Layout/Content max-width` | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} | {Content View max-width} |
| `Multi-column Layout/Inspector View width` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `Multi-column Layout/Inspector View min-width` | 320 | 436 | 320 | 320 | 320 | 320 | 320 |
| `Multi-column Layout/Inspector min-width` | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} | {Inspector View min-width} |
| `Multi-column Layout/Inspector View max-width` | 499 | 987 | 1079 | 1271 | 1439 | 3840 | 3840 |
| `Multi-column Layout/Inspector max-width` | 499 | 980 | 980 | 980 | 980 | 980 | 980 |
| `Multi-column Layout/Breakpoint` | SM (320px) | MD (500px) | LG (988px) | XL (1080px) | XXL (1272px) | Max (1440px) | Max (1440px) |
| `Modal/Extra Small/Width` | 320 | 500 | 360 | 360 | 360 | 360 | 360 |
| `Modal/Small/Width` | 320 | 500 | 480 | 480 | 480 | 480 | 480 |
| `Modal/Medium/Width` | 320 | 500 | 600 | 600 | 600 | 600 | 600 |
| `Modal/Large/Width` | 320 | 500 | 720 | 720 | 720 | 720 | 720 |

## Layout

| Variable | simple_layout | detailed_layout | content_layout | immersive_layout | multicolumn_layout |
|---|---|---|---|---|---|
| `Gutter` | {Simple Layout.Gutter} | {Detailed Layout.Gutter} | {Content Layout.Gutter} | {Immersive Layout.Gutter} | {Multi-column Layout.Gutter} |
| `End margins` | {Simple Layout.End margins} | {Detailed Layout.End margins} | {Content Layout.End margins} | {Immersive Layout.End margins} | {Multi-column Layout.End margins} |
| `Columns` | {Simple Layout.Columns} | {Detailed Layout.Columns} | {Content Layout.Columns} | {Immersive Layout.Columns} | {Multi-column Layout.Columns} |
| `Viewport size` | {Simple Layout.Viewport size} | {Detailed Layout.Viewport size} | {Content Layout.Viewport size} | {Immersive Layout.Viewport size} | {Multi-column Layout.Viewport size} |
| `Viewport min-width` | {Simple Layout.Viewport min-width} | {Detailed Layout.Viewport min-width} | {Content Layout.Viewport min-width} | {Immersive Layout.Viewport min-width} | {Multi-column Layout.Viewport min-width} |
| `Viewport max-width` | {Simple Layout.Viewport max-width} | {Detailed Layout.Viewport max-width} | {Content Layout.Viewport max-width} | {Immersive Layout.Viewport max-width} | {Multi-column Layout.Viewport max-width} |
| `Sidebar View width` | {Simple Layout.Sidebar View width} | {Detailed Layout.Sidebar View width} | {Content Layout.Sidebar View width} | {Immersive Layout.Sidebar View width} | {Multi-column Layout.Sidebar View width} |
| `Sidebar View min-width` | {Simple Layout.SidebarView min-width} | {Detailed Layout.SidebarView min-width} | {Content Layout.SidebarView min-width} | {Immersive Layout.SidebarView min-width} | {Multi-column Layout.Sidebar View min-width} |
| `Sidebar min-width` | {Simple Layout.Sidebar min-width} | {Detailed Layout.Sidebar min-width} | {Content Layout.Sidebar min-width} | {Immersive Layout.Sidebar min-width} | {Multi-column Layout.Sidebar min-width} |
| `Sidebar View max-width` | {Simple Layout.Sidebar View max-width} | {Detailed Layout.Sidebar View max-width} | {Content Layout.Sidebar View max-width} | {Immersive Layout.Sidebar View max-width} | {Multi-column Layout.Sidebar View max-width} |
| `Sidebar max-width` | {Simple Layout.Sidebar max-width} | {Detailed Layout.Sidebar View max-width} | {Content Layout.Sidebar max-width} | {Immersive Layout.Sidebar max-width} | {Multi-column Layout.Sidebar max-width} |
| `Content View width` | {Simple Layout.Content View width} | {Detailed Layout.Content View width} | {Content Layout.Content View width} | {Immersive Layout.Content View width} | {Multi-column Layout.Content View width} |
| `Content View min-width` | {Simple Layout.Content View min-width} | {Detailed Layout.Content View min-width} | {Content Layout.Content View min-width} | {Immersive Layout.Content View min-width} | {Multi-column Layout.Content View min-width} |
| `Content min-width` | {Simple Layout.Content min-width} | {Detailed Layout.Content min-width} | {Content Layout.Content min-width} | {Immersive Layout.Content min-width} | {Multi-column Layout.Content min-width} |
| `Content View max-width` | {Simple Layout.Content View max-width} | {Detailed Layout.Content View max-width} | {Content Layout.Content View max-width} | {Immersive Layout.Content View max-width} | {Multi-column Layout.Content View max-width} |
| `Content max-width` | {Simple Layout.Content max-width} | {Detailed Layout.Content max-width} | {Content Layout.Content max-width} | {Immersive Layout.Content max-width} | {Multi-column Layout.Content max-width} |
| `Inspector View width` | {Simple Layout.Inspector View width} | {Detailed Layout.Inspector View width} | {Content Layout.Inspector View width} | {Immersive Layout.Inspector View width} | {Multi-column Layout.Inspector View width} |
| `Inspector View min-width` | {Simple Layout.Inspector View min-width} | {Detailed Layout.Inspector View min-width} | {Content Layout.Inspector View min-width} | {Immersive Layout.Inspector View min-width} | {Multi-column Layout.Inspector View min-width} |
| `Inspector min-width` | {Simple Layout.Inspector min-width} | {Detailed Layout.Inspector min-width} | {Content Layout.Inspector min-width} | {Immersive Layout.Inspector min-width} | {Multi-column Layout.Inspector min-width} |
| `Inspector View max-width` | {Simple Layout.Inspector View max-width} | {Detailed Layout.Inspector View max-width} | {Content Layout.Inspector View max-width} | {Immersive Layout.Inspector View max-width} | {Multi-column Layout.Inspector View max-width} |
| `Inspector max-width` | {Simple Layout.Inspector max-width} | {Detailed Layout.Inspector max-width} | {Content Layout.Inspector max-width} | {Immersive Layout.Inspector max-width} | {Multi-column Layout.Inspector max-width} |
| `Breakpoint` | {Simple Layout.Breakpoint} | {Detailed Layout.Breakpoint} | {Content Layout.Breakpoint} | {Immersive Layout.Breakpoint} | {Multi-column Layout.Breakpoint} |
| `Readable max-width` | 700 | 980 | 960 | 980 | 980 |

## Safe area

| Variable | none | landscape | duo_landscape |
|---|---|---|---|
| `Safe area left` | 0 | 62 | 16 |
| `Safe area right` | 0 | 62 | 16 |

## Presentation

| Variable | full_screen | window |
|---|---|---|
| `Window inset top` | 0 | 10 |
| `Sidebar inset` | 0 | 8 |
| `Sidebar radius` | 0 | 34 |
