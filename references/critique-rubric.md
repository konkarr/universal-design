# Critique rubric

Load this file when scoring a design or ranking what is wrong with
it. Score each dimension that applies; a dimension that does not
apply to the screen is skipped, never scored as good by default.
Give a score per dimension — 2 good, 1 weak, 0 failing — and rank
the fixes by impact, highest first.

## How to rank a fix

Rank by what the failure costs the user, in this order:

1. **Blocks** — the user cannot complete the job, read the content,
   or tell what to do next. Fix first.
2. **Misleads** — the user can proceed but will misunderstand the
   product, the price, or the state. Fix second.
3. **Erodes trust** — the design looks careless, generic or
   dishonest, and the user believes the product less. Fix third.
4. **Polish** — the design works and is believed, but a detail is
   uneven or unconsidered. Fix last.

A 0 in a blocking dimension outranks a 0 in a polish dimension,
however visible the polish issue is. A fix without an exact value —
spacing, color, type size, copy wording — is not a fix; go back and
supply the value from `tokens.md`.

## Hierarchy

- **Good:** one thing on the screen is clearly first, one thing is
  second, everything else is quiet. The primary action is found
  without reading.
- **Failure:** everything competes at the same size and weight; two
  buttons, three headings or four colors all shout at once; the
  primary action hides among equals.
- **Rank:** blocking when the user cannot tell what to do first;
  otherwise erodes trust. Fix by removing emphasis, not adding it:
  demote everything except the one first thing.

## Spacing

- **Good:** every gap is a step on the 4px scale in `tokens.md`;
  related items sit close, unrelated groups sit far apart; the
  rhythm is the same across screens.
- **Failure:** gaps of 5px, 10px, 20px or 28px; equal gaps between
  related and unrelated items; one screen padded 16px and the next
  24px for no reason.
- **Rank:** blocking when unrelated items read as one group, or
  related items read as separate; otherwise polish. Fix by snapping
  every gap to the scale, in the spacing pass before any other pass.

## Color

- **Good:** one tinted neutral ramp, one accent, three text roles;
  the accent appears only on the primary action and links; nothing
  else on the screen competes with it.
- **Failure:** gradient backgrounds, glowing blobs, gradient text, a
  second accent, rainbow badges, color used as decoration, or text
  that fails 4.5:1 contrast.
- **Rank:** blocking when contrast fails or color is the only thing
  carrying meaning; erodes trust when the palette looks generic or
  decorative. Fix by deleting color first, then re-adding the single
  accent where the action is.

## Type

- **Good:** three roles only (heading, body, secondary), sizes and
  weights from `tokens.md`; 400 for body, 500 for headings, 600 at
  most once per screen; line height gives the text room to breathe.
- **Failure:** four or more sizes on one screen, bold text
  everywhere, 700-weight headings, uppercase tracked labels, tiny
  body copy, or a different font per section.
- **Rank:** blocking when body copy is unreadable at the shipping
  size; otherwise erodes trust. Fix by collapsing sizes to the three
  roles and removing weight before adding any.

## Copy

- **Good:** real copy about this product, in sentence case, saying
  what the thing does and what happens next; numbers, prices and
  claims that are true and checkable.
- **Failure:** hype words ("amazing", "revolutionary", "best"),
  invented features, prices, testimonials or data used to fill a
  layout, placeholder text, or a headline that would fit any product.
- **Rank:** misleads when a claim is invented or a price is wrong —
  fix before anything visual. Erodes trust when the copy is generic;
  run the template test: swap the product name — if the copy still
  fits, push the direction harder.

## Layout

- **Good:** one mode per screen (Persuade, Operate, Read or
  Experience); the layout follows the mode; the most-scanned data
  is where the eye lands first; related controls sit together.
- **Failure:** a dashboard that reads like a landing page, a reading
  page broken into cards, the primary action below content the user
  never reads, or a grid that changes column count for no reason.
- **Rank:** blocking when the layout hides the job or the action;
  otherwise erodes trust. Fix by choosing the mode first, then
  moving blocks to serve it — never by restyling in place.

## Details

- **Good:** borders, dividers, icons and states are consistent and
  quiet; every state (empty, loading, error, success, disabled) has
  a defined look; nothing decorative is left unexplained.
- **Failure:** "New" badges, emoji labels, pulsing elements,
  inconsistent dividers, a disabled button with no reason given, an
  empty state that is just blank space.
- **Rank:** erodes trust in most cases; blocking when a missing
  state leaves the user not knowing whether the product worked.
  Fix by deleting the decorative detail; a detail that survives
  deletion is the one to keep.

## Visuals

- **Good:** one image or visual per bright moment, real and specific
  to the product; empty states and onboarding earn their image; the
  rest of the screen is quiet chrome.
- **Failure:** stock imagery that could belong to any product, a hero
  image on a screen whose job is operating, decorative illustrations
  on every card, or an image that contradicts the copy.
- **Rank:** erodes trust when generic; misleads when the image
  promises something the product does not do. Fix by removing the
  image — a screen that still works without it never needed it.

## Motion

- **Good:** one easing curve, 120–300ms, motion only on a state
  change the user caused or needs to see; nothing moves on its own.
- **Failure:** looping or pulsing animation, bouncy or spring
  easing, transitions over 300ms, motion that plays on load to show
  off, or movement that distracts from reading.
- **Rank:** blocking when motion hides content or makes the user
  wait; otherwise erodes trust. Fix by deleting the motion; keep
  only the transitions that show a state change.

## Accessibility

- **Good:** text contrast 4.5:1 or better, focus always visible,
  keyboard reaches every action in a sensible order, meaning is
  never carried by color alone, and text scales without breaking
  the layout.
- **Failure:** low-contrast secondary text, invisible focus,
  color-only status, a control reachable only by pointer, or text
  that clips when enlarged.
- **Rank:** blocking — accessibility failures are never polish.
  Fix before visual work, and re-check after every later pass.

## Responsive

- **Good:** at the shipping size the first screen reads as a whole;
  on mobile, content stacks in reading order, nothing overlaps, no
  horizontal scroll, and the primary action stays reachable.
- **Failure:** a desktop layout squeezed onto a phone, overlapping
  text, clipped buttons, horizontal scrolling, or a primary action
  that falls below three screens of content.
- **Rank:** blocking at any size the design will actually be used
  at. Fix by stacking in reading order and re-checking at the real
  size — never by shrinking the desktop layout.

## RTL

- **Good:** real RTL layout with logical properties, mirrored
  layout, flipped directional icons, one digit system, zero
  letter-spacing on Arabic, and mixed-language text isolated so it
  cannot reorder its neighbours.
- **Failure:** English letter-spacing kept on Arabic text, mixed
  digit systems on one screen, unflipped back/forward arrows,
  physical left/right positioning that breaks the mirror, or
  English text that drags Arabic words out of order.
- **Rank:** blocking — an Arabic screen with these failures is not
  a finished screen. See `rtl.md` for the rules and the RTL test.
