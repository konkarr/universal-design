# Icons and identity

Load this file when a logo or brand identity exists, or when the work
needs an icon set. Everything visual derives from the logo and the
identity — never from a generic icon pack, and never from the model's
own taste. The logo is the source. It is never redrawn, recoloured,
stretched, or invented.

## Read the logo first

Before any direction, mockup or code, read the identity:

- **Logo file or brand guide** — the actual file when it exists, not
  a description of it from memory. Ask for it once when it is
  missing: "Send the logo file (SVG or PNG) and the brand colours,
  if you have them."
- **Primary colour** — the one colour the logo is known by. It
  becomes the accent token.
- **Neutral ground** — the background the logo sits on. It picks the
  neutral ramp in `tokens.md`, or defines one from the product.
- **Geometry** — is the mark round or sharp, geometric or organic,
  thick or thin? The answer sets the radii, the icon corner
  treatment, and the stroke weight.
- **The distinctive shape** — the one curve, angle or form that
  makes the mark recognisable (a river curve, a cut corner, a
  double line). Icon shapes borrow from this shape. They never
  borrow from another brand's shape language.
- **Character** — what the logo feels like: friendly, strict, fast,
  calm. It feeds the direction's character line, in one line.

If there is no logo at all, say so in one line and fall back to
`feature-to-design.md`: the direction comes from the features, and
the icon style is stated as an assumption, not presented as brand.
Never present a generic icon style as if it came from a logo.

## Derive the tokens from the logo

- Accent = the logo's primary colour. If it fails 4.5:1 as text,
  use it as a fill only and pick the nearest darker step for link
  text — and write the step down.
- Radii = the mark's corner treatment. A mark with 8px corners
  gives 8px control radii; a sharp mark gives 4px or 0. Never mix
  round icons with sharp cards from the same brand.
- Stroke weight = the mark's stroke. A 2px mark gives 2px icons.
  One weight across the whole set, no exceptions.
- The direction's five lines come from the logo's character and
  the product's facts together. If the logo and the features
  disagree (a playful logo on a strict banking product), say so in
  one line and let the user choose which leads.

## Icon inventory

One icon per real action or section — nothing more:

- List the actions and sections from the features and the screens
  first (send, receive, wallet, chart, settings, back). Every icon
  maps to one of them.
- No icon without a rendered use. An icon in the inventory that
  never appears on a screen is deleted, not kept "for later".
- No rendered icon outside the inventory. An icon on a screen that
  is not in the inventory is a mistake, not a bonus.
- Never add an icon for a feature the backend does not have, and
  never use an icon to stand in for a missing label on a primary
  action: the primary action keeps its words.

## SVG rules

Every icon is inline SVG, built to one system:

- `viewBox="0 0 24 24"`, sizes 16, 20 and 24px only — 20px is the
  default, 16px for dense lists, 24px for nav and primary actions.
- Stroke icons: `fill="none"`, `stroke="currentColor"`, one stroke
  width from the logo, round caps and joins unless the logo is
  sharp — then square caps and mitre joins.
- Colour is never a hardcoded hex inside an icon. Icons inherit
  `currentColor` from their context; the context gets its colour
  from the tokens. A hex inside an SVG is a one-off with no source.
- Corners and curves inside an icon follow the logo: the logo's
  radius on icon corners, the logo's distinctive curve where a
  curve belongs. A paper plane or a generic gear is not a derivation
  — if the shape does not come from the logo or the action itself,
  it is the wrong shape.
- No emoji, no raster images, no gradients inside icons. One icon,
  one idea, legible at 16px.

## States

- Default, hover, disabled and active each have a defined look.
- Hover changes opacity or background, never the icon's shape or
  stroke weight.
- Disabled uses the secondary text colour at reduced emphasis; it
  never invents a grey that is not in the ramp.
- A selected nav icon may use the accent; an unselected one uses
  secondary text. Nothing else on the screen uses the accent.

## RTL

- Directional icons flip in RTL: back, forward, send, and any arrow
  that points along the reading direction. Flip with a transform on
  the icon under `[dir="rtl"]`, never by drawing a second icon.
- Non-directional icons never flip: wallet, chart, settings, search,
  home. Flipping them is a mistake, not thoroughness.
- The flip rule is written in the code, not left to whoever builds
  the screen later.

## Verify the set

- Every icon renders legibly at 16px in a screenshot — if it does
  not, it is redrawn, not shrunk with hope.
- Stroke weight is the same across the set, measured, not eyeballed.
- Inventory and rendered icons match one to one, both ways.
- Every colour in the set traces back to the logo or the tokens.
- Directional icons flip in RTL; non-directional ones do not.
