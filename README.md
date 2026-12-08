# Universal Design

A skill for building a new interface, improving an existing design, auditing
UI/UX, or planning the structure of a product, website, app or dashboard —
in any stack or language.

## Install

Copy this folder into your harness's skills directory:

- **Claude Code:** `~/.claude/skills/`
- **Codex / Gemini:** `~/.agents/skills/`
- **Muse:** `~/workspace/custom-skills/`

Generic step:

```bash
cp -r universal-design <your-skills-directory>/
```

## Logo-driven icons

When a logo or brand identity exists, everything derives from it:
accent, radii, direction, and the SVG icon set — one stroke weight
from the mark, sizes 16/20/24px, `currentColor`, directional icons
flipped in RTL. See `references/icons-and-identity.md`. The logo
itself is never redrawn or recoloured. With no logo, the skill says
so and derives from the features instead.

## Companion skills — install both for full power

`universal-design` works as a lone copy, but it is built to delegate to
these two skills when they are present. Install both, in the same skills
directory as above, for the full result:

| Skill | What it does here | Where to get it |
|---|---|---|
| **Impeccable** | Build and Audit modes delegate to it: new work, redesign, critique, polish, design systems | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) — Apache 2.0. Install with `npx impeccable install`, or in Claude Code: `/plugin marketplace add pbakaus/impeccable` |
| **Unslop** | Improve mode delegates to it: fixing AI-looking UI in nine passes | [heydamir/unslop](https://github.com/heydamir/unslop) — CC BY 4.0 by Damir Sokolovsky. Install with `git clone https://github.com/heydamir/unslop`, then `cp -r unslop/skills/unslop ~/.claude/skills/` |

How delegation is decided: a companion counts as installed only if it
appears in the model's available skills list for that session. If it is
not listed, or the model is unsure, `universal-design` uses its own local
references instead and never claims delegation happened.

## Lone-copy check

The skill works as a lone copy with no other skill installed: it has no
required scripts and no dependencies on other skills. After copying, invoke
it on a design task (build, improve, audit, or architecture planning) and
confirm it loads and responds without errors. The companion skills above
are recommended, not required.
