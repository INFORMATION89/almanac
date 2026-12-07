# External event entry and full-calendar access — session 29 proposal

2026-12-07 · M0/P06 · Design only. D249 requires a route from widget-opened event detail into the full calendar. D187–D188 already approve shared translucent expandable event detail, event-color title and tonal groups, independent calendar marker, full-screen editor. PLATFORM_INTEGRATIONS.md §6 specifies one selected date across Schedule/Month, internal explicit deep links and predictive back. Do not create a widget-only detail component or second application navigation system.

## Entry alternatives

A — Calendar first, detail above (recommended): open the normal Almanac task and prepare the relevant Schedule date underneath the existing event detail sheet. The user sees the requested event immediately. Dismissing the sheet or using its accessible Close action reveals that day's full Schedule and shared toolbar; Month and other controls are available normally. The underlying calendar is a real destination, not a screenshot or placeholder. Expanded detail still uses the same sheet state; platform back may first collapse expanded detail before dismissing according to the existing sheet contract. A visible direct close-to-calendar affordance should work even from expanded detail. Reuse this flow for other external occurrence-entry surfaces where their existing contracts permit, after separate validation.

B — Detail first with an explicit calendar action: enter existing detail as root, with a visible calendar action that navigates to Schedule on the event date. Simpler to explain as a dedicated action, but potentially duplicates navigation affordances and makes back more likely to leave the app. No separate detail implementation. This is an alternative, not approved.

## Date context and back behavior (proposed)
Use the widget's displayed date when it corresponds to the tapped occurrence on that civil day in the applicable display zone (important for multi-day events). Otherwise use the resolved occurrence date; do not always navigate to today. Treat any supplied date as a hint checked against authorized occurrence data. An explicit occurrence launch must remain scoped to its account/calendar/occurrence identity; never infer from title or color. Honor existing app calendar visibility and widget-specific filters without silently changing them. If the event cannot appear in the underlying Schedule because that calendar is hidden there, preserve filters and do not expose unauthorized content; exact authorized hidden-calendar UX remains gated. If occurrence is inaccessible/missing, use existing safe date fallback and qualified message.

On a cold start, propose a normal Schedule root with detail above it; close reveals Schedule, subsequent system back uses normal Android behavior. On a warm start, handle incoming explicit intent in the existing navigation state without duplicate tasks, duplicate detail entries, silent draft loss or bypassing pending-change protections. Preserve already-open editor drafts under existing contract; no silent destructive replacement. Exact warm-stack/predictive-back handling, deep link origin and payload, multi-day/time-zone and date fallback rules need native API/device verification.

## Owner choices
1. Entry pattern A (calendar under normal detail) vs B (explicit calendar action from detail root).
2. Access affordance for A: conventional visible close/dismiss leading to calendar (recommended) vs additional dedicated calendar icon/action; retain accessible action name, avoid instructional text. If B is chosen, explicit calendar action is required.
3. Calendar destination: Schedule on relevant occurrence/widget-displayed date (recommended) vs last-used Schedule/Month on that relevant date. Do not change widget filters or app appearance.

No new external integration, exported link, dependency, widget layout, production UI or implementation. References for widget visual design pending owner upload. Verify cold/warm/recreated process, missing/revoked occurrences, pending drafts, task/back stack, collapsed/expanded sheet, accessible dismissal, privacy, selected-date synchronization, filters and large text. Native behavior not yet tested.

## Session 29 comparison requested by owner

D250 (session 29, 2026-12-07): confirm that full-calendar access from an externally opened event leads to Schedule on the relevant occurrence/widget-displayed civil date, resolved against authorized occurrence context. Owner tentatively prefers detail-first entry (1B) and an additional calendar icon (2B) but explicitly requests visual comparisons before deciding; neither entry pattern nor icon placement is frozen. Preserve app/widget filter isolation, privacy, authorized identity, existing missing-target fallback, drafts and normal navigation protections. No implementation authorization.

1B — Detail-first: use the existing event detail content in a full usable-page entry, with an ordinary close/back route and a recognizable calendar icon in the top action area. The calendar action opens Schedule on the event date. A close/back from a cold external entry may return to the source surface; it is distinct from entering Schedule. Exact warm-stack behavior is still a proposal and needs verification. No second detail component.

2B — Calendar-backed sheet plus dedicated calendar action: show the standard expandable detail sheet over the real relevant Schedule; retain ordinary dismiss/close and add an explicit calendar icon that dismisses the detail directly into Schedule, including from expanded detail. Distinct from option 1B because Schedule already exists below it. The action is not a new destination, calendar switcher or editable date picker. Icon carries accessible name “Open schedule”; no permanent explainer. Compare the two without changing event content, calendar identity or controls.

Owner can choose detail-first or calendar-backed after viewing both; a dedicated icon can also be evaluated independently of stack construction. Actual icon choice, placement, action semantics and cold/warm back behavior remain open. No tests run.

## Owner final confirmation

D252 (session 29 final confirmation, 2026-12-07): owner selects detail-first external widget event entry with a dedicated calendar icon. Reuse existing event detail content in a full usable-page entry; calendar action opens full Schedule on the relevant validated civil date (D250). Ordinary close/back remains distinct from opening Schedule. Preserve in-app expandable detail sheet, safe occurrence resolution, filter isolation, drafts, privacy and task/back-stack safeguards. Exact icon placement, warm-stack behavior and native verification remain pending. No implementation authorization.
Calendar-backed external entry is historical, not selected.
