# DESIGN.md — قائمة شاي جسار (Shay Jassar menu, page 1)

A printed café menu carried onto the web. The menu **is** the first viewport: no hero, no CTA, no marketing chrome — a guest opens the page to read prices, and reading it is the whole experience. Arabic-only, RTL.

## Concept & story

- **Thesis:** the Canva print menu (cream ground, plum calligraphy, camel-tan accents, desert footer) translated 1:1 into HTML — same world, not a redesign.
- **Own-world rule:** every structural motif is authored for this page (dotted leaders, rosette dividers, fallback icon set). Product imagery and footer artwork come from the café's own asset library (see *Real assets*). No stock imagery, no emoji, no Canva exports (export was permission-blocked; content extracted via Canva MCP `READ_DESIGN` + vision analysis of the page thumbnail).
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
- **Teas:** compact one-line rows <720px → 4-column grid ≥720px — 7 items, 4+3 on desktop (شاي جسار / شاي مدخن / شاي أخضر / كرك / شاي مغربي / شاي عراقي / نعناع وزعفران). Each: glass row (قزاز) + paper row (ورق) with dotted leaders. The four core teas carry the café's real cup artwork (glass/paper per tea) at 26px mobile / 38px desktop; the three owner-moved items keep hand-drawn line-art cup icons sized to match the image rows.
- **Specialists & pots/snacks:** 1-col list <860px → 2-col ≥860px. Specialists (5): قهوة سعودية / قهوة تركية / كركدية / V60 / ايس تي — single-line rows with the café's real vessel artwork and dotted leaders (تجاي عراقي and نعناع وزعفران moved to the tea grid per owner). Pots & snacks: براد (real pot art), مكسرات مشكلة, كيك برتقال.
- **بف:** photo-card band between pots/snacks and add-ons — 3 equal cards (جبن مالح / جبن شيدر / شيدر هالبينو), enamel-pin artwork ≤170px wide, name under each. No prices yet (owner pending).
- **Add-ons:** centered heading, 2-col → 3-col grid with centered columns (symmetric, no gutter-hugging), no prices (per menu).
- **Footer:** `clamp(120px,20vw,175px)`-tall scene band built from the café's real artwork — the wide watercolor camel-on-dunes strip (`camel-dunes.webp`, 2200×275, 8:1 aspect) cover-fit so it clips horizontally at any viewport ratio, its bottom edge alpha-faded into the cream; the café's lavender botanical corner art (`lavender-corner.webp`) placed bottom-right and bottom-left (mirrored) at 82% height, framing the scene symmetrically.

## Components

- **Icon set (inline SVG, camel → plum on hover with 1px lift):** line-art glass/paper cup glyphs for the three tea items without café artwork (شاي مغربي، شاي عراقي، نعناع وزعفران), sized to match the image rows. Hand-authored paths; `role="img"` + Arabic `aria-label` on each.
- **Product imagery:** café artwork composited on transparent WebP (see *Real assets*) — `.cup-img` (26/38px rows), `.item-img` (40px list rows), `.puff-img` (card band). Decorative `alt=""` (item names adjacent as text); explicit width/height prevent CLS. All images load eagerly — total image payload is ~460KB, and lazy-triggering proved unreliable in automated/in-app browsers (WhatsApp in-app webview audience).
- **Dotted leaders:** 1px dotted camel, `opacity:.6`, flex-grow between name and price.
- **Ornament dividers:** fading rule + eight-point rosette (two rotated squares) between bands.
- **Brand mark & favicon:** the café's own logo (`logo.webp`) inside a plum rounded badge; favicon is a plum cup glyph PNG (`favicon.png`).

## Real assets

Source: the café's own library — `Pictures/tea/` (cups, glasses, dallah, cezve, karkadeh (= `hibiscus.png`), iced tea, pots, nuts, cake, logo, botanical sprigs, wide camel-on-dunes watercolor, lavender botanical corner art) and `Pictures/gen/` (enamel-pin-style puff & cake illustrations). 24 WebPs + `favicon.png` in `assets/img/`: 19 menu-item assets, `logo`, the two footer-scene pieces (`camel-dunes`, `lavender-corner`), and 2 processed spares (`pot-small`, `snack-nuts-small`). The former Gemini-sprig `lavender.webp` was removed in favor of the café's real lavender artwork.

Pipeline (scripts in `~/.hermes/cache/scratch/teaproc/`):

1. **Background removal** — flood fill from edges (RGB ≥ 245, tolerance), preserving any source alpha.
2. **Plate pass** — where a light-gray serving plate survived the flood (dominant ring colour ≈ (230,230,230)), a second flood removes it. **Exception — karkadeh:** `hibiscus.png` ships with clean native binary alpha (83.6% opaque, zero semi-transparent pixels) and is used as-is (stray-component removal + crop/resize only). The original flood pipeline eroded its light-pink lid — owner flagged the result as looking bad; re-processed from source alpha 2026-12-13.
3. **Crop + resize** — subject bbox + 8% padding, max-dim 360px, WebP q85.
4. **Sliver fill** — interior transparent components ≤300px filled by multi-source BFS from visible neighbours (contour pinholes from resampling).
5. **Programmatic audit** — per file: transparency %, interior hole components (BFS from border), low-transparency check. **All 20 pass:** zero unintended holes; pot-large keeps its 2,191px handle-loop gap (legitimate negative space). Vision pass on cream-composited sheets confirms silhouettes read cleanly.

Footer scene art (separate pipeline):

6. **Wide camel strip** (source 5632×704) — semi-alpha sky residue killed outside the camel columns, opaque distant-ridge tips preserved, smoothstep alpha fade over the bottom 18% so the dunes melt into the page; exported 2200×275.
7. **Lavender corner** (botanical corner art, 2720×1530) — two-pass saturation keying against the white ground, then residue sweeps: faint warm-neutral haze and isolated low-saturation specks removed from the sky zone while saturated purple spikes (and their 2px halos) are protected; exported 711×400.

Mapping (menu → asset):

| Menu item | Asset |
|---|---|
| شاي جسار / مدخن / أخضر / كرك — قزاز & ورق | `tea-jassar-*`, `tea-smoked-*`, `tea-green-*`, `tea-karak-*` |
| قهوة سعودية | `sp-saudi` |
| قهوة تركية | `sp-turkish` |
| كركدية | `sp-karkadeh` (native source alpha) |
| V60 | `v60-cup` (coffee-cup cutout from `coffee.png`) |
| ايس تي | `sp-icedtea` |
| براد | `pot-large` |
| مكسرات مشكلة | `snack-nuts-large` |
| كيك برتقال | `snack-cake` |
| بف ×3 | `puff-salty`, `puff-cheddar`, `puff-jalapeno` |
| masthead badge | `logo` |
| footer camel-on-dunes strip | `camel-dunes` |
| footer lavender corners | `lavender-corner` |
| favicon | `favicon.png` |

Note: puff/cake artwork is enamel-pin illustration style, not photography — owner asked for «photos»; style flagged for confirmation.

## Motion

- Icon hover: color shift + `translateY(-1px)`.
- `prefers-reduced-motion: reduce` disables transitions.
- No entrance animations and no footer motion — a menu is read, not performed.

## Craft floor

Self-hosted fonts only · no emoji-as-icons · no kicker/eyebrow labels · no gradient text · no one-sided accent bars · no offset shadows · themed scrollbar, selection, `:focus-visible`, `caret-color` · skip-link to `#menu` · OG meta + `ar_SA` locale · semantic landmarks (`header/main/section/footer`, `aria-label` bands) · `theme-color` cream.

## Known owner-facing ambiguities (flagged, not blocking)

- Calorie values («السعرات») illegible at thumbnail resolution — omitted pending owner's numbers.
- براد ابو اربعة read as 7; V60 size pricing — confirm with owner before print reuse. (Renames اتاي مغربي → شاي مغربي and تجاي عراقي → شاي عراقي were directed by the owner, Dec 2026.)
- بف variants have no prices yet — awaiting owner's numbers.