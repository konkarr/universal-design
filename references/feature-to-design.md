# Feature to design

Read this first, before choosing a look, whenever a backend, feature
list or API exists and no design direction does. The product decides
the design; the design never rewrites the product.

## Read first

Before any direction, mockup or code, read what already exists:

- **Feature list** — what the product does, in the user's words.
- **API routes** — what can be listed, created, changed and deleted.
- **Entities and fields** — what things exist, and what each one
  carries. Keep every field name exactly as it is.
- **Roles** — who can do what, and what each role is never shown.
- **Main actions** — the verbs: the things users actually do.
- **Data that matters most** — the one or two values the user checks
  first, and the ones they only look at when something is wrong.

If any of these do not exist, say so in one line and work from what
does. Do not invent the missing piece.

## Infer from the facts

From what you read, infer:

- **Who the user is** — from the roles and the actions, not from a
  persona you made up.
- **The one job they do most** — the action the product exists for.
- **The primary action** — the one button or control the screen is
  built around.
- **Data they scan versus data they edit** — scanned data gets
  tables, lists and summaries; edited data gets forms and controls.
  Never put an edit form where a scan belongs, or a table where an
  edit belongs.
- **States the backend already has** — empty, loading, error,
  success. Every screen needs the states the backend has — empty,
  loading, error, success where they apply; the backend tells you
  what each one means. An empty list is a state, not a missing screen.

## Derive the direction in five lines

Write the direction from the facts above, before any code:

1. **Product** — what it is, in one line.
2. **Character** — how it feels to use, in one line.
3. **World** — where it lives and what it looks like, in one line.
4. **Moments** — the bright moment and the everyday moment, in one
   line.
5. **Signature** — the one detail that makes it unmistakably this
   product, in one line.

If a line cannot be written from the facts, that fact is missing —
go back and read, or state the inference (see below).

## Map entities to screens, fields to components

- One entity, one screen or one clear section — not one screen per
  field, and not every entity crammed onto one screen.
- A list screen comes from a list route; a detail screen from a
  detail route; a form from a create or update route. If there is no
  route for it, there is no screen for it.
- Fields map to components by what they are: short text to a line,
  long text to a block, a choice to a select, a date to a date
  control, a number that matters to a figure, a status to a badge.
  The field's type and role decide the component, not the layout's
  need for variety.

## Keep the contracts unchanged

- Every API contract, field name and flow stays exactly as it is.
  Improve presentation only.
- Do not rename a field to sound better, merge two fields into one,
  split one field into two, or reorder a flow to look cleaner.
- Do not add a feature the backend does not have, a filter the API
  cannot serve, or a state the backend never returns — even to fill
  an empty layout.
- If the presentation needs something the backend cannot give, say
  so in one line and design around it. The gap belongs to the
  backend, not to the design.

## When the backend is ambiguous

If the backend does not say who the user is or what the main job is,
do not guess silently. But ask only when the backend leaves the user
or the main job genuinely ambiguous: when the routes directly imply
the answer — a pending-orders queue and a confirm/cancel route only
make sense for staff, for example — state the inference in one line
with its evidence and proceed; no question is needed.

When it is genuinely ambiguous:

- State the inference in one line with its evidence: "Assuming the
  user is X and the main job is Y, because [evidence]."
- Ask one question: the one whose answer would change the screens.
- Then build on the stated inference until the answer arrives.
