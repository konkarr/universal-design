# Before and after: Kayfa Feedback Dashboard overview

One real screen, before and after the Improve passes. The screen is the
overview of the Kayfa Feedback Dashboard, the live dashboard at
`https://kayfa-feedback-dashboard.vercel.app` where Ahmed reads student
feedback across the diploma sheets. The figures shown are the real
figures from the 12 feedback sheets loaded on 2026-12-07: 114 responses,
average rating 4.12, 60 of 114 rated, 80% satisfied. The before state
below is the screen's first-pass build, written out as this example's
starting point; the after state is the same screen after the nine
passes, in order. Nothing was invented to fill the layout: no new
feature, no new claim, no new price, no testimonial.

Shipping size: desktop, 1440px wide. This is the size the dashboard is
used at.

## Direction

Five lines, written before any edit:

- **Product:** The overview of the Kayfa Feedback Dashboard — one glance
  tells Ahmed how students rated the diplomas.
- **Character:** A careful analyst's desk: plain, exact, nothing shouting.
- **World:** White paper, one ink, one blue pencil — the numbers do the
  talking.
- **Moments:** The moment the average rating lands — 4.12, large and
  still. The moment a low-rated sheet stands out in the list.
- **Signature:** One blue action, one quiet table, no decoration.

## Before — the first build

The overview opened with an indigo-to-violet gradient header, the title
"Feedback Overview" in gradient text at 28px and weight 700, and a
pulsing green "Live" dot. Below it, four stat cards glowed with soft
shadows and carried emoji labels: a star for the average, a page for
responses, a smiling face for satisfaction. Section labels read
"OVERVIEW" and "SHEETS" in uppercase with letter-spacing. A "New" badge
sat on the export button. Two accents competed — blue for actions, teal
for the satisfaction badges, which ran green, amber and red by score.
Gaps were 10px, 20px and 28px in different places. Four text sizes
(13px, 15px, 18px, 28px) shared the screen, headings bold everywhere.
Each stat card carried a small decorative illustration, and the cards
bounced in on load. The average rating, the one number Ahmed opens the
screen for, sat third in the row, after two louder cards.

What was wrong, in rubric terms: hierarchy failed (everything shouted,
the primary action hid among equals); color failed (gradient, glow,
second accent, rainbow badges); type failed (four sizes, 700 weight,
tracked uppercase labels); motion failed (pulsing dot, load-in bounce);
copy was generic ("Feedback Overview" would fit any product). The
numbers themselves were real; the design around them was not believed.

## What changed, pass by pass

The pass order — spacing, color, icons, copy, type, layout, details,
visuals, motion — is adapted from Unslop, CC-BY-4.0 by Damir Sokolovsky.

### 1. Spacing

Every gap snapped to the 4px scale. Card padding `space-4` (16px).
Gap between the four summary cards `space-4` (16px). Gap between the
summary row and the sheet list `space-6` (24px). Gap between page
sections `space-8` (32px). Gap inside a stat, number to label,
`space-2` (8px). Gap between rows in the sheet list `space-3` (12px).
The 10px, 20px and 28px gaps are gone. Related items sit close,
unrelated groups sit far apart, and the rhythm is the same across the
screen.

### 2. Color

One neutral ramp: Graphite, the cool ramp for a technical, data-heavy
product. Surface `#FFFFFF`, surface-muted `#F4F4F5`, border `#E4E4E7`,
text-secondary `#52525B` (7.7:1), text-primary `#18181B` (17.7:1).
Deleted first, then re-added: the gradient header, the card glow, the
teal second accent, the rainbow satisfaction badges. One accent,
`#1D4ED8`, used only for the primary action "Upload a sheet" and for
links. Satisfaction is text — "80% satisfied" in text-secondary — never
carried by color alone. Borders use the ramp border step only.

### 3. Icons

The emoji labels are gone: no star, no page, no smiling face. One
consistent stroke icon set, used only where an icon carries meaning —
upload, download, filter. No icon is decoration, and no label is an
emoji. Status is shown with text plus icon, never color alone.

### 4. Copy

Sentence case everywhere. The title is "Feedback overview". Section
labels are "Summary" and "Sheets", not tracked uppercase. Stat labels
say what the number is: "Average rating", "Responses", "Rated",
"Satisfied". The primary action says what happens next: "Upload a
sheet". The "New" badge and every hype word are gone. The numbers stay
real and checkable: average 4.12, 114 responses, 60 of 114 rated, 80%
satisfied. The template test: swap "Kayfa" for another academy and the
copy stops fitting, because it names this dashboard's sheets and
ratings, not feedback in general.

### 5. Type

Three roles only. Heading 24px / 32px, weight 500, for "Feedback
overview". Body 16px / 24px, weight 400, for stat values and sheet
names. Secondary 14px / 20px, weight 400, for labels and metadata.
12px / 16px only for the "12 sheets" metadata line, never for body
copy. Weight 700 is gone; weight 600 is not used on this screen.
Letter-spacing is 0 everywhere. The average rating, 4.12, is the one
large number on the screen — it is the heading-sized figure at 24px / 32px, and
nothing else competes with it.

### 6. Layout

One mode: Operate. The summary row comes first — average, responses,
rated, satisfied — because those are the numbers Ahmed scans. Then the
sheet list, one row per sheet, in reading order. The primary action,
"Upload a sheet", sits top right, where the eye lands after the title.
The decorative illustration cards are gone; the table is the screen.
Nothing sits below content Ahmed never reads.

### 7. Details

The "New" badge, the pulsing "Live" dot and the glow shadows are
deleted. Borders are the ramp border step `#E4E4E7`, one weight, used
for the card edges and the row dividers and nowhere else. Two radii
only: 12px for the summary cards, 8px for small controls. The nested
rule holds — a 12px card with 8px padding holds content at 4px, the
minimum — so no inner radius is set by eye. Every state
has a defined look: empty — "No sheets uploaded yet. Upload a sheet to
see feedback here."; loading — the summary row shows muted placeholder
bars, not a spinner over blank space; error — the sheet name stays
visible with the reason beside it in secondary text; disabled — Export
stays visible and disabled until at least one sheet is selected, with
the reason shown in secondary text. A detail that survived deletion is
the one kept.

### 8. Visuals

The decorative illustrations on every card are removed. This is an
Operate screen: no hero image, no stock imagery, no illustration that
could belong to any product. The screen works without any image, so it
never needed one. The one visual that stays is the data itself — the
numbers and the list.

### 9. Motion

The load-in bounce and the pulsing dot are deleted. One easing curve
for everything: `cubic-bezier(0.2, 0, 0, 1)`. 120ms for hover and
focus state changes, 200ms for opening a sheet's detail, 300ms maximum
for any transition. Nothing moves on load, nothing loops, nothing runs
without a user action or a state change behind it.

## After — the screen now

White surface `#FFFFFF`, graphite text `#18181B` with secondary
`#52525B`, one blue action `#1D4ED8`. The title "Feedback overview" in
24px / 32px, weight 500. A row of four quiet stats — average rating
4.12, 114 responses, 60 of 114 rated, 80% satisfied — on
`space-4` (16px) padding, `space-4` (16px) apart. Then the sheet list,
rows `space-3` (12px) apart, `space-6` (24px) below the summary. One
blue button, "Upload a sheet", top right. No gradient, no glow, no
emoji, no badge, no motion on load. Swap the product name and the
screen stops making sense: it is this dashboard, for these sheets,
for these numbers.

## Verification

NEEDS MAIN AGENT BROWSER CHECK: Task 6, examples/before-after.md,
shipping size. The before and after screens were NOT rendered and NOT
looked at with a screenshot or browser tool in this run — no screenshot
or browser tool was available to this agent. The shipping size to check
is desktop, 1440px wide. What was checked in this run: every value used
above appears in `references/tokens.md` (spacing steps, Graphite ramp,
accent `#1D4ED8`, the three type roles, the nested-radii rule, the
easing curve and the 120ms / 200ms / 300ms durations), and the core
skill links this file once (see Step 4 check in the task report).
