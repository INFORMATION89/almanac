# Almanac — M0 pre-plan

> **Active functional color direction (D212–D214):** neutral-based surfaces with subtle monthly tint and curated light/dark role sets; monthly derived primary accent replaces fixed red. Daily changes affect editorial accents only. Earlier monochrome/red proposals below are historical where conflicting. See [SEMANTIC_COLOR_STUDY.md](SEMANTIC_COLOR_STUDY.md).

> **Active artwork scope (D209–D211):** Month-only artwork presentation for now. Earlier Schedule/widget artwork references below are historical or deferred. Retain palette, typography and native decorative shapes on those surfaces; do not render catalog artwork there. See EDITORIAL_PAIRING_STUDY.md and DECISIONS.md. No implementation authorization.

Status: planning, not frozen. Updated 2026-12-05.
Purpose: produce a comprehensive specification and ordered, testable implementation plan before coding. Confirmed requirements below are distinct from proposals and research questions.

## Confirmed product decisions (Block 1 and subsequent corrections)
- Working product name: Almanac. Public open-source distribution; Apache-2.0 approved; LICENSE/NOTICE added on planning branch with Marco García attribution; release naming clearance pending.
- Android first, Android 14+; shared Rust core, native UIs. No Electron or mandatory independently hosted server. Keep iOS compatible without committing to release; Windows/macOS research/design planning may overlap Android coding; implementation follows Android 1.0.
- Direct Google Calendar API; multiple Google accounts; offline read/create/edit/delete with durable local changes uploaded on reconnect. Additional providers optional after first release.
- Two main destinations: Schedule and Month. Schedule is one day per vertically paged screen, swipe up for next day and down for previous, never a continuous multi-day agenda. Month is a split calendar grid and selected-day events. Return to today and optional week numbers. See Block 04 below for confirmed interaction behavior.
- Prototype: standard Material 3 Expressive. Material/Compose-first animations, maintained libraries for verified gaps; no mandatory Motion UI (Block 10A supersedes prior requirement). Haze planned for translucent overlapping surfaces (D177); exact compatible version/effect modules require dependency review and device validation.
- Home-screen widgets in 1.0. Prioritize Live Updates for ongoing events (scheduled progress and remaining time, not upcoming event countdown); eligibility must be verified against Android policy. Standard ongoing notification / in-app progress fallback wherever promotion is unsupported, disabled by the user or ineligible (corrected 2026-12-05; see PLATFORM_INTEGRATIONS.md); no policy workarounds. Smartspacer optional, not a release priority. Apple Live Activities research deferred until iOS planning.
- Directions actions for events with physical destinations; only installed compatible apps (Google Maps, Transit if supported, OSM-compatible clients). Verify actual handoff contracts.
- No in-app generative AI. Deterministic English/Spanish natural-language event creation is a 1.0 target, not MVP; research maintained libraries before implementation.
- Future optional integrations: Solstice/Meridian weather, Open-Meteo fallback, Commonplace notes/tasks through PSC (interoperability implementation belongs in PSC), MCP, additional calendar providers. Core works without integrations.
- No AI-generated project artwork; conventional procedural graphics and appropriately licensed real artwork are candidate approaches. AI-assisted icons/mockups remain allowed under prior decision, not production artwork. Desktop UX may learn from Notion Calendar, but native performance is a goal.

## Confirmed calendar functionality (Block 03)
- Google calendars only for 1.0; no independent local-only calendars. Offline cache and pending mutations remain local.
- Select, create, rename and manage calendars within provider permissions.
- Timed, all-day and multi-day events; full recurrence and individual occurrence editing.
- Invite participants and respond to invitations; explicitly specify notification and offline side effects in later blocks.
- Respect Google colors with optional local-only overrides; do not change provider colors.
- Offline search plus remote results when needed, with clear offline coverage and deduplication; verify provider limits.
- Preserve existing special Google event types and provider-specific fields; creation of special types is not required. Never silently degrade read-only or unsupported fields.
- Display calendar-provided events including birthdays where accessible; separate task management and Google Tasks integration deferred.
- English and Spanish for 1.0; localization-ready architecture.

## Confirmed Schedule and Month interactions (Block 04)
- Schedule is a compact chronological timeline with empty hours collapsed. Overlapping events remain chronological cards with overlap indicators rather than parallel lanes. Empty days have their own page.
- Scroll overflowing content within a day; swiping beyond the content boundary changes the day. Preserve one-page-per-day snapping; test nested scrolling, accessibility and accidental paging.
- Month uses vertical swipes between months, colored dots corresponding to calendars and an automatically content-adaptive split between the calendar grid and selected-day events. Keep the event list independently usable on dense days; exact layout and gesture arbitration remain design/test tasks.
- Schedule and Month share the selected date. Both support return to today and optional week numbers as previously approved. Week start follows system locale with a manual override.
- Integrate the add-event action into the toolbar, not a separate floating button. Provide contextual long-press creation shortcuts.
- Expand an event card into its detail page; motion behavior confirmed in Block 10F; exact tokens and platform compatibility pending.
- Open today by default on a new app session; preserve navigation within the active session.
- Show a current-time indicator and highlight ongoing events. Final placement in a collapsed-hours timeline remains a design detail.

## Confirmed event editor and attendee behavior (Block 05)
- Full-screen editor with expandable advanced options; configurable default duration of 60 minutes and configurable default writable calendar.
- Use contextual event time when available, otherwise next convenient slot; exact rounding and date-boundary behavior to be specified. Recoverable local drafts and discard confirmation.
- Duplicate events and move between calendars where supported, with confirmation for organizer changes. Never blindly copy conference credentials or trigger attendee notifications.
- Free-text location, optionally select via external map app where supported. Preserve existing conference links and support Google Meet creation where available.
- Preserve and open existing attachments; adding files deferred. Manual participant email entry and optional native contact picker.
- Ask before sending invitations or notifying attendees of material changes, within provider-supported semantics; research notification restrictions and communicate any unavoidable delivery behavior. Accept/decline/tentative offline with pending status and durable queue.
- Undo personal-event deletions; explicit confirmation before attendee-affecting cancellations. Specify safe undo and delivery ordering in sync block.
- Natural-language creation moved into 1.0 by the owner (supersedes initial Block 05 deferral). Research deterministic English/Spanish parsers; confirm parsed fields before saving.

Competitive research: [CALENDAR_RESEARCH.md](CALENDAR_RESEARCH.md). Owner approved calendar sets, templates, one-tap meeting join, non-destructive duplicate consolidation, condensed secondary calendars, ICS sharing and optional month heatmap for 1.0. Favorite time zones and daily briefing are deferred.

## Confirmed accounts and provider capabilities (Block 06)
- MVP supports multiple personal Google and Google Workspace accounts; Workspace administrator restrictions must be respected. Combined view with individual calendar visibility toggles; all accessible shared calendars supported according to effective permissions.
- Request minimum required OAuth permissions as features need them. Expired authorization retains eligible cached events and pending edits, shows reconnection request; do not treat revocation or confirmed loss of access as simple expiry.
- Disconnecting warns about unsynchronized changes before removing local account data; safe discard/sync workflow to be specified in Blocks 07 and 11.
- Create, rename, change settings and unsubscribe where supported and permitted; confirm destructive operations. Preserve existing sharing settings; delegate permission management to Google Calendar initially.
- Calendar color overrides are local only; do not change provider colors. Calendar sets may span accounts.
- Provider-neutral architecture; research CalDAV, Outlook and iCloud after 1.0. Investigate supported authorization on devices without Google Play Services; not an MVP requirement.
- Isolate credentials, identity, access roles, caches, mutations and sync cursors by account; never upload an edit under another account. OAuth verification and on-device token renewal feasibility remain research gates.

## Confirmed offline synchronization (Block 07)
- Full offline reading of cached data and event editing. Prioritize nearby events during initial sync, then remaining accessible history; retain downloaded history with storage controls. Show coverage and partial-sync states; provider cursor/query constraints must be respected.
- Synchronize on app opening, event changes, reconnection, manual refresh and permitted background execution. Adaptive background scheduling respects OS, quota and battery constraints. Explicit refresh or compatible pull gesture must not conflict with vertical pagination.
- Automatically merge independent fields only when demonstrably safe; otherwise user chooses version or field. Treat coupled fields (start/end/timezone, recurrence, attendee side effects) atomically where required. On remote deletion versus local edit, preserve authorized local changes and ask to recreate or accept deletion.
- Persist pending mutations across restarts, atomically with local edits; retry transient failures with backoff and expose permanent errors. Rebuild remote cache on expired sync tokens without losing drafts or pending changes. Account isolation includes failures, queues and cursors.
- Discreet global status plus event-level pending/error indicators. Stable identifiers and verify ambiguous write outcomes before retrying; avoid duplicate creation or attendee notifications.
- Queue approved invitations and responses offline; distinguish queued, remotely accepted and unknown delivery. For personal deletion provide undo before sending remote deletion; confirm attendee-affecting cancellation per Block 05.
- Detailed sync contract and test fixtures required before freeze: conditional writes, pagination/checkpoints, full resync, revocation/access loss, retries/rate limits, crash recovery, conflict resolution and preservation of provider fields. No promise of instant background synchronization. Exact cache limits, backoff, API budgets and undo window remain open.

## Confirmed recurrence, dates and time zones (Block 08)
- MVP displays existing recurring events correctly, including modified and cancelled occurrences; advanced recurrence editing is required before 1.0, not an MVP gate. Guard unsupported edits rather than silently changing series.
- 1.0 supports daily, weekly, monthly, yearly and custom intervals; endings by never, date or occurrence count; edit this occurrence, this and following, or entire series. Preserve unsupported complex rules without destructive conversion.
- Expand recurrence locally offline using an established, validated library with bounded date ranges; preserve provider recurrence definitions, original occurrence identities, exceptions and cancellations. Follow RFC 5545 and provider-specific semantics; verify equivalence with Google fixtures.
- Display follows device time zone by default, with a fixed-zone override in settings. Support independent event start/end zones where provider permits; offer preserving local clock time or absolute instant when changing an event zone.
- All-day events retain calendar dates independent of display zone; use exclusive end dates. Multi-day events appear on every relevant day with continuation indicators.
- Preserve intended recurrence wall-clock time across daylight saving changes; explain ambiguous or nonexistent local times during editing rather than silently guessing. Use IANA time-zone data, not fixed offsets.
- Follow system 12/24-hour preference with manual override. ISO week numbering default, optional locale-specific numbering; week start remains independently configurable per Block 04.
- Mandatory fixtures: leap years, month boundaries, DST gaps/overlaps, time-zone changes and travel, recurrence exceptions and cancellations, all-day boundaries, series edits and offline expansion. Library choice, supported custom rule UI, split-series transaction/recovery semantics and timezone data update policy remain to be specified before freeze.

## Confirmed reminders and Live Updates (Block 09)
- Basic reminders in MVP. Respect Google calendar defaults and event overrides; schedule locally from cached events including offline. Explain possible duplicates with Google Calendar and offer per-calendar reminder controls.
- Notifications support snooze with selectable durations/configurable default, open event, directions and meeting join where applicable. Show relevant recent missed reminders without flooding. Optional alerts for newly detected invitations, cancellations and significant changes; delivery is limited by synchronization availability.
- Owner prefers automatic tracking of every timed event, not manual per-event activation. Simultaneously approved eligibility constraint: only timed, finite events with meaningful user-initiated tracking; exclude all-day events. Interpret automatic tracking as the desired product behavior, not blanket permission to promote all timed events. Track one selected event by default, allow switching. Automatic promoted Live Updates require documented policy and platform validation; if not eligible, use an opt-in standard notification or in-app progress instead, not a policy workaround. OD-01 confirmed: automatic in-app progress, ordinary ongoing notification optional/off by default, Track for eligible promotion. No blanket promotion; overlap selection and device proof per PLATFORM_INTEGRATIONS.md.
- Display event name, scheduled elapsed and remaining time and progress (not actual attendance/completion). Automatically dismiss at scheduled end, permit early dismissal, respect suppression and update/cancel on event changes. Optional standard ongoing timer notification on older Android or unsupported promotion.
- Respect system lock-screen privacy with additional sensitive-content hiding. Smartspacer optional post-1.0.
- Use system timers and scheduled updates, no continuous background service solely for progress. Validate permission denial, exact-alarm restrictions, reboot recovery, timezone/clock changes, force-stop/platform limits, notification deduplication, rescheduling and battery use.
- Android reference: https://developer.android.com/develop/ui/views/notifications/live-update (ongoing, user-initiated and time-sensitive activities; upcoming calendar events explicitly inappropriate). Automatic promotion of ordinary ongoing calendar events is not established; do not promise universal promotion.

## Confirmed widgets and directions (Block 10)
- Widgets after MVP, before 1.0: next event, daily schedule and month; responsive sizing; share app editorial identity; per-widget content/layout controls (Block 10E refines appearance controls). Choose individual calendars or a calendar set per widget.
- Daily widget: previous/next day and return to today. Month widget: navigate months and open selected dates in Almanac. Open events, create events and expose contextual actions where supported.
- Update from local data on edits, sync and relevant time boundaries, respecting OS limits. Optional hiding of sensitive event titles/details; respect account access and invalidate removed data. Evaluate Jetpack Glance and launcher capabilities before implementation.
- Directions via installed Google Maps, Transit and compatible map apps where supported. Remember preferred app, allow manual selection; support walking/driving/cycling/public transit when the receiving app supports them. Pass destination only on explicit user action; no background location access. Unrecognized locations may be opened as text or copied. Defer integrated travel estimates; receiving navigation app calculates routes. Transit handoff contract remains unverified.

### Additional widget concepts requested by owner
- Dynamic contextual sentence widget, sharing the Schedule summary's deterministic local facts and localization.
- Dynamic event/day progress widget: show percentage remaining for the ongoing event, then transition to end-of-day schedule information. Distinguish elapsed versus remaining percentage, scheduled time versus actual completion; define overlapping events, next-event/empty-day states and refresh precision at design freeze. No continuous execution or remote AI. Respect widget privacy, calendar filters and OS refresh limits. Pretty Progress studied as a reference for reusable data-independent widget styles; contextual sentence, dynamic event/day progress and editorial date widgets approved for 1.0; existing post-MVP widget timing unchanged.

## Confirmed Schedule contextual summary (additional owner requirement)
- Display a short natural-language contextual paragraph (one or more sentences; D168) on the Schedule screen for its selected day, reflecting current time when viewing today. Examples from owner: “You have 3 events left, your day ends at 8pm”; “You have one event today”; “Your day starts at 7am, you'll be free by 7pm”; “Tomorrow your day starts at 10am and finishes at 5pm”; “You have one meeting scheduled at 1pm”.
- Use deterministic local computation and localized text templates (English and Spanish), no generative AI or external service. This is distinct from natural-language event input and the deferred daily briefing notification.
- MVP inclusion approved in Block 10A; proposed placement below date, refresh on date/time boundary, calendar filters, edits and sync; count displayed distinct occurrences, handle ongoing, all-day, past/empty and partial-data days. Avoid counting cancelled/declined items as commitments; define handling of tentative/free events, multi-day intervals, duplicates and calendar visibility at freeze. Only describe meetings when classification is supported by event metadata; otherwise say event. Describe scheduled end/availability rather than promise actual free time; qualify incomplete/stale coverage when relevant. Use locale-aware pluralization and 12/24h preferences; avoid showing sensitive titles in summary. Exact wording, layout and controls remain to be confirmed during moodboard/design review.

## Block 10A confirmed visual design
- One visual identity, with month-specific curated artwork and palette and compatible daily variations; Archivo as preferred display family for headings and bold editorial elements; Roboto Flex as preferred readable UI family. Exact type tokens and font assets pending. Museum artwork and procedural non-AI graphics; automatic compatible treatments including original; Schedule page-integrated artwork (not a separate artwork header), Month grid background and selected widgets; bundled offline collection with optional downloads.
- Automatically collapse past timed events, reveal by swipe or tap; detailed gesture arbitration remains open. Contextual Schedule paragraph in MVP (D168). Contextual sentence, dynamic event/day progress and editorial date widgets in 1.0.
- Compose and Material first; no mandatory Motion UI. Strict anti-vibe-coding policy in RULES.md; research candidates in [VISUAL_RESEARCH.md](VISUAL_RESEARCH.md). No final assets/dependencies selected.

## Block 10B confirmed color direction
- Human-curated palette combinations selected deterministically; new compatible monthly palettes each year and related daily variations, without fixed seasonal rules. Select compatible artwork after palette selection; avoid nearby repetition and allow longer-term reuse.
- Vary Archivo editorial width and weight within design tokens; retain Roboto Flex for functional UI. Neutral or restrained artwork-tinted functional surfaces, colorful editorial areas (Block 10D refinement); preserve artwork identity across light/dark modes. See DESIGN_DIRECTION.md for details. Exact palette and processing parameters pending. Artwork catalog and treatment policy confirmed in Block 10C.

## Block 10C confirmed artwork policy
- Small human-curated catalog with compatibility and rights metadata, expanded through updates/optional curated downloads with storage controls. Original, duotone, dithering, halftone and procedural treatments selected for artwork/palette suitability and rights.
- One primary monthly artwork with related daily compositions; vary crop, scale, placement and typography within approved templates. Accessible artwork information page; preserve date compositions across catalog updates, subject to lawful asset availability. Process once per required rendition, cache and reuse. See DESIGN_DIRECTION.md; exact assets and parameters remain pending.

## Block 10D confirmed layouts and expressive refinements
- Compact Schedule date with collapsible functional header and artwork integrated into page composition (no standalone art banner; D162), fully colored calendar-specific event cards, separate compact all-day section, ongoing scheduled progress and artwork/contextual empty-day state.
- Artwork behind Month grid, filled selected-date indicator (month-varying shape allowed), calendar-colored dots, adaptive selected-day event panel. Shared bottom toolbar for Schedule, Month, Today and Add; contextual artwork information action; existing Material Symbols/native icons.
- Artwork-derived tints may integrate into Schedule surfaces. Curated month-specific shapes and dynamic creative shape use where appropriate; extend editorial identity recipe with shape/tint roles. Keep calendar colors, semantics, legibility, touch targets and motion requirements independent. Material/Compose shapes first, no custom framework. See DESIGN_DIRECTION.md; exact tokens and shape assignments pending.

## Block 10E confirmed widgets and end-of-day behavior
- Shared monthly/daily identity, reusable typography/artwork/bar/matrix layouts, responsive date/artwork/shape compositions; content/layout/calendar filter settings. Automatic ongoing/next/end-of-day progress with remaining percentage/time, prioritized overlapping event plus additional-event indicator. Respect Android refresh limitations.
- At end of scheduled day show completion message, collapse finished day and show tomorrow's schedule in the same surface. For Schedule interpret as a labeled next-day preview within the selected-day page, retaining one-day navigation; compact widgets adapt to space. Exact preview density, overlap priority and time-boundary states pending; see DESIGN_DIRECTION.md.

## Block 10F confirmed motion and gestures
- Interruptible spring-based motion, velocity continuity where applicable, gesture-driven vertical paging, scroll-linked header, gesture/tap reveal of past events, gradual collapse preserving reading position and non-abrupt tomorrow preview.
- Artwork, palette and shape follow navigation; shared-element detail expansion and predictive back where supported; Material Expressive toolbar transitions; subtle native haptics and system reduced motion. Central motion tokens, existing Compose/Material APIs first. Verify frame pacing against device refresh on physical devices; thresholds, compatibility and performance budgets pending. See DESIGN_DIRECTION.md.

## MVP versus Android 1.0
See [RELEASE_PLAN.md](RELEASE_PLAN.md) for confirmed release decisions and acceptance allocation. MVP: a working Google Calendar client implementing the approved core UI and basic calendar workflows, not every 1.0 feature. Proposed minimum acceptance scope: multi-account Google sign-in (personal and Workspace where permitted), calendar selection, correct event display (including all-day, multi-day and existing recurrence), basic event CRUD, durable offline edits/sync, Schedule day pages, Month split view, shared date, toolbar creation, contextual Schedule paragraph and event details. Unsupported advanced edits must be guarded; preserve provider data. Advanced recurrence editing belongs before 1.0, not MVP; basic local reminders are required from MVP.
1.0: complete approved calendar capabilities, widgets, eligible Live Updates, navigation, final design, plus approved competitive features and natural-language creation. No requirement to implement these extras before the MVP. Detailed milestone allocation remains open.

## Visual direction
See [DESIGN_DIRECTION.md](DESIGN_DIRECTION.md). Material 3 Expressive component foundation; single coherent expressive visual identity built on monochrome/red functional surfaces, temporal palettes and calendar data colors. No alternate minimal or Material You appearance under Block 10A (interpretation of single appearance; normal light/dark and accessibility behavior retained). Calendar-specific colors must remain prominent and independent of theme selection. Owner also requests vibrant varied colors, visual differentiation between days/months, bold varied typography, and non-AI artwork with dithering. Moodboard reviewed: editorial printed-calendar identity, independent temporal colors, prominent date typography, licensed collection artwork and procedural non-ML print effects. See design direction for detailed findings, proposed past-event collapse and native animation alternatives. Owner requires interruptible interactive motion approaching iOS fluidity without copying, and a simple deterministic date-based algorithm for cohesive palette/artwork/treatment variation; see DESIGN_DIRECTION.md. No final token values or visual assets approved.

## Block 11 — Privacy/security (delegated decisions)
- No telemetry/analytics or automatic crash reports. Local redacted diagnostics and user-initiated sharing. No separate account/server; document external data flows, least privilege and Google Limited Use compliance.
- App-private storage plus established encryption at rest for sensitive data; native protected credentials/keys; exclude sensitive data from backup/transfer, allow explicitly non-sensitive preferences. Optional app lock and preview redaction. Exact implementation and allocation pending.
- Configurable authorized history, separate artwork/calendar storage, preserve unsynced edits during cache cleanup; safe disconnect, explicit pending-change resolution, revoke where appropriate and purge confirmed inaccessible data/derived outputs. Permitted event and non-sensitive settings exports. Responsible security disclosure and dependency audits.
- See [PRIVACY_SECURITY.md](PRIVACY_SECURITY.md) for requirements, policy references and verification gates.

## Block 12–15 — Delegated technical planning (requirements recorded; freeze pending)
Rust shared library, native Android UI/OS adapters, typed UniFFI candidate and encrypted SQLite candidate. Account-bound credential broker, atomic local edits/outbox, paginated token sync and ETag conflict handling. See [ARCHITECTURE.md](ARCHITECTURE.md), [DEPENDENCY_RESEARCH.md](DEPENDENCY_RESEARCH.md), [VERIFICATION.md](VERIFICATION.md), [DEVELOPMENT_POLICY.md](DEVELOPMENT_POLICY.md). Candidate dependencies/toolchain, concrete contracts and test baselines require validation; no dependency pins or implementation yet.

Google sync: research incremental tokens, conditional writes/ETags, durable mutation queue, idempotent creates, retries, token invalidation and conflict handling. No webhook-dependent promise of immediate synchronization. Establish account isolation and safe disconnect behavior. Recurrence, time zones, all-day dates, invitation side effects and lossless provider round-tripping require dedicated specifications. Google OAuth verification and distribution feasibility are early gates.

## Proposed milestones (ordering subject to freeze)
M0 — product and architecture specification, research, decision log, task graph and explicit owner approval.
M1 — working shared architecture and native interoperability proof with fixtures.
M2 — Google provider, auth, offline sync and correctness tests.
M3 — functional Android MVP with approved Schedule/Month UI and core event workflows.
M4 — alpha: complete remaining approved calendar capabilities, reminders, widgets, search/navigation, competitive features and eligible Live Updates; natural-language research and implementation allocation to be frozen.
M5 — visual design, editorial identity, artwork and animation refinement.
M6 — beta: reliability, privacy, accessibility, battery and performance verification.
M7 — Android 1.0, release and support documentation.
M8 — separate desktop design freeze and native implementation.
M9 — optional ecosystem integrations.

Block 16 confirms private alpha and beta, Android-only first release via GitHub, Play evaluation separate, functional MVP with basic editorial identity and progressive polish, no release-date compromise. See [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) and [FREEZE_REVIEW.md](FREEZE_REVIEW.md). Prototype, alpha and 1.0 scope remain subject to explicit freeze approval; recurrence belongs in domain/sync design early, not tacked on after synchronization. Search and reminders are confirmed; milestone allocation is recorded in RELEASE_PLAN.md. Name availability is not formally cleared; review before public release.

## Decision blocks
01 foundations — confirmed.
02 naming/identity — Almanac selected for repository; legal clearance pending.
03 calendar functionality — confirmed.
04 day/month navigation and interactions — confirmed.
05 event editor and attendee behavior — confirmed.
06 accounts/provider capabilities — confirmed.
07 offline sync and conflicts — confirmed.
08 recurrence/time zones — confirmed.
09 reminders/Live Updates — confirmed (automatic promotion eligibility pending).
10 widgets/directions — confirmed.
10A visual design foundations — confirmed.
10B color and editorial identity — confirmed.
10C artwork selection and processing — confirmed.
10D Schedule and Month layouts — confirmed.
10E widget layouts and dynamic states — confirmed.
10F motion and gesture specifications — confirmed.
11 privacy/security — delegated decisions recorded; implementation gates pending.
12 Rust architecture and contracts — delegated planning recorded; concrete contracts pending freeze.
13 dependency and platform research — candidates and gates recorded; pin/audit pending.
14 testing/performance/accessibility — verification plan and provisional budgets recorded.
15 development and AI policy — operational rules recorded.
16 release scope and criteria — confirmed; task graph recorded.
17 final design freeze — owner chose continued planning; no implementation authorization. See [EXTENDED_PLANNING.md](EXTENDED_PLANNING.md), [CORE_CONTRACTS.md](CORE_CONTRACTS.md) and revised [FREEZE_REVIEW.md](FREEZE_REVIEW.md) (P01–P05, P07, P09, P10 documentary complete; P06/P08 visuals open; all OD-01…OD-07 decisions confirmed; registration/signing/OAuth/setup gates remain).

Owner delegates routine technical planning choices to agents with documented rationale/evidence. Collaborate on design/UI/UX and user-visible behavior; escalate material scope, privacy, cost, major architecture or compatibility tradeoffs in plain language. No repeated approval forms for routine technical decisions. No coding, spikes, dependencies or CI scaffolding before freeze approval. Research and specifications only.

P06/P08 session 1 (D161–D164): application ID app.almanac.calendar and owner-held release signing strategy confirmed. Schedule art belongs within page composition rather than an art header, subtle art-derived tint, single compact contextual sentence; mix all four illustrated palette families. See DESIGN_DIRECTION.md for current visual direction and superseded banner proposals. Exact visual specimens/tokens/assets still require owner review.

P06/P08 session 2 (D165–D168): all three integrated artwork placements in curated templates, subtle decorative texture, bold Archivo date with compact month/year, compact fully colored event cards, full Month-grid art with contrast protection, variable editorial typography and shapes. Contextual Schedule paragraph supersedes session 1 single-sentence constraint; exact wording later. Widget summary remains compact/size-adaptive. See DESIGN_DIRECTION.md for latest binding direction.

P06/P08 session 3 (D169–D173): external time labels on connected timeline; collapsed past occurrences retain individual dots and count-row reveal (easy swipe plus accessible tap; optional collapse setting under review); ongoing marker expands into progress pill, compact typography and Material progress with minimal eyebrow labels; combine end and remaining duration in one metadata line. Tomorrow preview next 2–3 events and open action, paragraph richer in tomorrow facts (copy later). Month adaptive panel has handle and expands to fill usable page; artwork covers entire Month view, protected for contrast. Functional event-card shape remains consistent. Exact progress encoding, gesture arbitration, panel anchors and setting default remain design gates. No code authorized.

P06/P08 session 4 (D174–D177): same aligned timeline rail for minimized past dots, ongoing vertical progress pill and upcoming dots; highlight ending time strictly after halfway. Auto-collapse default on with disable setting, downward reveal before previous-day paging. Month panel two resting states (split/full usable page), shared toolbar visible, continuous full-page artwork. Owner explicitly wants Haze for translucent overlapping surfaces; plan shared glass/blur material with contrast/performance-safe fallback and solid calendar cards. No dependency or code authorized.

D178–D179: one consistent Android 17-inspired transparent-with-blur material for overlapping app-owned surfaces. Latest stable Haze 2.2.0 candidate evaluated; recheck version and compatibility at adoption, no install. See TRANSLUCENT_MATERIAL.md; source-backed blur baseline and native 37.2 experimental path separate; Android 14 floor unchanged.

P06/P08 session 5 (D181–D183): persistent icon-only accessible bottom toolbar, top-corner settings/calendar access and search, restrained monthly-tinted full-screen editor with stronger contained control separation and inline advanced options. Grouped B favored but pending confirmation; connected C optional motion research only. Material 3 Expressive component-first editor grouping proposal in DESIGN_DIRECTION.md; no milestone changes or implementation authority.

Session 6 D184–D186: grouped B toolbar and contained editor confirmed, top-right Save, separate start/end date/time buttons, calendar color/account identity. Support Google's individual event colors (legacy colorId and new calendar-scoped eventLabelId), dynamic complete provider palette, no destructive fallback or hardcoded subset; EVENT_COLORS.md. Existing local-only calendar display override unchanged. Detail sheet preferred tentatively, final transition open. Custom RGB label definition management milestone/UX proposal pending. No implementation.

Session 7 D187–D189: translucent detail sheet expanding to full-page details, event-color title container and tonal groups, complete provider palette/all existing colors MVP, custom RGB creation M4-02 before 1.0, independent calendar-color marker on individually colored events. Owner provided distinctive expanded-swatch print reference; exact picker design deferred. No implementation.

Session 8 D190–D191: quick translucent calendar panel grouped by account, immediate local visibility toggles, separate Settings access, calendar-set switcher at M4-09. Categorized settings with Material 3 Expressive tonal containers and subtle monthly tint; system light/dark default and manual override. Independent widget/reminder filters remain; no change to milestone allocation. No implementation.

Session 9 D192–D194: adaptive contextual paragraph and granular local event classification, known holiday subscriptions, named occasions, safe meeting inference and generic fallback, no new scopes. More-detailed preference proposed. Google Tasks research recorded; integration remains deferred. See CONTEXTUAL_SUMMARY.md.

Session 10 D195–D197: expressive editorial widgets with selectable compatible compositions, content/layout/calendar/privacy configuration, creative internal shapes, time-only privacy default; Compact/Adaptive/Detailed summary preference and manual holiday classification. Initial palette/shape study proposed in EDITORIAL_PALETTE_STUDY.md. No implementation.

Session 11 D198–D200: actual Wada color combinations as palette source; previous 13 palettes mood references, mixed art/procedural directions, variable treatments and broad native decorative shapes, daily accent/type/composition variation, 13–20 initial artworks. Source/license research and first four museum candidates recorded; exact assets and tokens pending. No implementation.

Session 12 D201–D203 confirms primary Wada source with accessible derived roles, balanced multi-institution art and compatible pairings, accessible provenance. Owner wants eventual Commonplace design-language consistency; portable SHARED_DESIGN_LANGUAGE.md created, adoption later and no new code/dependency. Typography/material specimens and final art/catalog pending.

Session 14 D209–D211: D209–D211 (2026-12-07, session 14): multiple curated compatible artworks per palette; prefer transformed artworks (duotone, dithering, halftone; exact treatments after visual references); original non-ML procedural graphics are independent editorial catalog entries. Expand real artwork shortlist to 13–20 before final catalog. Owner's explicit comment limits visible artwork to Month view for now, superseding earlier Schedule/widget artwork display plans. The selected artwork remains continuous across Month panel anchors; preserve contrast and solid event cards. Schedule and widgets retain editorial palettes, typography and native decorative shapes without artwork renditions, including procedural artwork; artwork display outside Month is deferred, not rejected permanently. Earlier relative intensity preference (subtle Schedule, stronger Month/widgets) is retained only for potential future review. Attribution page still shows artwork/provenance. No exact treatment, assets, role tokens, implementation, dependency or freeze authorization.

Session 15: D212–D214 (session 15, 2026-12-07): subtle monthly tint on neutral functional surfaces; individually curated light/dark derived palettes, not automatic inversion; primary action uses a contrast-safe accent derived from the current Wada combination, superseding the earlier permanent red accent. Functional color roles remain stable within a month; daily variation is limited to editorial accents (and previously agreed typography/composition). System/light/dark preference, semantic error/status roles, provider event colors and local calendar overrides remain independent. No new appearance modes, wallpaper palette, exact role values, implementation or freeze approval.

Session 16: D215 (session 16, 2026-12-07): owner selects composition A as the Schedule date baseline: dominant Archivo day numeral, weekday and compact month/year in adjacent stacked metadata. Preserve daily curated Archivo width/weight variation, Roboto Flex functional text and summary, stable functional spacing, no artwork on Schedule, collapsible header and one-day paging. Reflow for narrow screens, localized dates, RTL and large text without clipping; collapse retains readable date identity. B/C are unapproved alternate Schedule compositions, not automatic daily variants. Exact font axes, scale, dimensions and compact collapsed appearance remain open; no implementation authorization.

Session 17: D216 (session 17, 2026-12-07): owner selects Month date indicator A. Today uses a thin circular outline; the selected date uses a filled native-compatible curated monthly shape in the monthly primary/on-primary roles. When both are the same date, preserve an independently visible outer outline around the fill, with sufficient separation and contrast, rather than concealing either state. Semantics independently announce today and selected. Stable date-cell geometry, hit targets, event-indicator row and seven-column grid; honor week-start override, optional week numbers, RTL, large text, reduced motion and artwork contrast/fallback. Exact shape presets, dimensions and outline tokens pending. No implementation authorization.

Session 18: D217–D219 (2026-12-07, session 18): measure Month intensity by union of occupied scheduled time, not event count; default to Intensity only once the heatmap feature is delivered, with local persistent selection of Intensity, Calendar dots, or Both. Curated tonal variations of each monthly Wada-derived palette, separate light/dark roles, no permanent traffic-light gradient. Preserve independent today outline, selected-date fill, provider event colors in day detail, accessible busy duration and coverage semantics, and Month-only artwork. Exact band boundaries, selected-date heat placement, dot identity/overflow and legend layout remain under review. Existing M4-09/1.0 allocation retained; MVP colored-dot display before heatmap delivery, no premature settings. No implementation authorization.

Session 19: D220–D222 (session 19, 2026-12-07): fixed elapsed-time bands 0, >0–2h, >2–4h, >4–6h, >6h; exact 2/4/6h in lower band; busy all-day occupies actual civil day, missing coverage is not zero. Tonal rounded day-cell backing remains visible around filled selection, with independent today outline. Selected-day panel shows total occupied scheduled time; owner wants a more creative visual presentation, potentially incorporating a strip, so exact presentation remains open. Dot modes (including pre-heatmap MVP) use one dot per distinct visible calendar with eligible occurrences, effective calendar display color, not event-label color or RGB deduplication. Event cards retain individual event colors and independent calendar identity. Overflow counts additional calendars, not events; precise capacity/order and legend placement remain pending. No implementation authorization.

Session 20: D223 (session 20, 2026-12-07): owner selects A, editorial time ribbon, for Month selected-day occupied-time presentation. Use prominent Archivo duration, a narrow chronological strip of merged occupied intervals and restrained localized clock labels across the actual civil day, with accessible text equivalent and explicit coverage qualification. The ribbon is informational, not a scrubber or completion/goal bar. Preserve D217–D222 projection, Month-only artwork, shared Haze material, solid event cards, selected-date semantics, both panel anchors and persistent toolbar. No second chart mode, arbitrary workday target, new provider calls or rendering framework. Existing M4-09 allocation remains; exact typography, geometry, axis labels and split/expanded layout await review. No implementation authorization.

Session 21: D224–D226 (session 21, 2026-12-07): confirm compact selected-day header at split anchor and expressive header at expanded anchor, using the same selected date, event list and (at M4-09) occupied duration/time ribbon. Expanded-panel list scrolling reversibly collapses the full header to a compact persistent date heading; reveal full header again on return to list start. Dense split view has an independently scrollable complete event list and accessible expansion available; no forced expansion or truncation. Preserve two resting anchors, handle/back/accessible expansion, gesture ownership, shared toolbar, artwork continuity, Haze fallback, focus and coverage qualification. No third anchor, duplicate list, extra provider calls, new feature scope or implementation authorization. Exact measurements, scroll thresholds and large-text layout remain pending.

Session 22: D227–D230 (session 22, 2026-12-07): compact five-tone intensity scale below the visible Month grid with optional expandable range details; hide in dots-only or expanded panel. No permanent info icon is required: make the scale itself the accessible disclosure. Adaptive distinct-calendar dots with +N counting additional calendars; reserve space for overflow, stable calendar order and scoped tie-break. Month indicator mode is a persistent Appearance setting with quick access from Month, using a single state and no extra permanent toolbar chrome. Owner explicitly clarifies that the filled selected-date indicator takes over the intensity indicator; suppress the selected cell's tonal heat backing, restore it on deselection, and keep today outline independent. This supersedes D220's visible heat backing around selection; occupied-time data, accessibility semantics and selected-day time ribbon remain unchanged. Dots remain independent in dot-enabled modes. Owner requires self-explanatory interfaces: use clear hierarchy, recognizable affordances and meaningful labels rather than pervasive explainer text, info icons, or unsolicited tutorials. Retain accessible names, necessary error/privacy/coverage disclosures and optional details where justified. No implementation authorization.

Session 24: D233–D235 (session 24, 2026-12-07): introduce tomorrow facts when only the final eligible timed event remains or the last scheduled timed end is within the next two hours. At finished-day state prioritize tomorrow, without changing selected date. Meaningful gaps are at least 60 elapsed minutes between merged occupied intervals, not day-edge gaps. Respect visibility, availability, coverage and civil-day/zone semantics. Owner selects upcoming commitments first with additional context when useful, and requests a side-by-side comparison with the richer editorial overview; this selection stands unless owner revises it. No colons or semicolons as sentence punctuation in generated paragraph templates; prefer natural sentences. Preserve locale/user clock formatting (e.g. 14:00) and literal authorized names rather than stripping their punctuation; this is a formatting interpretation, not a change to the time preference. Compact/Adaptive/Detailed remain unchanged. No implementation authorization.
