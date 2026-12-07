# Initial editorial palette and shape study — P08 session 11 proposal
2026-12-05. Review only; none of these hex values, shapes, artwork assets or tokens is approved. Existing rules: 13 or more active palettes with count coprime to 12, no seasonal mapping, at least two compatible daily variations per palette, stable recipe persistence, independent event colors, light/dark adaptation and WCAG AA contrast. These are print-inspired seed colors, not functional surface or text tokens. Ink and paper roles are candidates, not verified text pairs. No production assets, dependencies or code.

## Palette seeds
| ID | Family | Name | Paper | Ink | Accent A | Accent B | Accent C |
|---|---|---|---|---|---|---|---|
| 01 | Vivid complementary | Vermilion / cobalt | #F3E8D5 | #242C51 | #D83D27 | #245CB0 | #F6C64A |
| 02 | Earthy and botanical | Olive / apricot | #E9E8D0 | #34462D | #788C44 | #D99465 | #B5BC73 |
| 03 | Contemporary print | Ultramarine / pink | #F4F0E7 | #292B76 | #303DCD | #ED98BD | #CADF55 |
| 04 | Dark editorial | Ink / coral | #252523 | #F2E5CF | #DF604B | #A8A5D6 | #E3CA8D |
| 05 | Vivid complementary | Marigold / plum | #F7E4B5 | #51334D | #EFAF13 | #753D83 | #E88B64 |
| 06 | Earthy and botanical | Moss / rust | #E8E0CF | #314B3F | #53765D | #B65C3A | #CCB179 |
| 07 | Contemporary print | Aqua / cherry | #E1F0E7 | #23434D | #39B5B9 | #D83257 | #F3D45A |
| 08 | Dark editorial | Midnight / chartreuse | #242A42 | #F1F1D9 | #C8D95C | #728ACA | #D49EB4 |
| 09 | Vivid complementary | Rose / forest | #F6DCE4 | #34483B | #D94079 | #36654C | #E8AD4C |
| 10 | Earthy and botanical | Clay / indigo | #E9D8C7 | #343D58 | #AD644E | #536D98 | #C0A270 |
| 11 | Contemporary print | Lilac / tangerine | #E7DEF2 | #47335D | #F17B38 | #8669C4 | #7CB8AC |
| 12 | Dark editorial | Espresso / ice | #332A27 | #F2E9DC | #8FCAD8 | #E4A74F | #BA7774 |
| 13 | Contemporary print | Magenta / mustard | #F2E4CA | #4A2851 | #A62B80 | #D4A12B | #5D9F9C |

13 seeds satisfy the candidate cardinality constraint, not the full catalog lint or contrast requirements. Evaluate all with derived light/dark functional surfaces and real event colors before approval. Do not force a specific color to a calendar month. Daily variants should use compatible accents/crops/type arrangements without changing navigation positions. Each actual palette needs two verified variants and at least one rights-verified compatible bundled artwork. No palette selected for release; order not final.

## Shape study
Candidate curated native shape families: (1) soft rect / capsule; (2) rounded arch / asymmetric rounded rectangle; (3) rounded polygon / scalloped flower where supported by MaterialShapes or AndroidX graphics-shapes; (4) circular / oval compositions. Use shape variation for artwork masks, selected date indicators, decorative editorial elements and widgets, not functional event-card geometry. Native shape presets first; experimental API use only after compatibility/isolation evidence. No bespoke shape framework or fixed custom path collection. Test contrast, clipping, animation, size and accessibility.
 
## Artwork curation review
Candidate directions: botanical and natural-history prints; abstract geometric/printmaking; architectural drawings and maps; landscape/photography; original deterministic procedural graphics. Select real public-domain or CC0 item-level sources, preferably established museum open-access collections, with provenance, credit, redistribution and transformation rights verified. Not every museum object is eligible. No AI production artwork or copied reference images. Candidate initial collection remains 13–20 bundled artworks; optional catalog expansion per existing policy. No artwork selected or rights verified in this study. Next owner session chooses palette direction, art mix, creative shape breadth and daily variation; then curate specific rights-verified objects and representative Schedule/Month/widget specimens, and finalize typography/material tokens.

## Session 11 decision (D198–D200)
Owner approves refining all 13 mood references, with actual Wada combinations as source rather than invented palettes. See WADA_PALETTE_REVIEW.md for source-backed candidate data; prior five-color seeds remain mood references, not historical Wada combinations or final tokens. Owner approves mixed art directions, broad native shape variety, daily accent/type/composition changes and 13–20 initial artworks. See ARTWORK_CANDIDATES.md for first item-level shortlist. All exact values/assets remain provisional.

## Session 15 direction

D212–D214 (session 15, 2026-12-07): subtle monthly tint on neutral functional surfaces; individually curated light/dark derived palettes, not automatic inversion; primary action uses a contrast-safe accent derived from the current Wada combination, superseding the earlier permanent red accent. Functional color roles remain stable within a month; daily variation is limited to editorial accents (and previously agreed typography/composition). System/light/dark preference, semantic error/status roles, provider event colors and local calendar overrides remain independent. No new appearance modes, wallpaper palette, exact role values, implementation or freeze approval.
The original seed palettes are mood references only. SEMANTIC_COLOR_STUDY.md uses actual Wada source IDs and illustrative derived roles. No final shape, palette or tokens approved.

Session 27 proposed role-specific shape review: [EDITORIAL_SHAPE_STUDY.md](EDITORIAL_SHAPE_STUDY.md). No final shape catalog or numeric tokens approved.

Session 27 (D243–D245): D243–D245 (session 27, 2026-12-07): approve a broad curated pool of geometric and organic monthly shape families from supported native presets; use role-compatible variants from the same monthly family rather than stretching an identical silhouette across surfaces. Keep Schedule typography-led with no additional decorative shapes. Native functional shapes and event cards, swatch dimensions, stable date-cell footprint and independent today outline remain consistent. Editorial variation is limited to approved roles such as selected Month date, internal widget compositions and future approved Month artwork masks; respect launcher-owned outer bounds. Selected-date fill replaces heat backing (D229), with independent dot modes. Preserve monthly deterministic identity, Month-only artwork, accessible contrast/fit and reduced motion. No exact preset catalog, dimensions, paths, artwork mask, dependency or implementation approved.
