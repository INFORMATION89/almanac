# Progress widget compositions — session 34 proposal

2026-12-07 · M0/P06/P08 · Visual design only. D116–D118, D195, D210, D246–D253 and D261–D272 remain binding. Progress widget is one of six approved widget families. It is calendar-driven, unlike the Next event widget. Three proposed visual compositions use the same existing schedule-derived state; no arbitrary goals, manual timers or extra clock widget.

## Ongoing-event specimens
Use synthetic ongoing event Studio review, 14:00–15:00, snapshot at 14:30, 30 minutes and 50% of scheduled duration remaining. A calendar-color marker may identify event where privacy permits; visual progress uses palette roles, not a replacement event color. Remaining time is primary, percentage explicitly refers to remaining scheduled time. Progress must not imply actual work completion or attendance.

P1 — Typographic countdown: prominent remaining duration, compact event context, secondary remaining percentage. No mandatory progress graphic; useful where space is limited.

P2 — Linear progress: remaining duration plus a native-compatible horizontal progress bar representing remaining fraction, with matching concise percentage. Prefer standard supported widget progress primitives; do not build a custom widget framework or require animated transitions unsupported by the host.

P3 — Matrix progress: discrete dot/cell matrix representing remaining fraction, with duration and matching percentage. Direction and cell count, quantization and supported rendering path remain proposals; cells must not imply exact minutes when representing fractions. Use compatible bounded static/host-supported rendering, no repeated image generation or high-frequency redraw. Alternate shape-fill concepts deferred unless explicitly selected. Text is independently accessible; exact numeric text reflects the snapshot, not rounded matrix granularity.

## Shared state behavior
Ongoing: prioritized eligible finite timed event with remaining scheduled time/fraction; additional concurrent events +N when known; preserve existing event selection contract and privacy. Next: time until next scheduled start, no fake ongoing-event percentage or meaningless progress denominator. After final scheduled event ends: concise end-of-scheduled-day state and labeled tomorrow preview where space permits; no false actual completion claim. Empty day, all-day-only, stale/partial coverage and no known next event require truthful fallback. Do not mark day finished on incomplete coverage. No permanent explainer/extra eyebrow headings. Preserve essential timing labels and conditional warnings.

## Owner review
- Retain desired P1/P2/P3 styles and choose default (P2 proposed).
- Progress emphasis: remaining duration dominant, percentage secondary (recommended), or remaining percentage dominant with duration secondary. Both remain unambiguous.
- Finished-day presentation: compact tomorrow preview with next scheduled event where known (recommended), or tomorrow overview/count; both retain concise scheduled-day-finished state when justified. Adapt to size rather than force identical information density.

No claim that every style has live animation or continuously updated percentage. Follow PLATFORM_INTEGRATIONS.md §4: native supported countdown, coarse snapshot progress or as-of indication, no polling, exact alarms, wake locks or foreground service for widgets. Verify boundaries, privacy, calendar filtering, overlaps, timezone/DST, no-event and all-day cases, native host rendering, resize, contrast, accessibility and refresh/battery. Wada default, optional Material You, optional native translucency only if supported, no artwork. Exact numeric tokens, default style, progress geometry and native capability remain unapproved. No code, builds, tests, assets, dependencies or CI authorized.

## Session 34 confirmation

D273–D276 (session 34, 2026-12-07): confirm P1 Typographic countdown, P2 Linear progress and P3 Matrix progress as the retained Progress widget compositions, with P3 Matrix progress the default. Remaining scheduled duration has primary visual emphasis and remaining scheduled percentage is secondary, explicitly labeled; graphics represent remaining scheduled fraction, not actual task completion. After the last scheduled commitment ends, use a concise finished-day state and tomorrow's next eligible scheduled event with a known additional-event count when space permits. Interpret the selected 'next' option as counting additional events beyond the displayed next event, not counting that event twice. Do not invent counts or declare a finished day on incomplete coverage. Preserve automatic ongoing/next/finished states, overlap +N, independently configured filters, redaction, no artwork, Wada default or Material You, optional capability-gated translucency and native refresh constraints. No new progress denominator for upcoming events. Matrix dimensions, cell quantization, supported host rendering and accurate progress/clock refresh remain unverified; retain compatible fallback without losing chosen composition. No implementation authorization.
Next: [CONTEXTUAL_WIDGET_STUDY.md](CONTEXTUAL_WIDGET_STUDY.md).
