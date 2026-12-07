# Editorial date widget — sessions 30–31

2026-12-07 · M0/P06/P08 · Design-only. D246, D247, D251, D253 and D254–D256 govern this widget.

## Retained square compositions

| ID | Composition | Concept |
|---|---|---|
| A | Editorial poster (default) | Large fixed Archivo numeral, weekday and compact month/year metadata, open background. |
| C | Graphic editorial | Asymmetric date hierarchy and separate compatible monthly decorative shape. |
| D | Minimal date | Single saturated surface, sparse date typography and dominant numeral. |

Session 30 owner removed B Shaped date from the candidate set. All retained designs use padded day numerals and fixed type per composition. The review sketches are conceptual typography, not actual font rendering or approved exact axes. No artwork on widgets, no need for event content in this widget. Wada default, optional Material You, capability-dependent translucency, accessible date semantics and launcher clipping remain binding. Keep the three styles square-only; do not simply extend them into landscape.

## Session 31 — separate landscape exploration

These are new proposals, not retained or approved layouts. Use the same synthetic date Monday 07 December 2026 and fixed typography with padded numeral. All remain date-only. No agenda, progress, clock or month grid here; those belong to other widget families.

- L1 Date strip: dominant horizontal weekday and two-digit numeral on one line, quieter month/year below or beside; strong horizontal typography.
- L2 Split calendar label: narrow left block for month/year and weekday, larger right block for padded numeral, independent of the square designs.
- L3 Typographic banner: oversized horizontal day numeral with a separate compact stacked weekday/month label in a native-compatible tonal region; simple wide editorial layout.
- Alternative: do not support a standalone landscape date widget. Continue using other widget families for wide spaces.

Explore whether landscape support is wanted before fixing supported aspect ratios or styles. Wide specimens are illustrative; no promised launcher grid dimensions or minimum spans. If supported later, use distinct compatible landscape layout with persistent square preference restored on return to square; exact behavior for unavoidable launcher resize remains to verify. If square-only, investigate public resize constraints and graceful compatibility fallback rather than assuming all launchers enforce a precise 1:1 ratio. No code, dependencies, assets or CI.

## Session 31 confirmation

D257 (session 31, 2026-12-07): owner confirms the standalone Editorial date widget is square-only. Retain A/C/D, fixed typography and padded numeral (D254–D256); do not pursue L1/L2/L3 landscape candidates. Use supported launcher resize constraints where possible; if the launcher supplies non-square bounds, preserve the square composition and preferred style with a graceful fit/fallback rather than stretching, creating an alternate landscape design or changing widget type. Exact supported sizes, fallback, font metrics and device behavior remain unverified. Other widget families may use landscape and other compatible aspect ratios. No implementation authorization.
L1/L2/L3 are historical rejected proposals; no further standalone landscape date layouts in current scope.
