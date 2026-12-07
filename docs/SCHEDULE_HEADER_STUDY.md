# Schedule collapsed header — session 26 proposal

2026-12-07 · M0/P06 · Visual study only. D237–D239 approve open editorial spacing, Archivo weekday and bold same-family paragraph emphasis. D215 fixes the dominant day numeral composition. Existing Schedule scroll collapse, daily paging, past-event reveal, timeline, toolbar, date identity, coverage/error states and Month-only artwork remain binding.

## Compare compact date headers

A — Editorial date strip (recommended): when scrolling into events, the large Archivo day numeral contracts to a compact but prominent numeral, with weekday and month/year beside it. Retain the date hierarchy and recognizable daily type variation without recreating the full header. A single compact header remains pinned, contextual paragraph scrolls away, no duplicate date label. Keep existing top-corner actions in predictable positions. If width/large text requires, reflow date and metadata rather than truncate essential date identity.

B — Simple date line: compact stable Archivo date heading, e.g. Monday 7 December, with year where needed or always in accessible semantics. Less vertical space, less continuity with the dominant numeral composition. Same header controls and collapse behavior.

Both are presentation options for the same Schedule, not new destinations. Prefer a continuous interruptible collapse tied to scroll, native Compose scroll behavior and maintained animation primitives first. No custom animation engine. Expanded paragraph and date move out/reflow coherently; avoid duplicate accessible nodes, avoid pinning the full paragraph. The compact heading persists for historical/future selected days and at finished-day tomorrow preview, where tomorrow has its own existing explicit label. The selected date does not change. Restore full header when returning to the top. Keep month/day/year semantics, focus, content reading position, pending/partial coverage indicators and accessible alternatives. Use the shared Haze material only if content passes behind an overlapping pinned layer; fallback to opaque contrast-safe surface. No requirement to blur the foreground or add a second optical material.

## Additional choices

- Compact header treatment: A editorial strip or B simple line.
- Contextual paragraph during collapse: scroll out with expanded content (recommended), or retain a single abbreviated summary below the pinned date (would need a separately defined compact projection and duplicate-content review).
- Compact header daily type variation: retain restrained daily Archivo variation within stable measured bounds (recommended) or fixed compact typography. Full header continues approved daily variation.

Exact dimensions, spacing, type axis limits, transition thresholds, scroll ownership, reduced-motion behavior, native API compatibility and physical validation remain open. Large-text reflow must not shrink interactive targets or omit date/error information; don't add a new toolbar or new permanent explainers. No tests, code, assets or dependencies authorized.

## Session 26 confirmation

D240–D242 (session 26, 2026-12-07): confirm A, the compact pinned editorial date strip on Schedule scroll, with contracted Archivo day numeral and adjacent weekday/month/year. Contextual paragraph scrolls away with expanded content; no abbreviated duplicate summary. Restore the full editorial header at the top; preserve date identity, existing actions, coverage/error information, focus and scroll position, daily paging and past-event reveal. Retain restrained daily Archivo width/weight variation in compact state within stable measured bounds, with accessible reflow. Use native scroll/motion and shared translucent material only for overlapping layers, with contrast-safe fallback. Exact font metrics, scroll thresholds, geometry, animation and physical validation remain pending. No implementation authorization.
Next: [EDITORIAL_SHAPE_STUDY.md](EDITORIAL_SHAPE_STUDY.md).
