# System architecture

Load this file when the request is about structure, data, APIs or
scale. Design depth only: decisions and interfaces, not code. If the
request is mainly about screens, do the architecture first, then
continue in Build or Improve.

Two sides, both in scope: software architecture (this file) and the
design system (`references/design-system.md`). Do the side the request needs;
do both when the request spans them.

## Product structure

- Name the parts of the product: the screens or areas, what each one
  is for, and how a user moves between them. One line per part.
- Say what each part is not: what it deliberately leaves out. A part
  with no boundary grows until it holds everything.
- Order the parts by the user's job, not by the backend's tables.
  The part the user opens first is the part the structure serves
  first.

## Screens and states

- One screen per job or per entity, following the routes and entities
  that already exist. If there is no route for it, there is no screen
  for it.
- Every screen in its four states: empty, loading, error, success.
  The backend tells you what each state means; write it down per
  screen, not once for the whole product.
- Name the transitions: what action moves the user from one screen or
  state to another, and what changes when it happens. A transition
  with no trigger is a dead end.

## Data model

- List the entities and their fields, using the exact field names the
  backend already has. Do not rename, merge or split fields.
- Say which entity owns each piece of data, and which entities
  reference each other. If two entities carry the same fact, say
  which one is the source of truth.
- Say what is missing: a field the screens need that the model does
  not have. The gap belongs to the backend; design around it and say
  so in one line. Do not invent the missing field.

## APIs and boundaries

- List the routes the screens depend on: what each one lists,
  creates, changes or deletes, and what it returns.
- Draw the boundary between the design and the backend: the design
  may change presentation, never a contract, a field name, a flow or
  a behaviour the API defines.
- If a screen needs something no route provides — a filter, a sort, a
  field — say so in one line and design around it. Do not design a
  feature the API cannot serve.

## Auth and roles

- Cover auth and roles only where they change the UI: who sees which
  screens, which actions each role can take, and what each role is
  never shown. If a role changes nothing on screen, leave it out.
- For each role, name the one job that role does most, and the
  screens that job touches. A role with no job on screen is not a
  design concern.
- Never invent a role, a permission or a restriction the backend does
  not have.

## Scale and failure cases

- Say how the design holds up when the data grows: a list with ten
  items versus a list with ten thousand, one user versus many. Name
  the breaking point, not just "it scales".
- Name the failure cases the screens must handle: the backend is
  slow, a request fails, data is missing, two people change the same
  thing. For each one, say what the screen shows and what the user
  can do next. A failure with no screen is a failure the user cannot
  recover from.
- Keep the failure handling honest: say what is lost and what is
  kept, and never pretend a failed action succeeded.

## Tradeoff table

For every real decision, compare the two or three real options — never
a straw-man option, and never more than three.

| Decision | Option A | Option B | Option C (if real) | Chosen |
| --- | --- | --- | --- | --- |
| What is being decided | What it gains, what it costs | What it gains, what it costs | What it gains, what it costs | The pick, and the one reason why |

- One row per decision. Each option gets its gain and its cost, in
  the same terms, so the comparison is fair.
- The chosen option names the one reason it won — the reason that
  matters most to this product, not the longest list of reasons.
- If the options are not real — if one of them was never actually
  available — drop it and say so. A table with a fake option is a
  decision that was never made.
