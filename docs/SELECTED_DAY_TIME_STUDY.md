# Selected-day occupied-time presentation — session 20 proposal

2026-12-07 · M0/P06/P08. D220–D222 settle heatmap thresholds, tonal cells, total occupied time in the selected-day panel, and one dot per calendar. Owner requests a more creative occupied-time visual, potentially using a strip. No new data scope, implementation, dependencies or final tokens approved.

Compare three compact header compositions using the same synthetic day, 5h30m occupied across 09:00–11:00, 12:00–14:30, 16:00–17:00; ordinary 24-hour civil day. All retain the selected-date label, handle, calendar event list, Haze shared layer, both panel anchors, persistent toolbar and explicit readable duration.

A — Editorial time ribbon (recommended): prominent Archivo duration and a narrow horizontal chronological strip showing merged occupied intervals in the monthly accent, with quiet gaps and restrained clock labels. Full actual civil-day span by default; no misleading 8-hour workday denominator or equal-length event segments. The position of intervals conveys when, their sum matches occupied time. Strip is informational, not a scrubber. Use native layout/draw primitives only.

B — Circular day clock: a compact ring showing occupied intervals by elapsed time around the actual civil day, with duration adjacent. More decorative, but harder to decode on small screens and DST; no implication of current progress or actual completion. Not a new dial/gesture framework.

C — Editorial typographic block: dominant duration plus a simple five-step tonal band marker using approved thresholds. No temporal positions. Compact and legible, but less informative than A; do not imply the marker is a fraction of an 8-hour target.

Prefer one representation, not all three. None is an approved visual token or alternative app navigation. Use same occupied-duration union and coverage semantics across grid and panel. Show actual elapsed duration (DST-aware), localized times; for unknown/partial coverage use explicit qualification and avoid rendering unknown intervals as guaranteed free. Free events remain in list, not occupied ribbon. Accessible text equivalent, noninteractive graphics, contrast-safe light/dark/background fallback, large-text reflow and RTL where appropriate. A chronological axis remains time-ordered and has explicit labels. Avoid decorative continuous animation, arbitrary progress targets, custom renderer or per-screen hardcoded tokens. Render after native API evaluation and explicit implementation approval only.

Next owner review: choose one compact visual direction; exact layout, axis labels, legend, dot overflow and artwork references remain open.

## Session 20 confirmation

D223 (session 20, 2026-12-07): owner selects A, editorial time ribbon, for Month selected-day occupied-time presentation. Use prominent Archivo duration, a narrow chronological strip of merged occupied intervals and restrained localized clock labels across the actual civil day, with accessible text equivalent and explicit coverage qualification. The ribbon is informational, not a scrubber or completion/goal bar. Preserve D217–D222 projection, Month-only artwork, shared Haze material, solid event cards, selected-date semantics, both panel anchors and persistent toolbar. No second chart mode, arbitrary workday target, new provider calls or rendering framework. Existing M4-09 allocation remains; exact typography, geometry, axis labels and split/expanded layout await review. No implementation authorization.

Next review: [MONTH_PANEL_LAYOUT_STUDY.md](MONTH_PANEL_LAYOUT_STUDY.md). B/C are historical options, not additional approved modes.
