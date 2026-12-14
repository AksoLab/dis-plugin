# Dis recipes (validated batches — fill every `<placeholder>` from your plan)
Never ship the template values: `<brand>`, fonts and the neutral tint come from the direction you wrote for THIS
brief. Neutrals below are a cool slate — re-tint them toward your brand hue (warm brand → warm greys). Skip tokens
that already exist (`get_tokens`). Op syntax / result shapes: `get_guide` (topic `api`).

## 1. System: modes, semantic colors, spacing, radius, fonts, text styles
Placeholders: `<brand>` (solid on light, text-safe ≥ 4.5:1 on white with white text on it), `<brand-hover>`,
`<brand-on-dark>` (lighter, less chroma), `<brand-on-dark-hover>`, `<brand-subtle>` / `<brand-subtle-dark>` (tint
bg), `<on-brand-dark>` (text on `<brand-on-dark>`), `<font-display>`, `<font-body>` (may equal display).
```json
{"label":"Design system","ops":[
 {"op":"set_modes","modes":["light","dark"]},
 {"op":"set_token","name":"color.bg","token":{"type":"color","value":{"light":"#ffffff","dark":"#0b0d12"}}},
 {"op":"set_token","name":"color.bg-subtle","token":{"type":"color","value":{"light":"#f6f7f9","dark":"#111318"}}},
 {"op":"set_token","name":"color.surface","token":{"type":"color","value":{"light":"#ffffff","dark":"#16181f"}}},
 {"op":"set_token","name":"color.surface-raised","token":{"type":"color","value":{"light":"#ffffff","dark":"#1c1f27"}}},
 {"op":"set_token","name":"color.text","token":{"type":"color","value":{"light":"#0f1222","dark":"#ececf1"}}},
 {"op":"set_token","name":"color.text-muted","token":{"type":"color","value":{"light":"#5b6072","dark":"#9a9fb0"}}},
 {"op":"set_token","name":"color.border","token":{"type":"color","value":{"light":"#e4e6ec","dark":"#ffffff14"}}},
 {"op":"set_token","name":"color.border-strong","token":{"type":"color","value":{"light":"#8a8fa0","dark":"#ffffff40"}}},
 {"op":"set_token","name":"color.primary","token":{"type":"color","value":{"light":"<brand>","dark":"<brand-on-dark>"}}},
 {"op":"set_token","name":"color.primary-hover","token":{"type":"color","value":{"light":"<brand-hover>","dark":"<brand-on-dark-hover>"}}},
 {"op":"set_token","name":"color.on-primary","token":{"type":"color","value":{"light":"#ffffff","dark":"<on-brand-dark>"}}},
 {"op":"set_token","name":"color.primary-subtle","token":{"type":"color","value":{"light":"<brand-subtle>","dark":"<brand-subtle-dark>"}}},
 {"op":"set_token","name":"color.success","token":{"type":"color","value":{"light":"#047857","dark":"#34d399"}}},
 {"op":"set_token","name":"color.warning","token":{"type":"color","value":{"light":"#b45309","dark":"#fbbf24"}}},
 {"op":"set_token","name":"color.danger","token":{"type":"color","value":{"light":"#c81e1e","dark":"#f87171"}}},
 {"op":"set_token","name":"color.focus","token":{"type":"color","value":{"light":"<brand>","dark":"<brand-on-dark>"}}},
 {"op":"set_token","name":"space.xs","token":{"type":"number","value":4}},
 {"op":"set_token","name":"space.sm","token":{"type":"number","value":8}},
 {"op":"set_token","name":"space.md","token":{"type":"number","value":16}},
 {"op":"set_token","name":"space.lg","token":{"type":"number","value":24}},
 {"op":"set_token","name":"space.xl","token":{"type":"number","value":32}},
 {"op":"set_token","name":"space.2xl","token":{"type":"number","value":48}},
 {"op":"set_token","name":"space.section","token":{"type":"number","value":96}},
 {"op":"set_token","name":"radius.sm","token":{"type":"number","value":6}},
 {"op":"set_token","name":"radius.md","token":{"type":"number","value":10}},
 {"op":"set_token","name":"radius.lg","token":{"type":"number","value":16}},
 {"op":"set_token","name":"font.display","token":{"type":"string","value":"<font-display>"}},
 {"op":"set_token","name":"font.body","token":{"type":"string","value":"<font-body>"}},
 {"op":"set_default_font","font":"$font.body"},
 {"op":"set_text_style","name":"display","style":{"fontFamily":"$font.display","fontSize":64,"fontWeight":700,"lineHeight":1.05,"letterSpacing":-1.6,"color":"$color.text"}},
 {"op":"set_text_style","name":"h1","style":{"fontFamily":"$font.display","fontSize":48,"fontWeight":700,"lineHeight":1.1,"letterSpacing":-1,"color":"$color.text"}},
 {"op":"set_text_style","name":"h2","style":{"fontFamily":"$font.display","fontSize":36,"fontWeight":700,"lineHeight":1.15,"letterSpacing":-0.6,"color":"$color.text"}},
 {"op":"set_text_style","name":"h3","style":{"fontSize":24,"fontWeight":600,"lineHeight":1.3,"letterSpacing":-0.3,"color":"$color.text"}},
 {"op":"set_text_style","name":"title","style":{"fontSize":18,"fontWeight":600,"lineHeight":1.4,"color":"$color.text"}},
 {"op":"set_text_style","name":"body-lg","style":{"fontSize":18,"fontWeight":400,"lineHeight":1.55,"color":"$color.text-muted"}},
 {"op":"set_text_style","name":"body","style":{"fontSize":16,"fontWeight":400,"lineHeight":1.5,"color":"$color.text"}},
 {"op":"set_text_style","name":"body-sm","style":{"fontSize":14,"fontWeight":400,"lineHeight":1.45,"color":"$color.text-muted"}},
 {"op":"set_text_style","name":"label","style":{"fontSize":14,"fontWeight":600,"lineHeight":1.3,"color":"$color.text"}},
 {"op":"set_text_style","name":"caption","style":{"fontSize":12,"fontWeight":500,"lineHeight":1.35,"color":"$color.text-muted"}}
]}
```
Weights/sizes assume a sans display; a serif display often wants 400–500 at 48+ and less negative tracking.
Mobile (iOS) styles instead: large-title 34/700/1.2, title2 22/700, headline 17/600, body 17/400/1.3, subhead
15/400, footnote 13/400, caption 12/500. Display sizes: pick 2–3 from the scale for the screen, not all.

## 2. Button variant set — every axis up front (variant × size × state)
`make_variant_set` validates members against the axes after every op, so build all members first, then make the
set once. Members: ids `btn-<variant>-<size>-<state>`, plain frames — their values go in the `variants` map (a
`variant` key on a plain frame errors; only a node inserted with `"component": true` may carry its own). Later, a new
axis or value: `add_variant_axis` (below).
```json
{"label":"Button","ops":[
 {"op":"add_page","name":"Components","id":"components"},
 {"op":"insert","parent":"components","node":{"id":"btn-primary-md-default","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":8,"height":44,"padding":[0,20],"radius":"$radius.md","fill":"$color.primary","children":[{"id":"btn-primary-md-default-icon","type":"icon","name":"Icon","icon":"arrow-right","size":18,"color":"$color.on-primary","visible":false},{"id":"btn-primary-md-default-label","type":"text","name":"Label","text":"Button","textStyle":"label","color":"$color.on-primary"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-primary-md-hover","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":8,"height":44,"padding":[0,20],"radius":"$radius.md","fill":"$color.primary-hover","children":[{"id":"btn-primary-md-hover-icon","type":"icon","name":"Icon","icon":"arrow-right","size":18,"color":"$color.on-primary","visible":false},{"id":"btn-primary-md-hover-label","type":"text","name":"Label","text":"Button","textStyle":"label","color":"$color.on-primary"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-primary-sm-default","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":6,"height":36,"padding":[0,12],"radius":"$radius.sm","fill":"$color.primary","children":[{"id":"btn-primary-sm-default-icon","type":"icon","name":"Icon","icon":"arrow-right","size":16,"color":"$color.on-primary","visible":false},{"id":"btn-primary-sm-default-label","type":"text","name":"Label","text":"Button","textStyle":"label","color":"$color.on-primary"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-primary-sm-hover","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":6,"height":36,"padding":[0,12],"radius":"$radius.sm","fill":"$color.primary-hover","children":[{"id":"btn-primary-sm-hover-icon","type":"icon","name":"Icon","icon":"arrow-right","size":16,"color":"$color.on-primary","visible":false},{"id":"btn-primary-sm-hover-label","type":"text","name":"Label","text":"Button","textStyle":"label","color":"$color.on-primary"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-secondary-md-default","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":8,"height":44,"padding":[0,20],"radius":"$radius.md","fill":"$color.surface","stroke":{"color":"$color.border-strong","width":1,"align":"inside"},"children":[{"id":"btn-secondary-md-default-icon","type":"icon","name":"Icon","icon":"arrow-right","size":18,"color":"$color.text","visible":false},{"id":"btn-secondary-md-default-label","type":"text","name":"Label","text":"Button","textStyle":"label"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-secondary-md-hover","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":8,"height":44,"padding":[0,20],"radius":"$radius.md","fill":"$color.bg-subtle","stroke":{"color":"$color.border-strong","width":1,"align":"inside"},"children":[{"id":"btn-secondary-md-hover-icon","type":"icon","name":"Icon","icon":"arrow-right","size":18,"color":"$color.text","visible":false},{"id":"btn-secondary-md-hover-label","type":"text","name":"Label","text":"Button","textStyle":"label"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-secondary-sm-default","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":6,"height":36,"padding":[0,12],"radius":"$radius.sm","fill":"$color.surface","stroke":{"color":"$color.border-strong","width":1,"align":"inside"},"children":[{"id":"btn-secondary-sm-default-icon","type":"icon","name":"Icon","icon":"arrow-right","size":16,"color":"$color.text","visible":false},{"id":"btn-secondary-sm-default-label","type":"text","name":"Label","text":"Button","textStyle":"label"}]}},
 {"op":"insert","parent":"components","node":{"id":"btn-secondary-sm-hover","type":"frame","name":"Button","layout":"row","align":"center","crossAlign":"center","gap":6,"height":36,"padding":[0,12],"radius":"$radius.sm","fill":"$color.bg-subtle","stroke":{"color":"$color.border-strong","width":1,"align":"inside"},"children":[{"id":"btn-secondary-sm-hover-icon","type":"icon","name":"Icon","icon":"arrow-right","size":16,"color":"$color.text","visible":false},{"id":"btn-secondary-sm-hover-label","type":"text","name":"Label","text":"Button","textStyle":"label"}]}},
 {"op":"make_variant_set","name":"Button","id":"button",
  "ids":["btn-primary-md-default","btn-primary-md-hover","btn-primary-sm-default","btn-primary-sm-hover","btn-secondary-md-default","btn-secondary-md-hover","btn-secondary-sm-default","btn-secondary-sm-hover"],
  "axes":{"variant":["primary","secondary"],"size":["md","sm"],"state":["default","hover"]},
  "variants":{"btn-primary-md-default":{"variant":"primary","size":"md","state":"default"},"btn-primary-md-hover":{"variant":"primary","size":"md","state":"hover"},"btn-primary-sm-default":{"variant":"primary","size":"sm","state":"default"},"btn-primary-sm-hover":{"variant":"primary","size":"sm","state":"hover"},"btn-secondary-md-default":{"variant":"secondary","size":"md","state":"default"},"btn-secondary-md-hover":{"variant":"secondary","size":"md","state":"hover"},"btn-secondary-sm-default":{"variant":"secondary","size":"sm","state":"default"},"btn-secondary-sm-hover":{"variant":"secondary","size":"sm","state":"hover"}},
  "props":{"label":{"type":"text","default":"Button","target":"label.text"},"icon":{"type":"bool","default":false,"target":"icon.visible"}}}
]}
```
Use: `{"type":"instance","component":"button","variant":{"variant":"secondary"},"props":{"label":"Watch demo","icon":true}}`
(missing axes = first value). A `state` axis gives automatic hover/press in preview and `screenshot {state}`.
Extend later (existing members get the axis's first value; then insert the new members into the set):
`{"op":"add_variant_axis","id":"button","axis":"tone","values":["neutral","danger"]}` — on an existing axis it
appends the new values. Add `pressed` (fill one step darker / scale 0.98) and `ghost` the same way.

## 3. Input field
```json
{"label":"Field","ops":[{"op":"insert","parent":"components","node":{"id":"field","type":"frame","name":"Text field","component":true,"layout":"column","gap":8,"width":320,"children":[
  {"id":"field-label","type":"text","name":"Label","text":"Work email","textStyle":"label"},
  {"id":"field-box","type":"frame","name":"Input","layout":"row","crossAlign":"center","gap":8,"width":"fill","height":44,"padding":[0,12],"radius":"$radius.md","fill":"$color.surface","stroke":{"color":"$color.border-strong","width":1,"align":"inside"},"children":[
    {"id":"field-value","type":"text","name":"Placeholder","text":"name@company.com","textStyle":"body","color":"$color.text-muted","width":"fill"}]},
  {"id":"field-help","type":"text","name":"Helper","text":"We only use it for receipts.","textStyle":"caption","visible":false}]}}]}
```
Error state: `field-box` stroke `$color.danger` + `field-help` visible with what happened + how to fix, icon too.

## 4. Card + token-safe scrim
```json
{"label":"Card","ops":[{"op":"insert","parent":"components","node":{"id":"feature-card","type":"frame","name":"Feature card","component":true,"layout":"column","gap":12,"padding":24,"width":360,"radius":"$radius.lg","fill":"$color.surface","stroke":{"color":"$color.border","width":1,"align":"inside"},"children":[
  {"id":"feature-card-media","type":"rect","name":"Media","width":"fill","height":180,"radius":"$radius.md","fill":[{"type":"image","src":"https://images.unsplash.com/photo-1497366216548-37526070297c?w=1200","fit":"cover"},{"type":"linear","angle":180,"stops":[{"pos":0.5,"color":"$color.surface","opacity":0},{"pos":1,"color":"$color.surface","opacity":0.9}]}]},
  {"id":"feature-card-title","type":"text","name":"Title","text":"Hand off without a meeting","textStyle":"title"},
  {"id":"feature-card-body","type":"text","name":"Body","text":"Specs, tokens and states travel with the file.","textStyle":"body-sm","width":"fill"}]}}]}
```
Gradient stop `opacity` keeps scrims/fades/glows themed in every mode — never hard-code `#0000` / `#000000`.
Vary cards across a page: not every card gets the same radius + border + shadow + icon tile.

## 5. Skeletons
- Landing (1440): root `{layout:"column", width:1440, fill:"$color.bg"}`; each section = full-width frame
  `{layout:"column", crossAlign:"center", padding:["$space.section",32]}` holding a content frame
  `{layout:"column", width:"fill", maxWidth:1200, gap:48}`. Pick sections from the brief — not a fixed
  nav→hero→logos→features→testimonials→pricing→FAQ→CTA march.
- Mobile (402×874): `{layout:"column", padding:[62,20,34,20], gap:24, clip:true, fill:"$color.bg"}`; tab bar
  `{position:"fixed", absolute:true, x:16, right:16, bottom:24, height:64, radius:32}` on `color.surface-raised`
  + border; bottom padding on the screen = bar + safe area.
- Dashboard (1440×900): row `[sidebar 248 column padding 16 gap 4 | main column fill: topbar 64 + content
  padding 32 gap 24]`; grid `columns:["fill",360]` for chart + side panel; tables with right-aligned numbers.

## 6. Section patterns (vary — never one pattern per page)
- Split hero: grid `columns:["fill","fill"]`, gap 64; text one side, a visual built in Dis or cover image.
- Bento: `layout:"grid", columns:4, rows:[220,220], gap:16`, cells with `colSpan`/`rowSpan` 2 mixing a big
  visual, a list, a quote. (`rows:220` would mean 220 row TRACKS — always pass a list or fixed cell heights.)
- Testimonial: one large quote in the display face + name/role row, not six tiny cards.
- Pricing: 2–3 tiers; emphasize one by layout or fill, not by stacking badge + shadow + border.
- Editorial list: numbered rows with hairline dividers; long-form copy beside a sticky visual.
- Proof without a stat strip: a named customer story, a real screenshot, a changelog excerpt.

## 7. Arranging free layers, export, images (design side; syntax in get_guide)
- Loose layers (boards, decorative shapes, absolute badges): `align` / `distribute` — never hand-computed x/y.
- Deliverables: OG 1200×630 jpg, app icon 1024 + 180 png, decks → one vector `pdf` (frame per page), icons/logos
  → `svg` (text as `<text>`, blurs dropped). Save presets on the node (`export` prop); verify result width/height.
- Crop instead of nesting an oversized image in a clipped frame; focus faces with eyes ~⅓ down; read the source
  W×H from the file (e.g. `sips -g pixelWidth -g pixelHeight` on macOS).
- Masks: shaped photos (blob/arch path `mask:"outline"`), soft photo fades (`mask:"alpha"` gradient), poster
  headline cut-outs (heavy text as alpha mask over a photo).
- `lift_subject` (macOS 14+, doc must be saved): photo → big headline → Subject on top = depth (person over text).
- `generate_image` / `edit_image` (user's Google key; paid per image): target the real frame/rect so aspect matches;
  one image unless options were asked for; prompt light + composition + empty space for copy; never bake headlines
  into the image. Ad sets: generate the hero once, then `edit_image mode:"extend"` per size (4:5 → 16:9 → 9:16).
- `vectorize`: create brand color tokens first — colors within ΔE 3 snap to them; `logo` / `illustration` /
  `photo-poster` / `line-art` presets.
