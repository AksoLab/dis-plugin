# Components, platforms, accessibility, content

## Tokens (3 tiers)
- Base/primitive: `blue.500`, `gray.900` (raw ramps; optional in Dis — fine to inline in semantic token values).
- Semantic (what screens use): `color.bg`, `color.bg-subtle`, `color.surface`, `color.surface-raised`, `color.text`, `color.text-muted`, `color.text-subtle`, `color.border`, `color.border-strong`, `color.primary`, `color.primary-hover`, `color.on-primary`, `color.accent`, `color.success`, `color.warning`, `color.danger`, `color.info` (+ `-subtle` bg variants), `color.focus`.
- Component (only when needed): `button.primary.bg-hover`.
- Pick tokens by meaning, never because the hex matches [Atlassian]. Every color token has light+dark values.
- Also tokenize: `space.*` (xs 4, sm 8, md 16, lg 24, xl 32, 2xl 48, 3xl 64), `radius.*` (sm 6, md 10, lg 16, full 999), `font.display`, `font.body`.
- Interchange target: W3C DTCG ($value/$type, aliases `{a.b}`).

## Component anatomy & sizes
- Buttons: heights 32 (sm) / 40 (md) / 48 (lg) web; 44–50 mobile; padding x 12/16/20; icon 16 (sm/md) / 20 (lg); icon↔label 8; radius from scale; label 14–16 semibold, sentence case. Variants: primary (filled), secondary (outline/tonal), tertiary (ghost/text), destructive. Group gap 8–16; don't mix sizes.
- Inputs: height 40–48 (44+ mobile); label above (13–14 medium, 6–8 gap); helper/error below (12–13); border 1px ≥ 3:1 vs bg; padding x 12–14; placeholder is not a label.
- Cards: padding 16/24/32; radius 12–16; title→body gap 4–8; between sections in a card 16–24; one primary action max.
- Lists/table rows: 40–48 (compact 32–36); mobile list rows 44–56 (two-line 64–72); leading icon/avatar 24/40; dividers inset to text start.
- Avatars: 24/32/40/48/64 [C]. Icons: one family (lucide), sizes 16/20/24, consistent stroke; icon-only buttons need ≥ 44/48 hit area.
- Badges/chips: height 20–24 (badge) / 28–32 (chip), padding x 8–12, text 12–13 semibold.
- Modals: width 400–560 (forms) / 640–800 (content), padding 24, title 18–20, actions bottom-right (primary outermost). Toasts: 320–420 wide, bottom/top corner, auto-dismiss ≥ 5s with pause.
- Nav: web top nav 64–80 high, logo left (links home), 3–6 links, CTA right. Footer: columns of links, legal row.

## States (define as variant axis `state`)
- Interactive: rest, hover, pressed, focus-visible (2px ring, 2px offset, `color.focus` ≥ 3:1), disabled (avoid where possible; if used, keep text ≥ Lc 30 and explain why), loading, selected, error.
- Data views: loading (skeleton, not "No records"), empty (specific message + learning cue + CTA), error (what happened + retry), long content (truncate with `maxLines`, tooltip/expand), partial/huge numbers.
- Forms: default, focused, filled, error (red border + icon + message below with remedy), success, disabled.

## Platform conventions
- iOS (Liquid Glass, iOS 26): content under translucent bars; floating tab bar, tabs = navigation not actions, never hide/disable tabs, one-word labels, filled SF Symbols (use lucide equivalents), ≤ 5 tabs. Large title 34 bold on root screens. Sheets for secondary tasks. Margins 16–20. Safe areas: top 62 (402×874; 59 on 393×852), bottom 34. Grouped lists inset 16 radius 10–12. Font: SF Pro (fallback "Inter").
- Android M3: top app bar 64, nav bar 64–80 with pill indicator (3–5 destinations), FAB 56 (icon 24, radius 16), shape scale 0/4/8/12/16/28, touch 48dp, Roboto/Google Sans.
- Web: logo top-left links home; primary nav top; CTA top-right; footer with sitemap; breadcrumbs for deep hierarchies; visible focus.
- Dashboards: sidebar 240–256 with 36–40 nav items, section labels 12 (caps tracked, sparingly); top bar 56–64 with search + user; KPI cards: label 13 muted, value 28–32 tabular semibold, delta chip with arrow icon + color; charts with direct labels; tables with sticky header, right-aligned numbers.

## Accessibility (WCAG 2.2 AA + platform)
- Contrast: text 4.5:1 / large 3:1; non-text (input borders, icons, focus, chart lines) 3:1.
- Targets: ≥ 24×24 web (AA), 44×44 iOS, 48×48 Android; 8px between adjacent targets.
- Never color alone: errors/status/links get icon, text, or underline too.
- Text must survive 200% zoom & reflow at 320px; avoid fixed heights on text containers (use hug).
- Focus visible, not obscured by sticky headers/toasts. Motion > 5s pausable; no > 3 flashes/s.
- Headings nest in order; every image has alt intent (put it in `notes`); charts carry data in text.

## Content & microcopy
- Real content always: realistic names (diverse), plausible numbers ($1,284.50, 12 min ago), varied lengths. No lorem ipsum, no "Title"/"Button" left behind.
- Buttons: sentence case, verb-first, specific ("Create video", "Save and continue", not "Submit"/"OK"/"Click here").
- Headlines: benefit first, concrete, ≤ 8–10 words; subhead ≤ 2 lines explains how.
- Errors: next to the field, say what happened + how to fix, no codes, no blame ("invalid"), no humor.
- Links name their destination; avoid "learn more" alone.
- Numbers: thousands separators, units, consistent decimals; relative time for recency.
- Empty states: what this is, why empty, the one action to fill it.

## Imagery
- Images are paints (`fill:{type:"image",src|asset,fit}`) on rects/frames, not nodes. Cards whose picture changes
  per instance: an `image` prop (`{"art":{"type":"image","target":"art.fill"}}`) + instance value `"https://…"` —
  not raw overrides keyed by member ids (they break across variants).
- One photo style (lighting, palette, crop) per product; people photos with real context beat abstract 3D blobs.
- Use `fit:"cover"` + `position` for crops; aspect ratios 16:9 hero/video, 4:3 cards, 1:1 avatars/products, 3:4 portraits.
- Text over images: gradient scrim with token stops + stop `opacity` (`{pos:0,color:"$color.bg",opacity:0}` → `{pos:1,color:"$color.bg",opacity:0.8}`) or a solid panel; re-check contrast (lint approximates gradients).
- Illustrations/icons in one style and stroke weight; don't mix emoji with icons for UI glyphs.
