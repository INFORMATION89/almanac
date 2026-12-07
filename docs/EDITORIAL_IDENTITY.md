# Editorial identity — P08 technical specification and algorithm review
2026-12-05. Implements approved D092, D095–D096, D102–D110, D114–D115 without changing them. Visual values (palettes, artworks, shapes, templates, type tokens) are owner-collaborative P06/P08 work and are **not** defined here. No assets selected, downloaded or generated.

> **Active artwork scope (D209–D211):** Month-only artwork presentation for now. Earlier Schedule/widget artwork references below are historical or deferred. Retain palette, typography and native decorative shapes on those surfaces; do not render catalog artwork there. See EDITORIAL_PAIRING_STUDY.md and DECISIONS.md. No implementation authorization.

## 1. Review of the earlier proposed algorithm (DESIGN_DIRECTION.md)
| Concern | Finding | Resolution |
|---|---|---|
| Determinism | "Stable seed" was unspecified; language hash functions (Rust `DefaultHasher`, Kotlin `hashCode`) are not stable across versions/platforms; floating-point colour math can differ across devices. | No hashing or RNG at all: selection uses modular rotation over curated order fields and integer arithmetic only (§3). Pixel treatments use integer math so output is byte-identical (golden checksums). |
| Repetition avoidance | "Avoid nearby repetition" needs history; using whatever the user viewed makes results depend on viewing order. | Pure forward chain from a fixed epoch with a bounded exclusion window (§3.2); cost is linear in months and trivial. |
| Stability across catalog updates | Recomputing from the latest catalog changes past dates (violates D110). | Persist each resolved month recipe on first use; recompute only on legal withdrawal of a referenced asset (§4). |
| Annual change of the same month (D102) | Not guaranteed by naive `month mod palettes`. | Require palette count p ≥ 13 and coprime with 12: the same calendar month then gets a different palette for p consecutive years. |
| Performance | Runtime image processing per open would be wasteful. | Process once per rendition, LRU cache, size buckets (§5). |
| Maintainability | Risk of a custom rendering framework. | Four fixed treatments as small pure functions; everything else is curated data validated by a catalog lint test. No shader pipeline, no runtime ML, no generic plugin system. |
| Licensing | Algorithm original; no third-party code needed. Ordered dithering (Bayer matrices) and halftone screens are public mathematical techniques. A maintained crate offering only error-diffusion dithering exists, but ordered/halftone two-tone output is ~tens of lines; documented as a justified gap under RULES.md rule 1 (owner approval at freeze). Assets: CC0/public domain only for bundled items; fonts OFL 1.1. |

## 2. Catalog (versioned data file in the repository; schema frozen at M3-08)
- `catalog_version` (monotonic int), `algorithm_version`, `epoch` (fixed year-month, proposed 2000-01).
- **Palette**: stable `id`; `rotation_order`; month colours as named design tokens (values chosen in P08 with owner); `daily_variants` (≥2 curated related accents); `treatment_suitability` (subset of treatments); verified contrast pairs for editorial text roles; `status`.
- **Artwork**: stable `id`; source (institution, object ID, page URL); title, creator, date; rights (`CC0` or `public-domain`, evidence URL, date checked, transformation allowed, credit line); asset (bundled|optional, SHA-256, pixel size); focal box; orientation; tonal range; `palette_compat` (palette IDs); `allowed_treatments`; `templates` (≥2 template IDs); `status` active|withdrawn. IDs are never reused.
- **ShapeFamily**: `id`, `rotation_order`, references to Material 3 shape presets / `RoundedPolygon` definitions (no custom shape framework); roles where used (selected date indicator, artwork mask, badges).
- **Template**: `id`, crop/scale/placement and editorial-type role tokens.
- **Treatments** (fixed enum, not data): original, duotone, ordered dither, halftone, procedural-fallback.
- Catalog lint (unit test at M3-08): unique IDs; p ≥ 13 and gcd(p,12)=1; each palette has ≥1 compatible bundled artwork; each artwork has rights evidence and ≥2 templates; daily variants ≥2; contrast pairs meet VERIFICATION.md thresholds; withdrawn IDs still present.

## 3. Selection algorithm (pure function, Rust core)
Input: civil date (in the display zone), catalog, set of locally available artwork IDs. Output: recipe. Month index k = 12·(year − epoch_year) + (month − epoch_month).
1. **Palette**: palettes sorted by `rotation_order`, active only; `palette(k) = P[k mod p]` (Euclidean modulo so k < 0 works). Consecutive months differ; the same month differs for p consecutive years.
2. **Artwork** (chain): for months i from 0 (epoch) to k: candidates = active, available artworks compatible with `palette(i)` and with an allowed treatment suitable for it, excluding artworks chosen for months i−R … i−1 (R = repetition window token, initial 6). If candidates exist choose `C[(i div p) mod |C|]` with C sorted by `rotation_order`; else choose the least recently used compatible artwork (tie → lowest rotation order); else procedural fallback. For k < 0 (before epoch) skip the exclusion step. Complexity O(k·|artworks|): ~1,200 months × tens of artworks for 2000–2100; result cached.
3. **Treatment**: `T = allowed(artwork) ∩ suitability(palette)` in enum order; `treatment = T[k mod |T|]`; fixed for the month.
4. **Shape family**: `S[k mod s]`, s ≥ 2.
5. **Daily composition** (day-of-month d from 0): `variant = d mod v`; `template = artwork.templates[(d + k) mod t]`. Adjacent days differ because v ≥ 2.
Recipe = {algorithm_version, catalog_version, year, month, day, palette, variant, artwork|procedural, treatment, template, shape family}. No account, calendar, location or device data is an input (D092).

## 4. Persistence and stability
- On first resolution of a month the month part of the recipe is stored in the encrypted store (tiny row); later reads use it, so catalog growth does not reshuffle viewed months. Day parts are recomputed from the stored month part (pure).
- Recompute a stored month only when a referenced asset is withdrawn (legal removal wins, D110) or the algorithm version's migration says so; the info page then shows the new credit.
- An optional asset that is temporarily missing (cache cleared) is re-downloaded when downloads are enabled; meanwhile the stored recipe is kept and a procedural rendering in the same palette is shown — the identity is not silently changed (D110).
- Accepted limitation: a reinstall or a second device may resolve not-yet-viewed or past months differently if catalogs or downloaded sets differ. Within one installation results are stable.

## 5. Rendition pipeline
1. Native decodes the bundled/downloaded file with platform decoders at the target bucket size (no Rust image crate), crops by template focal box.
2. Rust applies the treatment to an RGBA8 buffer: duotone (integer BT.709 luminance → interpolate between the two palette colours), ordered dither (8×8 Bayer threshold, two colours), halftone (fixed cell size token, integer dot radius from cell luminance), original (no-op). Integer-only → golden checksums in tests and identical output on desktop later.
3. Native encodes lossless and stores in the artwork cache keyed by (recipe pixel fields, size bucket, density). Size buckets are tokens (e.g. a few widths) to bound variants. Cache is separate from calendar data, LRU, initial budget 64 MiB, user-clearable; renditions are recomputable so eviction never loses identity.
4. Work runs off the UI thread; UI shows the palette-only surface until the rendition is ready, with an interruptible crossfade (reduced motion: instant). Widgets use the same cache.
Performance targets (to measure at M3-08 on the reference device): one rendition ≤ 100 ms at the largest bucket, no frame overrun during paging caused by rendition work.

## 6. Rights, sources and downloads
- Bundled set: only items whose institution marks them CC0/public domain (e.g. Met Open Access CC0; Art Institute of Chicago items explicitly public domain). Record evidence URL and check date per item; AIC images that are not public domain are excluded. No keyed APIs (Smithsonian requires a key) and no runtime calls to museum APIs: the app downloads only from an Almanac-controlled static host chosen at M5-01 (no server, no tracking; inventory in PRIVACY_SECURITY.md).
- Attribution/info page from catalog fields, including treatment applied.
- Legal removal: catalog update marks `withdrawn`; app deletes the file and re-resolves affected months.

## 7. Verification (M3-08, M5-01)
Determinism across restarts and processes; golden checksums for each treatment; adjacent-day/month difference where catalog allows; annual difference for each month over p years; catalog lint; fallback when no compatible artwork; withdrawal re-resolution; cache eviction and re-render equality; contrast checks per palette/role in light and dark; reduced-motion transitions; rendition timing on reference device.

## 8. What needs the owner (P06/P08)
Palette values and count (≥13), daily variant sets, initial artwork list (proposal: 13–20 bundled items so every palette has a compatible bundled artwork), shape families, templates and type roles, approval of representative specimens (DESIGN_DIRECTION.md §P06 specimen brief). The algorithm above does not constrain visual taste beyond the counts it needs.

## OD-07 follow-up — hybrid direction confirmed; backend unresolved
See ARTWORK_TREATMENT_REVIEW.md. Proposed pure integer effects are reference semantics. Owner approves maintained-library-first hybrid, including narrowly justified small custom functions only for demonstrated gaps. ditherlib 1.0.0 provides ordered dithering and halftone with custom palettes; assess maintained-library fit first, preserve approved visual intent and native decoding/encoding. Exact integer determinism/duotone compatibility and dependency graph must be verified. No blanket exception, package installed or implementation approved. OD-07 decision recorded (D159); M3-08 requires exact backend review, licensing, evidence and approved specimens before implementation.

## P06/P08 session 1 presentation refinement (D162–D164)
Schedule artwork is page-integrated, not a standalone artwork header or banner. Template metadata must support approved page placements/crops/masks and negative space, avoid obstructing functional date, compact localized summary, calendar-colored cards or controls. Subtle artwork-derived tint; palette-only fallback retains layout. Month art behind calendar grid and widget artwork remain approved. Include vivid complementary, earthy/botanical, contemporary print and dark editorial curated families; no fixed seasonal mapping. No change to deterministic selection algorithm or compatibility/rights requirements. Exact placement, palettes, treatment and shape catalog remain pending visual specimens.

## P06/P08 session 2 presentation refinement (D165–D168)
Schedule uses curated peripheral, negative-space and continuous-canvas artwork placement as compatible alternatives. Keep decorative texture subtle, never a dedicated banner. Bold Archivo date, compact month/year, compact fully colored independent calendar cards; Month art behind full grid with contrast protection. Template variation includes placement, editorial type and decorative shapes but cannot alter core navigation/interaction semantics. Contextual Schedule copy is a compact paragraph, not restricted to one sentence; exact copy and visual dimensions remain owner work. Widget copy remains size-adaptive. Preserve stable layout and palette-only fallback. No change to deterministic catalog selection, rights, hybrid backend or implementation gates.

## P06/P08 session 3 presentation refinement (D169–D173)
Month artwork covers the entire Month view, not just grid, and remains consistent through resting/expanded selected-day panel states with contrast-safe surfaces. Keep calendar event-card shape consistent; monthly decorative shape variation elsewhere. Schedule timeline marks and ongoing progress are functional, not random monthly decorations. No algorithm/catalog change; exact viewport renditions, masks, panel backdrop and contrast tests remain pending specimens.

## P06/P08 session 4 (D174–D177)
Preserve continuous monthly artwork beneath two Month panel states and shared toolbar; Haze planned for translucent layered surfaces, contrast-safe tint/scrim and opaque fallback. Keep event cards solid and independent of artwork. No change to catalog algorithm; exact glass/tint tokens and artwork renditions pending specimens.

Session 10–11 (D195–D197): widgets use expressive shared identity with selectable compositions, content/layout/calendar filters/privacy and internal decorative shapes; no arbitrary palette/artwork overrides. New widget default time-only. See EDITORIAL_PALETTE_STUDY.md for proposed 13 seed palettes, shape and curation directions; no finalized values, production assets or catalog-lint proof. Preserve established rotation and rights policy, event color independence and maintained-library-first hybrid treatments.

D198–D200: curated actual Wada combinations as editorial palette source, preserve provenance/IDs and source swatches separately from derived UI roles. WADA_PALETTE_REVIEW.md records dataset/license and candidate sample, ARTWORK_CANDIDATES.md initial item shortlist. Confirm 13–20 initial artworks, mixed art/procedural directions, compatible treatments, broad shapes and daily type/accents/composition. Existing coprime count, rotation, rights/contrast lint and hybrid treatment gates unchanged. No production assets.

D201–D203: source-backed Wada primary with separately derived accessible UI roles, balanced multi-institution/culture/period art, curated compatible pairings and accessible art/palette information. SHARED_DESIGN_LANGUAGE.md extracts portable principles; calendar rotation and app-specific behavior are not automatically shared with Commonplace. Exact values/assets and cross-platform proofs remain gated.

## Session 13 confirmations (D206–D208, 2026-12-07)

- D206: Archivo display typography uses curated daily width and weight variation in editorial date/month headings and compatible widgets. Roboto Flex is consistent throughout functional UI, including the contextual paragraph with selective emphasis in the same family. Keep stable readable functional roles and user font scaling; no arbitrary per-screen font or axis values.
- D207: One shared translucent material with context-resolved tint and opacity, constrained by the common optical identity and contrast-safe fallback. Stable functional spacing with variable editorial compositions, not variable control spacing. Event cards remain solid and provider colors independent. Preserve native Material controls, approved Haze evaluation and native-first motion.
- D208: Accessible artwork information page includes artwork, institution, rights, actual Wada source swatches and derived UI colors, clearly distinguishing source from adaptation. Use available creator/title/date/source/credit/treatment metadata and provenance links. No exact numeric type, spacing, opacity or blur tokens, assets or implementation approved.

Session 14: see EDITORIAL_PAIRING_STUDY.md for preliminary pairing candidates and coverage gaps. All catalog rights, contrast, rendering and rotation gates remain in force.

## Session 14 confirmed scope

D209–D211 (2026-12-07, session 14): multiple curated compatible artworks per palette; prefer transformed artworks (duotone, dithering, halftone; exact treatments after visual references); original non-ML procedural graphics are independent editorial catalog entries. Expand real artwork shortlist to 13–20 before final catalog. Owner's explicit comment limits visible artwork to Month view for now, superseding earlier Schedule/widget artwork display plans. The selected artwork remains continuous across Month panel anchors; preserve contrast and solid event cards. Schedule and widgets retain editorial palettes, typography and native decorative shapes without artwork renditions, including procedural artwork; artwork display outside Month is deferred, not rejected permanently. Earlier relative intensity preference (subtle Schedule, stronger Month/widgets) is retained only for potential future review. Attribution page still shows artwork/provenance. No exact treatment, assets, role tokens, implementation, dependency or freeze authorization.

Do not schedule, generate, decode or cache artwork renditions for Schedule or launcher widgets under current scope. Preserve deterministic catalog/selection requirements for Month and attribution; artwork cache remains for Month use. Any future cross-surface artwork requires owner review. Actual visual reference, rights and contrast gates remain open.

## Session 15 color contract

D212–D214 (session 15, 2026-12-07): subtle monthly tint on neutral functional surfaces; individually curated light/dark derived palettes, not automatic inversion; primary action uses a contrast-safe accent derived from the current Wada combination, superseding the earlier permanent red accent. Functional color roles remain stable within a month; daily variation is limited to editorial accents (and previously agreed typography/composition). System/light/dark preference, semantic error/status roles, provider event colors and local calendar overrides remain independent. No new appearance modes, wallpaper palette, exact role values, implementation or freeze approval.

Separate monthly functional light/dark role records from editorial daily accent variants. The recipe does not derive arbitrary new functional colors per day. Preserve catalog invariants, selection, source swatches, provenance and Month-only artwork scope. See SEMANTIC_COLOR_STUDY.md.

## Session 16 date composition

D215 (session 16, 2026-12-07): owner selects composition A as the Schedule date baseline: dominant Archivo day numeral, weekday and compact month/year in adjacent stacked metadata. Preserve daily curated Archivo width/weight variation, Roboto Flex functional text and summary, stable functional spacing, no artwork on Schedule, collapsible header and one-day paging. Reflow for narrow screens, localized dates, RTL and large text without clipping; collapse retains readable date identity. B/C are unapproved alternate Schedule compositions, not automatic daily variants. Exact font axes, scale, dimensions and compact collapsed appearance remain open; no implementation authorization.

## Session 17 Month indicator

D216 (session 17, 2026-12-07): owner selects Month date indicator A. Today uses a thin circular outline; the selected date uses a filled native-compatible curated monthly shape in the monthly primary/on-primary roles. When both are the same date, preserve an independently visible outer outline around the fill, with sufficient separation and contrast, rather than concealing either state. Semantics independently announce today and selected. Stable date-cell geometry, hit targets, event-indicator row and seven-column grid; honor week-start override, optional week numbers, RTL, large text, reduced motion and artwork contrast/fallback. Exact shape presets, dimensions and outline tokens pending. No implementation authorization.

## Session 25 type and spacing direction

D237–D239 (session 25, 2026-12-07): approve open editorial spacing rhythm, with additional negative space around the date and contextual paragraph while keeping functional event-card padding, timeline spacing, toolbar and touch targets stable. Schedule weekday uses expressive Archivo alongside the dominant day numeral; month/year metadata remains compact Roboto Flex. Contextual paragraph uses selective bold Roboto Flex emphasis, not color-only distinction or a second headline. Preserve D206/D207/D215/D236, no artwork on Schedule, large-text reflow, localization and native-first components. Earlier compact editorial rhythm and Roboto Flex weekday options are not the baseline. Exact dp/sp values, font axes/weights, font assets and motion values remain unapproved. No implementation authorization.

## Session 26 header identity

D240–D242 (session 26, 2026-12-07): confirm A, the compact pinned editorial date strip on Schedule scroll, with contracted Archivo day numeral and adjacent weekday/month/year. Contextual paragraph scrolls away with expanded content; no abbreviated duplicate summary. Restore the full editorial header at the top; preserve date identity, existing actions, coverage/error information, focus and scroll position, daily paging and past-event reveal. Retain restrained daily Archivo width/weight variation in compact state within stable measured bounds, with accessible reflow. Use native scroll/motion and shared translucent material only for overlapping layers, with contrast-safe fallback. Exact font metrics, scroll thresholds, geometry, animation and physical validation remain pending. No implementation authorization.

## Session 27 shape roles

D243–D245 (session 27, 2026-12-07): approve a broad curated pool of geometric and organic monthly shape families from supported native presets; use role-compatible variants from the same monthly family rather than stretching an identical silhouette across surfaces. Keep Schedule typography-led with no additional decorative shapes. Native functional shapes and event cards, swatch dimensions, stable date-cell footprint and independent today outline remain consistent. Editorial variation is limited to approved roles such as selected Month date, internal widget compositions and future approved Month artwork masks; respect launcher-owned outer bounds. Selected-date fill replaces heat backing (D229), with independent dot modes. Preserve monthly deterministic identity, Month-only artwork, accessible contrast/fit and reduced motion. No exact preset catalog, dimensions, paths, artwork mask, dependency or implementation approved.

Session 28 (D246–D248): typography-led default widget date composition, automatic compatible resize, neutral agenda rows with permitted calendar accents. Other compatible compositions remain selectable; no exact sizes or assets approved. Widget-specific row treatment does not change Schedule event-card styling.

D253 (widget palette preference, 2026-12-07): owner approves a choice between Almanac's curated monthly Sanzo Wada-derived palettes and Android Material You dynamic colors for widgets, with Wada the default. This is a limited widget-only exception to the earlier no-palette-override rule; in-app editorial identity, artwork scope, typography, shape families and event/calendar color identity remain unchanged. Material You uses supported system dynamic color roles rather than arbitrary custom palettes. Both sources combine with compatible compositions, redaction and capability-dependent background treatment (D251). No wallpaper capture, extra permissions or background polling. Proposed per-widget selection in existing widget configuration; global default/placement and safe fallback if dynamic colors are unavailable remain review items. Native API support, refresh and contrast require later validation. No implementation authorization.

D254–D256 (session 30, 2026-12-07): retain three square-aspect-ratio editorial date widget compositions for further refinement: A Editorial poster (typography-led default, large day numeral with weekday and month/year), C Graphic editorial (asymmetric date typography and separate compatible decorative shape), D Minimal date (single saturated surface with minimal date typography). Drop B Shaped date from the retained date-widget candidates; this does not remove monthly shape families from other surfaces. All three use fixed typography within each composition, not automatic daily font-axis variation, and a zero-padded two-digit day numeral (01–31). Fixed type applies specifically to the editorial date widget and does not supersede daily Archivo variation in the app. Monthly palette rotation and optional Material You (D253) remain. Interpret the owner's square-only comment as restricting these three compositions to square aspect ratios; no landscape adaptation of these compositions is approved. Explore separate non-square designs only as proposals, including the option to keep the standalone date widget square-only. Automatic compatible resizing (D247) must not stretch square layouts, silently change widget type or discard the selected style; exact supported bounds and resize fallback await review. Exact fonts, layout dimensions, shape presets, contrast, launchers and background options remain subject to validation. No implementation authorization.
