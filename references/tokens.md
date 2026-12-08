# Tokens

Load this file when choosing exact spacing, color, type or radii
values. These are the only values to use; a value not listed here is
a one-off, and a one-off needs a reason written down. Pick one neutral
ramp for the product and use it everywhere — never mix ramps.

## Spacing

One scale, on a 4px grid. Every gap, padding and margin is a step on
the scale, never a value between steps.

| Token | Value | Use |
| --- | --- | --- |
| `space-1` | 4px | Tight gaps inside a control, icon to label |
| `space-2` | 8px | Gaps between related items, small padding |
| `space-3` | 12px | Gaps between items in a group |
| `space-4` | 16px | Default gap, card padding, section rhythm |
| `space-6` | 24px | Gap between groups, larger card padding |
| `space-8` | 32px | Gap between sections |
| `space-12` | 48px | Major section separation |
| `space-16` | 64px | Page-level separation, hero spacing |

Do not use 20px, 28px, 36px or any other in-between value. If two
steps both look wrong, the layout is wrong, not the scale.

## Color

### Neutral ramps

One ramp per product. Graphite and warm are light ramps; ink is the
dark ramp. Each ramp has five steps: surface, muted surface, border,
secondary text, primary text.

**Graphite** (cool, for technical and data-heavy products):

| Step | Value | Contrast on surface |
| --- | --- | --- |
| surface | `#FFFFFF` | — |
| surface-muted | `#F4F4F5` | — |
| border | `#E4E4E7` | — |
| text-secondary | `#52525B` | 7.7:1 |
| text-primary | `#18181B` | 17.7:1 |

**Warm** (for editorial, learning and consumer products):

| Step | Value | Contrast on surface |
| --- | --- | --- |
| surface | `#FFFFFF` | — |
| surface-muted | `#FAF7F2` | — |
| border | `#E8E2D9` | — |
| text-secondary | `#57534A` | 7.7:1 |
| text-primary | `#1C1917` | 17.5:1 |

**Ink** (dark surfaces; text roles reverse onto the dark ground):

| Step | Value | Contrast on surface |
| --- | --- | --- |
| surface | `#0F1115` | — |
| surface-muted | `#171A21` | — |
| border | `#2A2F3A` | — |
| text-secondary | `#9AA3B2` | 7.4:1 |
| text-primary | `#F2F4F7` | 17.2:1 |

Text roles are the only text colors. Never set a text color from
outside the ramp. Borders use the ramp border step only; a border
that needs to be darker is a design problem, not a new token.

### Accent

One accent, used for the primary action and for links. No second
accent.

| Token | Value |
| --- | --- |
| `accent` | `#1D4ED8` |

Contrast, verified against WCAG: accent text on a white surface is
6.7:1; white text on a filled accent is 6.7:1. Both pass 4.5:1, so
the accent works as link text and as a filled button. Never lighten
the accent for text — a lighter blue fails contrast. Never use the
accent for large fills or backgrounds; it marks the one action that
matters on the screen.

### Semantic colors

Use the semantic colors the product already has (success, error,
warning) only where a backend state needs them. They are not extra
accents: they never mark a primary action, and they never appear in
a combination that adds a second accent to the screen. Name each
semantic color once and record its value from the product; the skill
sets no semantic values of its own.

## Type

Three text roles, one size and one line height each. The scale below
is the full set of sizes; a screen uses the role sizes, not a free
pick from the scale.

| Role | Size / line height | Weight |
| --- | --- | --- |
| Heading | 24px / 32px | 500 |
| Body | 16px / 24px | 400 |
| Secondary | 14px / 20px | 400 |

Scale for larger headings, used sparingly and only when the screen
mode needs it: 32px / 40px, then 40px / 48px. Small text never goes
below 12px / 16px, and 12px is for labels and metadata only, never
for body copy.

Weights: 400 for body and secondary text, 500 for headings and
emphasis. 600 is rare — one element per screen at most, and only
where a heading must carry the whole screen. Never use 700 or above;
if a heading needs more weight to be seen, the hierarchy is wrong.

Letter-spacing is 0 everywhere. Never add tracking to labels,
headings or buttons. (Arabic text: see `rtl.md` — zero
letter-spacing is absolute there.)

## Radii

Two or three values at most per product: one for small controls, one for
cards, one for large surfaces if the product needs it. Pick from 4, 8, 12 or 16px.

Nested radii follow one rule: **inner radius = outer radius −
padding, minimum 4px.** A card with a 16px outer radius and 8px
padding holds content with an 8px radius. A card with a 12px outer
radius and 8px padding holds content with a 4px radius. If the
subtraction gives less than 4px, the padding is too large for the
radius — change the padding, not the rule. Never set an inner radius
by eye.

## Icons

Icon values live in `references/icons-and-identity.md` and derive
from the logo: one stroke weight from the mark, sizes 16/20/24px
only, `currentColor` for colour, corner treatment from the mark's
geometry. The accent token is the icon colour only where the icon
marks the primary action or a selected state; all other icons use
a text role from the ramp.

## Motion

One easing curve for everything: `cubic-bezier(0.2, 0, 0, 1)`
(ease-out). Durations: 120ms for small state changes (hover, focus),
200ms for most transitions (open, close, move), 300ms maximum for
large transitions (page-level, panel slides). Nothing runs longer
than 300ms.

No looping motion, no pulsing, no bouncing, no spring easing.
Motion shows a state change that already happened; it never draws
attention to itself, and it never runs without a user action or a
state change behind it.
