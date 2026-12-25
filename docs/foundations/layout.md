# Layout and breakpoints

The breakpoints on the web, and which parts of a screen each one shows.

## Width class

Regular width starts where a template hides Bottom Navigation; below it is Compact width, which shows it.

| Platform | Compact width | Regular width |
| --- | --- | --- |
| Web | SM 320 – 499 | MD 500 and up (Sidebar 64 from MD, wider from XL) |

## Layouts

Five layouts, one web section each. A layout says which Areas the screen uses and how wide each is per breakpoint.

| Breakpoint | Simple | Content | Detailed | Multi-column | Immersive |
| --- | --- | --- | --- | --- | --- |
| SM 320 · 499 | Content + BottomNav | Content + BottomNav | Inspector only | Content 2000 + BottomNav | Content + BottomNav |
| MD 500 · 987 | Sidebar 64 · Content | Sidebar 64 · Content | Sidebar 64 · Content · Inspector (Content and Inspector share the rest, 218 each at 500) | Sidebar 64 · Content 2000 | Content |
| LG 988 · 1079 | Sidebar 64 · Content | Sidebar 64 · Content · Inspector 360 | Sidebar 64 · Content 360 · Inspector | Sidebar 64 · Content 2000 | Content |
| XL 1080 · 1271 | Sidebar 240 · Content | Sidebar 240 · Content · Inspector 360 | Sidebar 240 · Content 360 · Inspector | Sidebar 240 · Content 2240 | Content |
| XXL 1272 · 1439 | Sidebar 320 · Content | Sidebar 320 · Content · Inspector 360 | Sidebar 320 · Content 360 · Inspector | Sidebar 320 · Content 2240 | Content |
| XXXL 1440 | Sidebar 320 · Content | Sidebar 320 · Content · Inspector 400 | Sidebar 360 · Content 400 · Inspector | Sidebar 320 · Content 2520 | Content |
| Max 1920 · 2560 · 3840 | Sidebar 320 · Content | Sidebar 320 · Content · Inspector 560 | Sidebar 360 · Content 560 · Inspector | Sidebar 320 · Content 3480 | Content, max 1440 |

- **Simple**: one page. **Content**: a list in Content, its detail in Inspector from LG. **Detailed**: the detail is the main page (Inspector), its list joins from LG. **Multi-column**: Content scrolls sideways (a board or wide table). **Immersive**: no navigation from MD (a flow, a full-screen chart).
- **Readable width**: the `Content` and `Inspector` columns stop at `Layout/Readable max-width`: Simple 700, Content 960 and Detailed 980. Their View centres them, so a wider screen shows an empty band each side. Immersive and Multi-column's board have none.
