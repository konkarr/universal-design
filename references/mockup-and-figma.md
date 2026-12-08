# Mockup and Figma

Load this file when the mockup or the Figma spec is being made.
The order is fixed: sketch, then a clickable mockup to test, then a
Figma-ready spec, then code. Never skip a step to get to code faster.

## Step 1 — Sketch

Draw the flow before drawing the screens.

- One sketch per screen, on paper or in a text wireframe: boxes for
  the sections, one line per piece of copy, the primary action marked.
- A text wireframe is enough: list the sections top to bottom, with
  the real heading and the real primary action for each screen.
- Sketch the flow, not just the screens: what the user taps, what
  changes, what the next screen shows. If a tap leads nowhere, the
  flow is incomplete.
- Use the real copy and the real field names from the brief or the
  backend. Placeholder text hides problems the real copy would show.

## Step 2 — Clickable mockup

Build the mockup in the browser so the flow can be tested, before any
production code.

- Real screens, real copy, real data. Use the data the backend
  already returns, or the real content the user supplied. Never fill
  a screen with invented features, prices, testimonials or data to
  make it look complete.
- Every screen reachable from the flow is in the mockup, including
  the states the backend already has: empty, loading, error, success.
  A flow that only shows the happy path has not been tested.
- Every control does something: buttons navigate or change state,
  forms show what happens on submit, errors show where they appear.
  A button that does nothing is a lie the test cannot catch.
- Test the flow by using it: complete the one job end to end, then
  the second most common job. Note what felt slow, confusing or
  missing, and fix the mockup — not the production code, which does
  not exist yet.
- The mockup is throwaway. It proves the flow; it is not the product.
  Do not polish its code, and do not ship it as the product.

## Step 3 — Figma-ready spec

Only after the mockup is tested and the flow feels right, write the
spec a designer can build in Figma without guessing.

- **Frames at real sizes.** One frame per screen, at the size it will
  actually be used at — the phone, tablet or desktop width the user
  has, not a generic canvas. List the frame size on every frame.
- **Tokens.** The exact values from the design system or the tokens
  reference: spacing scale, color values, type sizes and weights,
  radii. A value the spec does not name gets guessed.
- **Components and variants.** Every repeated piece named once, with
  its variants listed: button (primary, secondary, disabled),
  input (empty, filled, error), card, badge, and the states each one
  has. If two screens show the same piece differently, say which one
  is right.
- **Spacing.** The exact spacing between sections and inside
  components, on the 4px grid. Do not write "some space" — write the
  number.
- **States.** Every screen in its states: empty, loading, error,
  success, and the states of its interactive pieces (hover, focus,
  disabled, selected). A spec with only the success state is
  unfinished.
- **Handoff notes.** One line per screen saying what the developer
  needs to know that the frame does not show: which data comes from
  which source, what happens on each action, what is out of scope.
  Notes answer questions; they do not repeat what the frame shows.

## Step 4 — Code

Only after the mockup is tested and the Figma spec is agreed, write
production code. Layout first, then copy, then details. If testing
the mockup or agreeing the spec changes the flow, change the mockup
and the spec first, then the code.

## What this skill does not do

This skill gives a Figma spec. It does not create a live Figma file.
Never claim a Figma file was created, linked or shared. Hand over the
spec and say plainly that the designer builds the file from it.
