# Product

<!-- impeccable:product-schema 1 -->

<!-- Written from the explicit brief (plan-round answers: page 1 only, style based on the Canva
menu, enhance with impeccable, Arabic only). Structured question tooling does not render for this
user, so facts not answered directly are marked [Inferred]. -->

## Platform

web

## Stack

Static HTML/CSS with minimal vanilla JS; no build step. Constrained by the GitHub Pages deploy
target — the user approved "self-contained HTML/CSS" in the plan round. [Delegated: choice was
offered in the plan; the deploy target decides.]

## Users

Customers of Shay Jassar (شاي جسار), a tea café — mainly on phones (shared via WhatsApp / QR),
scanning drinks and prices in Arabic. [Inferred from brief: café menu page; audience not stated
explicitly.]

## Product Purpose

Present the café's page-1 menu — drinks in columns plus an add-ons band, with prices — as a fast,
readable Arabic web page that carries the Canva menu's design into the web. Success: a customer on
a phone can scan the whole menu and read every item and price clearly.

## Positioning

The content is the café's real printed menu (Canva design "منيو شاي جسار", page 1). The page's
claim is fidelity to that brand world — palette, motifs, and calligraphic identity — carried into
web craft.

## Operating Context

- Source of truth: Canva design `DAHK6lMY35s` ("منيو شاي جسار"), page 1 — content read via Canva
  MCP `READ_DESIGN`; layout/style from the page-1 thumbnail.
- Canva export is permission-blocked for the connected account: no original artwork/logos can be
  exported; motifs are recreated in code/SVG.
- Deploy: GitHub Pages under `kromoscopeos`, repo `jassar-menu` (public — required for free Pages).
- The owner (Adel) confirms items/prices before the page goes live.

## Since the first build (owner-directed, Dec 2026)

- The café supplied a real asset library (`Pictures/tea/`, `Pictures/gen/`): all product imagery is now the café's own artwork (cups, vessels, puff pins, logo), and the footer uses the café's real wide camel-on-dunes watercolor + lavender botanical corner art (owner's heavy left/right pair, unmirrored) — superseding the "recreate motifs generically" constraint for imagery.
- Owner restructured content: اتاي مغربي → شاي مغربي and تجاي عراقي → شاي عراقي (renames); شاي عراقي + نعناع وزعفران moved into the tea grid (7 teas, 4+3 desktop); specialists trimmed to 5; a بف photo-card band added; the V60 icon re-sourced to a coffee-cup cutout.
- Artwork reuse approved by owner: شاي مغربي + شاي عراقي display the red-tea (شاي جسار) glass/paper artwork («they look the same in reality»); نعناع وزعفران uses its own pin-style mint-saffron illustration. Tea line-art cup icons retired — every tea row now shows artwork. The owner also supplied a 2048px redraw of the mint-saffron illustration (monogram on the glass, mint + saffron garnish); its transparent glass headspace is tinted pale sage in processing so it reads as poured-to-level rather than missing fill on the cream page. A later owner drop added the paper-cup version of the same illustration — the ورق row now shows it (`mint-saffron-paper`), retiring the glass/paper single-asset exception.
- Owner supplied the remaining café assets: the 4-compartment snack tray (مكسرات مشكلة) and the enamel abu-arbaa teapot (براد ابو اربعة) — the last line-art menu icon is gone; every illustrated menu item now shows café artwork.
- Owner supplied background-removed versions of the two tea paper cups (fire tea → شاي مدخن, red tea → شاي جسار/مغربي/عراقي), 2026-12-13: cleaner cutouts than the flood-processed originals (same drawings, no residual drop shadow); they are now the site's paper-cup artwork for those items.
- Owner layout directive (Dec 2026): «make all sections like the puff section, big item images» — teas, specialists, and pots/snacks converted from compact rows to the بف band's card style: big artwork (fixed ~96–150px media band, bottom-aligned), name under, prices under; tea cards show both vessel artworks (قزاز + ورق) side by side with their two price rows. Dotted leaders retired with the row layouts; all prices preserved exactly.
- Where the owner's live instructions conflict with strict Canva page-1 fidelity, the owner's instructions win; prices still must never be invented.
- Owner pricing + currency directive (Dec 2026): «add price 2 to بف» — all three بف variants priced at 2; «use the riyal symbol next to prices» — every price site-wide now carries the new official Saudi riyal sign ⃁ (U+20C1 SAUDI RIYAL SIGN, Unicode 17.0, approved by King Salman Feb 2025 via SAMA — distinct from the old ﷼ U+FDFC), placed per SAMA's usage rules to the left of the number with a space. Since no widespread font ships the glyph yet, the page self-hosts a 1.2 KB single-glyph subset (Noto Naskh Arabic → `assets/fonts/riyal-sign.woff2`, `'Riyal Sign'` @font-face gated to `unicode-range: U+20C1`) so the symbol renders on every device immediately.
- Karak pricing (Dec 2026): owner — «karak is priced now at 7/8 glass 5/6 paper»; rendered per the site's large-first pair convention (subtitle «الأسعار: كبير / صغير»): قزاز ⃁ 8 / ⃁ 7, ورق ⃁ 6 / ⃁ 5 (karak replaces the default tea prices 7/6, 5/4).
- Owner directive (Dec 28, 2026): the شاي أخضر paper-cup artwork carried a residual gray drop shadow along its right flank (left over from flood processing of the source drawing). «green tea image has shadow that needs eliminating — use google flow … it has great transparency support». Reprocessed via a Google Flow image edit (shadow removed, fully transparent background, artwork unchanged); `tea-green-paper.webp` replaced, now 260×360 shadow-free.

## Capabilities and Constraints

- Single page; Arabic only (RTL); page-1 menu content only (drinks columns + add-ons band + prices).
- Items, sizes, and prices must match Canva page 1; user confirms the reconciled list before deploy.
- No build tooling; must work as a static GitHub Pages site.

## Brand Commitments

- Name: شاي جسار / Shay Jassar (binding, from the Canva design).
- Visual world pinned by the user: "style based on the menu" — the Canva page-1 design's world:
  warm cream ground, plum/maroon display type, camel-tan accents, lavender footer florals,
  cup-icon price rows, illustrated add-ons band — "enhance with impeccable" (web craft, not
  replacement).

## Evidence on Hand

- Page-1 text extraction (Canva READ_DESIGN): item names; cup-size labels (كوب قزاز / كوب ورق,
  كبير / صغير); price pairs (e.g. 7 / 6, 5 / 4, 7 / 5); calories lines (السعرات); براد prices
  (كبير 20 / وسط 17 / صغير 14); add-ons list (نعناع، حبق، زعتر، شيح، خزامة، سكر استيفيا،
  نعناع وزعفران، كيك برتقال).
- Page-1 thumbnail (extraction evidence, not used on the page): `assets/img/unused/menu-p1-thumb.png` (376×530).
- Palette extracted from the thumbnail: cream ground #f2ebdc–#f6f1e8; plum #5e3641; mauve #7b6167;
  lavender #9b8797; camel/tan #a9815c, #cca78c; warm greys #a7998b / #827973.
- Absences: no exported Canva assets (original logo/illustrations) — do not fabricate the café's
  logo; recreate motifs generically or use neutral cup/plant iconography.

## Product Principles

- Prices and items are truth: the page mirrors the printed menu; never invent or alter a price.
- Phone-first: the café's customers scan this on a phone; legibility beats decoration.
- The Canva world, carried into web craft: enhance the pinned identity, do not replace it.

## Accessibility & Inclusion

- Arabic RTL is the primary reading direction; semantic HTML structure; price/label contrast
  sufficient for casual phone reading in bright café light.