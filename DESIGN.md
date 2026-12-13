# DESIGN.md — قائمة شاي جسار (Shay Jassar menu, page 1)

A printed café menu carried onto the web. The menu **is** the first viewport: no hero, no CTA, no marketing chrome — a guest opens the page to read prices, and reading it is the whole experience. Arabic-only, RTL.

## Concept & story

- **Thesis:** the Canva print menu (cream ground, plum calligraphy, camel-tan accents, desert footer) translated 1:1 into HTML — same world, not a redesign.
- **Own-world rule:** every motif is authored for this page (inline SVG icon set, dotted leaders, rosette dividers, desert horizon). No stock imagery, no emoji, no Canva exports (export was permission-blocked; content extracted via Canva MCP `READ_DESIGN` + vision analysis of the page thumbnail).
- **Source of truth:** design `DAHK6lMY35s` page 1 (`PBxQn5hmSzV1Mrk8`). Page 1 only, per owner.

## Palette

Extracted from the menu thumbnail (PIL palette + vision pass):

| Token | Hex | Role |
|---|---|---|
| `--cream` / `--cream-2` | `#f6f1e8` / `#f2ebdc` | page ground (soft vertical gradient) |
| `--plum` | `#5e3641` | display type, structure, camel silhouette |
| `--mauve` | `#7b6167` | secondary text (cup labels, notes) |
| `--camel` / `--camel-ink` | `#a9815c` / `#8a6742` | icons, leaders, dunes / prices |
| `--tan` | `#cca78c` | near dune, scrollbar thumb |
| `--lavender` | `#9b8797` | footer florals **only** |

Cream dominates (~85%); plum carries all reading weight; lavender never leaves the footer.

## Typography

- **Display:** Aref Ruqaa 700 — masthead title «القائمة», brand wordmark. Ruqaa's slanted calligraphic rhythm is the page's voice.
- **Body/UI:** Cairo variable 400–900 — names (700/800), notes (400), prices (800).
- **Self-hosted:** WOFF2 subsets (arabic + latin + latin-ext) fetched from the Google Fonts CSS2 API by `gf_fonts.py`, declared in `fonts.css` with correct `unicode-range`. No runtime font CDN — the page works offline and on Pages.
- Numerals are Western digits inside `direction:ltr; unicode-bidi:isolate` spans so «7 / 6» never flips in RTL.

## Layout

- `max-width:1060px`, centered, `dir="rtl"`, padding `clamp(16px,4vw,32px)`.
- **Masthead:** title at reading start (right), brand lockup (octagon cup mark + شاي جسار + SHAY JASSAR) at left edge — mirrored anchors, same baseline band.
- **Teas:** compact one-line rows <720px → 3-column grid ≥720px → 5-column grid ≥980px (شاي جسار / شاي مدخن / شاي أخضر / كرك / اتاي مغربي). Each: glass row (قزاز 7/6) + paper row (ورق 5/4) with dotted leaders.
- **Specialists & pots/snacks:** 1-col list <860px → 2-col ≥860px. Two-tier rows (تجاي عراقي، نعناع وزعفران) stack both price sets; their leader centers on the name, single-row leaders sit near the price baseline.
- **Add-ons:** centered heading, 2-col → 3-col grid, no prices (per menu).
- **Footer:** desert horizon SVG, `clamp(120px,20vw,175px)` tall — layered dunes, one-humped dromedary (plum silhouette), lavender sprigs flanking the camel, positioned inside the mobile crop window so they survive `slice` scaling at every width.

## Components

- **Icon set (inline SVG, 30px, camel → plum on hover with 1px lift):** glass cup, paper cup, dallah (conical lid + finial + upward spout), rakwa (cezve: flared neck, spout, long handled), V60 dripper, karkadeh jar, iced-tea glass (straw + ice), water ewer (براد), nut plate, orange cake slice. All hand-authored paths; `role="img"` + Arabic `aria-label` on each.
- **Dotted leaders:** 1px dotted camel, `opacity:.6`, flex-grow between name and price.
- **Ornament dividers:** fading rule + eight-point rosette (two rotated squares) between bands.
- **Brand mark & favicon:** octagon + cup glyph; favicon is the same mark, plum on cream, as a data-URI SVG.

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