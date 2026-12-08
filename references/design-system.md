# Design system

Load this file when the request is about tokens, components or reuse
across screens. This is the system side of system architecture; the
software side lives in `references/system-architecture.md`.

## Tokens

Tokens are the named values every screen shares. Name them once, use
the names everywhere, never repeat a raw value in a component.

- **Spacing** — one scale on the 4px grid (4, 8, 12, 16, 24, 32, 48,
  64). Every gap and padding is a step on the scale, never a value
  between steps.
- **Color** — one tinted neutral ramp, one accent, and the semantic
  colors the product already uses (success, error, warning) where the
  backend's states need them. Each color has one name and one value.
  No second accent, no second ramp.
- **Type** — three text roles: heading, body, and secondary. Each
  role has one size, one weight and one line height. If a screen needs
  a fourth role, say why; otherwise it is a one-off, not a token.
- **Radii** — two or three values at most: one for small controls,
  one for cards, one for large surfaces if the product needs it.
- **Naming** — names describe the role, not the value: `accent`,
  not `blue`; `space-large`, not `24px`. A value that changes keeps
  its name.

## Components

A component is a piece used on more than one screen, with one name
and one behaviour everywhere it appears.

- Name each component once: button, input, card, badge, table, modal,
  and whatever the product actually repeats. A piece used once is
  not a component — it is part of its screen.
- Each component lists its purpose in one line: what it is for, and
  what it is never used for. A button that is also a link is two
  components sharing a look, not one component with two jobs.
- Components are built from tokens only. A component with a hardcoded
  color or spacing value is not part of the system yet.

## Naming

- Names are plain words for what the thing is: `primary-button`,
  `error-badge`, `data-table`. No abbreviations, no numbers, no
  reference to where it appears.
- One thing, one name. If two names describe the same piece, pick one
  and drop the other everywhere.
- Names stay stable when the look changes. Renaming a component
  because its color changed means the name described the value, not
  the role — fix the name.

## Variants

- A variant is a real, named difference in purpose: a primary button
  versus a secondary button, a success badge versus an error badge.
  List every variant of each component, and what each one is for.
- A variant is not a one-off tweak. If a screen needs a button that
  looks slightly different for no reason the system can name, that
  screen is drifting — fix the screen, do not add the variant.
- Keep the variant count small. Three variants that cover the real
  cases beat eight that cover imagined ones.

## States

Every component lists its states, and every state has a defined look:

- **Rest, hover, focus, disabled, selected** — where the component
  has them. A state with no defined look gets guessed.
- **Empty, loading, error, success** — for components that hold data.
  The empty state is a state, not a missing component.
- Focus is always visible, and contrast meets the accessibility bar
  in every state — including disabled, where the text must still be
  readable enough to know what is disabled and why.

## Density

- Pick one density for the product: comfortable or compact. Say which
  one, and why — who uses it, and how much they scan at once.
- Density is set by the tokens, not per screen: one spacing scale,
  one type scale, applied everywhere. A dense table on a comfortable
  page is not a density choice, it is an inconsistency.
- If two parts of the product genuinely need different densities — a
  data-heavy list versus a reading page — name both, say where each
  applies, and keep each one consistent inside its area.

## Extracting a system from an existing screen

Do not invent a new brand. The system comes from what is already
there.

1. Read the existing screens and list what repeats: the colors that
   actually appear, the spacing values actually used, the type sizes
   actually set, the pieces that appear on more than one screen.
2. Keep the most-used value in each case and name it the token. The
   value used on eight screens beats the value used on one.
3. Where two values are close, pick one and change the other screen
   to match. Where a value appears once and for no reason, drop it.
4. Name components after the pieces that already repeat. Do not add a
   component the screens do not have, and do not redesign the look
   while extracting — extraction records what is there; improving it
   is a separate step, done in Improve.
5. Write down what was dropped and what was unified, in one list, so
   the change is visible and reversible. A silent cleanup is a
   redesign nobody agreed to.
