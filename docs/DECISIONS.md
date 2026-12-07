# Decision log

## 2026-12-04 — accepted
D001 public open-source; Apache-2.0 licensing direction.
D002 shared Rust core, native platform UIs, Android first (14+).
D003 no independently hosted servers; direct Google Calendar API, multiple accounts.
D004 widgets in 1.0; iOS compatibility without release commitment.
D005 Schedule one calendar day per vertically paged screen, not multi-day scroll; Month split grid and selected-day list.
D006 prioritize ongoing-event progress Live Updates subject to platform eligibility; Smartspacer optional and lower priority.
D007 standard Material 3 Expressive prototype; original Motion UI requirement superseded by D094; research Haze and Compose, prefer platform/library functionality.
D008 repository/product working name Almanac; formal clearance pending.
D009 future optional weather, PSC/Commonplace, other providers and MCP; no in-app generative AI.
D010 no code until first viable product decisions and design freeze; Sonnet-first, maintainability and cost-aware verification.

## 2026-12-04 — Block 03 accepted
D011 Google calendars only; select/create/rename/manage within provider permissions.
D012 Timed, all-day and multi-day events; full recurrence and individual occurrence editing.
D013 Invite attendees and respond to invitations.
D014 Google colors with optional local overrides.
D015 Offline search with additional remote results when needed.
D016 Preserve existing special Google event types; their creation is not required.
D017 Display calendar-provided events; separate task management deferred.
D018 English and Spanish for 1.0; localization-ready architecture.

## 2026-12-04 — Block 04 accepted
D019 Compact chronological timeline; collapse empty hours; overlap indicators on chronological cards; keep empty day pages.
D020 Internal day scrolling; swipe beyond boundary for day paging.
D021 Vertical month paging; calendar-colored dots; adaptive split view.
D022 Shared selected date; locale week start with manual override.
D023 Add-event action integrated into toolbar; contextual long-press shortcuts.
D024 Expand event cards into detail pages.
D025 Open today by default; preserve navigation during active session.
D026 Current-time indicator and ongoing-event highlighting.

## 2026-12-04 — Block 05 accepted
D027 Full-screen editor, expandable advanced options.
D028 Configurable 60-minute duration and default writable calendar; contextual time or next convenient slot.
D029 Recoverable local drafts and discard confirmation.
D030 Duplicate and move events within provider capabilities; confirm organizer changes.
D031 Free-text location with optional external map selection.
D032 Preserve conferencing links; create Meet where supported; preserve/open attachments, defer addition.
D033 Manual email and optional native contact picker.
D034 Ask before sending invitations or material-change notices where supported; offline RSVP queue and pending state.
D035 Personal deletion undo; confirm attendee-affecting cancellations.
D036 Deterministic English/Spanish parser research; initial post-1.0 allocation superseded by D039.

## 2026-12-04 — Competitive features and release direction accepted
D037 Android 1.0 includes calendar sets, event templates, one-tap video meeting join, non-destructive duplicate event consolidation, condensed secondary calendars, ICS event sharing and optional month heatmap.
D038 Favorite time zones and optional daily briefing deferred.
D039 Natural-language event creation in 1.0, not MVP; deterministic English/Spanish approach and research requirement retained. Supersedes D036's original timing.
D040 MVP is a functional calendar with the agreed UI design; additional 1.0 features do not gate MVP. Detailed acceptance criteria still to be frozen.
D041 Visual direction: Material You-inspired components, plain white/black and red; final visual design subject to moodboard review. Default fixed palette with optional wallpaper-derived Material You dynamic colors (clarified by owner). Calendar-specific colors remain visible and should stand out against monochrome surfaces, independent of theme selection; exact visual treatment pending. [Optional Material You dynamic colors superseded by D097.]

## 2026-12-04 — Block 06 accepted
D042 Multiple Google accounts from MVP; personal and Workspace accounts subject to administrator authorization.
D043 Combined view and per-calendar visibility toggles; all accessible shared calendars respecting permissions.
D044 Minimum required OAuth scopes as features need them.
D045 Preserve eligible cache and pending edits on expired authorization; request reconnection.
D046 Warn about unsynchronized changes before account disconnect and local removal.
D047 Create/rename/change settings/unsubscribe within provider capabilities; confirm destructive operations.
D048 Preserve sharing; delegate sharing permission management to Google Calendar initially.
D049 Local-only calendar color overrides; cross-account calendar sets.
D050 Provider-neutral architecture; CalDAV, Outlook and iCloud research post-1.0.
D051 Investigate supported alternatives to Google Play Services for authentication; not required for MVP.

## 2026-12-04 — Block 07 accepted
D052 Full offline reading/editing; prioritize nearby events then remaining accessible history; retain downloaded history with storage controls.
D053 Sync on open, changes, reconnect, manual refresh and permitted background execution; adaptive scheduling.
D054 Safe independent-field auto-merge; incompatible changes resolved by user at version/field level.
D055 Remote deletion versus local edit: preserve authorized local changes and ask whether to recreate or accept deletion.
D056 Durable pending changes across restarts; transient retries/backoff, visible permanent errors; expired cursor rebuild preserves drafts and pending edits.
D057 Discreet global status plus event-level pending/error indications.
D058 Stable identifiers and verification before retrying ambiguous writes.
D059 Queue approved offline invitations and RSVPs; display pending delivery.
D060 Undo personal deletion before remote commit.
D061 Isolate account failures; manual refresh action compatible with paging gestures.

## 2026-12-04 — Block 08 accepted
D062 Correct existing recurrence display in MVP; advanced editing before 1.0.
D063 Daily/weekly/monthly/yearly/custom intervals; end never/by date/by count.
D064 Edit single occurrence, this and following, or whole series; preserve unsupported rules without destructive conversion.
D065 Local offline recurrence calculation using established library.
D066 Device display zone by default; optional fixed override.
D067 Independent event start/end zones; preserve wall-clock time or absolute instant on zone change.
D068 All-day dates independent of device zone; multi-day events on every relevant day with continuation.
D069 Preserve intended local recurrence time through DST; explain ambiguous/nonexistent editing times.
D070 System time format with manual 12/24-hour override; ISO week numbers default, optional locale numbering.

## 2026-12-04 — Block 09 accepted
D071 Basic reminders from MVP; Google calendar defaults and event overrides; local offline scheduling.
D072 Explain duplicate notifications; per-calendar controls; snooze/open/directions/join actions where applicable; selectable snooze with configurable default.
D073 Relevant recent missed reminders without flooding; optional newly detected invitation/cancellation/significant-change notifications.
D074 Owner desires automatic tracking of every timed event. Separately approved eligibility: finite timed, meaningful user-initiated tracking, no all-day events. Actual automatic promotion subject to platform policy validation; no bypass; use compliant fallback if ineligible.
D075 Scheduled event name/progress/elapsed/remaining; one selected event by default, switchable.
D076 Auto-dismiss at end, allow early dismissal; optional standard ongoing timer fallback.
D077 Respect lock-screen privacy and offer additional content hiding.
D078 Smartspacer optional after 1.0; system timers and scheduled updates, no continuous background execution.

## 2026-12-04 — Block 10 accepted
D079 Next event, daily schedule and month widgets after MVP, before 1.0; responsive sizing, app theme default and per-widget appearance. [Per-widget appearance narrowed by D116: content/layout/filters within the shared identity.]
D080 Individual calendars/calendar sets per widget; daily previous/next/today, month navigation and date opening; event/create/contextual actions.
D081 Local data updates after changes/sync/time boundaries; optional sensitive-content hiding.
D082 Google Maps, Transit and compatible map apps where supported; remember preferred app and permit manual selection; travel modes where supported.
D083 Explicit destination handoff only, no background location; open or copy unrecognized location text; defer integrated travel estimates.

## 2026-12-04 — Additional Schedule requirement
D084 Contextual natural-language sentence on the Schedule screen summarizing selected day's events, remaining events and scheduled start/end times. No in-app generative AI (D009); deterministic localized text. Proposed MVP placement/allocation and detailed semantics remain open pending design review.

## Additional widget and visual direction (owner input)
D085 Contextual sentence widget and dynamic scheduled event percentage-remaining widget transitioning to end-of-day information requested; exact states, timing and release allocation pending.
D086 Vibrant varied colors, day/month visual distinction, bold varied typography and non-AI dithered artwork requested. Preserve D041 calendar colors and optional Material You [Material You part superseded by D097]; reconcile expressive palettes with the default monochrome base during moodboard review. Procedural non-ML rendering is a candidate, not a final technique.

## 2026-12-04 — Moodboard and interaction review
D087 Owner proposed artwork from public sources/museums/galleries, without AI. Candidate policy: verified public-domain/CC0 or compatible licenses, per-item provenance and rights, offline fallback; no blanket fair-use assumption. Final providers/allocation open.
D088 Owner proposed collapsing past events and revealing them by downward swipe. Interaction design pending, including paging arbitration and accessibility; no claim that time elapsed equals completion.
D089 Owner reconsidering mandatory Motion UI; proposed supersession of D007 is Compose/Material-first with maintained libraries for verified gaps. Superseded by D094; no implementation authorized.
D090 Moodboard reviewed from 12 supplied references; visual proposals in DESIGN_DIRECTION.md, final design tokens and release allocation open.

## 2026-12-04 — Additional motion and artwork requirements
D091 All interactive animations interruptible, responsive and reversible where applicable; preserve position/velocity where meaningful, target iOS-quality fluidity without copying. Native Compose-first approach, reduced-motion support and device verification required.
D092 Simple deterministic non-ML algorithm to select compatible colors, artwork and processing for varied yet cohesive temporal identities. Curated compatibility catalog, stable date seeds and rights/contrast/fallback safeguards proposed; exact parameters pending.
D093 Pretty Progress reviewed as a reference for separable progress data and reusable rendering styles; not a mandate to reproduce its features or designs.

## 2026-12-04 — Block 10A accepted
D094 Compose and Material first; remove mandatory Motion UI; maintained libraries only for verified gaps.
D095 Distinct curated monthly palette/artwork; daily variants derived from month; expressive display and consistent UI typography.
D096 Curated museum and procedural non-AI artwork; compatible automatic processing, sometimes original; Schedule/Month headers and selected widgets; bundled offline collection plus optional downloads.
D097 Single visual appearance (interpreted as superseding alternate minimal and optional Material You theme choices; normal light/dark and accessibility retained; owner can clarify).
D098 Automatically collapse past events; swipe/tap expansion; gesture details pending.
D099 Contextual Schedule sentence from MVP; contextual sentence, dynamic event/day progress and editorial date widgets in 1.0.
D100 Mandatory anti-vibe-coding rules and task/PR gates in RULES.md; owner requested eight explicit prohibitions, additional safeguards documented. No implementation until freeze.

## Typography direction — owner preference
D101 Archivo for headers and bold editorial/display elements; Roboto Flex for functional interface typography. Preferred pairing, pending specimen review and exact font file/license, variable axes, type scale and widget compatibility validation. No assets selected or bundled.

## 2026-12-04 — Block 10B accepted
D102 Human-curated palette combinations, algorithmic selection; each month receives new compatible palette annually, related daily variations, no fixed seasonal rules.
D103 Select artwork for visual compatibility with palette; avoid nearby repetitions, permit longer-term reuse.
D104 Vary Archivo weight/width for editorial elements within design tokens; preserve consistent Roboto Flex interface.
D105 Neutral functional surfaces with colorful editorial areas; preserve artwork identity across light/dark, adapt functional surfaces. Calendar data colors independent.

## 2026-12-04 — Block 10C accepted
D106 Small human-curated artwork catalog with compatibility metadata; expand through updates and optional curated downloads with storage controls.
D107 Original, duotone, dithering, halftone and procedural graphics; choose compatible treatments by artwork/palette and rights.
D108 One primary artwork per month, related daily compositions; vary crop, scale, placement and typography within approved templates.
D109 Accessible artwork information page for source, creator and rights.
D110 Preserve date compositions after catalog updates; cache and reuse processed renditions across surfaces. Exact cache/recipe mechanics pending; rights and lawful removal take precedence.

## 2026-12-04 — Block 10D accepted
D111 Small Schedule date above artwork; collapse header to compact date; fully colored calendar-specific event cards; separate compact all-day section; ongoing scheduled progress; artwork/contextual empty days.
D112 Month artwork behind grid; filled selected-date indicator, calendar-colored dots, adaptive event panel.
D113 Shared bottom toolbar Schedule/Month/Today/Add; contextual artwork information action; existing Material Symbols/native icons, no bespoke collection.
D114 Artwork-derived Schedule surface tint allowed (refines D105); month-specific curated shapes, including selected-date shapes, and creative dynamic shape usage where appropriate. Preserve accessibility, independent calendar colors and interruptible motion; Material/Compose-first implementation. Exact shape and tint tokens pending.

## 2026-12-04 — Block 10E accepted
D115 Widgets share monthly/daily palettes, artwork and shapes; reusable typography/artwork/bar/matrix layouts; adapt date composition to size; editorial date includes artwork and shape.
D116 Configure content, layout and calendar filters within shared identity. Automatically transition ongoing/next/end-of-day states, emphasize remaining time/percentage; prioritized overlapping event with additional-event indicator.
D117 End of scheduled day: show finished-day message, collapse finished day and show tomorrow's schedule in same page/surface. Interpreted as labeled inline next-day preview on Schedule (no change to selected day or one-day navigation); widget representation size-adaptive. Exact extent/gestures pending.
D118 Adapt widget refresh to supported Android mechanisms, no guaranteed live custom percentage refresh.

## 2026-12-05 — Block 10F accepted
D119 Interruptible spring motion with velocity continuity where applicable; gesture-driven vertical paging, natural resistance and settling.
D120 Artwork/palette/shapes transition with navigation; reversible scroll-linked header; gesture/tap past-event reveal.
D121 Gradual past-event collapse preserving reading position; end-of-day collapse and tomorrow preview without abrupt page change.
D122 Shared-element detail expansion and interruptible predictive back where supported; Material Expressive toolbar selection/shape transitions.
D123 Subtle native haptics for meaningful interactions/page selection; respect system preferences and reduced-motion alternatives.
D124 Centralized Compose/Material motion tokens; device-refresh-aware motion and physical-device frame-pacing verification. Exact parameters and performance budgets pending.

## 2026-12-05 — Owner delegation and Block 11
D125 Owner delegates routine logical technical choices with evidence/rationale; owner retains design/UI/UX collaboration, material tradeoffs and explicit freeze authorization. No implementation authority.
D126 Delegated: no telemetry/analytics or automatic crash reporting; local redacted diagnostics with manual sharing; external connection transparency, least privilege and policy compliance.
D127 Delegated: app-private storage with additional sensitive-data encryption; native protected credentials/keys, no sensitive backups, explicitly non-sensitive preferences only. Optional application lock and sensitive previews.
D128 Delegated: authorized history with storage controls, separate calendar/artwork caches, protect pending changes; safe disconnect and revocation cleanup, permitted event/non-sensitive preferences export.
D129 Delegated: responsible vulnerability disclosure, dependency audits and verified patches. Detailed privacy/storage/OAuth/backup requirements and verification gates in PRIVACY_SECURITY.md.

## 2026-12-05 — Blocks 12–15 delegated planning
D130 Minimal Rust library with native OS adapters/typed UniFFI candidate; encrypted SQLite candidate, atomic local overlay/outbox, account-bound provider streams, structured error/coverage semantics. ARCHITECTURE.md defines invariants; concrete schemas and signatures pending freeze.
D131 Google native authorization and REST Standard Tier; no backend token exchange or paid enrollment. Verify account binding, background renewal, scope/verification and quota at early gates. Supported live notification/widget/reminder mechanisms only; promotion eligibility conditional.
D132 Candidate maintained libraries and platform verification gates in DEPENDENCY_RESEARCH.md; exact versions, native builds and license/security audits pending.
D133 VERIFICATION.md defines synthetic correctness, fault injection, privacy/accessibility, device testing, provisional performance/storage/battery budgets and bounded CI. Targets not measured.
D134 DEVELOPMENT_POLICY.md operationalizes delegated decisions, task/PR gates, model use and anti-vibe-coding enforcement; no implementation authority.
 
## 2026-12-05 — Block 16 accepted
D135 Functional MVP with approved layouts/basic editorial identity; progressive polish; private alpha and private beta, selected testers, first public release at 1.0.
D136 Android exclusively first; desktop research/design planning may overlap Android development; native desktop implementation afterward. No Android milestone dependency on desktop implementation.
D137 GitHub Releases first; evaluate Google Play separately; delay rather than compromise reliability or approved design.
D138 Delegated milestone allocation and task graph prepared in RELEASE_PLAN.md and IMPLEMENTATION_PLAN.md; staged freeze recommendation in FREEZE_REVIEW.md remains pending owner approval.

## 2026-12-05 — Block 17 owner decision
D139 Owner explicitly chooses continued M0 planning rather than staged freeze. All implementation packages remain blocked; extended document-level planning P01–P10 in EXTENDED_PLANNING.md. Core contract draft and synthetic fixture matrix in CORE_CONTRACTS.md; candidate details remain subject to review. No code or tests.
D140 Delegated native compatibility requirement: verify 16 KiB Android page support for all bundled native libraries and APK alignment/runtime before foundation gate; use NDK r28+ candidate, compatible AGP and verified native dependencies. No version pin or compatibility claim yet.

## 2026-12-05 — Extended M0 contract and provider research
D141 Delegated logical record constraints, explicit patch operations, separate completeness/freshness, query/command examples, recurrence semantics and 32 synthetic case descriptions recorded in CORE_CONTRACTS.md. Initial configuration values provisional; no physical schema or executable tests.
D142 P04 candidate: narrow incremental Google scopes, explicit account and verified subject association, native on-device token reacquisition, separate environment/signing setup and free-tier quota model. GOOGLE_AUTHORIZATION.md; actual registration/verification/device proof not performed.
D143 P03 partial: documented AGP 9.1.1 candidate defaults and separate stable Compose BOM candidate, preliminary license/necessity matrix in TOOLCHAIN_CANDIDATE.md. Full stack compatibility, exact Rust/native releases, security and transitive license audit remain open; not a lockfile.

## 2026-12-05 — Final M0 technical planning audit (delegated; no implementation authority)
D144 Sans-I/O Rust core: Rust builds provider requests and applies responses transactionally; native code acquires tokens and executes HTTP with OkHttp over the platform trust store. Tokens never enter Rust/FFI. FFI calls are synchronous on background dispatchers; no Rust async runtime or HTTP/TLS stack. Supersedes the open "native HTTPS or Rust HTTP client" choice and token handoff options in ARCHITECTURE.md/GOOGLE_AUTHORIZATION.md.
D145 jiff 1.x is the single core date/time/zone library and the only converter of event times (native formats components). tzdb: newer of bundled jiff-tzdb and readable Android system tzdata; bundled data updated every release. rrule used only in floating mode behind one adapter; nonexistent recurrence local times never silently dropped or shifted until provider fixtures decide. chrono-tz rejected for zone math (bundles tzdb 2025b).
D146 P03 candidate set revised from primary sources: AGP 9.4.x, Gradle 9.6.0, JDK 17, Kotlin 2.5.0 (fallback 2.4.21/AGP 9.3), NDK 28.2, Compose BOM 2026.12.00 / material3 1.5.0, Navigation 3 1.2.x, Glance 1.2.0, WorkManager 2.12.0, Rust 1.100.1, UniFFI 0.32.2 (JNA ≥5.17 transitively), rusqlite 0.43 + bundled SQLCipher 4.21 (libtomcrypt), OkHttp 5.5.x. Removed Credential Manager, security-crypto (deprecated), DataStore and Haze. Candidates only; exact pins at M1-01.
D147 Storage key: random DB key wrapped by a non-exportable Keystore AES-GCM key without user-auth requirement; fail closed; confirmed reset is the only destructive path. Back up nothing; settings travel by export. Not direct-boot aware (disclosed). Initial network inventory recorded.
D148 Editorial identity algorithm: hash-free modular rotation over curated order, forward chain repetition window, palette count ≥13 and coprime with 12, per-month persisted recipes, integer-only treatments in Rust with native decode/encode and LRU rendition cache; bundled art CC0/public domain only; downloads only from an Almanac-controlled static host. Visual values remain owner work (P06/P08). Small treatment functions need rule-1 exception approval (OD-07).
D149 Platform integrations per PLATFORM_INTEGRATIONS.md: single next-due exact alarm with USE_EXACT_ALARM and checked inexact fallback; system chronometer for remaining time; promotion only when eligible and per OD-01; widgets via Glance with snapshot validity and inexact scheduling; directions via `geo:` chooser with remembered app and Google Maps URL travel modes; https meeting links only; Navigation 3 and internal immutable PendingIntent deep links.
D150 Task graph revised to 42 packages (M3-08 basic editorial identity, M4-09 split from M4-03), dependency corrections and owner prerequisites O-01…O-07 (IMPLEMENTATION_PLAN.md).
D151 Release preflight (RELEASE_PREFLIGHT.md): SPDX headers, generated third-party notices, one owner-held release key for alpha/beta/1.0 (recommendation pending OD-03), OAuth Testing for development/alpha and verification before 1.0, evidence record templates.

## 2026-12-05 — Owner decisions and follow-up research
D152 OD-01 confirmed: automatic in-app scheduled progress, optional ordinary ongoing notification off by default, Track action for eligible promoted Live Updates; no automatic blanket promotion. API 36 promotion documented; actual support and eligibility device-gated.
D153 OD-05 confirmed: try free GitHub Pages first; paid domain only if required and separately approved. Google domain ownership/verification remains a release gate.
D154 OD-06 confirmed: keep Almanac working name, free desk search authorized, final clearance before public 1.0. Existing calendar-related iOS app and GitHub project are conflicts to assess; not legal clearance.
D155 Owner confirms friends as intended private testers; distribution channel OD-04 not yet selected. OD-02 copyright attribution and OD-03 app ID/signing explanation requested, not approved. OD-07 asks comparison; ARTWORK_TREATMENT_REVIEW.md identifies ditherlib candidate, hybrid recommendation pending owner decision; no exception or dependency adoption.
D156 Follow-up source check: Google lists play-services-auth 22.0.0; AuthorizationRequest.Builder.setAccount documented for authorization; preserve verified subject binding and two-account proof, no deprecated sign-in APIs. UniFFI documentation/runtime proof remain open. No implementation authorization.

## 2026-12-05 — Owner follow-up decisions
D157 OD-02 confirmed: copyright attribution Marco García for the owner's original contributions. Add canonical Apache-2.0 text and project NOTICE; contributors retain their respective rights. Third-party notices and item-specific asset rights still require review.
D158 OD-04 confirmed: private alpha/beta with friends via Firebase App Distribution, no integrated Firebase SDK, analytics or crash reporting. Tester invitation/distribution service is separate from Calendar OAuth test-user authorization. No setup, uploads or invitations performed.
D159 OD-07 confirmed: maintained-library-first hybrid artwork treatments, with narrowly justified custom functions only when an actual gap is demonstrated. Evaluate ditherlib/native graphics, verify visual fit, maintenance, licenses, deterministic normalized pixel results and performance. No new graphics framework, blanket exception, dependency adoption or implementation authority.
D160 OD-03 remains open: owner requests project-only app ID without GitHub username. Propose app.almanac.calendar, alternatives org.almanac.calendar, com.almanac.calendar, almanac.calendar; no final selection or signing key creation. Android package registration/eligibility check required before external distribution. Google November 19, 2026 announcement: global developer verification rollout starts January 2027; limited-distribution allowance expanded to 50 authorized devices, no fee or government ID verification for that account type. Evaluate free limited distribution for friends; public release registration route and any cost remain owner-gated. This is separate from OAuth and Firebase.
 
## 2026-12-05 — P06/P08 design session 1
D161 OD-03 confirmed: application ID app.almanac.calendar, one securely backed-up release signing key controlled by the owner, separate debug identity. Registration eligibility and signing/OAuth setup remain unperformed. No key generation authorized.
D162 Schedule artwork must be integrated into page composition, not a standalone artwork header/banner. This supersedes the Schedule artwork-header interpretation of D094–D111 and earlier P06 panel proposals; keep compact date and collapsible functional header, subtle artwork-derived page tint, calendar-specific event colors and readable content. Month artwork-behind-grid decision and widget art remain unchanged. Exact placement, opacity, masks, cropping and responsive treatment require specimens.
D163 Contextual Schedule summary is one compact localized sentence, not a large headline plus supporting sentence. Preserve deterministic facts and partial-coverage qualification.
D164 Curated palettes may span all four illustrated directions (vivid complementary, earthy/botanical, contemporary print, dark editorial) throughout the year without fixed seasons. These are aesthetic families, not approved hex values or a finalized catalog. P06/P08 visual review continues; no implementation approval.

## 2026-12-05 — P06/P08 design session 2
D165 Owner approves all three integrated Schedule artwork placements (peripheral, negative-space composition and continuous canvas), chosen within curated monthly templates. Artwork is subtle decorative texture, not a dominant image or dedicated header. Subtle artwork-derived surface tint remains approved; protect readability and calendar-specific colors.
D166 Bold Archivo date with compact month/year; compact fully colored calendar-specific event cards. Functional header collapses to compact date; preserve readable controls and large-text adaptation. Exact type/spacing tokens remain pending.
D167 Month artwork integrated behind the entire calendar grid with contrast protection. Allow artwork placement, editorial typography and decorative shapes to vary within curated templates while retaining stable navigation, recognizable controls and accessibility.
D168 Owner revises D163: contextual Schedule summary should be a paragraph rather than a single sentence. Treat it as a compact natural-language paragraph (one or more sentences), not a separate oversized headline. Exact wording, content priority, length and responsive treatment to be explored later with owner. Existing deterministic localized facts, offline/privacy constraints and no generative AI remain binding. Widget summaries retain size-adaptive compact treatment; no new widget paragraph mandate. No implementation authority.

## 2026-12-05 — P06/P08 design session 3
D169 External time labels with a connected chronological timeline. Past timed events minimize but retain their timeline dots; active event dot/pill expands to visually indicate scheduled progress. Preserve compact spacing with empty hours collapsed; do not imply proportional elapsed hours through inter-card distance. Exact marker geometry and progress encoding require specimens.
D170 Ongoing event combines typography and Material progress indication, minimizing separate labels and avoiding eyebrows wherever possible. Combine end time and remaining duration in one natural metadata line (e.g. Ends at 10 AM • 35 min remaining, illustrative only). Avoid redundant progress indicators or unrelated progress meanings; remaining and elapsed values must be coherent. Card shape stays consistent for functional cards, monthly decorative variation elsewhere.
D171 Earlier events use a single expandable count row plus retained individual timeline dots when collapsed. Swipe reveal should be easy and nonintrusive; retain tap/accessibility alternative. Consider a setting to disable automatic collapse; setting and exact gesture ownership/default require confirmation. Preserve selected date and reading position, reveal before paging when gesture originates in past-event region.
D172 End-of-day tomorrow preview shows next two or three events and action to open tomorrow. Contextual paragraph should provide substantially more information about tomorrow in this state. Exact copy/fact priority deferred to later paragraph session; respect filters, cache completeness, scheduled facts and privacy, no generative AI.
D173 Month panel adaptive to selected-day density with visible drag handle; swipe upward to expand selected day's events to fill usable page. Artwork covers the entire Month view rather than only grid (supersedes grid-only scope interpretation of D167), with contrast-protected functional surfaces and continuous monthly identity when panel expands. Selected date remains unchanged; expansion is not a day/month navigation gesture. Exact panel anchors/toolbar behavior and gesture arbitration require specimens; use maintained native Compose/Material mechanisms first. No implementation authority.

## 2026-12-05 — P06/P08 design session 4 and Haze follow-up
D174 Confirmed vertical progress pill replaces ongoing event dot; use one aligned continuous chronological timeline for past, ongoing and future events, including minimized past dots. Highlight ending-time label only after strictly more than 50% of scheduled duration elapsed; exact 50% remains unhighlighted. Do not imply actual task completion. Native indicator fit, geometry and accessibility proof pending.
D175 Auto-collapse past events enabled by default with Settings option to disable; downward swipe originating near collapsed past region reveals before previous-day navigation, accessible tap/expand alternative. Avoid inadvertent page change and preserve focus/scroll; exact gesture threshold and nested-scroll behavior require later proof.
D176 Month panel exactly two resting positions: adaptive split and expanded events filling usable page, shared toolbar visible at both. Visible handle, reversible gestures and unchanged selected date; continuous full-page monthly artwork through expansion.
D177 Owner prefers overlapping surfaces to be translucent, considers glass for Month panel, and explicitly wants Haze. Haze restored as planned UI dependency for shared backdrop-blur material, superseding its removal/optional-only status in D146. Use Haze for meaningful layered surfaces, initially Month panel and floating toolbar candidates; keep ordinary calendar cards solid. Exact effect modules/version, contrast, fallbacks, licensing and runtime performance remain evidence gates. No blanket refraction or experimental effect approval, dependency install, code or freeze authorization.

## 2026-12-05 — Unified translucent material
D178 Owner confirms same transparent-with-blur material across all app-owned overlapping surfaces, Android 17 aesthetic reference. Central shared Haze style and tokens; no per-component material variants. Preserve solid event cards and crisp foregrounds; accessibility/privacy/performance fallbacks and native platform-owned UI limitations remain. Exact numerical tokens pending specimens.
D179 Owner requests latest Haze version evaluation. Haze 2.2.0 (Dec 2) is current documented stable candidate; recheck latest stable and coherent compatibility at adoption, honor existing maturity/pinning/license/security policy. Evaluate 2.x reusable styles and Material 3 integration; prefer simple blur/tint over Glass optics. Android 17 QPR2 native backdrop (full SDK 37.2) experimental opt-in in Haze, default off; captured-source path preserves Android 14 floor and privacy-sensitive source selection. Detailed assessment in TRANSLUCENT_MATERIAL.md. No implementation, install or version pin.

## 2026-12-05 — Haze effects exploration and next design session
D180 Continue P06/P08 with Haze effects exploration welcomed by owner; evaluate masks, progressive blur, animated tint, Material 3 style integration, content filters/grain for editorial artwork, and Glass merging/interaction/continuous corners for contextual toolbar controls. This records research direction, not blanket approval of effects or modules. Single shared transparent-blur material D178 remains binding; no refraction/dispersion by default, no custom shader framework, no replacement of deterministic artwork pipeline or native Compose/Material gestures/motion. Exact visual choices and runtime evidence pending.

## 2026-12-05 — P06/P08 design session 5
D181 Owner confirms icon-only toolbar with accessible names, persistent on Schedule and Month including expanded Month panel; top-corner settings/calendar management access and top-corner search action. Preserve selected-state semantics and approved release allocations (search M4-03, advanced management M4-02). Owner leans toward grouped toolbar B and asks rationale for connected C; exact composition not yet approved. B recommended baseline with integrated navigation/action grouping; C only optional transition experiment if meaningful, not reason to require Haze Glass.
D182 Owner confirms restrained functional full-screen editor with subtle monthly tint and asks stronger distinction of controls from background, potentially using cards, following Material 3 Expressive guidelines. Advanced options expand inline. Preserve previous editor scope, writable calendar/account identity, safe drafts, validation and milestone allocation.
D183 Official Compose Material 3 research: HorizontalFloatingToolbar supports companion primary action and essential visible controls; use maintained native components first while respecting integrated Add and persistent toolbar. Expressive tonal text fields, contained/segmented ListItem groups, cards for coherent subjects, filled primary buttons, tonal secondary actions, native date/time pickers and theme roles support editor hierarchy. Proposed grouped editor specimen; exact field grouping, calendar selection and button placement pending owner review. No code, dependency or freeze authorization.

## 2026-12-05 — P06/P08 design session 6
D184 Confirm grouped B toolbar as baseline, C optional animation research only; grouped tonal editor, top-right filled Save, separate start/end date/time controls, calendar color indicator and account name confirmed. No mandatory Haze Glass module.
D185 Owner leans toward translucent event-detail bottom sheet but explicitly uncertain between sheet and full-screen shared-element card expansion. Keep final presentation open; compare sheet first with expand-to-full-detail alternative, preserving native back/gesture, selected date, permissions and shared material. Do not freeze transition yet.
D186 Owner requires full Google event color support, not a hardcoded subset. June 2026 Google custom label system verified; EVENT_COLORS.md defines legacy and modern provider paths, account/calendar-scoped label cache, non-destructive unknown handling, event color precedence, narrow metadata read scope/cost implications, guarded mutation and fixtures C41–C46. Read/preserve/select existing colors in MVP; proposed creation/management of custom RGB labels in existing M4-02 before 1.0, owner UX decision pending. No silent color changes, no claim about Notion's actual cause. No implementation or live calls authorized.

## 2026-12-05 — P06/P08 design session 7
D187 Confirm translucent event detail sheet expanding to full-page details, event-color title container with tonal information groups (calendar color when inherited). Reuse one detail content/state model across expansion; editing remains full-screen. Existing shared material, native gestures, accessible expansion/dismissal and selected-date preservation apply. Exact geometry and transitions remain specimens.
D188 Confirm complete authorized provider event palette including custom labels, select/preserve existing colors in MVP; custom RGB creation in M4-02 before 1.0, subject to existing permissions, sync and conflict gates. Individually colored events retain small independent calendar-color indicator, with accessible calendar identity. See EVENT_COLORS.md.
D189 Owner supplied a color-picker graphic reference (Westbund Pink / PANTONE 232 U, printed color-system layout: narrow rounded vertical swatches, greatly expanded selected pink swatch, compact RGB/CMYK metadata). Likes distinctive interfaces; defer exact color picker visual design. Explore an expressive selection composition based on expanded selected swatch, using maintained accessible controls and shared motion/tokens. Reference is inspiration only; no asset reproduction, exact palette, proprietary color data, custom framework or final design approved. Keep dynamic complete provider palette and scalable accessible fallback. No implementation authorization.

## 2026-12-05 — P06/P08 design session 8
D190 Confirm quick translucent calendar panel with separate full Settings access, calendars grouped by account, and immediate visibility changes on toggle. Calendar-set switcher belongs in quick panel when M4-09 is available. Existing account identity, permissions, pending changes, local filtering and privacy requirements remain. Visibility is a local display choice, not unsubscribe or deletion; no implicit changes to independently configured widgets/reminders.
D191 Confirm categorized settings pages as in session 8 specimen: Accounts and calendars, Calendar preferences, Appearance, Schedule, Notifications, Widgets, Privacy and security, Storage and synchronization, About Almanac. Grouped Material 3 Expressive tonal containers and subtle monthly tint; overlapping surfaces use shared translucent material. Appearance follows system light/dark by default with manual light/dark override. No separate visual themes or changes to prior editorial palette requirements. Features appear only at approved milestones. Exact control layout and copy remain detailed design work; no implementation authorization.

## 2026-12-05 — P06/P08 session 9 and holiday follow-up
D192 Confirm natural conversational adaptive paragraph, generally 1–3 sentences, more when useful; dynamic facts, meaningful gaps, gradual tomorrow emphasis, selective typography and default-on disable setting. More-detailed preference proposed Compact/Adaptive/Detailed, not yet confirmed.
D193 Granular birthday, holiday, meeting, status and ordinary event summaries requested. Owner supplied Notion holiday-calendar screenshot as UI reference. Detect known Google holiday subscriptions via existing authorized calendar identity/provenance; no dedicated holiday eventType or guaranteed universal ID pattern; optional local user classification proposed. Preserve named visible occasions, distinguish observances from legal days off, cautious online meeting inference from metadata/recognized links, no external fetch/extra scopes. See CONTEXTUAL_SUMMARY.md, C47–C52.
D194 Google Tasks separate REST and MCP APIs researched; REST scheduled date not time/recurrence parity; MCP AI-agent OAuth requirement. Earlier Tasks deferral unchanged, no scope or integration approval. No implementation authorization.

## 2026-12-05 — P06/P08 session 10
D195 Confirm expressive editorial widgets using shared monthly identity; selectable compositions per compatible widget; content/layout/calendar filters/privacy customization, creative internal shapes within launcher bounds. Time-only redaction default for new widgets until user explicitly enables fuller content. Preserve per-widget filters, accessible live text and honest refresh; no launcher blur or arbitrary palette/artwork overrides approved.
D196 Confirm Compact, Adaptive and Detailed contextual summary options in Settings, default Adaptive as proposed; summary remains default on and separately disable-able. Known holiday calendars recognized and manual local holiday classification allowed. Scope classification by account/calendar; no provider mutation or new scope. Exact controls/copy and gap/tomorrow thresholds remain pending. See CONTEXTUAL_SUMMARY.md.
D197 Session 11 proposed editorial study prepared (EDITORIAL_PALETTE_STUDY.md): 13 candidate palette seeds, four shape families and artwork curation directions. Not approved production colors, order, assets or shape tokens. No implementation authorization.

## 2026-12-05 — P06/P08 session 11
D198 Confirm refine all 13 candidate palette moods using real combinations from A Dictionary of Color Combinations; Wada source primary, no fabricated attribution. Confirm mixed four artwork directions plus procedural graphics, original/duotone/dither/halftone according to compatibility, broad expressive native shape choices, daily accent/type/composition variation, initial 13–20 curated works expandable through updates. Exact palette/asset/token values not approved.
D199 Reviewed Matt DesLauriers MIT digitization at fixed commit; WADA_PALETTE_REVIEW.md records 13 actual four-color combination candidates, provenance, license text and further rights/contrast review. Original print rights distinct from digital dataset license. No runtime dependency or production adoption. Rotation requirements unchanged; final subset and order pending.
D200 First four public-domain-labeled Met object candidates documented in ARTWORK_CANDIDATES.md; no asset downloaded, final artwork selection or worldwide rights clearance. Continue representative visual review and broader candidate curation. No implementation authorization.

## 2026-12-05 — P06/P08 session 12 and portable design language
D201 Confirm actual Wada combinations as primary source with separate accessible derived UI colors, balanced familiar/lesser-known art, multiple cultures/periods/institutions, curated compatible art-to-palette pairings, accessible artwork and palette provenance page. Exact catalog and assets remain open.
D202 Owner wants Almanac's design work available eventually as rules for Commonplace, to maintain a consistent visual language. Extract shared design principles in SHARED_DESIGN_LANGUAGE.md; keep calendar-specific behavior and user-authored notebook content separate. No shared code/library, Commonplace repository changes or implementation authorized. Commonplace adoption and platform mapping require later review.
D203 Session 13 proposed typography/material review: Archivo expressive display within curated axes, Roboto Flex stable functional typography, consistent derived color roles, unified translucent material and provenance page. Expand artwork shortlist with NGA public-domain-labeled photographic/print candidates. Exact type/optical tokens and art pairings remain provisional.

## 2026-12-05 — Motion reuse review
D204 Owner requested reviewing Solstice and Motion-UI animation rules, retaining reusable work for Almanac and later upstreaming genuinely generic interactions rather than reimplementing them per app. MOTION_REUSE.md documents existing principles/API candidates and native-first selection, behavior/style separation, provenance and verification. D094 remains binding: no mandatory Motion dependency, no implementation or new motion values approved. No other repository changed.

## 2026-12-07 — Native-first motion direction
D205 Supersede D204's future Motion adoption/upstream route following the owner-approved Motion-UI framework freeze. Motion-UI is frozen as a general-purpose framework ([decision / PR #37](https://github.com/INFORMATION89/Motion-UI/pull/37)); preserve its research and interaction principles as reference, not a dependency or upstream implementation queue. Almanac owns specialized interactions and uses native Compose, Material 3 Expressive and reviewed Haze facilities first. Do not add a Motion dependency, resume the framework audit, copy inherited code or propose routine Motion upstream work. Verify behavior and licensing in the app. Extract a small independent reusable solution only after at least two actual apps demonstrate the same unmet need and the owner approves the scope. Existing design/verification requirements and M0 no-implementation gate remain binding. No application code, dependencies, visual tokens or freeze approval.

## 2026-12-07 — P06/P08 session 13
D206 Confirm daily curated Archivo width/weight variation for editorial typography, consistent Roboto Flex for functional UI and contextual paragraph with selective emphasis. Exact type axis/size values pending actual font specimens and accessibility validation.
D207 Confirm one shared translucent material with contextual tint/opacity, stable functional spacing with variable editorial compositions; preserve contrast fallbacks and solid event cards. Exact material and spacing values pending.
D208 Confirm accessible artwork information page with artwork, institution, rights, original Wada swatches and derived colors, visibly distinguished. Preserve detailed attribution requirements. No implementation authorization, assets, final color or numeric tokens approved.

## 2026-12-07 — P06/P08 session 14
D209 Confirm multiple compatible artworks per palette, prefer transformed artwork throughout, independent non-ML procedural graphic catalog entries. Exact techniques and compatibility pending references.
D210 Explicit owner clarification: artwork visible only in Month for now; supersedes Schedule/widget artwork display. Preserve broader relative intensity direction for future review only. Schedule and widgets retain editorial palette/type/shapes; attribution page unchanged.
D211 Expand real artwork shortlist to 13–20 before finalizing. Seven additional item-level museum records documented (14 real candidates total). No final assets, exact visual tokens or implementation authorization.

## 2026-12-07 — P06/P08 session 15
D212 Confirm neutral functional foundations with subtle monthly tint and individually derived dark palettes; preserve System/Light/Dark and source/derived color distinction.
D213 Confirm monthly derived primary action accent, superseding fixed red in earlier D041/Block 10 proposals. Preserve semantic status/error and provider event/calendar color meaning.
D214 Confirm daily color changes only for editorial accents; stable functional roles throughout a month. Existing daily Archivo variation and composition remain. Exact color tokens and implementation not approved. See SEMANTIC_COLOR_STUDY.md for illustrative contrast samples and session 16 proposal.

## 2026-12-07 — P06/P08 session 16
D215 (session 16, 2026-12-07): owner selects composition A as the Schedule date baseline: dominant Archivo day numeral, weekday and compact month/year in adjacent stacked metadata. Preserve daily curated Archivo width/weight variation, Roboto Flex functional text and summary, stable functional spacing, no artwork on Schedule, collapsible header and one-day paging. Reflow for narrow screens, localized dates, RTL and large text without clipping; collapse retains readable date identity. B/C are unapproved alternate Schedule compositions, not automatic daily variants. Exact font axes, scale, dimensions and compact collapsed appearance remain open; no implementation authorization.

## 2026-12-07 — P06/P08 session 17
D216 (session 17, 2026-12-07): owner selects Month date indicator A. Today uses a thin circular outline; the selected date uses a filled native-compatible curated monthly shape in the monthly primary/on-primary roles. When both are the same date, preserve an independently visible outer outline around the fill, with sufficient separation and contrast, rather than concealing either state. Semantics independently announce today and selected. Stable date-cell geometry, hit targets, event-indicator row and seven-column grid; honor week-start override, optional week numbers, RTL, large text, reduced motion and artwork contrast/fallback. Exact shape presets, dimensions and outline tokens pending. No implementation authorization.

## 2026-12-07 — P06/P08 session 18
D217 Confirm Month intensity from total occupied scheduled time; merge overlapping blocking intervals rather than count events. Calendar eligibility, free/busy, day boundaries and coverage apply.
D218 Confirm Intensity only default when heatmap delivered; allow persistent switching between Intensity, Calendar dots and Both. Existing M4-09/1.0 timing retained; no change to MVP scope.
D219 Confirm tonal intensity derived from current Wada palette, separate light/dark roles. Preserve today/selection and calendar identity. Exact thresholds, geometry, dots semantics and legend still open. No implementation authorization.

## 2026-12-07 — P06/P08 session 19
D220 Confirm fixed two-hour occupied-time bands with darkest >6h and distinct known-zero/unknown coverage; tonal cell backing remains visible around selected fill and independent today outline.
D221 Confirm selected-day total occupied time; owner requests a more creative visual presentation, possibly a strip. Exact graphic remains open.
D222 Confirm one dot per distinct visible calendar, effective calendar display color, not per-event or event-label color. Overflow capacity/order and legend remain pending. No implementation authorization.

## 2026-12-07 — P06/P08 session 20
D223 (session 20, 2026-12-07): owner selects A, editorial time ribbon, for Month selected-day occupied-time presentation. Use prominent Archivo duration, a narrow chronological strip of merged occupied intervals and restrained localized clock labels across the actual civil day, with accessible text equivalent and explicit coverage qualification. The ribbon is informational, not a scrubber or completion/goal bar. Preserve D217–D222 projection, Month-only artwork, shared Haze material, solid event cards, selected-date semantics, both panel anchors and persistent toolbar. No second chart mode, arbitrary workday target, new provider calls or rendering framework. Existing M4-09 allocation remains; exact typography, geometry, axis labels and split/expanded layout await review. No implementation authorization.

## 2026-12-07 — P06/P08 session 21
D224 Confirm compact split header and expressive expanded header, sharing date, content and ribbon projection.
D225 Confirm expanded header collapses to a compact persistent date heading during list scroll; reversible at list start.
D226 Confirm independently scrollable complete dense-day list in split with expansion available. Preserve approved two anchors, gesture ownership, toolbar, coverage and material. No implementation authorization.

## 2026-12-07 — P06/P08 session 22
D227 Confirm compact below-grid intensity legend with expandable details; adaptive calendar dots with +N for additional calendars.
D228 Confirm Appearance setting plus Month quick access, persistent single preference.
D229 Selected fill replaces intensity backing on selected date; restore intensity on deselection. Supersedes conflicting D220 visual layering; today outline, dot modes and occupied-time projection remain independent.
D230 Owner requires self-explanatory interface, no pervasive explainers; keep essential labels, accessible semantics and necessary conditional disclosures. No implementation authorization.

## 2026-12-07 — P06/P08 session 23
D231 (session 23, 2026-12-07): owner confirms A with animated Cover Flow-inspired horizontal swatches; expand downward by dragging/swiping the swatch area into the full grid, with a discreet handle candidate and accessible tap/expand/collapse action, not an All colors text button. Swatches move continuously into their grid positions, preserving identity, selection and draft, and reverse coherently. Avoid extra explanatory text. Keep essential color name, calendar-default/reset distinction, accessible state and conditional errors. The handle position, actual motion/geometry and native API compatibility are pending design/device review. No implementation authorization.

D232 (session 23 clarification, 2026-12-07): owner supplies a carousel reference with rounded adjacent cards and clarifies that the only mandatory visual requirement at this stage is consistent swatch size. Keep color swatches equal in size; do not enlarge the selected swatch or assign different sizes according to carousel position. This supersedes D231's earlier size-hierarchy/expanded-swatch proposals. Preserve existing color identity, selection and accessibility contracts. Cover Flow-inspired motion, downward expansion into a grid, handle, exact geometry and transition treatment are exploration directions, not frozen implementation requirements; revisit later with owner. No text-heavy explanation, no copied reference asset, no code or implementation authorization.

## 2026-12-07 — P06/P08 session 24
D233 Confirm progressive tomorrow introduction at final remaining timed event or within two hours of the last scheduled timed end; finished-day summary prioritizes tomorrow, selection unchanged.
D234 Confirm meaningful between-event gaps of at least 60 elapsed minutes, based on merged occupied intervals and known coverage.
D235 Confirm upcoming commitments first with useful additional context; owner requests comparison to richer editorial overview. No colons or semicolons as prose punctuation; retain localized clock formatting and literal names (interpretation). No implementation authorization.

D236 (session 24 follow-up, 2026-12-07): owner changes contextual paragraph direction to B, the richer editorial overview, superseding D235's upcoming-commitments-first ordering only. Compose a natural localized overview of relevant occasions, overall scheduled span/count, remaining commitments and meaningful gaps as supported and useful; vary the lead according to the day state, not a fixed birthday-first formula. Next-event timing can still be included when useful. Adaptive remains default; Compact prioritizes the most useful supported facts and Detailed adds context without filler. Finished-day tomorrow priority, final-event/two-hour trigger, >=60-minute gap rule, no colon/semicolon prose punctuation, coverage and privacy safeguards, deterministic local EN/ES templates, and Roboto Flex selective emphasis remain binding. Exact strings remain illustrative. No implementation authorization.

## 2026-12-07 — P06/P08 session 25
D237 Confirm open editorial spacing while preserving stable functional spacing and touch targets.
D238 Confirm expressive Archivo weekday and dominant numeral; compact Roboto Flex month/year.
D239 Confirm selective bold Roboto Flex paragraph emphasis. Exact numeric tokens and actual font validation remain open. No implementation authorization.

## 2026-12-07 — P06/P08 session 26
D240 Confirm pinned compact editorial date strip A, with contracted numeral and adjacent metadata.
D241 Confirm contextual paragraph scrolls away and returns with full header; no duplicate abbreviated summary.
D242 Confirm restrained daily Archivo variation in compact header within stable measured bounds. Preserve existing interactions, accessibility and coverage. No implementation authorization.

## 2026-12-07 — P06/P08 session 27
D243 Confirm broad curated geometric and organic monthly shape families using supported native presets.
D244 Confirm compatible role-specific variants from the same monthly shape family, not identical stretched silhouettes.
D245 Confirm typography-led Schedule with no additional decorative shapes; native functional shapes remain. Exact presets, dimensions and masks remain pending. No implementation authorization.

## 2026-12-07 — P06/P08 session 28
D246 Confirm typography-led default date widget; retain compatible selectable compositions.
D247 Confirm automatic compatible resize within the same widget type, retaining explicit style preference.
D248 Confirm neutral widget agenda rows with permitted calendar-color accents; in-app solid colored cards unchanged.
D249 Require direct access to full Almanac calendar after a widget event opens; no isolated detail trap. Exact route/affordance pending. Defer further widget styling until owner references arrive. No implementation authorization.

## 2026-12-07 — P06/P08 session 29
D250 (session 29, 2026-12-07): confirm that full-calendar access from an externally opened event leads to Schedule on the relevant occurrence/widget-displayed civil date, resolved against authorized occurrence context. Owner tentatively prefers detail-first entry (1B) and an additional calendar icon (2B) but explicitly requests visual comparisons before deciding; neither entry pattern nor icon placement is frozen. Preserve app/widget filter isolation, privacy, authorized identity, existing missing-target fallback, drafts and normal navigation protections. No implementation authorization.

D251 (widget appearance follow-up, 2026-12-07): owner requests a widget translucency setting using Android-native blur where genuinely supported. Treat this as a capability-dependent preference, not a guaranteed effect on every Android version or launcher. Native launcher-hosted backdrop blur is preferred; when unavailable, provide contrast-safe translucent tint if readable, otherwise opaque monthly surface. No fake wallpaper capture, wallpaper permission, screenshot sampling, custom launcher, Haze dependency in RemoteViews, or hidden/system-only API. Per-widget versus global setting, default and opacity choices remain proposed. Widget reference images were supplied as preliminary ideas alongside existing standard layouts; their specific contents could not be retrieved from the current file surface and have not been characterized or copied. Further widget layout decisions remain open.

D252 (session 29 final confirmation, 2026-12-07): owner selects detail-first external widget event entry with a dedicated calendar icon. Reuse existing event detail content in a full usable-page entry; calendar action opens full Schedule on the relevant validated civil date (D250). Ordinary close/back remains distinct from opening Schedule. Preserve in-app expandable detail sheet, safe occurrence resolution, filter isolation, drafts, privacy and task/back-stack safeguards. Exact icon placement, warm-stack behavior and native verification remain pending. No implementation authorization.

D253 (widget palette preference, 2026-12-07): owner approves a choice between Almanac's curated monthly Sanzo Wada-derived palettes and Android Material You dynamic colors for widgets, with Wada the default. This is a limited widget-only exception to the earlier no-palette-override rule; in-app editorial identity, artwork scope, typography, shape families and event/calendar color identity remain unchanged. Material You uses supported system dynamic color roles rather than arbitrary custom palettes. Both sources combine with compatible compositions, redaction and capability-dependent background treatment (D251). No wallpaper capture, extra permissions or background polling. Proposed per-widget selection in existing widget configuration; global default/placement and safe fallback if dynamic colors are unavailable remain review items. Native API support, refresh and contrast require later validation. No implementation authorization.

Reference review correction: all three owner images were visually inspected from the conversation; see WIDGET_COMPOSITION_STUDY.md for observations and proposed layouts. Original image binaries have not been copied into the repository. No reference-derived layout is approved yet.

## 2026-12-07 — P06/P08 session 30
D254–D256 (session 30, 2026-12-07): retain three square-aspect-ratio editorial date widget compositions for further refinement: A Editorial poster (typography-led default, large day numeral with weekday and month/year), C Graphic editorial (asymmetric date typography and separate compatible decorative shape), D Minimal date (single saturated surface with minimal date typography). Drop B Shaped date from the retained date-widget candidates; this does not remove monthly shape families from other surfaces. All three use fixed typography within each composition, not automatic daily font-axis variation, and a zero-padded two-digit day numeral (01–31). Fixed type applies specifically to the editorial date widget and does not supersede daily Archivo variation in the app. Monthly palette rotation and optional Material You (D253) remain. Interpret the owner's square-only comment as restricting these three compositions to square aspect ratios; no landscape adaptation of these compositions is approved. Explore separate non-square designs only as proposals, including the option to keep the standalone date widget square-only. Automatic compatible resizing (D247) must not stretch square layouts, silently change widget type or discard the selected style; exact supported bounds and resize fallback await review. Exact fonts, layout dimensions, shape presets, contrast, launchers and background options remain subject to validation. No implementation authorization.

## 2026-12-07 — P06/P08 session 31
D257 (session 31, 2026-12-07): owner confirms the standalone Editorial date widget is square-only. Retain A/C/D, fixed typography and padded numeral (D254–D256); do not pursue L1/L2/L3 landscape candidates. Use supported launcher resize constraints where possible; if the launcher supplies non-square bounds, preserve the square composition and preferred style with a graceful fit/fallback rather than stretching, creating an alternate landscape design or changing widget type. Exact supported sizes, fallback, font metrics and device behavior remain unverified. Other widget families may use landscape and other compatible aspect ratios. No implementation authorization.

## 2026-12-07 — P06/P08 session 32
D258–D260 (session 32, 2026-12-07): owner retains all three Daily Schedule candidates S1 Standard agenda, S2 Split editorial agenda and S3 Two-column agenda, and all three Next event candidates N1 Event-led, N2 Countdown-led and N3 Split layout for further visual refinement. Retention is not final layout approval; default selections remain provisional. Agenda overflow uses complete visible rows and +N additional events when the count is known, rather than a scrollable list; qualify incomplete coverage without inventing counts. Owner questions the utility of prominent duplicate date information, especially on Pixel launchers that already show the date, and requests a more useful secondary region for S2. S2 remains explicitly unresolved pending the incoming owner reference and a subsequent confirmed decision; do not finalize its date block, substitute another feature, or mark Daily/Next widget visual review complete. Preserve minimal meaningful selected-date context and existing prev/next/today navigation; exact date header treatment awaits review. Standalone Editorial date remains square-only. No new widget type, feature, artwork, implementation, dependencies, assets or CI authorized.

D261–D263 (session 32 follow-up, 2026-12-07): owner requires contextual overview and Month overview as split-agenda options and supports exploring world-clock/time-zone information based on the supplied reference. Target three meaningful visual compositions per widget family where useful and feasible, not a mandatory count or new widget type. Propose keeping the previously retained S1 Standard agenda, S2 Split/modular agenda and S3 Two-column agenda as three primary Daily layouts, with S2's secondary region offering contextual paragraph, compact Month overview or world-clock modules. This grouping and the time-zone module details are proposals awaiting owner confirmation; contextual and Month overviews are mandatory retained directions. Remove the dedicated large decorative date block from S2 candidates; use compact selected-day context and preserve date navigation. Do not infer automatic launcher date detection. Retain N1–N3, known +N overflow, time-only default, Wada default/Material You option, capability-dependent translucency, no widget artwork and independent calendar filters. World-clock exploration is limited to the secondary region, not an approved standalone clock widget or new integration. No implementation authorization.

D264–D268 (session 32 final follow-up, 2026-12-07): confirm three primary Daily Schedule layouts S1 Standard agenda, S2 Split/modular agenda and S3 Two-column agenda; S2 has nested selectable secondary content S2a Contextual overview, S2b Month overview, S2c World clocks. No separate primary layout for each module. S2a omits the visible 'Daily outlook' heading and presents the contextual paragraph directly; preserve accessible identity, meaningful selected-day context and coverage/privacy safeguards without unnecessary text. S2b date taps update the adjacent agenda and widget-local selected date, not launch Almanac or silently change the app's selected date; event taps retain D252 detail-first/calendar action. S2c offers both analog and digital clock appearances, selectable by the user, with an additional option to show the corresponding digital time at the bottom of each analog clock module. Both use the same current time and selected IANA time zone, with honest native update/refresh support, DST/day rollover and accessible local-time labels; never display a stale clock as live. Clock rendering remains capability-gated with no new provider, location permission, independent polling or standalone clock widget. Retain compact selected-day context, known +N overflow, no widget artwork, independent filters, Wada default/Material You option and optional capability-dependent translucency. Default module, exact clock count, digital-time option default, layout dimensions, font metrics and native implementation feasibility remain open; design direction only, no implementation authorization.

D269–D272 (session 33, 2026-12-07): confirm Month widget compositions M1 Classic calendar (default), M2 Month and selected-day agenda, and M3 Month intensity. M1/M3 date taps open the relevant day in Almanac; M2 continues widget-local date selection updating its adjacent agenda. M1/M2 calendar-color event dots are optional, respecting redaction and known coverage. No persistent explainer in Month widget, including no default intensity legend/scale or explanatory prose; retain essential labels, accessible descriptions, selected/today distinction and necessary conditional coverage information. The owner clarifies the optional digital time in S2c analog clock modules: place it as another compact information line directly below and left-aligned with the UTC offset text in the metadata column, not centered beneath the clock or in a separate full-width row. Keep analog clock size and footprint unchanged when toggling digital time; fit metadata in its own region, using compatible size/reflow fallback if necessary. This supersedes the earlier bottom-of-module placement interpretation. Digital time option default and exact clock count remain open. Preserve Month-only artwork within the app (no widget artwork), Wada default/Material You option, privacy, resize and native capability gates. M3 remains dependent on shared occupied-time calculation and M4-09 delivery; actual dependency sequencing and release staging await review, no new calculation or scope expansion. No implementation authorization.

D273–D276 (session 34, 2026-12-07): confirm P1 Typographic countdown, P2 Linear progress and P3 Matrix progress as the retained Progress widget compositions, with P3 Matrix progress the default. Remaining scheduled duration has primary visual emphasis and remaining scheduled percentage is secondary, explicitly labeled; graphics represent remaining scheduled fraction, not actual task completion. After the last scheduled commitment ends, use a concise finished-day state and tomorrow's next eligible scheduled event with a known additional-event count when space permits. Interpret the selected 'next' option as counting additional events beyond the displayed next event, not counting that event twice. Do not invent counts or declare a finished day on incomplete coverage. Preserve automatic ongoing/next/finished states, overlap +N, independently configured filters, redaction, no artwork, Wada default or Material You, optional capability-gated translucency and native refresh constraints. No new progress denominator for upcoming events. Matrix dimensions, cell quantization, supported host rendering and accurate progress/clock refresh remain unverified; retain compatible fallback without losing chosen composition. No implementation authorization.

D277–D280 (session 35, 2026-12-07): confirm all three Contextual paragraph widget compositions C1 Editorial paragraph (default), C2 Expressive paragraph and C3 Editorial split. Integrate date context naturally in the paragraph where relevant, not through a separate decorative date or persistent heading. Automatically adapt summary density and complete localized sentence projection to the actual widget bounds, privacy and supported facts; no separate density setting for this widget. Existing in-app Compact/Adaptive/Detailed preference and Adaptive default remain unchanged. Preserve selective same-family bold emphasis, existing deterministic EN/ES fact/coverage/temporal rules, no colon/semicolon as generated sentence punctuation, no duplicated facts or permanent explainers. C3 uses complementary supported next-event timing; use an appropriate compatible fallback if unsupported or insufficient space, retaining style preference. Exact C3 action, typography metrics, supported size thresholds, native font and launcher rendering, redaction and refresh remain verification items. No new algorithm, provider queries, artwork, dependencies, code or implementation authorization.

D281–D284 (session 36, 2026-12-07): confirm two-step widget configuration: first choose a compatible primary layout, then customize relevant content and appearance with preview. Share native Material 3 Expressive components, retain draft choices across steps, commit only with explicit Add/Save and cancel without modifying existing instances. Appearance preferences are individual per widget, without app-wide widget appearance defaults or changes to in-app identity. Wada remains default color source, Solid is default background; optional Translucent remains subject to D251 capability/contrast fallback, not a promise of blur. Support editing through native launcher reconfiguration where available and a shared in-app widget management surface for existing instances. Public APIs and lifecycle/host identity must be verified; do not promise access to launcher placement, force removal or expose inert actions. Preserve independent filters, time-only default redaction, conditional nested controls, no artwork, no redundant explainers and compatible resizing with retained preferred composition. Configuration visual details, management list design, exact control placement and platform capabilities remain open. No implementation authorization.

D285–D289 (session 37, 2026-12-07): confirm G2 horizontal layout-selection carousel, inspired by Cover Flow; use a focused selected preview with adjacent previews indicating available layouts. Cover Flow is a visual/motion direction, not authorization for a custom 3D renderer or framework. Prefer existing maintained Compose/Material primitives and review achievable treatments before selecting exact motion/geometry. Preserve each preview's intrinsic widget aspect ratio, accessible selection and reduced-motion behavior. The earlier equal-sized event color swatches rule (D232) remains independent; no change to color-picker design. Step-two preview scrolls with the settings, not sticky. Existing-widget editing opens customization directly with a Change layout action, sharing the two-step draft transaction; do not commit until Save. In-app management uses compact thumbnail rows identifying widget family and composition only, without custom nicknames or private event content. Retain native launcher edit where available and safe lifecycle/identity handling. Exact carousel depth, perspective, adjacent preview visibility, focus/selection behavior, labels, controls, typography and public API feasibility remain open. No implementation authorization.

D290–D293 (session 38, 2026-12-07): retain F1 Layered Cover Flow as the preferred widget layout-carousel visual candidate and F3 Equal footprint as the alternative to consider; do not retain F2 as a primary candidate. Final F1 versus F3 choice remains open pending native-first feasibility and visual review. The centered settled preview automatically becomes the draft layout selection, with a finite sequence stopping at first/last composition and no looping. Show only the focused composition name; no visible selection/navigation controls such as arrows, pagination dots, radio/check indicators or separate Select button in the final gallery. Interpret removal of controls as removal of visible carousel chrome, not removal of accessible scroll/selection actions, keyboard/focus navigation, tap-to-focus on visible neighboring previews, or the required configuration Continue/Add/Save actions. Never commit on browsing. Preserve intrinsic preview proportions, interruptible native-supported motion, reduced-motion behavior and draft transaction; avoid custom frameworks, forced 3D rendering or speculative abstractions. D232 equal-size event color swatches are separate and unchanged. Exact geometry and runtime support remain unverified. No implementation authorization.

D294–D297 (session 39, 2026-12-07): confirm E1 expandable horizontal event-color swatch strip, with check mark only as the visible selection indicator and one selected-color name label. No selection outline or per-swatch visible names; keep accessible names/state and calendar-default/reset distinction. Owner reiterates Cover Flow inspiration for this strip's visual motion; preserve equal apparent swatch size regardless of focus, selection or position (D232), without scaling or perspective distortion that alters swatch dimensions. Explore equal-size continuous horizontal browsing and a coherent strip-to-grid transition with downward expansion in the same picker, not a new window; exact motion, handle placement, swatch proportions and expanded geometry remain under review. Browsing/centering alone must not change the event draft; explicit swatch selection updates the draft, Save commits through the existing event editor. Maintain stable provider/account/calendar/label identity, complete authorized palette access, unknown label preservation, contrast-safe check, accessibility, reduced motion, and native-first implementation principles. Do not hardcode a production palette, copy reference artwork or import a custom animation framework. No implementation authorization.

D298–D301 (session 40, 2026-12-07): retain K2 layered Cover Flow rail as the current collapsed event-color-picker direction, with T1 continuous swatch-to-grid transition and a discreet Material-style expansion handle. Owner clarifies equal visual swatch size is mandatory only in the expanded grid; the collapsed rail may use apparent size differences, overlap, scaling or perspective-inspired treatment where supported and usable. This supersedes D232 and D294–D297 only insofar as they required equal apparent size in the collapsed rail or throughout motion; check-only selected indicator, single color name, provider identity and complete palette access remain unchanged. Do not infer an exact scale, tilt, stacking order or size hierarchy. On expansion, swatches converge to equal-size grid cells independent of selection, with stable identities, accessible target sizes and visible checks; reverse coherently on collapse. Downward expand/upward collapse with accessible handle activation; explicit tap changes draft, browsing alone never changes color, and Save remains the commit boundary. Prefer maintained native Compose/Material primitives; T1 is a visual goal, not a guarantee of interactive shared-element support. If native feasibility fails, return for review of simpler fallback rather than invent a custom framework. Preserve interruption, reduced motion, gesture arbitration, palette scoping and offline/error behavior. No implementation authorization.

D302–D303 (session 41, 2026-12-07): owner retains A1 Full-bleed field, A2 Contrast-led field and A3 Graphic field for further Month artwork refinement. Contrast protection adapts to the artwork within curated limits rather than imposing one fixed opacity/treatment; verify readable calendar/header/selection/indicators and translucent panel contrast, including dark/light, crop and panel anchors, with stronger protection or opaque fallback where needed. No fixed scrim, mask, treatment strength or one-to-one art/palette assignment approved. Artwork remains Month-only and continuous across panel anchors; no Schedule/widget artwork. Owner requests real artwork review next. Retain previous library-first hybrid treatment direction, curated compatible Wada pairings, independent procedural entries and rights/provenance gates. No implementation authorization.

D304 (owner direction, 2026-12-07): suspend further speculative visual design sessions until a working Almanac product is running on the owner's physical Android phone. Preserve all confirmed design decisions and retain unapproved candidates, including session 42 artwork review, as deferred rather than approved or discarded. Prioritize readiness for a device-first development milestone and defer optional design refinements until hands-on feedback. This changes the review sequence, not the approved product scope, license, privacy/security/quality requirements or release gates. The owner has not explicitly authorized a freeze, merge, implementation, dependency changes, CI or live provider access in this turn; those gates remain in force. Prepare a staged execution proposal for explicit approval.

D305 (owner approval, 2026-12-07): approve staged M1 foundation development and device-first sequencing following the verified merge of planning PR #1 into main (1b8d087becfeec116a3ff2a20cab5615c6ebd2cf). The M1-01 through M1-05 work packages are authorized subject to their existing prerequisites, task briefs, dependency, security/licensing, verification and merge gates. Deferred P06/P08 artwork, typography tokens, motion refinements and widget design do not block M1. This is not a full MVP freeze or authorization for M2–M7, M3-01 production visual acceptance, real provider calls, release signing/registration, publication or paid services. Prepare a separate early functional fixture-only phone slice with explicit dependency and acceptance criteria for owner review; do not implement that slice or reorder existing M2/M3 packages until its task brief is accepted. Preserve all confirmed requirements; resume speculative visual refinement only after a meaningful working calendar runs on the owner's phone. The M1 diagnostic APK is a foundation proof, not a complete calendar. No application work or checks have been performed in this approval-recording change.

## Open
All OD-01…OD-07 decisions recorded; P06/P08 design collaboration, actual setup/registration and name clearance still pending (FREEZE_REVIEW.md §5); empirical gates (FREEZE_REVIEW.md §4). Earlier list below kept for history; most items are now specified in the documents named in D141–D151.
Remaining design details and gesture validation, editor edge cases, provider limits, detailed sync contract and verification, detailed recurrence/time-zone contracts and verification, notification permissions and automatic Live Updates eligibility/selection semantics, widget and directions API verification, contextual summary details and moodboard review, privacy, architecture contracts, dependency versions, testing budgets, release scope. See PREPLAN.md for blocks and CALENDAR_RESEARCH.md for accepted and deferred feature candidates; DESIGN_DIRECTION.md for pending visual decisions. No proposed decision becomes accepted until confirmed or delegated within approved constraints.


D306 (owner approval, 2026-12-07): approve development methodology revision around vertical slices and early physical-device feedback. Preserve all confirmed product scope, privacy, security, licensing and quality requirements; retain M1 foundation gates and private alpha/beta/public 1.0 sequencing. Add VS-01 fixture-only functional calendar checkpoint and staged S0–S6 delivery plan (IMPLEMENTATION_PLAN.md). Approval is for methodology and documentation only; D305 M1 authority remains unchanged and later slice execution requires separate approval. No application implementation or merge authorized in this turn.
