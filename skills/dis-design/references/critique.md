# Critique, QA, anti-slop

## Critique loop (each pass; ≥ 2 passes)
1. Review shot: `screenshot {id}` full → walk the checklist; for detail `screenshot {ids:[section…]}` (≤ 8 per call,
   also good for comparing variants side by side). User shot: `screenshot {viewport:true}` = what they see.
2. Squint: `screenshot {id, scale:0.15}` → exactly one focal point? groups separate? primary action findable?
3. `lint {id}` (add `modes:[…]` to limit) → errors, warns, info. `get_layout {id}` for overflow/overlap.
4. Responsive / theme proof: `preview {id, width, mode}`; web pages also get a 402px mobile version of key sections.
5. Write findings as a table, fix in ONE batch, re-run. Stop when a pass yields no P0–P2.

| Sev | Meaning | Example |
|---|---|---|
| P0 | broken / unshippable | lint error, unreadable text, clipped CTA, missing state that blocks a flow |
| P1 | clearly wrong | lint warn without reason, two primaries, muddled grouping, AI-default look |
| P2 | weaker than it should be | weak hierarchy, off-scale spacing, generic copy, repeated section pattern |
| P3 | polish | optical alignment, tabular figures, quotes/dashes |

Format: `| P1 | hero/CTA row | two filled buttons compete | secondary → outline |`.

Bulk fixes: `{"op":"update","match":{"within":"<screen>","name":"Divider"},"set":{"fill":"$color.border"}}` (stored
nodes only; result `matched`; `allowNone:true` when zero matches is fine). Instance children need `override`.
Inherited raw design: `replace_values` + `rename_token` to tokenize (fixes `tokens` info).

## Lint: what fires when
- Errors: contrast below floor − 1 (`contrast-text`), size < 11 (`type-min`), weight < 400 under 24px.
- Warns: contrast just under floor, size 11 (`type-min`), > 7 sizes (`type-scale`), > 2 families (`fonts`),
  `grouping` (inner column gap ≥ outer column gap), `line-length`, `line-height`, `centered-text`, `all-caps`,
  `touch-target`, motion/fixed rules, `mask-flow`, `ai-eyebrow` (≥ 2 eyebrow+heading pairs).
- Info: `spacing-scale`, `tokens` (raw colors), `naming`, `tracking`, `type-weights`, `layout`, `ai-palette`,
  `ai-font`, `ai-stat-strip`, `ai-arrow`.
- `touch-target` only checks frames ≤ 500 wide AND nodes whose name / component name contains button, btn, cta, tab,
  link, toggle, switch, chip, checkbox, radio, close, back, menu or fab — name interactive nodes accordingly.
- Contrast uses what renders underneath: ancestor fills, opacity groups, earlier overlapping siblings
  (`(over 'id')`) and each span. Mobile safe insets 34/47/59/62 are accepted as padding.
- The checklist severities below are design policy; lint's own severities can differ — fix by the table.

## Checklist (E = must fix, W = fix unless deliberate)
| # | Check | Threshold | |
|---|---|---|---|
| 1 | Spacing on scale | 4 8 12 16 20 24 32 40 48 64 80 96 128 | W |
| 2 | Grouping | parent gap ≥ 1.5× child; section padding ≥ 2× inner gap | W |
| 3 | Heading rhythm | space above ≥ 1.5× below | W |
| 4 | Padding | cards ≥ 16 mobile / 24 desktop; sections 96–128 desktop, 56–64 mobile | W |
| 5 | Text contrast | 4.5:1; large 3:1; every mode | E |
| 6 | Non-text contrast | borders, icons, focus 3:1 | E |
| 7 | Targets | 44pt iOS / 48dp Android / ≥ 24px web | E |
| 8 | Min text | ≥ 12 (11 iOS Caption2 only); body 16 web / 17 iOS / 14 dense | E/W |
| 9 | Thin weights | no < 400 below 24px | E |
| 10 | Type tiers | ≤ 3/component, ≤ 6/screen, one scale, 2–3 weights, ≤ 2 families | W |
| 11 | Line height / length | body 1.4–1.65, ≥ 32px ≤ 1.3; 45–75ch; centered ≤ 3 lines | W |
| 12 | Primary action | exactly one filled primary per view/section | W |
| 13 | Focal point | one; hero headline in top half of first viewport | W |
| 14 | Tokens | no raw hex in screens/components; light + dark | W |
| 15 | Accent area | vivid color ≤ 10–15% of frame | W |
| 16 | Color-only signals | status/error also icon/text | E |
| 17 | States | rest/hover/pressed/focus/disabled; empty/loading/error | W |
| 18 | Dark mode | raised lighter; no #fff on #000; rechecked | W |
| 19 | Shadows/radii | one light direction; alpha ≤ 0.25; inner radius = outer − padding | W |
| 20 | Alignment | few edges; numbers right-aligned; icons optically centered | W |
| 21 | Content | real, specific copy; verb-first sentence-case labels | W |
| 22 | Stress | 2× strings, empty, narrow, dark survive | W |

## Art-director eye (lint can't see)
- Designed or assembled? Is there one idea, executed with discipline? Is it right for the mode (marketing bold,
  product UI calm)?
- Rhythm: section heights vary deliberately; dense/airy alternate; not 8 identical blocks.
- Edges: a few vertical lines; no 2–3px misalignments; equal card heights (`crossAlign:"stretch"`).
- Optics: play triangles shift right 1–2px; pill text centered; avatars `aspectRatio:1`.
- Consistency: one radius family, one shadow family, one icon stroke, one button height per row.
- Copy: would a real company ship this sentence? Tighten.

## Elevate (beyond competent)
1. One strong idea repeated with restraint (oversized type, a color block, a photo treatment, an editorial grid).
2. Typographic contrast: a characterful display at 56–80px with a calm body; steps by weight + color, not sizes.
3. Neutrals do the work; brand marks the primary path.
4. Real content: specific names, numbers, dates; product UI built in Dis instead of stock.
5. Depth with subtlety: low-alpha layered shadows, hairlines, tinted section backgrounds instead of boxes.
6. Details: tabular numbers, consistent icon sizes, real quotes “ ” and dashes –, non-breaking units.
7. Complete systems: every state, both themes, empty/loading/error.

## Anti-slop — named AI-default looks (avoid unless the brief truly asks)
- Indigo/violet SaaS: #4f46e5 / #6366f1 / #8b5cf6 primary, purple→blue gradient hero, glow blobs. (`ai-palette`)
- Inter (or Roboto / Space Grotesk) for everything, no typographic voice. (`ai-font`)
- ALL-CAPS tracked eyebrow above every heading. (`ai-eyebrow`)
- Hero metric / stat strip: "10k+ teams · 99.9% uptime · 4.9★" as 3–4 identical tiles. (`ai-stat-strip`)
- "Learn more →" arrows on every link and card. (`ai-arrow`)
- Warm cream #f4f1ea + terracotta #d97757 "editorial"; black + acid green #c6ff00 "tech"; broadsheet hairlines
  everywhere; mono font as costume for labels.
- SaaS card kit: centered H2 + 3 identical cards (same radius + border + shadow + icon tile), repeated per section.
- "A · B · C" taglines; "X. Y." two-word headings ("Fast. Secure."); invented specifics (fake metrics, logos, quotes
  from "Sarah, CEO"); hero copy that says nothing ("Revolutionize your workflow").
- 1st generation: glassmorphism cards, emoji icons, gradient text everywhere, lorem ipsum, "Feature 1/2/3".
- Equal spacing at every level (no grouping); borders + shadow + bg on the same card; mixed radii on one screen.

## Stress tests
- Copy with predictable ids: `{"op":"duplicate","id":"screen","idSuffix":"-stress"}` → `hero-title-stress` etc. (or
  read `idMap["op[0]"]`). Then 2× strings, numbers 1,234,567.89, names "Maximilian Alexander Featherstonehaugh".
- Dark: `update {id:"screen-stress", set:{mode:"dark"}}` → screenshot → `lint`.
- Empty: `{"op":"delete","match":{"within":"screen-stress","name":"Row"},"allowNone":true}` → is the empty state
  designed?
- Cleanup: `undo` if the copy is your newest batch (it errors if someone edited since — then `delete`), or keep it on
  a "States" page as documentation.
