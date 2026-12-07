# Daily Schedule and Next event widget study — session 32 proposal

2026-12-07 · M0/P06/P08 · Design only. D246–D249, D251–D253 and D257 govern shared widgets. Daily Schedule and Next event remain distinct widget types within the existing six (M4-05), not new scope. Wada default, optional Material You, capability-gated background translucency, no artwork, neutral agenda rows with permitted calendar-color accents, time-only redaction by default and independent calendar filters remain binding. The standalone Editorial date widget is square-only; these agenda designs may use compatible square, landscape or larger bounds.

## Daily Schedule composition candidates

S1 Standard agenda (recommended baseline). Compact editorial day numeral plus weekday/month heading; existing previous/next/today actions in a stable, accessible header; chronological neutral rows with narrow permitted calendar accents, title and time when allowed. At larger sizes add complete rows rather than stretching them. Compact layouts retain date navigation where usable; actual supported minimum must be checked. Overflow indicates additional known events, not calendars; do not claim an exact total when coverage is incomplete.

S2 Split editorial agenda. Wider layout with a left date-led region and right chronological agenda, inspired by owner R2. Keep date region and agenda visually distinct without making each event a heavy card; same calendar accent and privacy semantics as S1. No clock/world-clock feature. Not a new layout for the standalone date widget.

S3 Two-column agenda. Larger landscape or tall layout using two reading-order columns of neutral events and a shared header; inspired by R3. Chronological reading order is explicit (left column then right), maintain accessible traversal and known overflow count. No recorder controls, no Month grid or countdown added here; combined Month/dashboard proposals are separate. When space or text scaling makes columns impractical, revert to compatible single-column agenda without changing selected widget type or stored composition preference.

## Next event composition candidates

N1 Event-led (recommended baseline): prominent permitted event title or generic redacted label, clear start time, narrow calendar accent and optional permitted metadata only when space and privacy allow. Countdown is secondary and omitted if unavailable. N2 Countdown-led: dominant time until next event, with event label and start time subordinate; use supported system chronometer/refresh mechanism, honest granularity and stale fallback. N3 Split wide: distinct remaining-time block and neutral event details, same snapshot and semantics; no live progress meter in Next event, which remains a separate widget from Progress. No promise of per-second custom refresh; at the event boundary resolve the next eligible occurrence, not a speculative countdown. If nothing upcoming is known, render honest empty/coverage state. Existing timing eligibility and redaction remain unchanged; ongoing-event behavior should be reviewed separately if ambiguous rather than inventing a new selection policy.

## Proposed owner review

- Retain desired Daily compositions S1/S2/S3 for refinement; S1 proposed default.
- Retain desired Next event compositions N1/N2/N3 for refinement; N1 proposed default.
- Agenda overflow behavior: fit complete rows with known +N continuation (recommended), or use launcher-supported scrollable list if feasible and desired. Existing previous/next/today navigation remains; scrolling must not replace that behavior or interfere with launcher gestures. No extra provider queries solely for rendering. Exact scrolling, sizing, control placement, live update availability, empty-state copy and color contrast remain open.

Illustrative specimens use the same synthetic date/events and explicit full-detail mode; new widgets still default to time-only. Fixed typography rule applies only to Editorial date, not an automatic global restriction. Calendar action from event detail follows D252. Verify accessibility, large text, time zones, display-date changes, incomplete/stale coverage, all-day/multi-day events, privacy, filter isolation, launcher navigation/resize, countdown boundaries, native font and rendering fallback. No production layouts, code, assets, dependencies or CI authorized.
