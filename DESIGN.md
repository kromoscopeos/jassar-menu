# DESIGN.md — قائمة شاي جسار (Shay Jassar menu, page 1)

A printed café menu carried onto the web. The menu **is** the first viewport: no hero, no CTA, no marketing chrome — a guest opens the page to read prices, and reading it is the whole experience. Arabic-only, RTL.

## Concept & story

- **Thesis:** the Canva print menu (cream ground, plum calligraphy, camel-tan accents, desert footer) translated 1:1 into HTML — same world, not a redesign.
- **Own-world rule:** every structural motif is authored for this page (dotted leaders, rosette dividers, desert horizon, fallback icon set). Product imagery comes from the café's own asset library (see *Real assets*). No stock imagery, no emoji, no Canva exports (export was permission-blocked; content extracted via Canva MCP `READ_DESIGN` + vision analysis of the page thumbnail).
- **Source of truth:** design `DAHK6lMY35s` page 1 (`PBxQn5hmSzV1Mrk8`). Page 1 only, per owner.

## Colors

Extracted from the menu thumbnail (PIL palette + vision pass); values as implemented in `:root`:

| Token | Hex | Role |
|---|---|---|
| `--cream` / `--cream-2` | `#f6f1e8` / `#f2ebdc` | page ground (soft vertical gradient) |
| `--plum` | `#5e3641` | display type, structure, camel silhouette |
| `--mauve` | `#6f555c` | secondary text (cup labels, notes) |
| `--camel` / `--camel-ink` | `#a9815c` / `#7d5c39` | icons, leaders, dunes / prices |
| `--tan` | `#cca78c` | near dune, scrollbar thumb |
| `--lavender` | `#9b8797` | footer floral family — footer sprigs are now the café's real lavender artwork |

Cream dominates (~85%); plum carries all reading weight; lavender never leaves the footer.

## Typography

- **Display:** Aref Ruqaa 700 — masthead title «القائمة», brand wordmark. Ruqaa's slanted calligraphic rhythm is the page's voice.
- **Body/UI:** Cairo variable 400–900 — names (700/800), notes (400), prices (800).
- **Self-hosted:** WOFF2 subsets (arabic + latin + latin-ext) fetched from the Google Fonts CSS2 API by `gf_fonts.py`, declared in `fonts.css` with correct `unicode-range`. No runtime font CDN — the page works offline and on Pages.
- Numerals are Western digits inside `direction:ltr; unicode-bidi:isolate` spans so «7 / 6» never flips in RTL.

## Layout

- `max-width:1060px`, centered, `dir="rtl"`, padding `clamp(16px,4vw,32px)`.
- **Masthead:** title at reading start (right), brand lockup (plum rounded badge holding the café's logo mark + شاي جسار + SHAY JASSAR) at left edge — mirrored anchors, same baseline band. The badge exists because the logo is cream-on-cream and vanishes on the page ground without it.
- **Teas:** compact one-line rows <720px → 3-column grid ≥720px → 5-column grid ≥980px (شاي جسار / شاي مدخن / شاي أخضر / كرك / اتاي مغربي). Each: glass row (قزاز 7/6) + paper row (ورق 5/4) with dotted leaders. Rows carry the café's real cup artwork (glass/paper per tea) at 26px mobile / 38px desktop; اتاي مغربي keeps the line-art cup icons (no asset) sized to match the image rows.
- **Specialists & pots/snacks:** 1-col list <860px → 2-col ≥860px. Two-tier rows (تجاي عراقي، نعناع وزعفران) stack both price sets; their leader centers on the name, single-row leaders sit near the price baseline.
- **بف:** photo-card band between pots/snacks and add-ons — 3 equal cards (جبن مالح / جبن شيدر / شيدر هالبينو), enamel-pin artwork ≤170px wide, name under each. No prices yet (owner pending).
- **Add-ons:** centered heading, 2-col → 3-col grid with centered columns (symmetric, no gutter-hugging), no prices (per menu).
- **Footer:** desert horizon SVG, `clamp(120px,20vw,175px)` tall — layered dunes, one-humped dromedary (plum silhouette), lavender sprigs flanking the camel, positioned inside the mobile crop window so they survive `slice` scaling at every width.

## Components

- **Icon set (inline SVG, camel → plum on hover with 1px lift):** line-art fallbacks for items with no café asset — V60 dripper, براد ابو اربعة, اتاي cups, price-set cup glyphs. Hand-authored paths; `role="img"` + Arabic `aria-label` on each.
- **Product imagery:** café artwork composited on transparent WebP (see *Real assets*) — `.cup-img` (26/38px rows), `.item-img` (40px list rows), `.puff-img` (card band). Decorative `alt=""` (item names adjacent as text); explicit width/height prevent CLS. All images load eagerly — total image payload is ~324KB, and lazy-triggering proved unreliable in automated/in-app browsers (WhatsApp in-app webview audience).
- **Dotted leaders:** 1px dotted camel, `opacity:.6`, flex-grow between name and price.
- **Ornament dividers:** fading rule + eight-point rosette (two rotated squares) between bands.
- **Brand mark & favicon:** the café's own logo (`logo.webp`) inside a plum rounded badge; favicon is a plum cup glyph PNG (`favicon.png`).

## Real assets

Source: the café's own library — `Pictures/tea/` (41 PNGs: cups, glasses, dallah, cezve, karkadeh (= `hibiscus.png`), iced tea, pots, nuts, cake, logo, botanical sprigs) and `Pictures/gen/` (enamel-pin-style puff & cake illustrations). 22 sources processed to `assets/img/*.webp` (+ `favicon.png`): 20 menu-item assets + `v60-cup` (from `green tea paper 2.png`, gray-plate flood) + `lavender` (Gemini sprig illustration, white-keyed with soft ramp); `pot-small` and `snack-nuts-small` are processed spares.

Pipeline (scripts in `~/.hermes/cache/scratch/teaproc/`):

1. **Background removal** — flood fill from edges (RGB ≥ 245, tolerance), preserving any source alpha.
2. **Plate pass** — where a light-gray serving plate survived the flood (dominant ring colour ≈ (230,230,230)), a second flood removes it. **Exception — karkadeh:** `hibiscus.png` ships with clean native binary alpha (83.6% opaque, zero semi-transparent pixels) and is used as-is (stray-component removal + crop/resize only). The original flood pipeline eroded its light-pink lid — owner flagged the result as looking bad; re-processed from source alpha 2026-12-13.
3. **Crop + resize** — subject bbox + 8% padding, max-dim 360px, WebP q85.
4. **Sliver fill** — interior transparent components ≤300px filled by multi-source BFS from visible neighbours (contour pinholes from resampling).
5. **Programmatic audit** — per file: transparency %, interior hole components (BFS from border), low-transparency check. **All 20 pass:** zero unintended holes; pot-large keeps its 2,191px handle-loop gap (legitimate negative space). Vision pass on cream-composited sheets confirms silhouettes read cleanly.

Mapping (menu → asset):

| Menu item | Asset |
|---|---|
| شاي جسار / مدخن / أخضر / كرك — قزاز & ورق | `tea-jassar-*`, `tea-smoked-*`, `tea-green-*`, `tea-karak-*` |
| قهوة سعودية | `sp-saudi` |
| قهوة تركية | `sp-turkish` |
| كركدية | `sp-karkadeh` (native source alpha) |
| V60 | `v60-cup` |
| ايس تي | `sp-icedtea` |
| براد | `pot-large` |
| مكسرات مشكلة | `snack-nuts-large` |
| كيك برتقال | `snack-cake` |
| بف ×3 | `puff-salty`, `puff-cheddar`, `puff-jalapeno` |
| masthead badge | `logo` |
| footer lavender clusters | `lavender` |
| favicon | `favicon.png` |

Note: puff/cake artwork is enamel-pin illustration style, not photography — owner asked for «photos»; style flagged for confirmation.

## Motion

- Lavender sprigs sway 7s ease-in-out alternate, staggered via `--d` delays (`transform-box:fill-box`).
- Icon hover: color shift + `translateY(-1px)`.
- `prefers-reduced-motion: reduce` disables sway and transitions.
- No entrance animations — a menu is read, not performed.

## Craft floor

Self-hosted fonts only · no emoji-as-icons · no kicker/eyebrow labels · no gradient text · no one-sided accent bars · no offset shadows · themed scrollbar, selection, `:focus-visible`, `caret-color` · skip-link to `#menu` · OG meta + `ar_SA` locale · semantic landmarks (`header/main/section/footer`, `aria-label` bands) · `theme-color` cream.

## Known owner-facing ambiguities (flagged, not blocking)

- Calorie values («السعرات») illegible at thumbnail resolution — omitted pending owner's numbers.
- براد ابو اربعة read as 7; V60 size pricing; اتاي مغربي vs شاي مغربي — confirm with owner before print reuse.
- بف variants have no prices yet — awaiting owner's numbers.