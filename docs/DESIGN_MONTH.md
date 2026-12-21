# Design · Month

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. Exact geometry, thresholds, artwork treatment and tokens are open, and nothing here authorizes implementation. Precedence: [DECISIONS.md](DECISIONS.md), then [CORE_CONTRACTS.md](CORE_CONTRACTS.md) and [EVENT_COLORS.md](EVENT_COLORS.md), then the studies, then this page.

Read this before work on the Month view. Shared rules for color, type, shape and art are in [Identity](DESIGN_IDENTITY.md); toolbar, material and motion are in [Shell](DESIGN_SHELL.md).

## The page

- Months page vertically. A seven-column grid with stable date-cell geometry and hit targets, honoring the week-start override, optional week numbers, RTL and large text (D021, D216).
- Below or over the grid sits the selected-day panel (see below). The shared toolbar stays visible in every state (D176, D181).
- Month is the only view with catalog artwork (D210).

## Artwork

- The month's artwork spans the whole usable Month page, behind the grid and the panel, and stays continuous while the panel moves between its anchors. No reset during transitions (D167, D210, session 3 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)).
- Contrast protection adapts to each artwork within curated limits: stronger protection or an opaque fallback where a crop, panel anchor, light or dark mode needs it. Calendar, header, selection, indicators and the translucent panel must stay readable (D302–D303).
- Three composition candidates remain for refinement: A1 Full-bleed field, A2 Contrast-led field, A3 Graphic field. None is approved (D302–D303).
- A contextual action on the artwork opens its information page, with an accessible alternative (D113, D208).
- Keep a palette-only fallback and a stable layout while art loads.

## Date indicators

- **Today:** a thin circular outline (D216).
- **Selected date:** a filled shape from the month's curated shape family, in the monthly primary and on-primary roles (D216, D243).
- **Both on one date:** the outline stays visible around the fill with enough separation and contrast (D216).
- Accessibility announces today and selected independently.

## Calendar dots and intensity

The grid shows calendar dots, an intensity heatmap, or both. MVP ships dots; the heatmap arrives with M4-09 for 1.0 (D218).

- **Dots:** one dot per distinct visible calendar that has eligible occurrences that day, in the calendar's effective display color. Not one per event and not the event-label color (D222). When they do not fit, `+N` counts additional calendars, with space reserved for it and a stable calendar order (D227–D228).
- **Intensity:** measured by the union of occupied scheduled time, not by event count (D217). Fixed bands: 0, more than 0 to 2 h, more than 2 to 4 h, more than 4 to 6 h, more than 6 h; exactly 2, 4 or 6 h falls in the lower band. A busy all-day event occupies its civil day. Missing coverage is not zero (D220). Tones are curated variations of the monthly Wada-derived palette, with separate light and dark roles and no traffic-light gradient (D219).
- **Selected date:** the selection fill replaces the heat backing on that cell; deselecting restores it. Today's outline stays independent, and dots stay in dot modes (D229).
- **Legend:** a compact five-tone scale below the grid. The scale itself opens optional range details; no info icon. Hidden in dots-only mode and when the panel is expanded (D227, D230).
- **Mode setting:** Intensity, Calendar dots or Both, stored as one persistent Appearance setting with quick access from Month and no extra toolbar control. Intensity alone becomes the default once the heatmap ships (D218, D228).

## Selected-day panel

- Exactly two resting positions: an adaptive split whose height follows the selected day's density, and an expanded state filling the usable page. A visible drag handle, reversible drag, back, and accessible Expand and Collapse actions (D173, D176).
- Gesture ownership: vertical swipes on the grid change months, the handle moves the panel, and the event list scrolls inside the panel. The selected date never changes by moving the panel.
- **Split:** a compact selected-day header and a complete, independently scrollable event list. Dense days are never truncated or forced to expand (D224, D226).
- **Expanded:** an expressive header that collapses to a compact persistent date heading while the list scrolls and returns at the top (D224, D225).
- The panel uses the shared translucent material; event cards inside it stay solid and keep their individual event colors and calendar identity (D178, D222).
- **Occupied time (M4-09):** the panel shows the selected day's total occupied scheduled time as an editorial time ribbon: a prominent Archivo duration, a narrow chronological strip of merged occupied intervals across the civil day, and restrained localized clock labels. It has a text equivalent and a coverage qualification. It is information only: not a scrubber, not a goal bar, and there is no second chart mode or workday target (D221, D223).

## Rules for agents

- Calendar dots and the heatmap use calendar and occupied-time data; event cards use event colors. Do not mix them.
- Verify every date state against the artwork: selection, today, outside-month dates, dots and large text.
- No third panel anchor, duplicate event list, extra provider calls or new rendering framework.

## Open (do not decide silently)

- Shape presets, cell and outline dimensions, dot capacity and ordering tie-break.
- Panel measurements, scroll thresholds and large-text layout; ribbon typography and axis labels.
- Artwork composition (A1, A2 or A3), crops, treatments and contrast protection values; the real artwork review is deferred by D304.

## Evidence

[MONTH_DATE_INDICATOR_STUDY.md](MONTH_DATE_INDICATOR_STUDY.md) · [MONTH_EVENT_DENSITY_STUDY.md](MONTH_EVENT_DENSITY_STUDY.md) · [MONTH_INTENSITY_DETAIL_STUDY.md](MONTH_INTENSITY_DETAIL_STUDY.md) · [SELECTED_DAY_TIME_STUDY.md](SELECTED_DAY_TIME_STUDY.md) · [MONTH_PANEL_LAYOUT_STUDY.md](MONTH_PANEL_LAYOUT_STUDY.md) · [MONTH_LEGEND_STUDY.md](MONTH_LEGEND_STUDY.md) · [MONTH_ARTWORK_COMPOSITION_STUDY.md](MONTH_ARTWORK_COMPOSITION_STUDY.md) · [MONTH_ARTWORK_REFERENCE_STUDY.md](MONTH_ARTWORK_REFERENCE_STUDY.md) · sessions 3, 4 and 17 to 22 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)
