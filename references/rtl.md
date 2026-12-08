# RTL

Load this file when the interface is Arabic or bilingual. These
rules win where they differ from the LTR rules: an Arabic screen is
a real RTL layout, not an English layout mirrored by a tool. Every
rule below is checked, not assumed — see the RTL test at the end.

## Direction and language

- Set `dir="rtl"` on the `<html>` element for a fully Arabic page,
  and `lang="ar"`. For a bilingual product, set `dir` and `lang`
  per page or per section, matching the content actually shown —
  never leave an Arabic section inside an `ltr` document without
  its own `dir="rtl"`.
- A page that mixes Arabic and English sets `dir` on the page and
  `dir` on any block whose language differs from the page. The
  document direction is a fact about the content, not a styling
  choice.

## Logical properties

Never position or space with physical directions in RTL work. Use
logical properties so the layout mirrors when the direction flips.

| Instead of | Use |
| --- | --- |
| `margin-left` / `margin-right` | `margin-inline-start` / `margin-inline-end` |
| `padding-left` / `padding-right` | `padding-inline-start` / `padding-inline-end` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `border-left` / `border-right` | `border-inline-start` / `border-inline-end` |
| `text-align: left` / `right` | `text-align: start` / `end` |

`margin-top`, `margin-bottom`, `padding-block`, heights and vertical
spacing do not change: direction is horizontal only. A rule that
still says `left` or `right` in an RTL stylesheet is a bug, not a
choice — find it and replace it.

## Mirrored layout

- The whole layout mirrors: navigation, sidebars, cards, forms and
  tables start from the right. The first item in reading order is
  the rightmost; the primary action sits where the reading eye
  lands first in RTL, not where it landed in LTR.
- Progress, sliders, steppers and timelines run right to left: the
  start is on the right, the fill grows leftwards, step 1 is the
  rightmost step.
- Do not mirror what has no direction: logos, photographs, media
  controls' play triangle, clocks, and charts keep their original
  orientation. Mirroring a photo or a logo is a defect.
- Numbers, phone numbers, URLs and code stay left-to-right inside
  the RTL flow (see mixed text below) — they are not mirrored.

## Directional icons

Flip every icon that points in a reading direction. In RTL:

- Back becomes a right-pointing arrow; forward becomes
  left-pointing. "Next" points left; "previous" points right.
- Chevrons, carets, pagination arrows and breadcrumbs follow the
  same flip.
- Icons that do not point — search, settings, close, menu, home,
  download — do not flip.

An unflipped directional icon is a wrong icon, not a cosmetic miss:
a back arrow pointing the wrong way sends the user the wrong way.

## Mixed text isolation

Arabic and English on the same line can reorder each other. Isolate
mixed runs so each keeps its own order and cannot drag its
neighbours out of place.

- Wrap embedded English words, brand names, URLs and code in
  `<bdi>` or an element with `unicode-bidi: isolate`, or set
  `dir="auto"` on user-generated content whose language is unknown.
- Never rely on the surrounding paragraph to sort out the order of
  a mixed line — check it rendered in the right order, with the
  punctuation on the right side.
- A sentence that ends in an English word must not leave its final
  full stop stranded on the wrong side. If the punctuation lands
  wrong, the run is not isolated.

## One digit system

Pick one digit system for the whole product and use it everywhere:

- Western Arabic digits: 0 1 2 3 4 5 6 7 8 9.
- Eastern Arabic digits: ٠ ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩.

Never mix the two on one screen, in one table, or in one flow. The
choice follows the product's audience and stays fixed once made —
prices, dates, counts and phone numbers all use the same system.
When in doubt, use Western Arabic digits (0–9), which is the
common default for product interfaces in the region.

## Letter-spacing on Arabic

Letter-spacing on Arabic text is zero, always. Arabic letters join;
spacing breaks the joins and makes the text unreadable. Never apply
tracking, uppercase styling, or `letter-spacing` to Arabic text —
including headings, labels and buttons. Uppercase tracked labels
are already forbidden everywhere; on Arabic they are not a style
choice, they are broken text.

## Numbers with tabular figures

Numbers in tables, prices, counts and lists use tabular figures, so
digits line up in columns: `font-variant-numeric: tabular-nums`.
This applies in both directions and to both digit systems. A price
column where the digits wander is a layout defect, not a font quirk.

## The RTL test

Before handover, open an Arabic RTL screen and check all three:

1. No English letter-spacing survives on Arabic text — inspect the
   headings, labels and buttons; `letter-spacing` is 0 everywhere.
2. No mixed digits — every number on the screen uses the one chosen
   digit system.
3. No unflipped directional icons — back, forward, next, previous,
   chevrons and pagination arrows all point the RTL way.

Fail any one of the three and the screen is not done. The check is
done on the rendered screen, not on the stylesheet alone.
