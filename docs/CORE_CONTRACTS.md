# Core contracts — extended M0 draft
Status: document-level logical specification, not generated Rust/Kotlin source, migration or tested API. Names are proposed contract names; physical encodings and library versions require review and later proof. References: ARCHITECTURE.md, PRIVACY_SECURITY.md, VERIFICATION.md.

## Record model and invariants
| Record | Required fields / meaning |
|---|---|
| Account | Internal opaque ID, provider kind, verified provider principal, authorization state, granted capabilities, access epoch. No tokens in domain snapshots. |
| Calendar | Internal ID, account ID, remote ID, access role, display zone, visibility, provider color, local color override, remote revision. Unique account+remote ID. |
| RemoteEvent | Calendar ID, provider event ID, raw authorized provider payload, ETag, event type, status, typed time interval, recurrence data, access epoch. Unique account/calendar/remote event identity. |
| Occurrence | Stable series/instance identity, original recurrence start (civil date or zoned instant as appropriate), actual start/end, cancellation/exception, source and coverage. Moving instance cannot change original identity. |
| Draft | Local draft ID, target account/calendar, base revision when editing, editable fields, validation state. Not remotely visible until explicit save. |
| Mutation | Opaque command ID, account/calendar/event identity, expected access epoch/base ETag, operation, field mask plus base and desired values, approval metadata, dependency IDs, stable remote insert ID if applicable, status and retry deadline. |
| SyncStream | Account/calendar resource stream, canonical query fingerprint, committed token, staging generation, page cursor, coverage/status and last successful sync. |
| Conflict | Mutation ID, current base/local/remote comparison, conflicting groups, permitted resolutions and fresh revision. |
| Editorial recipe | Separate date/catalog/algorithm version and asset/palette/shape/template/treatment IDs; no account IDs or personal content. |

All sensitive records and staging/derived material remain in encrypted private storage. Credentials and key operations stay native and account-bound. Foreign keys/queries enforce account scope, not merely UI filters; stale callbacks rejected by access epoch. Maintain one serialized write owner; transaction commits precede successful UI acknowledgements. No remote data needed for local time calculation.

## Time and query contracts
- Timed interval: start and end absolute instants, start/end IANA zones, original provider representation; require end after start for ordinary event creation. Existing provider zero-duration/unsupported records preserved and displayed safely, not silently modified. All-day interval: start date inclusive, end date exclusive, never converted to UTC midnight. Occurrences overlap selected date if start < day end and end > day start; zero-duration records use point-in-day rule. Multi-day continuation markers derive from interval; date zone affects timed view only. DST ambiguous editing requires explicit earlier/later offset; nonexistent local time must be corrected or confirmed with disclosed adjustment. Recurrence expands in recurrence zone, not display zone.
- Query request: account/calendar scope, range, display zone, bounded page/continuation, current instant from injectable clock. Query result: stable typed rows, data revision, coverage (complete/partial/stale/unavailable for requested window), pending/conflict state and safe error. Cached empty with partial coverage is not proof of no events. Never discard master or exception because one query window excludes it.
- Contextual facts: count distinct visible non-cancelled/declined occurrences according to approved filters. All-day separate; ongoing timed event iff start <= now < end. Remaining events count includes ongoing and future timed events (label explicitly); last scheduled timed end is maximum applicable end; never infer free time or attendance. All-day-only or empty days have separate messages. End-of-day collapse only for today with adequate coverage and no remaining timed commitments; tomorrow preview explicitly labeled, does not change selected day. Overlap priority initial proposal: retain user-selected eligible event if still ongoing; otherwise earliest end, then stable identity; show count of other ongoing events. Progress remaining = clamp((end-now)/(end-start), 0,1) for positive duration. Localized text rendered by native layer. Review user-visible wording and overlap rules in P06/P07.

## Boundary shape
| Operation | Outcome / guarantee |
|---|---|
| OpenStore / CloseStore | Version, key status, migration readiness; explicit unavailable/wrong-key result; no plaintext or destructive recovery fallback. |
| QueryDay / QueryMonth / Search | Account-scoped immutable snapshot with coverage/revision and bounded page; no UI-thread I/O. |
| SaveDraft / DiscardDraft | Durable local result; explicit discard of unsaved user input; no remote side effect. |
| SubmitCommand | Validated durable queued/pending result or typed rejection; includes command ID and expected revision. Cancellation after commit cannot undo mutation. |
| SyncAccount | Account-scoped status, committed coverage and typed failure; cancellation stops future work, not already committed changes. |
| ResolveConflict | Recheck current authorization/revision; explicit local/remote/field decision; stale decision rejected. |
| PrepareDisconnect / CommitDisconnect | Preview pending edits, explicit sync/retry/discard or cancel, then purge/revoke as appropriate; invalidate notifications/widgets. |
| Projection / Export | Minimal authorized data only, no credential, redaction and visibility applied, coverage included. |

Error families: validation, auth required, permission/revoked, retryable, conflict, unsupported, incomplete coverage, storage/key/migration, cancelled. Error payload includes safe code, retryability, affected local IDs only where necessary, no secret or raw provider response; user-facing strings localized natively.

## Pull contract
Canonical Google event stream uses non-expanded recurring masters and exceptions (singleEvents=false); consistent query parameters and deletion handling. Near-term window requests are separate projections, never used to advance canonical cursor. A new sync generation stages authorized changes; last page and new token must commit atomically with reconciled remote data. Interrupted page replays idempotently or restarts staging; old committed token remains until completion. 410 invalidates remote snapshot/token; mark coverage incomplete and remove invalidated provider snapshot from active views; retain independent authorized local outbox/drafts, rebuild and rebase after permission confirmation. Confirmed access loss overrides preservation of inaccessible provider data. Purge or block stale staging and callbacks via access epoch.

## Push transition table
| Current | Trigger | Next / invariant |
|---|---|---|
| draft | explicit save, validation and local transaction | queued; overlay+outbox committed atomically |
| queued | authorized, dependencies satisfied, retry due | in-flight persisted before network |
| in-flight | confirmed success and resource reconciliation | applied; update remote snapshot and clear only acknowledged overlay fields |
| in-flight | timeout, process death, ambiguous response | verify-required; no blind resend |
| verify-required | matching stable insert ID or verified intended remote state | applied, or side-effect-uncertain review if delivery cannot be proved |
| verify-required | proven no effect and still authorized | queued/retryable; side-effectful retry requires explicit appropriate handling |
| in-flight | transient rate/network/server failure with proven safe retry | retryable; persisted backoff, respect Retry-After |
| in-flight | 412 or remote incompatible change | reconcile base/local/remote; disjoint safe merge or conflict |
| any pending | confirmed auth loss or changed access epoch | blocked; no network replay; apply provider deletion/purge rules |
| conflict | explicit resolution against fresh revision | queued new command or accept remote; no last-write-wins |
| queued personal delete | undo within configured window | cancel command/restore overlay before remote request |
| permanent error | user action/correction | blocked or corrected new command, never infinite retry |

Use narrow field masks to protect unrelated data. Google PATCH replaces provided arrays in entirety and consumes three quota units; choose PATCH for safe narrow updates or GET+conditional UPDATE only after complete writable-field preservation is demonstrated. Never blindly PUT a partial response. Explicitly handle conferenceDataVersion and attachments support when necessary; preserve unsupported fields or guard edit. Never guess sendUpdates defaults: review operation-specific behavior, persist approval, disclose provider-side unavoidable notifications, do not promise delivery or exact-once email. Do not coalesce attendee-affecting commands. Multi-step recurrence split/move uses explicit steps, recorded completion and repair, never an assumed atomic server transaction. Sources: https://developers.google.com/workspace/calendar/api/v3/reference/events/patch ; https://developers.google.com/workspace/calendar/api/v3/reference/events/update ; https://developers.google.com/workspace/calendar/api/v3/reference/events/list ; https://developers.google.com/workspace/calendar/api/guides/sync ; https://developers.google.com/workspace/calendar/api/guides/version-resources .

## Initial fixture matrix (synthetic, documentation only)
| ID | Scenario | Required result |
|---|---|---|
| C01 | Same remote event ID in two accounts | Independent events and commands; no cross-account read/write. |
| C02 | All-day Dec 4 to Dec 5 viewed in another zone | Only Dec 4, unchanged civil dates. |
| C03 | Timed event ends exactly at selected day start | No overlap; multi-day continuing event remains visible. |
| C04 | Weekly 09:00 event crosses DST | 09:00 recurrence wall time maintained. |
| C05 | Moved occurrence and cancelled exception | Original occurrence identity preserved; cancelled occurrence suppressed. |
| C06 | Unsupported recurrence or incomplete cache | Explicit partial coverage/read-only guard; no invented events. |
| C07 | Crash after local commit before push | Pending overlay and same mutation ID recovered. |
| C08 | Create succeeds remotely but response lost | Verify stable ID and desired resource; no duplicate insertion. |
| C09 | Remote changes description, local changes title | Merge only independent fields against current ETag. |
| C10 | Remote changes end time, local changes start | Treat coupled time fields as conflict. |
| C11 | Revoked access during in-flight request | Reject stale result; stop replay and purge inaccessible data. |
| C12 | Page 2 fails, last token not committed | Restart or resume idempotently, old token stays committed. |
| C13 | 410 with pending local edit | Rebuild authorized remote snapshot; preserve permitted outbox, reconcile. |
| C14 | PATCH attendee list with partial response | Prevent destructive array replacement or require complete authorized data and approval. |
| C15 | Split-series step 1 succeeds and step 2 fails | Persist partial state and repair path; no silent success. |
| C16 | Last timed event ends, another ongoing overlap | Not end-of-day until all applicable timed events ended. |
| C17 | No remaining events but partial data | Qualify summary, do not confidently claim day finished. |
| C18 | Widget and notification after disconnect | No private stale output; redacted/unavailable state. |

Before implementation: finalize record cardinality/indexes, serialization/null/patch semantics, operation-level scope table, side-effect/recovery cases, exact configuration budgets and physical contract names; verify with source docs and later runtime proof. No fixtures executed or schema installed.

## Extended M0 contract review (P01/P02/P05)
Logical contract baseline, not a physical database or generated binding. Add constraints: internal account/calendar IDs immutable; provider principal unique by provider and subject; event unique by calendar plus remote ID; occurrence exception unique by series plus original start; mutation command ID unique per account; stream unique by account/resource/query fingerprint; conflict references pending mutation; drafts may exist independently of remote event. Enforce composite account-bound foreign references and index calendar/range, recurrence series/original start, pending queue due/dependencies and account access epoch. Persist raw provider JSON and typed projections in same transaction; raw data never a UI contract. Unknown enum values survive round trip. Serialize UTC instants and civil dates distinctly; original timezone and offset retained. Optional/absent/explicit null are distinct. Commands represent field operations (unchanged, set, clear), not whole UI snapshots. A clear operation must map to documented provider semantics; reject unsupported clearing. Arrays use full verified intended replacement or guarded operation-specific merge; no blind partial list writes.

### Contract examples (synthetic, language-neutral)
- Query day: selected civil date 2026-12-05, display zone America/Mexico_City, account A, calendar C, page limit 100; response includes rows, revision R7, complete/stale/partial coverage dimensions, optional cursor bound to query and revision. If revision changes while paging, restart or explicitly reconcile; never silently skip events.
- Edit title: command Q1, account A/calendar C/event E, expected revision R7 and access epoch 3, title set to "Studio review"; no other fields changed, no attendee side-effect approval. Return durable pending Q1 only after transaction. Reusing same command ID with same payload returns existing result; different payload rejects. An already committed local command cannot be cancelled by cancelling the FFI request.
- Error result: validation with field code and safe context; conflict with fresh revision and field groups; auth-required with affected account and user action; storage-unavailable without destructive reset. Do not expose raw exception bodies.
- Coverage is two dimensions: completeness of selected range (complete/partial/unknown) and freshness (fresh/stale/offline); offline does not imply incomplete, stale does not mean missing. Explicitly combine per-calendar coverage; report no events only if all visible requested calendars have adequate coverage.

### Recurrence/time semantics
| Case | Required handling |
|---|---|
| DTSTART, RRULE, RDATE, EXDATE | Recurrence set in event zone; remove excluded starts, collapse duplicate starts; respect supported RFC 5545 semantics and preserve original rule text |
| UNTIL and COUNT | Preserve inclusive UNTIL boundary, validate date/time form against DTSTART; count recurrence according to rule before exception suppression; reject unsupported ambiguous definitions rather than normalize destructively |
| All-day recurrence | Civil dates and exclusive end; no timezone shift |
| Moved instance | Keep recurringEventId and originalStartTime identity; range selection uses actual interval, including moved into/out of view |
| Cancelled exception | Retain tombstone while parent exists; suppress occurrence; do not treat minimal cancelled payload as malformed event |
| DST gap/overlap | For explicit user edits request resolution; RFC-generated recurrence invalid local starts handled according to applicable RFC/provider behavior, compare provider instances rather than force shift |
| Series edit | Preserve unsupported attributes; individual instance update only for this occurrence; entire series updates master; this-and-following requires documented multi-step split |
| Split | Preview affected occurrences, permissions, exception handling and approval; preserve master/exception references, persist step journal; if exception mapping unsupported block operation rather than lose exceptions. No remote atomicity or auto rollback that sends duplicate notices |
| Provider projection | When unsupported local rule, fetch permitted instances for bounded range, indicate offline coverage; no fabricated expansion |

References: https://developers.google.com/workspace/calendar/api/guides/recurringevents ; https://developers.google.com/workspace/calendar/api/v3/reference/events ; https://developers.google.com/workspace/calendar/api/v3/reference/events/instances ; https://www.rfc-editor.org/rfc/rfc5545 .

### Initial configuration candidates (not measured)
Keep one serialized writer, max two concurrent account syncs, foreground stale threshold 5 min, opportunistic background 60 min (OS may delay), exponential jittered retry starting 2 s capped 1 h except longer server delay, personal delete undo 10 s persisted before dispatch. Query page 100 rows, recurrence generation bounded by requested window plus explicit limit 10,000 candidates/query; limit hit returns incomplete coverage and no silent truncation. Calendar cache retains authorized history with user-controlled cleanup; pending mutation and draft never evicted by ordinary cache pressure. Artwork cache initial 64 MiB separate. These values are proposed configuration tokens, not UI literals; validate against fixture stress and device measurements before production freeze.

### Additional synthetic cases (no execution)
| ID | Scenario | Required result |
|---|---|---|
| C19 | Same command submitted twice with different payload | Reject second; no duplicate mutation |
| C20 | Remote event field absent versus explicit clear | Preserve unchanged fields; clear only through verified operation |
| C21 | Query pagination while new sync revision commits | Invalidate or reconcile cursor, no missing/duplicated rows |
| C22 | DST gap explicit 02:30 edit in America/New_York on 2027-03-14 | No silent correction; request valid time or disclosed adjustment |
| C23 | Ambiguous 01:30 on 2027-11-07 in America/New_York | Choose offset explicitly; preserve chosen instant |
| C24 | RDATE duplicate and EXDATE exclusion | No duplicate occurrence; excluded occurrence suppressed |
| C25 | Cancelled minimal exception with no title/end | Preserve cancellation identity and suppress original |
| C26 | Exception moved from outside date range into it | Show at actual time with original occurrence ID |
| C27 | Access epoch changes after token verified before response | Reject stale write/read commit; reconcile safely under new authorization |
| C28 | Undo delete after process restart before deadline | Cancel pending command; no remote request |
| C29 | Split series with unsupported exception mapping | Block before any remote side effect |
| C30 | All visible calendars cached complete but offline | Preserve coverage, show stale/offline separately |
| C31 | Recurrence budget exhausted | Explicit partial result, no false empty or endless expansion |
| C32 | Key unavailable during mutation commit | No acknowledged save, no plaintext fallback or destructive reset |

P01/P02/P05 logical documentary baseline prepared; physical migrations, binding names and executable vectors remain M1/M2 evidence gates. Provider notification semantics and supported recurrence corpus require focused verification before affected implementation. No tests ran.

## Revision 2026-12-05 — boundary, projections and added fixtures (P01/P02/P05/P07/P08)
Follows ARCHITECTURE.md §Boundary execution model, §Time authority and §Recurrence adapter. Logical names; physical signatures frozen at M1-05.

### Sync step operations (sans-I/O)
| Operation | Guarantee |
|---|---|
| NextSyncAction(account) | Returns one of HttpRequest / Wait(until) / NeedsAuthorization / Idle. A returned HttpRequest whose effect is not idempotent (insert, patch, delete, RSVP) has already been persisted as in-flight with its request ID before return. Never returns a request for an account whose access epoch changed. |
| ApplyResponse(request_id, status, headers subset, body) | One transaction: validates request ID and access epoch (stale → rejected, C27), maps body, advances stream/outbox state, returns a small status summary. Unknown request ID → typed error, no state change. |
| ApplyTransportFailure(request_id, kind) | kind ∈ timeout, connection, cancelled, tls. Non-idempotent request → verify-required (C08); idempotent read → retryable with persisted backoff. |
| ReportAuthorization(account, outcome) | granted(scopes, verified subject) / interaction-required / denied / revoked. Subject mismatch → account blocked, no data access (never switch account). |
Headers passed to Rust are limited to those the contract needs (ETag, Retry-After, Date, Content-Type); response bodies never logged.

### Projections for native OS surfaces
| Projection | Content | Rules |
|---|---|---|
| ReminderSchedule(now, horizon) | Ordered list of (fire instant, reminder key, occurrence key, account, privacy class) for the next window, plus `next_recompute_at` | Deterministic from stored data + settings; reminder key stable across recomputation so native can deduplicate; excludes disconnected/blocked accounts and hidden calendars per per-calendar reminder settings; cancelled/declined occurrences excluded (C37). |
| NotificationContent(reminder key, redaction level) | Title/time/location/join link or redacted placeholders | Redaction applied in Rust from settings; native never receives hidden fields when redacted. |
| ProgressState(now, filters) | ongoing event (selected/prioritized), other-ongoing count, start/end instants, next event, end-of-day state, coverage | Overlap priority per Contextual facts; native renders remaining time with system chronometer from end instant, so no per-minute recomputation is required. |
| WidgetSnapshot(widget config, now) | Day/month/next/progress/summary data limited to the widget's calendars and redaction setting; `valid_until` instant | Next update time = earliest of valid_until, next event boundary, midnight in display zone (C38). |
| EditorialRecipe(civil date, surface class) | Resolved recipe IDs (EDITORIAL_IDENTITY.md) | Never depends on account data. |

### Added synthetic cases (documentation only, not executed)
| ID | Scenario | Required result |
|---|---|---|
| C33 | Weekly 00:30 event in a zone whose DST transition skips 00:00–01:00 | Affected instance not silently dropped or shifted; date marked partial until provider behaviour fixture decides (ARCHITECTURE.md) |
| C34 | System tzdata newer than bundled tzdb with a rule change for the event zone | Newer database used; same local times on Schedule, widget and reminder |
| C35 | Response applied after process restart for a request ID issued before restart | Accepted only if request still in-flight in store and access epoch unchanged |
| C36 | Two reminders for different events at same minute | One alarm wake, two notifications, stable keys; no duplicates after recompute |
| C37 | Event declined after reminder scheduled | Reminder removed at next recompute; already shown notification cancelled |
| C38 | Widget snapshot across midnight in display zone with no events | Widget updates to new date at next allowed update; stale content labeled with its date, never shown as "today" |
| C39 | Display zone override changed while widget/notification visible | Projections recomputed; local times consistent across surfaces |
| C40 | Recurrence UNTIL in UTC with zoned DTSTART near DST | Last occurrence included iff its instant ≤ UNTIL |

## P06/P08 session 2 summary presentation (D168)
Schedule contextual copy is a compact localized paragraph, not restricted to one sentence. Existing deterministic summary facts and projections are unchanged; native localized rendering may combine sentences, with exact content/wording and layout deferred to owner review. Keep widget projection and size-adaptive compact text independent. No generative AI or additional data collection.

## P06/P08 session 3 — temporal projection requirements (D169–D173)
Presentation retains stable occurrence IDs for collapsed past-event dots, count and reversible expand state; no domain deletion or actual-completion inference. Ongoing marker and metadata use same scheduled start/end/now projection; elapsed fraction is complement of remaining fraction for positive duration, clamp and define rounding together; no progress for unsupported/zero-duration interval. Expanded Month panel does not change selected date or query scope. Tomorrow preview uses up to 2–3 next eligible visible events and a separate tomorrow coverage/result; paragraph fact selection remains owner review, not additional collection. Keep widget semantics separate.

## Session 4 presentation projection (D174–D176)
Positive-duration ongoing occurrence ending-time emphasis iff scheduled elapsed fraction >0.5, computed before rounding and from same clock/interval as remaining duration. Stable occurrence IDs for aligned dots/pill. Auto-collapse is local presentation preference default true; Month panel state presentation-only, no date or sync mutation.

## D186 provider event color contract extension
EVENT_COLORS.md governs account+calendar scoped label definitions, raw colorId/eventLabelId presence and unknown preservation, separate palette coverage/revision, read-only metadata capability, color precedence and explicit field mutations. Add C41–C46 fixtures from that document to existing 40-case catalog; none executed. No new domain identity for event solely due to label change; invalidate derived presentations on palette revision. Preserve labels through recurrence exceptions, pending commands, safe conflict merge, reconnect and cache rebuild; cross-calendar destination label identity cannot be assumed equivalent.

D190: calendar visibility toggles update local display projection immediately for shared Schedule/Month date, event counts and contextual paragraph; preserve data, account access, pending mutations and independently configured reminder/widget filters. Calendar-set selection at M4-09 uses same scoped visibility projection; exact editing of saved sets remains UX work. D191 appearance preference is local System/Light/Dark setting, not provider mutation.

D192–D193: contextual fact selection and category provenance per CONTEXTUAL_SUMMARY.md; local classification is read-only projection and never modifies provider events. Preserve unknown types and names only within authorized/redacted scopes. C47–C52 additional fixture specifications in CONTEXTUAL_SUMMARY.md, no tests executed. Tasks remain outside current core contracts.

D195–D196: widget time-only default, no private names/categories/locations in redacted projection; summary detail level local preference (Adaptive default) separate from visibility and widget sizing. Local holiday classification keyed by account/calendar, resettable to automatic, no provider write; preserve scope, access purge and coverage.

## Session 18 Month intensity contract (D217–D219)

Calculate occupied duration locally from eligible visible cached occurrences intersecting the displayed civil day, merging overlaps across calendars/accounts rather than summing durations. Respect display time zone, half-open intervals, actual 23/24/25-hour or other civil-day length, all-day civil date semantics, availability/transparency, cancellations/declines, authorized coverage and recurrence expansion. Busy all-day blocks the relevant civil day; free all-day does not increase occupied time. Do not treat absent or partial coverage as known zero; report known occupied duration with completeness/staleness state, not guaranteed free time. No extra provider calls or persisted provider mutation. Exact handling of unknown availability follows verified provider semantics at later authorized implementation. Presentation may use derived local cached projections; no new API or storage schema approved.

D217–D219 (2026-12-07, session 18): measure Month intensity by union of occupied scheduled time, not event count; default to Intensity only once the heatmap feature is delivered, with local persistent selection of Intensity, Calendar dots, or Both. Curated tonal variations of each monthly Wada-derived palette, separate light/dark roles, no permanent traffic-light gradient. Preserve independent today outline, selected-date fill, provider event colors in day detail, accessible busy duration and coverage semantics, and Month-only artwork. Exact band boundaries, selected-date heat placement, dot identity/overflow and legend layout remain under review. Existing M4-09/1.0 allocation retained; MVP colored-dot display before heatmap delivery, no premature settings. No implementation authorization.

## Session 19 presentation projection (D220–D222)

D220–D222 (session 19, 2026-12-07): fixed elapsed-time bands 0, >0–2h, >2–4h, >4–6h, >6h; exact 2/4/6h in lower band; busy all-day occupies actual civil day, missing coverage is not zero. Tonal rounded day-cell backing remains visible around filled selection, with independent today outline. Selected-day panel shows total occupied scheduled time; owner wants a more creative visual presentation, potentially incorporating a strip, so exact presentation remains open. Dot modes (including pre-heatmap MVP) use one dot per distinct visible calendar with eligible occurrences, effective calendar display color, not event-label color or RGB deduplication. Event cards retain individual event colors and independent calendar identity. Overflow counts additional calendars, not events; precise capacity/order and legend placement remain pending. No implementation authorization.
Use the same union duration/interval projection for heat bands and selected-day summary; derive calendar presence from eligible occurrences independent of busy status. A free event can contribute a dot but not busy time. No extra provider calls or state mutation. Any chronological graphic must preserve actual civil-day time mapping and coverage semantics. No new public API approved.

## Session 20 selected-day ribbon projection (D223)

D223 (session 20, 2026-12-07): owner selects A, editorial time ribbon, for Month selected-day occupied-time presentation. Use prominent Archivo duration, a narrow chronological strip of merged occupied intervals and restrained localized clock labels across the actual civil day, with accessible text equivalent and explicit coverage qualification. The ribbon is informational, not a scrubber or completion/goal bar. Preserve D217–D222 projection, Month-only artwork, shared Haze material, solid event cards, selected-date semantics, both panel anchors and persistent toolbar. No second chart mode, arbitrary workday target, new provider calls or rendering framework. Existing M4-09 allocation remains; exact typography, geometry, axis labels and split/expanded layout await review. No implementation authorization.
Use merged elapsed intervals relative to actual civil-day start/end; preserve DST-aware length, interval ordering and coverage semantics. Exact duration must equal sum of displayed occupied intervals (before display rounding); unknown/uncovered intervals must not be presented as guaranteed free. Accessible summary includes selected date, duration and coverage. No new public API approved.

## Session 21 panel presentation

D224–D226 (session 21, 2026-12-07): confirm compact selected-day header at split anchor and expressive header at expanded anchor, using the same selected date, event list and (at M4-09) occupied duration/time ribbon. Expanded-panel list scrolling reversibly collapses the full header to a compact persistent date heading; reveal full header again on return to list start. Dense split view has an independently scrollable complete event list and accessible expansion available; no forced expansion or truncation. Preserve two resting anchors, handle/back/accessible expansion, gesture ownership, shared toolbar, artwork continuity, Haze fallback, focus and coverage qualification. No third anchor, duplicate list, extra provider calls, new feature scope or implementation authorization. Exact measurements, scroll thresholds and large-text layout remain pending.
Panel/header state remains local presentation state; no change to selected-date query or event identity. Preserve list anchor/focus during header and anchor transitions.

## Session 22 presentation clarification

D227–D230 (session 22, 2026-12-07): compact five-tone intensity scale below the visible Month grid with optional expandable range details; hide in dots-only or expanded panel. No permanent info icon is required: make the scale itself the accessible disclosure. Adaptive distinct-calendar dots with +N counting additional calendars; reserve space for overflow, stable calendar order and scoped tie-break. Month indicator mode is a persistent Appearance setting with quick access from Month, using a single state and no extra permanent toolbar chrome. Owner explicitly clarifies that the filled selected-date indicator takes over the intensity indicator; suppress the selected cell's tonal heat backing, restore it on deselection, and keep today outline independent. This supersedes D220's visible heat backing around selection; occupied-time data, accessibility semantics and selected-day time ribbon remain unchanged. Dots remain independent in dot-enabled modes. Owner requires self-explanatory interfaces: use clear hierarchy, recognizable affordances and meaningful labels rather than pervasive explainer text, info icons, or unsolicited tutorials. Retain accessible names, necessary error/privacy/coverage disclosures and optional details where justified. No implementation authorization.
Selection changes rendering only, never busy-duration computation or coverage. Shared preference controls update one local display-mode state; no provider mutation.

## Session 24 summary presentation

D233–D235 (session 24, 2026-12-07): introduce tomorrow facts when only the final eligible timed event remains or the last scheduled timed end is within the next two hours. At finished-day state prioritize tomorrow, without changing selected date. Meaningful gaps are at least 60 elapsed minutes between merged occupied intervals, not day-edge gaps. Respect visibility, availability, coverage and civil-day/zone semantics. Owner selects upcoming commitments first with additional context when useful, and requests a side-by-side comparison with the richer editorial overview; this selection stands unless owner revises it. No colons or semicolons as sentence punctuation in generated paragraph templates; prefer natural sentences. Preserve locale/user clock formatting (e.g. 14:00) and literal authorized names rather than stripping their punctuation; this is a formatting interpretation, not a change to the time preference. Compact/Adaptive/Detailed remain unchanged. No implementation authorization.
Use existing eligible occurrence projection, merged busy intervals and current clock/day state; no extra network or data mutation. Trigger updates at relevant boundaries only. No new API approved.

D236 (session 24 follow-up, 2026-12-07): owner changes contextual paragraph direction to B, the richer editorial overview, superseding D235's upcoming-commitments-first ordering only. Compose a natural localized overview of relevant occasions, overall scheduled span/count, remaining commitments and meaningful gaps as supported and useful; vary the lead according to the day state, not a fixed birthday-first formula. Next-event timing can still be included when useful. Adaptive remains default; Compact prioritizes the most useful supported facts and Detailed adds context without filler. Finished-day tomorrow priority, final-event/two-hour trigger, >=60-minute gap rule, no colon/semicolon prose punctuation, coverage and privacy safeguards, deterministic local EN/ES templates, and Roboto Flex selective emphasis remain binding. Exact strings remain illustrative. No implementation authorization.
No change to event queries, projection, clocks or provider operations.

Session 28 (D249): external widget occurrence entry must offer access to full calendar; preserve existing authorized occurrence identity, redaction, app/widget filter isolation and safe date fallback. Proposed navigation alternatives in EXTERNAL_EVENT_ENTRY_STUDY.md; no API or stack implementation approved.

D250 (session 29, 2026-12-07): confirm that full-calendar access from an externally opened event leads to Schedule on the relevant occurrence/widget-displayed civil date, resolved against authorized occurrence context. Owner tentatively prefers detail-first entry (1B) and an additional calendar icon (2B) but explicitly requests visual comparisons before deciding; neither entry pattern nor icon placement is frozen. Preserve app/widget filter isolation, privacy, authorized identity, existing missing-target fallback, drafts and normal navigation protections. No implementation authorization.
No new public route contract or provider queries approved; widget background preference is local presentation state.

D252 (session 29 final confirmation, 2026-12-07): owner selects detail-first external widget event entry with a dedicated calendar icon. Reuse existing event detail content in a full usable-page entry; calendar action opens full Schedule on the relevant validated civil date (D250). Ordinary close/back remains distinct from opening Schedule. Preserve in-app expandable detail sheet, safe occurrence resolution, filter isolation, drafts, privacy and task/back-stack safeguards. Exact icon placement, warm-stack behavior and native verification remain pending. No implementation authorization.
Widget palette preference is local presentation state; no calendar mutation or new provider API (D253).
