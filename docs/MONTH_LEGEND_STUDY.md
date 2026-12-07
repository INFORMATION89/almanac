# Month legend and calendar presence — session 22 proposal

2026-12-07 · M0/P06/P08. D216–D226 establish date selection, heatmap, occupied-time ribbon and adaptive selected-day panel. This review resolves remaining presentation choices, not additional navigation, dependencies or implementation.

## Intensity legend
A (recommended): compact inline five-tone scale below the grid, above the selected-day panel, only when the grid and intensity are visible. End labels "0h" and ">6h"; intermediate thresholds available in an accessible summary and on explicit help disclosure. Prefer exact labels in the help: 0, >0–2, >2–4, >4–6, >6 hours. Unknown coverage is separately identified, not a sixth busy level. Hide the grid legend when expanded and in dots-only mode.
B: a compact "Occupied time" information affordance near the month heading opens the same scale and explanation on demand, saving space but reducing immediate discoverability.
Never imply actual free time, productivity, or a goal. Artwork remains visible behind the contrast-protected grid; preserve selection/today distinction. Reflow the legend for large text, do not shrink touch targets or omit accessible explanations.

## Calendar presence dots
Propose adaptive capacity, not a fixed per-day maximum. Fit stable distinct calendar indicators and reserve space for +N if more calendars exist. For example, if a date has six distinct calendars and only three indicator slots fit including overflow, show two calendar dots and +4 (additional calendars). Same-color calendars remain distinct. Stable order follows existing user/calendar order with scoped deterministic tie-break. In combined mode dots stay below numeral/selection in a reserved row, independent of heat fill. Date remains one accessible target; details announce calendar names/count as permitted, not individually focusable dots. Free events count toward presence, not occupied time. Unknown coverage is qualified, not zero. Dot capacity and exact dimensions require real specimens. Alternative: dots alone with no overflow number, accessibility still includes exact known count; less transparent visually.

## Mode placement
Propose an explicit local "Month indicators" setting under Appearance, with Intensity / Calendar dots / Both. An optional small selector in the existing Month-specific header/help affordance would permit quicker switching without extra permanent toolbar chrome; compare with settings-only. At MVP before heatmap ships retain calendar dots and no unavailable controls; M4-09 remains unchanged. Preserve selection, scroll and visibility filters when switching. No widget setting or independent view mode added. Exact component choice and placement remain subject to owner review.

Verify all combinations, narrow width, six-week months, week numbers, large text, RTL, empty/partial coverage, color contrast on artwork and both appearances, selected/today and mode persistence. No tests executed or artwork/tokens approved.
