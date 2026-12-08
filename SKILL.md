---
name: universal-design
description: "Use when building a new interface, improving an existing design, auditing UI/UX, or planning the structure of a product, website, app or dashboard, in any stack or language."
---

## Overview

One skill for the whole design job: build a new interface, improve an
existing one, audit it, or plan the structure behind it, in any stack or
language. It routes the request to the right mode, carries one quality
bar, and loads detailed guidance only when the task needs it.

Design from the product, not from a template. One idea, one bright
moment, quiet chrome, real copy, verified by looking.

## When to use

- A new screen, page, app, dashboard, landing page or flow needs
  designing from scratch.
- An existing design looks generic, bland, inconsistent, or like every
  other AI-made screen, and needs raising in quality.
- A design needs a judgement: what is wrong, how bad, and what to fix
  first — without editing it.
- The structure behind the screens needs planning: product structure,
  data model, APIs, states, scale, or a design system.
- A quick frontend built to test a backend needs improving without
  breaking its API contracts or inventing features.
- An icon set is needed for a product, derived from its logo and
  identity — not a generic pack.

## When not to use

- Writing backend code, database migrations, or API implementations.
- Generating a brand identity from scratch.
- Image generation by default — images only for a hero, empty state or
  onboarding moment, and only when the brief needs one.
- Teaching a language, framework or testing beyond what a design
  decision needs.
- Building a Figma plugin — this skill gives a Figma-ready spec, never
  a live Figma file.

## Mode router

Pick the first mode whose condition matches, in this order:

1. **Build** — no design exists yet, or the look is being replaced.
2. **Improve** — a design exists and looks AI-made, bland or
   inconsistent.
3. **Audit** — a design exists and the user wants a judgement, not
   an edit.
4. **System architecture** — the request is mainly about structure,
   data or scale, not screens; then continue in Build or Improve.

When the brief is missing, ask only the questions whose answers change
what gets built. Load `references/workflow.md` when the brief is thin,
contradictory, or the next step is unclear.

## Build

1. Read the logo and identity first when they exist, then the
   features and backend: the logo file, its colours, its geometry
   and its character decide the tokens, the direction and the icon
   style. Load `references/icons-and-identity.md` when a logo or
   identity exists, or when the work needs an icon set. When there
   is no logo, say so in one line and derive from the features
   instead. Then read the feature list,
   API routes, entities and fields, roles, main actions, and the data
   that matters most. Load `references/feature-to-design.md` when a
   backend, feature list or API exists and no design direction does.
2. From those facts infer who the user is, the one job they do most,
   the primary action, the data they scan versus the data they edit,
   and the states the backend already has (empty, loading, error,
   success). If the backend is ambiguous about the user or the main
   job, state the inference in one line with its evidence and ask one question.
3. Agree the brief: audience, the one job, the one bright moment,
   constraints, and what is out of scope.
4. Pick the mode of the screen: Persuade, Operate, Read, or
   Experience. One screen, one mode.
5. Write the direction in five lines: product, character, world,
   moments, signature. Write it before any code.
6. Sketch, then a clickable mockup with the real screens, real copy
   and real data, so the flow can be tested before any production
   code. Load `references/mockup-and-figma.md` when the mockup or the
   Figma spec is being made.
7. When the flow feels right, write a Figma-ready spec: frames at real
   sizes, tokens, components and variants, spacing, states and
   handoff notes, so a designer can build it in Figma without
   guessing and a developer can build from it after. This skill gives
   the spec; it never claims it created a live Figma file.
8. Only then write code. Layout first, then copy, then details.
9. Verify before handover — see Quality floor.

Load `references/tokens.md` when choosing exact spacing, color, type
or radii values. Load `references/rtl.md` when the interface is Arabic
or bilingual.

## Improve

1. Read the features and backend first when they exist, as in Build
   step 1. Load `references/feature-to-design.md` when a backend,
   feature list or API exists.
2. Infer the direction from the product, as in Build step 2: who the
   user is, the one job they do most, the primary action. Do not
   invent features, claims, prices, testimonials or data to fill a
   layout. Do not rename fields, change behaviour, or break API
   contracts.
3. Look first. Audit the existing design against the signs of
   AI-made UI: gradient backgrounds, glowing blobs, gradient text,
   emoji labels, "New" badges, pulsing elements, uppercase tracked
   labels, uneven spacing. Load `references/critique-rubric.md` when
   scoring or ranking what is wrong.
4. Set the direction in five lines (product, character, world,
   moments, signature) before editing anything.
5. Fix in passes, in this order: spacing, color, icons, copy, type,
   layout, details, visuals, motion. One pass at a time; do not
   rework a later pass while an earlier one is unfinished. Load
   `references/icons-and-identity.md` when the icons pass runs, or
   when a logo exists — icons derive from the logo, never from a
   generic pack.
6. Verify before handover — see Quality floor.

Load `references/tokens.md` when a pass needs exact values.
Load `references/rtl.md` when the interface is Arabic or bilingual.

## Audit

1. Score the design against the rubric. Load
   `references/critique-rubric.md` when scoring — hierarchy, spacing,
   color, type, copy, layout, details, visuals, motion,
   accessibility, responsive behaviour, and RTL where applicable.
2. Rank the fixes by impact, highest first.
3. Give exact values for the top fixes: spacing, color, type size,
   copy wording. A fix without a value is not a fix.
4. Do not edit the design unless asked. Hand back the score, the
   ranked fixes, and the exact values.
5. If asked to apply the fixes, continue in Improve.

## System architecture

Two sides, both in scope. Do the side the request needs; do both when
the request spans them.

- **Software architecture.** Product structure, screens and states,
  data model, APIs and boundaries, auth and roles where they change
  the UI, scale and failure cases, and a tradeoff table for the two
  or three real options. Decisions and interfaces, not code. Load
  `references/system-architecture.md` when the request is about
  structure, data, APIs or scale.
- **Design system.** Tokens, components, naming, variants, states,
  density, and how to extract a system from an existing screen
  without inventing a new brand. Load `references/design-system.md`
  when the request is about tokens, components or reuse across
  screens.

After the architecture is settled, continue in Build for new screens
or Improve for existing ones.

## Delegation

Reuse the specialist skills when they are present; work alone when
they are not.

- **Build and Audit delegate to Impeccable** when it is installed.
- **Improve delegates to Unslop** when it is installed.
- "Installed" means the skill appears in the model's available skills
  list for this session. Never check a filesystem path. If it is not
  listed, or the model is unsure, use this skill's own references and
  do not claim delegation happened.
- Fallback, one line per mode: Build without Impeccable — follow the
  Build steps above and load the matching references in this folder.
  Improve without Unslop — follow the Improve passes above and load
  the matching references in this folder. Audit without Impeccable —
  score against `references/critique-rubric.md` and rank the fixes
  yourself.
- Unslop is CC-BY-4.0 by Damir Sokolovsky; adapted Unslop material
  keeps that credit. Impeccable material is referenced by name, not
  copied.
- The no-invention rule and the Quality floor apply to delegated
  work too: run the handover check on the delegated output, and a
  delegate's "ship" verdict does not override a failed check.

## Quality floor

Run this before every handover. Load
`references/verification-checklist.md` when running the check.

- Spacing on a 4px grid; one tinted neutral ramp; one accent;
  three text roles; sentence case; real copy; real data.
- No invented features, claims, prices, testimonials or data.
- Accessible contrast and focus; responsive behaviour at the size
  the design will be used at.
- Look at the rendered result at the shipping size with a screenshot
  or browser tool, for every mode. That check is required, not
  optional. When no screenshot or browser tool is available, inspect
  the generated HTML/CSS against the checklist, run the structural
  checks, and say plainly in the handover that the visual check was
  not done — never claim it was looked at.
- The template test: swap the product name for another product. If
  the design still fits, push the direction harder.
- Arabic or bilingual work: real RTL layout with logical properties,
  mirrored layout, flipped directional icons, one digit system, and
  zero letter-spacing on Arabic. Load `references/rtl.md` when
  checking RTL.
- Icons: one system from the logo — one stroke weight, sizes 16/20/
  24, `currentColor` never a hardcoded hex, inventory matching the
  rendered icons one to one, directional icons flipped in RTL and
  non-directional ones never flipped.

## Common mistakes

- Looking like every other AI-made screen: gradient backgrounds,
  glowing blobs, gradient text, emoji labels, "New" badges, pulsing
  elements, uppercase tracked labels, uneven spacing.
- Inventing features, claims, prices, testimonials or data to fill a
  layout.
- Copying a template look and only swapping the product name.
- Shipping without looking at the design at the size it will be used
  at.
- Treating Arabic as English mirrored by a tool, instead of a real
  RTL layout.
- Coding before the mockup is tested and the Figma spec is agreed.
- Claiming a Figma spec is a live Figma file.
- Icons with hardcoded colours, generic shapes, or an inventory
  that does not match what is rendered — and a logo redrawn or
  recoloured instead of used as the source.

## Example

See `examples/before-after.md`: one real screen, before and after,
with the direction five lines, what changed per pass, and the exact
values.
