# Month date indicator study — session 17 proposal

2026-12-07. Design-only. Preserve D210 Month-only artwork, D212–D214 stable monthly functional colors and D215 Schedule date baseline. Earlier approved Month contract remains: locale/override week start, optional week numbers, selected-date state shared with Schedule, filled selected-date indicator with curated monthly native shape, calendar-colored event dots, two-anchor day panel and persistent toolbar. No new calendar behavior.

## Proposed grid hierarchy

- Roboto Flex for weekday labels, date numbers and metadata; Archivo for the editorial month heading. Keep seven equal day columns, stable row/cell layout, locale-aware weekday labels, and an optional week-number gutter. No ornamental font in date cells.
- The selected date uses the current monthly primary role with contrast-safe on-primary text. Allow monthly curated native shapes within a stable footprint; do not change date hit regions, row sizing or event positions. Reduced motion preserves the same selected state without decorative morphing.
- Today and selection must be independently identifiable. Option A (recommended): today uses a thin circular outline and selection a filled monthly shape; when selected=today, retain a distinct outline around the filled indicator. Option B: today uses a short underlined numeral, including on the filled selected date. Neither relies on color alone. Accessibility semantics explicitly announce today and selected independently.
- Keep calendar/event indicators in a consistent row below the numeral/selection shape, rather than recoloring them to match the monthly accent. The number of indicators, overflow treatment, order/deduplication and event/calendar-label semantics are deferred to a separate density review; avoid claiming that a dot proves a count or a particular event. Outside-month dates use lower-emphasis readable text; preserve agreed date navigation semantics.
- Artwork is continuous across Month grid and panel, but exact artwork, scrim strength and crop await owner visual references. Specimens use palette-only fallback, not a proposed artwork design. Verify date text, today/selection, focus, dots and backdrop contrast in light/dark, dense days, 200% font scale, RTL and week-number mode. Use native controls and supported shape presets; no custom shape framework.

No numeric tokens, shape catalog, dependencies or implementation approved.

## Session 17 owner confirmation

D216 (session 17, 2026-12-07): owner selects Month date indicator A. Today uses a thin circular outline; the selected date uses a filled native-compatible curated monthly shape in the monthly primary/on-primary roles. When both are the same date, preserve an independently visible outer outline around the fill, with sufficient separation and contrast, rather than concealing either state. Semantics independently announce today and selected. Stable date-cell geometry, hit targets, event-indicator row and seven-column grid; honor week-start override, optional week numbers, RTL, large text, reduced motion and artwork contrast/fallback. Exact shape presets, dimensions and outline tokens pending. No implementation authorization.

Option B remains historical, not approved. Next indicator density review: MONTH_EVENT_DENSITY_STUDY.md.

Session 22 (D229): filled selected-date indicator replaces intensity backing on selected cell (not layered together); today outline remains visible independently. Restore heat backing on deselection; retain occupied-time semantics and ribbon. Dot-enabled modes retain independent dots. No implementation authorization.
