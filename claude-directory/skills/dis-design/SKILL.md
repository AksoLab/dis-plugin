---
name: dis-design
description: Design workflow and judgment for Dis, a desktop design tool driven over MCP (.dis files; tools apply_ops, screenshot, lint, get_guide). Use for any design work in Dis — screens, landing pages, mobile apps, dashboards, components, design systems, themes — and for reviewing, polishing or addressing comments on an existing Dis design. Gives a brief → direction → plan review → system → build → critique loop with Dis lint, numeric rules (spacing, type, color, contrast, platforms, accessibility), anti-"AI look" checks and validated op recipes.
---

# Dis Design

Requires the Dis app (macOS) running: https://disein.app/download. If the Dis MCP tools (`apply_ops`, `get_guide`…)
are missing, tell the user to install or open Dis and connect their agent (Settings › Agents) — don't fake the work.

Goal: work that a senior product designer would sign. Quality comes from constraints (scales, tokens, few type
tiers), relationships (inner gap < outer gap, one focal point, one primary action), a direction chosen for THIS
brief, and a critique loop with screenshots + `lint` — not from more styling.

Split of knowledge: **API syntax, props, ops, result shapes → `get_guide`**. The API comes in slices < 20 KB, one
per call: `api` (default: workflow, concepts, result shapes + the topic index — read first), `props`, `ops`,
`system` (tokens, text styles, components/variants), `layout`, `motion-api`, `timelines`, `export`, `images`,
`comments`, `flows` (connectors / user-journey arrows). Fetch a slice when you need it, not all up front. This
skill = design decisions, process and a few validated batches, also served by `get_guide {topic}`: `design` (this
file), `foundations`, `components`, `recipes`, `critique`, `motion`.

## Pick the mode first (it sets the ambition)
| Mode | Examples | Push | Hold back |
|---|---|---|---|
| Marketing | landing, launch page, poster, ad | one bold signature idea, display type, art-directed imagery | — |
| Product UI | app screens, settings, forms, flows | clarity, density that fits the job, complete states | signature moves; decoration |
| Data | dashboards, tables, admin | precision, alignment, tabular numbers, quiet color | hero moments, big type |
| Reading | docs, blog, article | measure 60–75ch, rhythm, typographic detail | chrome, cards |
| Experience | onboarding, game, brand moment | motion, character, surprise | — (but keep floors) |

## Workflow (always; never skip the critique loop)
0. **Open comments first.** If tool results end with `📌 N open comments`: `get_comments` → `get_nodes {ids:[nodeId]}`
   → fix → `screenshot` → `address_comment {id, text:"what changed"}` right after each fix. `reply_comment` only to
   ask a question; `detached:true` → ask, don't guess. Never `resolve_comment` — the user resolves.
1. **Brief** (3–5 lines, in your head): audience, job of the screen, platform + frame size, the ONE primary action,
   content inventory (real copy, real numbers, real names — never lorem ipsum).
2. **Read Dis state**: `get_guide` once per session, `get_overview`, `get_tokens`. Polishing an existing design:
   `find_nodes {within, path, exact}` + `get_nodes {ids, depth:1}` before editing. Reuse the system that exists.
   Read tools: `get_overview`, `get_tokens`, `find_nodes`, `get_nodes`, `get_selection`, `get_layout {id, depth}`
   (rendered boxes: overflow/overlap), `get_motion`, `lint`, `screenshot`, `get_comments`. Inline image bytes read
   as `"<data image/png 140 KB #id>"` markers (pass one back = same image); a `truncated:true` result lists the
   `omitted` ids — read those separately, never assume they don't exist.
3. **Direction → plan**, written out before touching the canvas:
   - mood in 3 words; 4–6 named colors with hex (neutral ramp tint, ONE brand hue, one accent max);
   - type roles: display + body family chosen for this brief (any Google Font loads; a fallback comes back as a
     warning — read it), sizes from one scale;
   - radius personality (sharp 2–4 / soft 10–14 / pill), density, one signature element (marketing/experience only);
   - an ASCII wireframe of the first viewport.
4. **Plan self-review** — ask: "Would I produce this exact plan for any similar brief?" and "Which named AI-default
   looks (critique → Anti-slop) does it hit?" If yes to either, change the weakest part (palette, type, layout or
   signature) and say in one line what changed. Then build.
5. **System first** (one `apply_ops`): modes, semantic color tokens (light+dark), space/radius tokens, font tokens,
   text styles, `set_default_font`. Template: `references/recipes.md` §1 — fill every `<placeholder>` from YOUR plan.
6. **Components** on a Components page (folders for big libraries: Components / Screens / States). Variant sets
   with every axis built up front (variant × size × state — see recipes §2). Give member values in
   `make_variant_set`'s `variants` map; a member may only carry its own `variant` if inserted with
   `"component": true`. Instances only inside screens.
7. **Screens**, one batch each: nested auto-layout, semantic names + ids, tokens only, `width:"fill"` to stretch.
   Read `warnings` in every result and fix them.
8. **Critique loop — ≥ 2 passes** (`references/critique.md`): full screenshot → squint (`scale:0.15`) → `lint` →
   P0–P3 findings table → one fix batch (bulk fixes via `update {match:{within,name}}`) → repeat.
9. **Motion** when the screen will be previewed: one hero moment, in-view reveals, hover/press, sticky/fixed bars,
   `on` navigation (`references/motion.md`). Verify with filmstrips; `lint` motion rules.
10. **Stress** (components/app screens): `duplicate {idSuffix:"-stress"}` → 2× strings, empty data, dark mode →
    screenshot → fix the source → `undo` the copy (if it was your last batch) or `delete` it.
11. **Finish only on a clean lint**: errors 0; every remaining warn justified in the report. Report = what was built,
    the direction in one line, deliberate rule breaks, findings left at P3.

## Hard floors (never ship)
- Text contrast ≥ 4.5:1 (≥ 3:1 at ≥ 24px or ≥ 18.67px bold). Icons, input borders, focus rings ≥ 3:1. Every mode.
- Touch targets: iOS 44×44pt, Android 48dp, web ≥ 24px (buttons 40–48).
- Text ≥ 12px (11 only for iOS Caption2 — expect a `type-min` warn). Body 16 web / 17 iOS / 14 dense data.
  No weight < 400 below 24px.
- Color never the only signal (status = color + icon/text). Exactly one filled primary action per view/section.

## Core defaults (deviate with a reason)
- Spacing 4 8 12 16 20 24 32 40 48 64 80 96 128. Inside components 4–16, between groups 24–48, sections 64–128
  (mobile ≈ half). Parent gap ≥ 1.5× child gap; space above a heading ≥ 1.5× below.
- Type: ≤ 6 sizes per screen, ≤ 3 per component, 2–3 weights, ≤ 2 families (+ mono). Line height body 1.5,
  headings 1.1–1.25, ≥ 48px 1.0–1.1. Display tracking: Dis `letterSpacing` is **px** → fontSize × −0.01…−0.025
  (64px → −0.6…−1.6). SF Pro needs none.
- Measure 45–75ch (`maxWidth` 560–720 for 16–18px). Centered text ≤ 3 lines.
- Color: tinted neutrals do 85–90% of the work; one brand hue marks the primary path; semantic success/warning/
  danger/info. Tokens by meaning (`color.bg`, `color.surface`, `color.text`, `color.text-muted`, `color.border`,
  `color.primary`, `color.on-primary`…).
- Dark: not inverted. bg ≈ L 0.13–0.18 tinted, raised surfaces lighter, text ≈ #ececf1, accents lighter and less
  saturated, borders white 6–12%. Scrims/fades use token colors with gradient stop `opacity` (recipes §4).
- Frames: desktop 1440 (content max 1200–1280); iPhone 17 Pro 402×874 (status ≈ 62, home 34, margins 16–20;
  393×852 also fine); Android 412×915; dashboard 1440×900 with 240–256 sidebar.

## Dis specifics that affect quality
- Many ops per `apply_ops`; name ids (`hero-title`) so you can fix them later. `undo` backs out your own last batch.
- Before a big or risky change to an existing design (redesign, restyle, deleting pages) call
  `save_version {name:"Before <change>"}` — the user can restore it from Version history (agents can't restore).
- `textStyle` on every text; never ad-hoc sizes. `spans` for inline emphasis — consecutive runs of text, not
  ranges: `"spans":[{"text":"Save "},{"text":"20%","fontWeight":700,"color":"$color.primary"},{"text":" today"}]`
  (run keys: `text` + optional `fontWeight fontStyle color decoration fontSize fontFamily letterSpacing link`; the
  node's `text` becomes their concatenation). `maxWidth` on paragraphs.
- Images are paints, not nodes: `"fill":{"type":"image","src":"https://…","fit":"cover"}` on a rect/frame.
- `crossAlign:"stretch"` for equal-height cards; `grow`, `aspectRatio`, anchors instead of magic numbers.
- Name interactive nodes with their role (`Button`, `Tab`, `Close`, `Link`…) — `touch-target` lint keys off names.
- `notes` on interactive nodes ("tap → checkout") — code-gen reads them.
- Multi-screen products: once screens link with `on` navigate/overlay, Dis draws dashed auto flows; add `connector`
  nodes (labelled, e.g. "Add to cart") only for the journey map the user asked for (`get_guide {topic:"flows"}`).
- You appear on the canvas as a short name + cursor (your edits, comments, history). `set_identity {name}` picks
  your name once per session if you want one; a name the user set wins.
- Mockups of other UIs inside a design (device previews, an embedded app shot at real scale) may use raw colors and
  small type deliberately: set `mockup: true` on the mockup frame — lint skips its type / contrast / touch / spacing
  rules and reports them as skipped, so "finish on a clean lint" stays reachable. Say so in the report.

## References
- `references/foundations.md` — layout, hierarchy, type, color, dark mode, shadow numbers.
- `references/components.md` — tokens, component anatomy/states/sizes, platforms, accessibility, copy, imagery.
- `references/recipes.md` — validated batches with placeholders: system, button set, field, card, skeletons,
  section patterns, design ideas for masks/crops/image tools, export checklist.
- `references/critique.md` — loop, P0–P3 table, checklist, lint rule notes, anti-slop list, stress tests.
- `references/motion.md` — durations/easing/stagger, choreography, frequency rule, scroll structure, verification.
