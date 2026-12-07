# Month event density study — session 18 proposal

2026-12-07 · M0 / P06/P08. D216 confirms outlined today and filled monthly selected-date shape. Preserve Month-only artwork (D210), full-view continuous artwork, panel anchors, selected date, stable calendar grid and independent provider colors. All samples are synthetic and palette-only; no actual artwork, numeric tokens or implementation approved.

## The unresolved question

PREPLAN.md / D021 describe calendar-colored dots corresponding to calendars. EVENT_COLORS.md also describes event-color resolution shared with Month event dots. These can diverge when multiple events use custom event labels within the same calendar. Decide explicitly which information a dot encodes before implementation. The selected-day panel continues to show individual event colors and independent calendar identity (D188), regardless of the grid decision.

## Candidate representations

A (recommended): one dot per distinct visible calendar with at least one visible occurrence intersecting that day. Use effective calendar display color, including authorized local override. A small stable row displays up to a capacity determined from available space and accessibility; overflow may use a concise +N for additional calendars. Dots represent calendar presence, never event count. This keeps dense workdays from hiding other calendars. Same-colored calendars are still distinct; do not deduplicate by RGB. Distinct identity includes account and calendar identifiers.

B: one dot per visible occurrence using its resolved event color (EVENT_COLORS.md), preserving calendar identity in the day panel; overflow +N means additional occurrences. Can show individual event color and rough event density, but busy calendars can crowd out other calendars. Use deterministic chronological order and stable occurrence identity; all-day/multi-day and recurring occurrences follow existing day-projection contract.

C: calendar-presence dots as in A plus a separate compact total occurrence count where useful. More explicit density signal, at higher visual cost; do not confuse count with calendar count or add separate tap targets.

Examples for one synthetic date: Work 5 events, Personal 2, Study 1 (8 occurrences, 3 calendars); A = 3 calendar dots, B = e.g. 3 event dots +5 at a hypothetical 3-slot limit, C = 3 calendar dots and 8-event count. No final limit or count label approved. For one calendar with custom label colors, A retains the calendar color while B resolves individual event colors. 

## Shared requirements

Use only events eligible under current visible calendar filters and existing occurrence/day projection; all-day and multi-day events appear on relevant civil dates, recurring events by occurrence, and canceled/deleted/hidden data follow existing rules. Do not imply completeness when coverage is partial or unknown. Zero visible events under known coverage gives no dots. Maintain stable order (proposed for A: user/calendar ordering with deterministic account/calendar tie-break), avoid jitter during updates and preserve selected-day state. Overflow must communicate what is hidden; TalkBack announces date, today/selected, available event count when known and relevant calendar information, not decorative individual dot focus stops. A date cell remains a single accessible selection target. Large text, narrow screens, RTL, week-number gutter and high-contrast backing may reduce visual indicator capacity without changing facts. No extra provider calls or calendar mutations. Final marker geometry, capacity, overflow typography, contrast and behavior require owner review and device validation.

Next: approve indicator meaning and overflow policy, then review selected-day panel density. Await owner artwork references separately. No implementation authorization.
