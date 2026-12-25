# Motion

How long a movement takes, how it eases, and what it becomes with reduced motion.

- **Motion tokens** are Carbon's six durations with its three productive easings. A spec writes them as `<duration> · <easing>`, e.g. `moderate-01 · standard`.

  | Duration | Android + web | Used for |
  | --- | --- | --- |
  | `fast-01` | 70 ms | a state change in place: press, hover, selected, a toggle's thumb, a field's stroke |
  | `fast-02` | 110 ms | a fade, a crossfade, a small surface leaving |
  | `moderate-01` | 150 ms | a small expansion: an accordion row, a progress step filling |
  | `moderate-02` | 240 ms | a small surface arriving: Snackbar, Toggletip, Alert and Menu |
  | `slow-01` | 400 ms | a large surface arriving: Sheet and Action Sheet |
  | `slow-02` | 700 ms | a scrim dimming in behind a sheet or dialog |

  | Easing | Curve (Android + web) | Used for |
  | --- | --- | --- |
  | `standard` | `cubic-bezier(0.2, 0, 0.38, 0.9)` | something that changes and stays on screen |
  | `entrance` | `cubic-bezier(0, 0, 0.38, 0.9)` | something arriving |
  | `exit` | `cubic-bezier(0.2, 0, 1, 0.9)` | something leaving |

  A surface that moves also names its **Movement** after the token, from Carbon's motion surfaces (`@carbon/motion@11.56.0`, `tokens/surfaces.tokens.json`), e.g. `moderate-02 · entrance · scale-in`. A change that stays in place (a state change, a fade, a scrim) names none.

  | Movement | Amount | Used for |
  | --- | --- | --- |
  | `scale-in` | scale 0.96 → 1, with opacity | a small surface opening from its anchor: Toggletip, Menu and Alert |
  | `slide-full` | the surface's own height, from the edge it is anchored to | a surface that comes in from an edge: Snackbar, Sheet and Action Sheet |
  | `expand` | height 0 → its content, with opacity | content opening in place: Accordion |

  - Leaving runs the same Movement in reverse.
  - Leaving takes the `exit` easing and the next shorter duration than the arrival: a `moderate-02` arrival leaves in `moderate-01`. A scrim fades out with the surface.
  - Carbon's expressive curves and `.bouncy` are not used in Core.
- **Reduced-motion form** (Reduce Motion, Android's remove animations, web's `prefers-reduced-motion`):
  - movement (a Movement, a thumb's travel, a selection sliding) becomes a `fast-02 · standard` crossfade, or no animation where the change is small.
  - colour and opacity changes may stay.
  - Skeleton stops shimmering and shows its static shape; Loading keeps turning.
