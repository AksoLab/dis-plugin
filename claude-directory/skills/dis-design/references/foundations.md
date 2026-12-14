# Foundations — layout, hierarchy, type, color (numbers)
Sources in brackets. [S]=standard/platform (hard), [C]=convention (overridable preset).

## Spacing
- Scale: 4 8 12 16 20 24 32 40 48 64 80 96 128 (union of IBM Carbon + Atlassian) [C]. Off-scale only 0–2 or safe-area insets.
- Bands [Atlassian]: 0–8 icon↔text, badge/input padding, title→description; 12–24 button padding, elements in a card; 32–80 page blocks. Carbon: 2–16 inside components, 24–160 layout.
- Proximity [NN/g, Refactoring UI]: label↔control ~8, between fields ~24. Parent gap ≥ 1.5× child gap. Section padding ≥ 2× largest inner gap. Heading: space above ≥ 1.5–2× below.
- Adjacent scale steps ≥ ~25% apart; never 14 vs 16 vs 18 for "different" spacing.
- Start with too much whitespace, then remove (cramped padding = #1 amateur tell).
- Card padding: 16 dense/dashboard, 24 default, 32 marketing [C]. Landing sections: 96–128 desktop, 56–64 mobile [C]. Section side padding desktop 24–32 inside a 1200–1280 container.
- Let parent `gap` own spacing; avoid spacer frames except push-apart (`grow`/fill spacer).

## Frames & grids
| Context | Frame | Container | Notes |
|---|---|---|---|
| Desktop web | 1440×900 (or 1280) | max 1200–1280, side 24–32 | 12 col, gutter 24–32 [C] |
| Tablet | 768/834 | padding 24 | 8 col [C] |
| iPhone | 402×874 (17 Pro; 393×852, 440×956 Max) | margins 16–20 | safe top 62 (59 on 393), bottom 34 [S] |
| Android | 412×915 (360) | margins 16 | compact <600dp [S] |
| Dashboard | 1440 | sidebar 240–256 (rail 64), top bar 56–64, content padding 24–32 | KPI row 3–5 cards |
- Breakpoints: Android 600/840/1200/1600; Primer 544/768/1012/1280/1400.
- Grid in Dis: `layout:"grid", columns: 12, columnGap: 24` or `columns:[256,"fill"]` (sidebar+content).

## Line length
- 50–75 ch ideal, 80 max (WCAG 1.4.8), 45–90 tolerable. ≈ width / (0.5 × fontSize).
- Paragraph `maxWidth`: 560–720 at 16–18px; hero subhead ≤ 560; centered text ≤ 3 lines.

## Hierarchy
- ≤ 3 type sizes per component/card, ≤ 2 large elements per view, ≤ 3 contrast levels [NN/g].
- Emphasize with weight + color before size; de-emphasize with muted color, not tiny size [Refactoring UI].
- One focal point per view: hero headline is the largest text and sits in the top half of the first viewport (57% of attention above fold, 74% first two screens) [NN/g].
- Front-load headings: gist in first 2 words (F-pattern).
- One filled primary action per view; secondary = outline/tonal; tertiary = text/ghost; destructive only with confirm [GOV.UK, Carbon]. Don't mix button sizes in a group; primary on the outer edge.
- Alignment: few alignment axes; stacked sections share left edge; numbers right-aligned in tables; indent = subordinate.
- Saturated color only for what matters; red reserved for errors/destructive.

## Typography
- Web scale (Tailwind): 12/16, 14/20, 16/24, 18/28, 20/28, 24/32, 30/36, 36/40, 48/48, 60/60, 72/72 (size/line-height px). In Dis lineHeight multiplier: 16→1.5, 20→1.4, 24→1.33, 30→1.2, 36→1.11, ≥48→1.0–1.1.
- iOS Dynamic Type: Large Title 34/41, Title1 28/34, Title2 22/28, Title3 20/25, Headline 17/22 semibold, Body 17/22, Callout 16/21, Subhead 15/20, Footnote 13/18, Caption 12/16, Caption2 11/13. Min 11 [S].
- Material 3: Display L 57/64 … Headline L 32/40, Title L 22/28, Body L 16/24 (+0.5 tracking), Body M 14/20, Label L 14/20, Label S 11/16 [S].
- Minimums: body 16 web / 17 iOS / 14 dense dashboards; captions ≥ 12; nothing < 12 except iOS Caption2 11. No weight < 400 below 24px. Avoid Ultralight/Thin/Light in UI [Apple].
- Weights: 2–3 per screen (400 + 600 (+700/800 display)). Families ≤ 2 (+ mono for code/data). Never bold+italic.
- Tracking (Dis `letterSpacing` = px): display ≥ 32px −1 to −2.5% → px = fontSize × −0.01…−0.025 (64 → −0.6…−1.6; not SF Pro, which goes positive). All-caps +5–12% (≈ +0.6–1.5px at 12–14px), ≤ 1 line.
- Numbers: tabular figures for KPIs/prices/tables (pick fonts with tnum, e.g. IBM Plex Sans, Geist, Inter).
- Choosing fonts: start from the brief's voice (precise, warm, editorial, playful, technical), not a favorites list. Any Google Font loads in Dis; a missing family returns a fallback warning. Display face carries character (a serif, a grotesk with quirks, a condensed face); body face is calm and legible at 14–17. One family with strong weight contrast beats a weak pairing. Avoid the defaults every AI reaches for (Inter-only, Space Grotesk + Inter, Playfair + Source Sans) unless the brief earns them — lint `ai-font` flags Inter-only screens. Single-weight display faces (Young Serif, Instrument Serif, DM Serif Display…) → set `fontWeight:400` in their text styles; check the font warning after the first screenshot.

## Color
- Palette: neutrals 8–10 shades (tinted toward brand hue, chroma 0.003–0.03), 1 primary (max 2), semantic success/warning/danger/info. Define every shade up front; no ad-hoc lighten/darken [Refactoring UI].
- Build ramps in OKLCH (perceptual lightness); hover ≈ ±0.05–0.1 L.
- Radix step roles: 1 app bg, 2 subtle bg, 3–5 element bg/hover/pressed, 6–8 borders→focus ring, 9–10 solid fill + hover, 11 low-contrast text, 12 high-contrast text. Yellow/amber/lime/sky/mint solids need dark text.
- Accent ≲ 10–15% of frame area (60-30-10 heuristic [C]).
- Contrast [WCAG 2.2, S]: text 4.5:1; large (≥24px or ≥18.67 bold) 3:1; UI parts/graphics 3:1. Apple: aim 7:1 for small text. APCA targets (quality, not standard): Lc 75 body, 60 other text, 45 large/icons, 30 placeholder/disabled, 15 dividers.
- Most common failure: muted grey text (#9ca3af on white ≈ 2.5:1). Muted text on white should be ≥ #6b7280 (4.8:1); on #0b0d12 ≥ #8b90a0.
- Never grey text on colored backgrounds — use white/black with opacity or a tint of the bg hue.

## Dark mode
- Not inversion: dimmer bg, brighter fg [Apple]. bg L≈0.13–0.18 tinted (e.g. #0b0d12, #111318), each elevation +0.03–0.05 L (#16181f, #1c1f27). Text ≈ #ececf1 / muted #9a9fb0. Accents one step lighter, less chroma. Borders white 6–12% (#ffffff14). Shadows mostly replaced by borders + lighter surfaces.
- Re-check contrast in dark: brand blue that passes on white often fails on dark surfaces.

## Shadows, radius, borders
- One light source, consistent x:y ratio (0:1 down). Elevation ↑ → offset/blur ↑, opacity ↓. Layer 2–3 shadows, alpha ≤ 0.25 total, tint with bg hue (e.g. #0b153014 not #000000).
  - sm: `{y:1,blur:2,color:"#0f172a0f"}` + `{y:1,blur:3,color:"#0f172a14"}`
  - md: `{y:4,blur:12,spread:-2,color:"#0f172a14"}` + `{y:2,blur:4,color:"#0f172a0a"}`
  - lg: `{y:16,blur:40,spread:-8,color:"#0f172a29"}` + `{y:4,blur:12,color:"#0f172a0f"}`
- Radius scale (M3): 0 4 8 12 16 20 28 32 48 full. Nested: inner radius = outer − padding. Keep one radius personality across the product.
- Prefer subtle borders (#0f172a14 light / #ffffff14 dark) or bg contrast over heavy shadows to separate cards.
