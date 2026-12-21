# Design · Identity (color, type, shape, art)

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. No exact token values, assets or catalog are approved, and nothing here authorizes implementation. Precedence: [DECISIONS.md](DECISIONS.md), then [EDITORIAL_IDENTITY.md](EDITORIAL_IDENTITY.md) for the technical recipe, then the studies, then this page.

Read this before work that touches color roles, typography, spacing, shapes, artwork or the monthly and daily editorial recipe.

## The recipe

Almanac has one expressive appearance, with light and dark (D097, D191). Each month gets an editorial identity: a curated palette, a shape family and, in Month view only, artwork. Each day gets related variations of that identity. A pure, deterministic, offline function in the Rust core picks it from a versioned curated catalog using the civil date; no account data, location, weather or randomness at open time (D095, D102, [EDITORIAL_IDENTITY.md](EDITORIAL_IDENTITY.md) §3).

- Each calendar month gets a new compatible palette in successive years. No fixed seasonal associations (D102, D164).
- Resolved identities stay stable across reopen, sync and catalog updates: stable asset IDs, versioned recipes and recorded assignments. Legal removal of an asset wins over persistence (D110).
- Avoid nearby repetition of monthly artwork where the catalog allows; no global uniqueness promise (D103).

## Color

- **Source palettes:** real Sanzo Wada combinations (A Dictionary of Color Combinations), kept with their original IDs and values. Accessible UI colors are derived from them and labeled separately (D198, D199, D201). Four aesthetic families appear through the year: vivid complementary, earthy or botanical, contemporary print and dark editorial (D164).
- **Functional surfaces:** neutral, with a subtle monthly tint (D212).
- **Light and dark:** individually curated derived role sets, not automatic inversion (D213).
- **Primary accent:** a contrast-safe accent derived from the current Wada combination. This replaced the earlier permanent red accent (D214).
- **What varies when:** functional color roles stay stable within a month. Daily variation is limited to editorial accents, typography and composition (D212–D214).
- **What stays independent:** system/light/dark preference, semantic error and status roles, provider event colors and local calendar overrides (D212–D214). Never encode meaning in color alone.
- **Widgets only:** a widget can use Material You dynamic color instead of Wada. Wada is the default; see [Widgets](DESIGN_WIDGETS.md) (D253).

## Typography

- **Archivo** for editorial display: date numerals, weekday on Schedule, month titles and bold editorial statements. Curated daily width and weight variation within approved bounds (D101, D104, D206, D238).
- **Roboto Flex** for all functional text: event titles and details, controls, labels, settings, compact metadata and the contextual paragraph, which uses selective bold in the same family for emphasis (D101, D206, D239).
- Central type roles only. No per-component font literals, arbitrary axis combinations or extra families. Validate Spanish glyphs, tabular numerals, large font scaling, narrow layouts, font licenses and widget font fallback before freeze.
- The standalone editorial date widget uses fixed typography per composition, not daily variation (D254–D256).

## Spacing

Open editorial rhythm: more negative space around the date and the contextual paragraph. Functional spacing stays stable: event-card padding, timeline spacing, toolbar and touch targets (D207, D237). Material defaults unless a value is justified.

## Shapes

- A broad curated pool of geometric and organic monthly shape families drawn from supported native presets (Material 3 Shapes, MaterialShapes where stable, Compose shapes). Each surface uses a role-compatible variant from the same monthly family, never one silhouette stretched across surfaces (D114, D243, D244).
- Editorial shape roles: the selected Month date, internal widget compositions and future approved Month artwork masks. Respect launcher-owned outer bounds on widgets (D243–D245).
- Functional shapes stay consistent: event cards, swatches, date-cell footprint, the today outline. Schedule is typography-led with no extra decorative shapes (D245).
- No custom shape framework and no random paths.

## Artwork

- **Where:** Month view only for now, continuous across both panel anchors. No catalog art or procedural art on Schedule or widgets; that is deferred, not rejected (D209–D211).
- **What:** real rights-verified museum, public-domain or CC0 works, balanced across cultures, periods and institutions, plus original non-ML procedural graphics as independent catalog entries. No AI-generated production art (D096, D201, D209).
- **Treatments:** original, duotone, ordered dithering, halftone and conventional procedural graphics, chosen by artwork characteristics, palette compatibility and rights. Transformed artworks are preferred. Library-first hybrid processing (OD-07) (D107, D209).
- **Catalog:** several compatible artworks per palette; 13 to 20 real works shortlisted before the final catalog (D209).
- **Provenance page:** an accessible page per artwork with creator, title, date, institution, rights and credit, treatment, the actual Wada source swatches and the derived UI colors, labeled as source versus adaptation (D109, D208).
- **Rights:** track source, license, credit and transformation per item. Public availability is not a license. No calendar, account or location data goes to art sources. Optional downloads are bounded and removable (D106, [EDITORIAL_IDENTITY.md](EDITORIAL_IDENTITY.md) §6).

## Rules for agents

- Do not tie event or calendar colors to the editorial palette.
- Do not add decoration to Schedule, or art to Schedule or widgets.
- Every color, type, shape and spacing value goes through tokens. There are no approved numbers yet, so a temporary value must be marked temporary and documented, as [M1_HANDOFF.md](M1_HANDOFF.md) requires for the early slice.
- Process each rendition once, cache it, and keep image work off the UI thread (D110).

## Open (do not decide silently)

- Exact palettes, derived role values, daily variant sets and art/palette pairings.
- Font axes, sizes and weights; spacing values; shape presets and dimensions.
- Treatment strengths, crops, catalog size, rotation and repetition window, cache limits.
- The real artwork review ([MONTH_ARTWORK_REFERENCE_STUDY.md](MONTH_ARTWORK_REFERENCE_STUDY.md)), deferred by D304.

## Evidence

[EDITORIAL_IDENTITY.md](EDITORIAL_IDENTITY.md) (catalog schema, selection algorithm, renditions, rights) · [WADA_PALETTE_REVIEW.md](WADA_PALETTE_REVIEW.md) · [EDITORIAL_PALETTE_STUDY.md](EDITORIAL_PALETTE_STUDY.md) · [SEMANTIC_COLOR_STUDY.md](SEMANTIC_COLOR_STUDY.md) · [TYPOGRAPHY_SPACING_STUDY.md](TYPOGRAPHY_SPACING_STUDY.md) · [EDITORIAL_SHAPE_STUDY.md](EDITORIAL_SHAPE_STUDY.md) · [EDITORIAL_PAIRING_STUDY.md](EDITORIAL_PAIRING_STUDY.md) · [ARTWORK_CANDIDATES.md](ARTWORK_CANDIDATES.md) · [ARTWORK_TREATMENT_REVIEW.md](ARTWORK_TREATMENT_REVIEW.md) · [VISUAL_RESEARCH.md](VISUAL_RESEARCH.md) · [SHARED_DESIGN_LANGUAGE.md](SHARED_DESIGN_LANGUAGE.md)
