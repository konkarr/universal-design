# Verification checklist

Load this file when running the check before handover. Run it for
every mode — Build, Improve and Audit. Nothing ships until every
item passes or is marked not applicable with a reason. A check that
was not run is a fail, not a skip.

## The rendered-check rule

Use an active screenshot or browser tool to check everything, where
available. When truly unavailable, inspect the generated HTML/CSS,
run the structural checks, and say plainly the visual check was not
done, never claim it was. Save the screenshots with the work, named
by size (desktop and mobile), so the check can be re-verified from
the artifacts. If no screenshot could be saved, say plainly in the
handover that no artifacts were kept.

## Pre-handover checklist

### 1. Render at the shipping size

- [ ] The design was looked at rendered, at the size it will
  actually be used at — desktop width for a desktop product,
  phone width for a phone product, both where both ship.
- [ ] The render used is the final code or mockup, not an earlier
  version and not a description of it.
- [ ] The screenshots are saved with the work, named by size
  (desktop and mobile), so the check can be re-verified from the
  artifacts. If no screenshot could be saved, the handover says
  plainly that no artifacts were kept.

### 2. Check the first screen as a whole

- [ ] The first screen reads as one whole: one thing is first, one
  thing is second, everything else is quiet.
- [ ] The primary action is visible without scrolling or hunting.
- [ ] Nothing overlaps, nothing clips, nothing is cut off at the
  edge of the viewport.

### 3. Check mobile stacking

- [ ] On mobile, content stacks in reading order — the order a
  user reads is the order the content appears.
- [ ] No horizontal scroll, no overlapping text, no clipped button.
- [ ] The primary action stays reachable without scrolling through
  three screens of content.

### 4. Check contrast and focus

- [ ] Every text role meets 4.5:1 against its background, using the
  values in `tokens.md` — primary and secondary text included.
- [ ] Focus is visible on every interactive element, by keyboard
  alone, in a sensible tab order.
- [ ] Meaning is never carried by color alone: status, errors and
  selection have a label or an icon as well as a color.

### 5. Check copy for hype and invented claims

- [ ] Every number, price, claim and testimonial is real and
  checkable. Nothing was invented to fill a layout.
- [ ] A figure labelled as a placeholder or `[ASSUMED]` in a side
  file is still invented: if a price or claim has no source, it
  stays off the page — say "prices confirmed at sign-up" instead of
  showing invented figures as the offer.
- [ ] No hype words, no superlatives the product cannot prove, no
  placeholder text left in.
- [ ] Copy is in sentence case. No uppercase tracked labels.

### 6. Run the template test

- [ ] Swap the product name for another product. If the design
  still fits, push the direction harder — the design is a template,
  not this product's design.
- [ ] The direction in five lines (product, character, world,
  moments, signature) is still true of the rendered screen. If a
  line no longer shows, say which one and fix it.

### 7. Check spacing, color, type and motion against the tokens

- [ ] Every gap and padding is a step on the 4px scale in
  `tokens.md`; no in-between values.
- [ ] One neutral ramp, one accent, three text roles; the accent
  appears only on the primary action and links.
- [ ] Type uses the three roles, weights 400/500 with 600 at most
  once per screen; letter-spacing is 0.
- [ ] Motion, if any, uses the one easing curve and runs 300ms or
  less; nothing loops, pulses or bounces.

### 8. Check states and the empty cases

- [ ] Empty, loading, error, success and disabled states each have
  a defined look, and each was looked at rendered.
- [ ] The empty state tells the user what to do next; it is not
  blank space.

### 9. Check RTL where it applies

- [ ] For Arabic or bilingual work, run the RTL test in `rtl.md`:
  no English letter-spacing on Arabic text, no mixed digits, no
  unflipped directional icons.
- [ ] Mixed-language lines render in the right order, with
  punctuation on the right side.

### 10. Confirm what was not checked

- [ ] If the visual check was not done because no screenshot or
  browser tool was available, the handover says so plainly: "the
  visual check was not done." It never claims the design was
  looked at when it was not.
- [ ] Every item above is checked, marked not applicable with a
  reason, or listed as unchecked. An unchecked item blocks
  handover.

### 11. Check icons against the logo

- [ ] Every icon traces back to the logo or the tokens: accent from
  the logo's primary colour, stroke weight from the mark, radii
  from the mark's geometry. No hardcoded hex inside any SVG.
- [ ] The inventory and the rendered icons match one to one, both
  ways — no icon defined but not rendered, none rendered but not
  in the inventory.
- [ ] Every icon is legible at 16px in the rendered check, with one
  stroke weight across the set.
- [ ] Directional icons flip in RTL; non-directional icons do not.
