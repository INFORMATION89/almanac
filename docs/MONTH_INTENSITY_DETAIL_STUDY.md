# Month intensity detail study — session 19 proposal

2026-12-07 · P06/P08 · Design only. D217–D219 approve the busy-time metric, default display, switchable modes and monthly tonal direction. D216 remains binding. No final visual tokens, code or artwork approval.

## Proposed scale

Use fixed elapsed-hour bands rather than a relative ranking within each month: 0, >0–2h, >2–4h, >4–6h, >6h. Exact 2/4/6h boundaries belong to the lower band. A blocking all-day event occupies the actual civil day and is darkest; a day with only free events is neutral if complete coverage. Missing coverage gets a distinct non-color cue and explicit accessible description, not a neutral no-events claim. Bands remain proposals. Actual hours remain available in selected-day information and semantics (never imply personal stress or guaranteed availability). Use separate accessible light/dark tonal ramps derived from the monthly Wada palette; no color values finalized.

## Selection layering options

A (recommended): soft rounded tonal cell backing around the existing filled selected-date shape; backing remains visible around the shape so selection never destroys the busy-day cue. Today retains separate circular outline; if selected today, outline remains distinguishable from selected fill and heat backing. Date remains a single touch target.

B: small horizontal tonal strip beneath each date, leaving the date/selection graphic untouched. Less interference with artwork but weaker glanceability. Both mode must reserve sufficient space for dots below or beside strip without conflating meanings.

C: full heatmap cell color with selection marked only by outline. Not recommended because it changes the approved filled selection shape; requires explicitly superseding D216.

## Legend and details

Propose a compact five-swatch legend, with range labels available in accessible text and compact help; optionally expose exact occupied duration in the selected-day panel (proposed e.g. “3h 30m scheduled busy time”) without an additional navigation destination. Avoid confusing visible events with blocking time. Retain selected-day cards and panel anchors, shared toolbar and date-state semantics. A free birthday still appears in the day list and may show calendar presence in dot modes. No artwork rendition outside Month.

Dots-only and Both retain unresolved calendar-presence vs occurrence dots question from MONTH_EVENT_DENSITY_STUDY.md; recommend calendar-presence using effective calendar color, not event-label color, with stable order and compact overflow counting additional calendars. This is a proposal, not an approved resolution. Event detail still preserves individual event colors. 

## Validation

Confirm range boundaries, overlapping events, all-day, midnight crossing, recurrence, DST, timezone change, filtered calendars, coverage unknown/partial/stale, selected/today combination, switching modes with selected date unchanged, persisted setting, contrast on art/light/dark, large text, RTL, week numbers, accessible legend and per-day duration. Exact shape geometry, legend placement, mode control placement, thresholds and dot capacity require specimen review. No tests run, no implementation authorization.

## Session 19 confirmations

D220–D222 (session 19, 2026-12-07): fixed elapsed-time bands 0, >0–2h, >2–4h, >4–6h, >6h; exact 2/4/6h in lower band; busy all-day occupies actual civil day, missing coverage is not zero. Tonal rounded day-cell backing remains visible around filled selection, with independent today outline. Selected-day panel shows total occupied scheduled time; owner wants a more creative visual presentation, potentially incorporating a strip, so exact presentation remains open. Dot modes (including pre-heatmap MVP) use one dot per distinct visible calendar with eligible occurrences, effective calendar display color, not event-label color or RGB deduplication. Event cards retain individual event colors and independent calendar identity. Overflow counts additional calendars, not events; precise capacity/order and legend placement remain pending. No implementation authorization.

Next: [SELECTED_DAY_TIME_STUDY.md](SELECTED_DAY_TIME_STUDY.md) for occupied-time header concepts.

Session 20 (D223): selected-day panel uses editorial occupied-time ribbon A; full-day chronological intervals and accessible exact duration. See SELECTED_DAY_TIME_STUDY.md. Legend, overflow and split/expanded composition still open.

Session 21 (D224–D226): D224–D226 (session 21, 2026-12-07): confirm compact selected-day header at split anchor and expressive header at expanded anchor, using the same selected date, event list and (at M4-09) occupied duration/time ribbon. Expanded-panel list scrolling reversibly collapses the full header to a compact persistent date heading; reveal full header again on return to list start. Dense split view has an independently scrollable complete event list and accessible expansion available; no forced expansion or truncation. Preserve two resting anchors, handle/back/accessible expansion, gesture ownership, shared toolbar, artwork continuity, Haze fallback, focus and coverage qualification. No third anchor, duplicate list, extra provider calls, new feature scope or implementation authorization. Exact measurements, scroll thresholds and large-text layout remain pending.
Legend and overflow review: MONTH_LEGEND_STUDY.md.

## Session 22 superseding selection behavior

D227–D230 (session 22, 2026-12-07): compact five-tone intensity scale below the visible Month grid with optional expandable range details; hide in dots-only or expanded panel. No permanent info icon is required: make the scale itself the accessible disclosure. Adaptive distinct-calendar dots with +N counting additional calendars; reserve space for overflow, stable calendar order and scoped tie-break. Month indicator mode is a persistent Appearance setting with quick access from Month, using a single state and no extra permanent toolbar chrome. Owner explicitly clarifies that the filled selected-date indicator takes over the intensity indicator; suppress the selected cell's tonal heat backing, restore it on deselection, and keep today outline independent. This supersedes D220's visible heat backing around selection; occupied-time data, accessibility semantics and selected-day time ribbon remain unchanged. Dots remain independent in dot-enabled modes. Owner requires self-explanatory interfaces: use clear hierarchy, recognizable affordances and meaningful labels rather than pervasive explainer text, info icons, or unsolicited tutorials. Retain accessible names, necessary error/privacy/coverage disclosures and optional details where justified. No implementation authorization.
Earlier text requiring heat backing visible around selection is historical; the selected cell uses selection instead, while all data remains available.
