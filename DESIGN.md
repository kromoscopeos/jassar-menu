# DESIGN.md — قائمة شاي جسار (Shay Jassar menu, page 1)

A printed café menu carried onto the web. The menu **is** the first viewport: no hero, no CTA, no marketing chrome — a guest opens the page to read prices, and reading it is the whole experience. Arabic-only, RTL.

## Concept & story

- **Thesis:** the Canva print menu (cream ground, plum calligraphy, camel-tan accents, desert footer) translated 1:1 into HTML — same world, not a redesign.
- **Own-world rule:** every structural motif is authored for this page (rosette dividers). Product imagery and footer artwork come from the café's own asset library (see *Real assets*). No stock imagery, no emoji, no Canva exports (export was permission-blocked; content extracted via Canva MCP `READ_DESIGN` + vision analysis of the page thumbnail).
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
- **Riyal symbol font:** every price carries the new official Saudi riyal sign ⃁ (U+20C1 SAUDI RIYAL SIGN, Unicode 17.0 — an atomic symbol, *not* the old ﷼ U+FDFC). No widespread font ships the glyph yet, so a 1.2 KB single-glyph subset of Noto Naskh Arabic's U+20C1 is self-hosted as `assets/fonts/riyal-sign.woff2` — `'Riyal Sign'` @font-face, `unicode-range: U+20C1`, wght 400–700 — listed first in both font stacks: zero cost to every other character, symbol renders identically on every device. Per SAMA usage rules the symbol sits to the **left** of each number with a space: «⃁ 7».
- Numerals are Western digits inside `direction:ltr; unicode-bidi:isolate` spans so «7 / 6» never flips in RTL.

## Layout

- `max-width:1060px`, centered, `dir="rtl"`, padding `clamp(16px,4vw,32px)`.
- **Masthead:** title at reading start (right), brand lockup (plum rounded badge holding the café's logo mark + شاي جسار + SHAY JASSAR) at left edge — mirrored anchors, same baseline band. The badge exists because the logo is cream-on-cream and vanishes on the page ground without it.
- **Item cards — every section, owner-directed (Dec 2026): «make all sections like the puff section, big item images».** One shared `.menu-cards` grid: big artwork in a fixed-height `.card-media` band (`clamp(96px,14vw,150px)`, bottom-aligned, `object-fit:contain`), name under it, prices under that. 2 columns on mobile; an odd last card centers itself.
- **Teas:** 2-col mobile → 4-col ≥720px — 7 items in two rows (row 1: شاي جسار / شاي مدخن / شاي أخضر; row 2: كرك / شاي مغربي / شاي عراقي / نعناع وزعفران). Each card shows BOTH vessel artworks side by side (glass + paper, bottom-aligned), then two price rows قزاز / ورق (7/6, 5/4; karak priced by owner Dec 2026 at 8/7 glass, 6/5 paper). **شاي مدخن is a double-width feature card** (`.tea-wide`, `grid-column:span 2`): its artwork is a near-square glass + landscape paper pair whose natural width overflows a normal card into the neighbours (owner: «wide enough to go near the items around it»); spanning 2 columns — 7 teas + 1 span = exactly 8 units = two full 4-col rows — renders the pair at the same band height as its neighbours with zero encroachment, and mobile dense flow wraps the full-width feature row with no holes. `min-width:0` on `.card-media img` is the containment safety net (flex refuses to shrink an img below its intrinsic width otherwise). The four core teas their own cup artwork; شاي مغربي and شاي عراقي reuse the red-tea (شاي جسار) glass/paper artwork per owner («they look the same in reality»); نعناع وزعفران uses its own pin-style mint-saffron illustration (tinted glass + owner's paper cup).
- **Specialists & pots/snacks:** same card grid. Specialists (5): 2-col mobile → 3-col ≥720px → 5-across ≥860px — قهوة سعودية (دلة مع التمر) / قهوة تركية / كركدية / V60 (كبير / صغير) / ايس تي, single vessel artwork + price. Pots & snacks (4): 2-col → 4-col ≥720px — براد (كبير 20 / وسط 17 / صغير 14), براد ابو اربعة (7), مكسرات مشكلة (كبير 7 / صغير 5), كيك برتقال (5).
- **بف:** photo-card band between pots/snacks and add-ons — 3 equal cards (جبن مالح / جبن شيدر / شيدر هالبينو), enamel-pin artwork ≤170px wide, name under each, price «⃁ 2» under the name (owner: «add price 2 to بف», Dec 2026). The original template the other sections were converted to.
- **Add-ons:** centered heading, 2-col → 3-col grid with centered columns (symmetric, no gutter-hugging), no prices (per menu).
- **Footer:** full-bleed scene band — `width:100vw` pulled out of the page padding via `margin-inline:calc(50% - 50vw)`, with `html{overflow-x:clip}` so the 100vw trick never adds a scrollbar — so the artwork reaches the window edges on every viewport. `clamp(120px,20vw,175px)`-tall, built from the café's real artwork: the wide watercolor camel-on-dunes strip (`camel-dunes.webp`, 2200×275, 8:1 aspect) cover-fit so it clips horizontally at any viewport ratio and spans the full width behind the corners, its bottom edge alpha-faded into the cream; the café's lavender botanical corner art as a dedicated unmirrored pair (`lavender-corner-left` / `lavender-corner-right`) anchored flush to the window's left and right edges at 82% height.

## Components

- **Icon set:** retired — no line-art menu-item glyphs remain; the last two (tea cups, then the براد ابو اربعة pot) were replaced with café artwork. Inline SVG survives only as decorative ornament dividers.
- **Product imagery:** café artwork composited on transparent WebP (see *Real assets*) — `.card-media img` (all item cards; `height:100%; width:auto; max-width:100%; object-fit:contain`, bottom-anchored) and `.puff-img` (≤170px band). Decorative `alt=""` (item names adjacent as text); explicit width/height prevent CLS. All images load eagerly — total image payload is ~488KB, and lazy-triggering proved unreliable in automated/in-app browsers (WhatsApp in-app webview audience).
- **Dotted leaders:** retired with the row layouts — the card grids are centered columns, so prices sit under names without leaders (owner: all sections in puff-card style, Dec 2026).
- **Ornament dividers:** fading rule + eight-point rosette (two rotated squares) between bands.
- **Brand mark & favicon:** the café's own logo (`logo.webp`) inside a plum rounded badge; favicon is a plum cup glyph PNG (`favicon.png`).

## Real assets

Source: the café's own library — `Pictures/tea/` (cups, glasses, dallah, cezve, karkadeh (= `hibiscus.png`), iced tea, pots, nuts, cake, logo, botanical sprigs, wide camel-on-dunes watercolor, lavender botanical corner art, mint-saffron pin illustration, 4-compartment snack tray, enamel teapot pin) and `Pictures/gen/` (enamel-pin-style puff & cake illustrations). 26 WebPs + `favicon.png` in `assets/img/`: 22 menu-item assets, `logo`, the three footer-scene pieces (`camel-dunes`, `lavender-corner-left`, `lavender-corner-right`); unused files live in `assets/img/unused/` (processed spare `pot-small`, page-1 thumbnail `menu-p1-thumb`). The former Gemini-sprig `lavender.webp` was removed in favor of the café's real lavender artwork; the `snack-nuts-*` pair was superseded by the café's real 4-compartment tray.

Pipeline (scripts in `~/.hermes/cache/scratch/teaproc/`):

1. **Background removal** — flood fill from edges (RGB ≥ 245, tolerance), preserving any source alpha.
2. **Plate pass** — where a light-gray serving plate survived the flood (dominant ring colour ≈ (230,230,230)), a second flood removes it. **Native-alpha exceptions — karkadeh, mint saffron, snack tray, abu-arbaa pot & both tea paper cups:** `hibiscus.png` ships with clean native binary alpha (83.6% opaque, zero semi-transparent pixels); `mint saffron.png`, `tray_big*.png` and `teapot_small*.png` ship with clean native alpha (single component, zero strays) — all bypass keying (stray-component removal + crop/resize only). The original flood pipeline eroded karkadeh's light-pink lid — owner flagged the result as looking bad; re-processed from source alpha 2026-12-13. The owner's background-removed drop (2026-12-13) then replaced both tea paper cups: `fire_tea_paper.png_ed7d7ad8.png` → `tea-smoked-paper.webp` (360×305, شاي مدخن) and `tea_paper_2.png_223f97c0.png` → `tea-jassar-paper.webp` (268×360, شاي جسار/مغربي/عراقي) — single component, zero strays, zero pinholes; the flood-processed predecessors had carried residual drop-shadow artifacts, the new cutouts are shadow-free. The green-tea paper cup (`tea-green-paper.webp`) followed the same fix on 2026-12-28 at owner direction: its flood-processed cutout still carried the source's gray cast shadow along the cup's right flank; re-processed from `green tea paper 2.png` (1856×2296, the variant matching the published artwork — `green tea paper.png` is squatter/oranger with a sparkle glyph, `green tea paper weird.png` has a vivid amber liquid) through a Google Flow image edit (remove shadow → fully transparent background, artwork unchanged; 2K download `green_tea_paper_2.png_e7e47d5e.png`, 1752×2336 native alpha, single component, one stray pixel removed) then the standard crop/resize → 260×360 WebP q85. Audit: zero interior holes, clean silhouette at render size on cream.
3. **Crop + resize** — subject bbox + 8% padding, max-dim 360px, WebP q85.
4. **Sliver fill** — interior transparent components ≤300px filled by multi-source BFS from visible neighbours (contour pinholes from resampling).
5. **Programmatic audit** — per file: transparency %, interior hole components (BFS from border), low-transparency check. **All 21 pass:** zero unintended holes; pot-barad and pot-abuarbaa keep their handle-loop gaps (2,191px / 2,078px — legitimate negative space). mint-saffron's glass interior (mouth + headspace) is tinted with a pale sage sampled from its own liquid surface during processing — the owner's 2048px redraw leaves it transparent, which read as missing fill against the cream page at row size. Vision pass on cream-composited sheets confirms silhouettes read cleanly.

Footer scene art (separate pipeline):

6. **Wide camel strip** (source 5632×704) — semi-alpha sky residue killed outside the camel columns, opaque distant-ridge tips preserved, smoothstep alpha fade over the bottom 18% so the dunes melt into the page; exported 2200×275.
7. **Lavender corners** (owner's heavy-variant pair, 2720×1530 each) — native-alpha sources: stray-component removal (<500px) + neutral-residue sweep (sat<0.20, alpha 6–169) with a 2px halo around purple-tinted pixels so the intentional pale-lavender depth wash survives; full-canvas export 711×400 each — `lavender-corner-left` / `lavender-corner-right`, placed unmirrored (the `scaleX(-1)` on the left corner is retired).

Mapping (menu → asset):

| Menu item | Asset |
|---|---|
| شاي جسار / مدخن / أخضر / كرك — قزاز & ورق | `tea-jassar-*`, `tea-smoked-*`, `tea-green-*`, `tea-karak-*` |
| شاي مغربي / شاي عراقي — قزاز & ورق | reuse `tea-jassar-glass` / `tea-jassar-paper` (owner: same drink in reality) |
| نعناع وزعفران — قزاز & ورق | `mint-saffron.webp` (قزاز — pin-style cutout, native alpha, tinted glass interior) + `mint-saffron-paper.webp` (ورق — owner's paper-cup version, solid cup, no tint needed) |
| قهوة سعودية | `sp-saudi` |
| قهوة تركية | `sp-turkish` |
| كركدية | `sp-karkadeh` (native source alpha) |
| V60 | `v60-cup` (coffee-cup cutout from `coffee.png`) |
| ايس تي | `sp-icedtea` |
| براد | `pot-barad` |
| براد ابو اربعة | `pot-abuarbaa` (enamel teapot pin cutout, native alpha) |
| مكسرات مشكلة | `snack-tray` (4-compartment tray, native alpha; superseded `snack-nuts-*`) |
| كيك برتقال | `snack-cake` |
| بف ×3 | `puff-salty`, `puff-cheddar`, `puff-habanero` |
| masthead badge | `logo` |
| footer camel-on-dunes strip | `camel-dunes` |
| footer lavender corners | `lavender-corner-left`, `lavender-corner-right` |
| favicon | `favicon.png` |

Note: puff/cake, mint-saffron, snack-tray and abu-arbaa-pot artwork is enamel-pin illustration style, not photography — owner supplied these as the items' «photos»; style flagged for confirmation.

## Motion

- Static page: hover accents died with the icon set; the only transition left is the skip-link reveal (`top .2s ease`).
- No entrance animations and no footer motion — a menu is read, not performed.

## Craft floor

Self-hosted fonts only · no emoji-as-icons · no kicker/eyebrow labels · no gradient text · no one-sided accent bars · no offset shadows · themed scrollbar, selection, `:focus-visible`, `caret-color` · skip-link to `#menu` · OG meta + `ar_SA` locale · semantic landmarks (`header/main/section/footer`, `aria-label` bands) · `theme-color` cream.

## Known owner-facing ambiguities (flagged, not blocking)

- Calorie values («السعرات») illegible at thumbnail resolution — omitted pending owner's numbers.
- براد ابو اربعة read as 7; V60 size pricing — confirm with owner before print reuse. (Renames اتاي مغربي → شاي مغربي and تجاي عراقي → شاي عراقي were directed by the owner, Dec 2026.)
- ~~بف variants have no prices yet — awaiting owner's numbers~~ Resolved Dec 2026: owner set all three بف variants at «⃁ 2», and directed the new official Saudi riyal sign (U+20C1) beside every price site-wide, following SAMA placement rules (left of the number, with a space).