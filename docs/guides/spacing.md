# Spacing, sizing and radius

How to use v3's scales in a product. Values: [Scale & Layout tokens](../tokens/scale.md).

## Spacing

Padding, and the gap between things. 14 steps, Carbon's names:

| Token | px | Token | px |
|---|---|---|---|
| `spacing-00` | 0 | `spacing-07` | 32 |
| `spacing-01` | 2 | `spacing-08` | 40 |
| `spacing-02` | 4 | `spacing-09` | 48 |
| `spacing-03` | 8 | `spacing-10` | 64 |
| `spacing-04` | 12 | `spacing-11` | 80 |
| `spacing-05` | 16 | `spacing-12` | 96 |
| `spacing-06` | 24 | `spacing-13` | 160 |

## Sizing

Sizing is by role, not by number.

| Token | px | For |
|---|---|---|
| `control-xsmall` | 28 | An XSmall control's height |
| `control-small` | 36 | Small |
| `control-medium` | 48 | Medium |
| `control-large` | 56 | Large |
| `control-xlarge` | 64 | XLarge, icon buttons only |
| `hit-target` | 48 | The least area that takes a tap, however small the control looks |

A control's height is a minimum: it grows with its text.

## Radius

`radius-0` to `radius-4xl` (0, 4, 8, 12, 16, 24, 32, 40, 48) and `radius-round`. A shape nested in a rounded one takes the outer radius minus the gap between them.
