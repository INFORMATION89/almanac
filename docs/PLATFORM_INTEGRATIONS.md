# Platform integrations — P07
2026-12-05. Specification for reminders, ongoing-event notifications and Live Updates, widgets, directions, meeting join and in-app navigation/deep links. Source of truth for these topics (DEPENDENCY_RESEARCH.md notes are summaries). Product behaviour is from Blocks 09, 10, 10E (D071–D083, D115–D118); items marked **OD** need owner input (FREEZE_REVIEW.md). Nothing here is device-verified.

> **Active artwork scope (D209–D211):** Month-only artwork presentation for now. Earlier Schedule/widget artwork references below are historical or deferred. Retain palette, typography and native decorative shapes on those surfaces; do not render catalog artwork there. See EDITORIAL_PAIRING_STUDY.md and DECISIONS.md. No implementation authorization.

## 1. Shared rules
- Rust computes what to show and when (CORE_CONTRACTS.md projections); native code only schedules OS work and renders. No duplicate time or filtering logic in Kotlin.
- No foreground service, wake lock or periodic job exists solely for progress, widgets or reminders. OS limits are disclosed, not worked around.
- Privacy: every surface outside the app (notification, lock screen, widget, Live Update chip) uses one redaction setting with three levels: full, time-only ("Event at 14:00"), hidden ("Upcoming event"). Default: full on unlocked surfaces; lock screen follows system "sensitive notifications" setting via `VISIBILITY_PRIVATE` with a redacted public version.
- Disconnect, revocation or calendar hide → immediately cancel affected notifications/alarms and push widget updates (C18).
- After reboot the app runs only after first unlock (not direct-boot aware, PRIVACY_SECURITY.md). Settings explain that reminders due before first unlock appear after unlock as missed reminders.

## 2. Reminders (MVP, M3-06; actions M4-04)
| Topic | Specification |
|---|---|
| Source | Google calendar default reminders and event overrides of type popup; email reminders are Google's and are not reproduced. Per-calendar toggle "Almanac reminders" (explains possible duplicates with Google Calendar app). |
| Permission | `POST_NOTIFICATIONS` requested in context (first reminder-bearing calendar enabled or onboarding step), with denial state shown in settings. |
| Exact timing | Declare `USE_EXACT_ALARM` (granted automatically, not user-revocable; Android guidance names calendar apps as an appropriate exact-alarm use). Still check `AlarmManager.canScheduleExactAlarms()` before each schedule; if false use `setAndAllowWhileIdle` (inexact) and show "Reminders may be delayed" in settings. Google Play policy for `USE_EXACT_ALARM` must be re-read before any Play evaluation (RELEASE_PREFLIGHT.md). |
| Scheduling model | Single "next due" alarm: native asks `ReminderSchedule`, sets one `setExactAndAllowWhileIdle` alarm at the earliest fire instant. On fire: post all reminders due up to now + 60 s grace, then schedule the next. Recompute on: data commit affecting reminders, settings change, `BOOT_COMPLETED`, `MY_PACKAGE_REPLACED`, `TIME_SET`, `TIMEZONE_CHANGED`, exact-alarm permission change. Rationale: Android throttles allow-while-idle alarms to roughly one per minute normally and longer (e.g. 15 min) in idle, so one alarm per distinct time is the cheapest reliable design. |
| Missed | If a fire happens more than a threshold after the due time (process/OS delay, before unlock), post as "missed" grouped notification; reminders whose events already ended more than the threshold ago are dropped. Threshold is a configuration token (initial 60 min). |
| Deduplication | Notification ID derived from stable reminder key; reposting replaces. Snooze stores a local snooze record keyed by reminder key. |
| Actions (M4-04) | Snooze (default duration setting + choices), Open, Directions (if location), Join (if validated https meeting link). No action performs network work in the receiver except enqueuing. |
| Changes/invitations (M4-04) | Optional, off by default: after a sync commit Rust reports newly seen invitations, cancellations and significant time changes for future events; one grouped notification per sync. Delivery limited by sync timing (no push). |

## 3. Ongoing-event progress and Live Updates (in-app MVP; notification M4-04)
Verified (Android Live Update guide, 2026-12-05): promotion requires an ongoing notification with content title, a standard/BigText/Call/Progress/Metric style, no custom views, not colorized, not a group summary, channel above minimum importance, the `POST_PROMOTED_NOTIFICATIONS` permission and an explicit promotion request (`setRequestPromotedOngoing`). Users can disable promotion per app (`canPostPromotedNotifications()`); OEMs may add criteria. Appropriate uses are "user-initiated" ongoing activities (navigation, calls, rideshare, delivery); **"upcoming calendar events" are listed as inappropriate**, though "events that are about to start can use a Live Update". Dismissed Live Updates must not be reposted. The status chip can show a countdown via `setWhen`/chronometer or short text (<7 characters fully shown). Android 16 (API 36) promotion capability is documented in NotificationManager.canPostPromotedNotifications and Notification.Builder; newer API variants must be guarded individually. On lower levels use standard ongoing notifications. Device/OEM eligibility still must be tested. https://developer.android.com/reference/android/app/NotificationManager ; https://developer.android.com/reference/android/app/Notification.Builder .

| Layer | Behaviour | Eligibility |
|---|---|---|
| In-app progress (MVP) | Schedule card of the ongoing event shows scheduled progress and remaining time; overlap = prioritized event + "+N ongoing". Updates while visible using frame/clock ticks owned by the UI, no background work. | Always (timed finite events; not all-day). |
| Standard ongoing notification (M4-04) | Ongoing-category notification for the prioritized ongoing event: title (or redacted), "ends 15:00", system chronometer counting down to end (`setUsesChronometer` + `setChronometerCountDown`) so remaining time updates without app wakeups; `ProgressStyle` or determinate progress updated only at coarse steps by the same single-alarm scheduler (initial step token: 10% of duration, min 5 min) and on data changes. Auto-cancel at scheduled end (`setTimeoutAfter`) and on event change/cancel. User dismissal suppresses that occurrence. | Allowed on all supported Android versions; not promoted. |
| Promoted Live Update (M4-04) | Same notification with promotion requested. | Only when the user explicitly started tracking that occurrence (see OD-01) and `canPostPromotedNotifications()` is true. Never for upcoming events beyond "about to start". |

**OD-01 (owner confirmed 2026-12-05):** Block 09 wants automatic tracking of every timed event, but the guide treats promotion as user-initiated. Confirmed: (a) in-app progress always automatic; (b) a setting "Ongoing event notification" that automatically posts the standard (non-promoted) notification for the prioritized ongoing event — default **off** to avoid an unexpected persistent notification during every meeting; (c) a "Track" action on the reminder notification and on event details that starts a promoted Live Update for that occurrence. This is compliant, keeps the one-tap experience, and avoids promising promotion. Ordinary notification default remains off; Track does not guarantee promotion, and ordinary ineligible/denied fallback applies. No blanket automatic promotion.

## 4. Widgets (1.0, M4-05)
| Topic | Specification |
|---|---|
| Framework | Jetpack Glance 1.2.x; `AndroidRemoteViews` interop only where Glance lacks a capability (chronometer). No custom launcher work. |
| Widgets | Next event; Daily (prev/next/today); Month (navigate months, open date); Editorial date; Contextual sentence; Progress (ongoing → next → end-of-day + tomorrow summary). Each configured with calendars or a calendar set, layout variant and redaction (D080, D116). |
| Data | `WidgetSnapshot` from Rust with `valid_until`; widget state stores only configuration, not event content. |
| Updates | Push updates after any committed change affecting the snapshot; schedule the next update at `min(valid_until, next event boundary, midnight)` via the shared alarm scheduler using inexact alarms (widgets do not justify exact alarms); `updatePeriodMillis` 30 min as safety net only (guide: "up to once every 30 minutes"). Remaining time in progress widgets uses a `Chronometer` countdown via `AndroidRemoteViews`, so percentage text is labeled with its as-of time or shown at coarse steps; no promise of live per-second percentage (D118). |
| Typography | Glance `TextStyle.fontFamily` exists, but support for app-bundled fonts in widgets is not documented: M4-05 gate. Fallbacks in order: XML RemoteViews layout using `@font` resources, rendered bitmap for the editorial date numeral only (with content description), system font. Functional text stays live text for accessibility. |
| Shapes/artwork | Glance offers corner radius only; month shapes and artwork come from cached rendered bitmaps (EDITORIAL_IDENTITY.md) sized to the widget's bounds; respect RemoteViews bitmap memory limits (measure at M4-05). |
| Navigation | Taps use deep links (§6). Prev/next/month navigation in widgets stores the widget's displayed date in widget state and triggers a Glance update — no app launch. |
| Privacy | Redaction per widget; when the device is locked the launcher may still show widgets: D195 confirms default redaction for new widgets = time-only until explicitly enabled by user. |
| Launcher test plan | Pixel Launcher (latest and Android 14), Samsung One UI, one other OEM if available, plus a third-party launcher (e.g. Nova-class). For each: add/resize all sizes, font rendering, dark/light, large text, chronometer behaviour, update after midnight/sync/edit, reboot, disconnect invalidation, battery observation over 8 h. Record device, launcher version, result. |

## 5. Directions and meeting join (1.0, M4-04; detail screen buttons M4-02)
- Directions: only on explicit tap. Build `geo:0,0?q=<URL-encoded location text>` (works with Google Maps, OSM clients that handle `geo:`). Show a small chooser listing apps that resolve `geo:` (requires a `<queries>` element for `ACTION_VIEW`/`geo` because of Android 11 package visibility); remember the chosen package (D082) and fall back to the chooser if it is uninstalled. Travel-mode selection is shown only when the chosen app is Google Maps, using Google Maps URLs `https://www.google.com/maps/dir/?api=1&destination=…&travelmode=driving|walking|bicycling|transit`. Transit app: no documented public handoff contract was found; it is offered only if it resolves `geo:`. Unrecognized/empty locations: copy or open as text. No geocoding, no background location (D083).
- Meeting join: use Google `conferenceData.entryPoints` of type video (or `hangoutLink`); open only `https` URIs with `ACTION_VIEW`; never parse descriptions for links in MVP/1.0 unless later approved.

## 6. In-app navigation and deep links
- Navigation 3 back stack (TOOLCHAIN_CANDIDATE.md): top-level Schedule and Month share the selected date in a single state holder (not per-destination); Today and Add are actions, not destinations. Secondary destinations: Event detail, Editor (create/edit), Conflict resolution, Accounts, Settings, Artwork information, Search (1.0).
- Back: predictive back on all destinations; detail↔card shared element where supported, otherwise standard transition (D122). Editor back with unsaved changes → draft is saved, discard is explicit (D029).
- Deep links (internal, explicit intents with `PendingIntent.FLAG_IMMUTABLE`; no exported URL scheme in MVP): `open-date(civil date, view)`, `open-occurrence(occurrence key)`, `create(start?)`. Targets resolve through Rust; a missing/inaccessible occurrence opens its date with a "no longer available" message (never leaks redacted content).
- Process recreation: selected date and open destination restored via saved state; new app session opens today (D025).

## 7. Empirical gates
| Gate | Task |
|---|---|
| Exact alarm delivery under Doze on reference devices, reboot/time-zone/clock change recovery | M3-06 |
| Notification permission denial UX; lock-screen redaction | M3-06 |
| Promotion API level and behaviour, chip countdown, dismissal handling, `canPostPromotedNotifications` toggling | M4-04 |
| Widget fonts, chronometer interop, bitmap limits, launcher matrix, battery | M4-05 |
| `geo:` handling of installed map apps; Google Maps URL travel modes | M4-04 |
| Navigation 3 shared element + predictive back | M3-02/M3-04 |

Session 10 review brief (proposed): six existing widget types, shared monthly/daily identity and responsive layouts, compact granular summary using CONTEXTUAL_SUMMARY.md; progress remaining time/percentage with honest OS refresh, text/bar/matrix editorial variants. Per-widget filters and redaction, time-only default confirmed in D195. Launcher widgets are not in-app Haze layers; no live backdrop blur or unsupported font/shape guarantee. Exact sizes and layout choices pending owner specimens.

Session 10 D195 confirms multiple selectable editorial compositions per compatible widget (including text/bar/matrix progress where viable), shared monthly identity, per-widget content/layout/calendar filters/redaction and creative internal shapes within launcher bounds. No manual palette/artwork overrides. Time-only default must suppress names, occasion/meeting classifications and locations, including accessible descriptions and cached output; full detail only by explicit choice. No live backdrop blur or new launcher capabilities assumed. Keep independent calendar filters, OS refresh limits and native accessibility. Exact widget specimens and device proof still pending.

## Session 14 widget artwork scope (D210)

Widgets retain editorial date, palette, typography and decorative native or procedural shape framing, but no catalog artwork or artwork renditions in current scope; do not fetch, cache or deliver art bitmaps for widgets. Earlier artwork-enabled widget examples are deferred until an explicit owner review. Preserve existing privacy, content and OS refresh contracts.

## Session 27 shape relationship and session 28 proposal

D243–D245 (session 27, 2026-12-07): approve a broad curated pool of geometric and organic monthly shape families from supported native presets; use role-compatible variants from the same monthly family rather than stretching an identical silhouette across surfaces. Keep Schedule typography-led with no additional decorative shapes. Native functional shapes and event cards, swatch dimensions, stable date-cell footprint and independent today outline remain consistent. Editorial variation is limited to approved roles such as selected Month date, internal widget compositions and future approved Month artwork masks; respect launcher-owned outer bounds. Selected-date fill replaces heat backing (D229), with independent dot modes. Preserve monthly deterministic identity, Month-only artwork, accessible contrast/fit and reduced motion. No exact preset catalog, dimensions, paths, artwork mask, dependency or implementation approved.
See WIDGET_COMPOSITION_STUDY.md for proposed default date composition, resize policy and agenda row treatment. Existing redaction, type, refresh and navigation rules remain unchanged; no device proof.

## Session 28 widget direction and external event entry requirement

D246–D249 (session 28, 2026-12-07): approve typography-led default editorial date widget, with other compatible compositions selectable; automatic size-compatible adaptation within the same widget type while retaining the user's preferred composition; neutral agenda rows with permitted calendar-color accents rather than fully colored cards (widget-specific, in-app solid event cards unchanged). Preserve time-only default, redaction, independent filters, launcher bounds and truthful refresh. Owner requires an obvious route into the full Almanac calendar after opening an event from a widget; do not trap users in isolated event detail or require relaunch from launcher. Exact event-detail navigation/affordance awaits review. Owner will provide calendar-widget references; defer further widget visual composition, including progress/Month, until these are reviewed. No implementation authorization.
See EXTERNAL_EVENT_ENTRY_STUDY.md for proposed normal calendar-root/detail stack, date context and accessible close-to-calendar alternatives. Existing deep-link security, privacy and provider resolution remain binding; no new route schema approved.
