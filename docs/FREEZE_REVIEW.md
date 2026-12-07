# Block 17 — Freeze review (revision 2, 2026-12-05)
Status: **STAGED M1 APPROVED (D305, 2026-12-07); full freeze remains open.** M0 continues by owner decision (D139). This revision reports the P01–P10 documentary work, the consistency audit, what still blocks a freeze, and the owner decisions needed. It does not authorize implementation, dependency installation, CI, provider calls or publication. Approving a freeze — staged or full — remains an explicit owner act; merging the planning PR does not count.

## 1. Planning package state
| ID | State after this revision | Remaining before freeze |
|---|---|---|
| P01 Domain/API boundary | Documentary complete: logical records, sans-I/O boundary, projections, error families (ARCHITECTURE.md, CORE_CONTRACTS.md) | Physical signatures/schema at M1-05 (empirical) |
| P02 Sync/durability | Documentary complete: transition table, recovery, sync step ops, 40 synthetic cases | Executable fixtures M2 |
| P03 Toolchain/licensing | Documentary complete as candidate set with verified versions/licenses (TOOLCHAIN_CANDIDATE.md) | play-services-auth version unread (registry host unreachable here); all build/alignment gates M1 |
| P04 Google provider | Documentary complete; policy facts verified (GOOGLE_AUTHORIZATION.md) | O-03 setup; OD-05; device proof M2 |
| P05 Time/recurrence | Documentary complete: jiff time authority, tzdb policy, floating rrule adapter, DST/UNTIL cases | Provider DST-gap behaviour and corpus M2-02/M2-09 |
| P06 MVP design specification | **Open — needs owner.** Specimen brief prepared (DESIGN_DIRECTION.md §P06) | Owner specimen sessions; tokens |
| P07 Notifications/widgets/directions/navigation | Documentary complete (PLATFORM_INTEGRATIONS.md) | OD-01; device gates M3-06/M4-04/M4-05 |
| P08 Editorial identity | Technical spec and algorithm review complete (EDITORIAL_IDENTITY.md) | **Owner**: palettes, catalog, shapes, templates, specimens; OD-07 |
| P09 Release preflight | Documentary complete (RELEASE_PREFLIGHT.md) | OD-02…OD-06 and O-items (owner actions) |
| P10 Consistency review | Complete (§3); this document is the revised freeze review | Owner review |

## 2. Ready to freeze as product requirements (unchanged in substance)
Android 14+ native first; independent Rust core; direct Google Calendar multi-account; offline durable edits; no independently hosted server, telemetry or in-app generative AI; Schedule/Month interactions; contextual sentence; editorial identity direction; MVP vs 1.0 allocation; private alpha/beta, GitHub 1.0, Play separate; privacy/security/anti-vibe-coding gates; desktop planning only until after Android 1.0. Task graph revised to 42 packages (IMPLEMENTATION_PLAN.md).

## 3. Consistency audit findings (P10)
| # | Finding | Resolution |
|---|---|---|
| F01 | Live Update fallback described as "Android 14/15 fallback"; promotion actually depends on platform support, user setting and eligibility | Corrected in PREPLAN.md; PLATFORM_INTEGRATIONS.md §3 |
| F02 | D041/D086 optional Material You conflicts with D097 single appearance | Annotated as superseded (DECISIONS.md) |
| F03 | D079 "per-widget appearance" conflicts with D116 shared identity | Annotated |
| F04 | AGP 9.1.1 baseline stale; AGP 9.5 outside Kotlin's tested range | Revised coherent set AGP 9.4/Gradle 9.6/Kotlin 2.5 |
| F05 | chrono-tz bundles tzdb 2025b; Kotlin and Rust could disagree on zone rules | jiff single time authority; tzdb policy (D145) |
| F06 | Where HTTP/TLS runs and how tokens reach Rust was unresolved | Sans-I/O core, native OkHttp, tokens never in Rust (D144) |
| F07 | `HttpURLConnection` cannot send PATCH | OkHttp |
| F08 | UniFFI Kotlin needs JNA (dual LGPL/Apache, native lib) — unrecorded license and 16 KB item | Recorded; Apache-2.0 option; M1-02 alignment check |
| F09 | Bundled SQLCipher assumed OpenSSL; current crate uses libtomcrypt | Recorded notices; OpenSSL path as fallback |
| F10 | security-crypto deprecated; Credential Manager and DataStore unnecessary | Removed (D146) |
| F11 | Authorization bound to a chosen account via `setAccount` not documented for authorize | Design relies on post-hoc subject verification; M2-04 proof |
| F12 | Testing-mode 7-day grant expiry affects private alpha | Recorded; RELEASE_PREFLIGHT.md §5 |
| F13 | OAuth brand verification needs a verified owned domain | OD-05 |
| F14 | Editorial "stable seed" unspecified; repetition avoidance history-dependent; annual change not guaranteed | Hash-free rotation, chain, p ≥ 13 coprime to 12, persistence (D148) |
| F15 | No task implemented basic editorial identity required by MVP | M3-08 |
| F16 | M4-03 bundled eight features | Split M4-03/M4-09 |
| F17 | All UI blocked on live provider proof | M3-02/M3-06 depend on synthetic engine M2-08 |
| F18 | Exact-alarm permission strategy open | USE_EXACT_ALARM + checked inexact fallback, single next-due alarm |
| F19 | Widgets assumed custom fonts/shapes | Glance limits and fallbacks documented; M4-05 gate |
| F20 | "Automatic tracking of every timed event" vs user-initiated promotion policy; "upcoming calendar events" explicitly inappropriate | OD-01 |
| F21 | RFC 5545 nonexistent-local-time tension for recurrence | No silent drop/shift; C33; provider fixture at M2 |
| F22 | Backup of "non-sensitive preferences" ambiguous | Back up nothing; export instead (D147) |
| F23 | Network inventory required but missing | Initial table in PRIVACY_SECURITY.md |
| F24 | Owner prerequisites absent from task graph | O-01…O-07 as dependencies |
| F25 | No maintained bilingual NL date parser found | M4-06 requires rule-1 exception decision before coding |
| F26 | Reminders before first unlock after reboot not addressed | Disclosed limitation; not direct-boot aware |
| F27 | Planning text said 40 packages | Updated to 42 |
| F28 | Transit app handoff assumed | Only via `geo:`; travel modes only for Google Maps URLs |

## 4. Empirical gates that documentation cannot close
| Gate | Earliest task |
|---|---|
| Toolchain resolves and builds; JNA/Rust 16 KB alignment and runtime; R8 | M1-01/M1-02 |
| SQLCipher(libtomcrypt) encryption of DB/WAL/temp; key loss behaviour | M1-03 |
| jiff system tzdata on API 34–37 | M1-02 |
| Multi-account authorization, subject verification, renewal, Testing-mode expiry | M2-04/M2-09 |
| Provider recurrence/DST behaviour vs adapter | M2-02/M2-09 |
| Exact alarm delivery under Doze; reboot/time changes | M3-06 |
| Navigation 3 shared element + predictive back | M3-02/M3-04 |
| Promotion API level/behaviour; widget fonts/chronometer/launchers | M4-04/M4-05 |
| Performance, memory, battery budgets on named devices | M3-07/M6-01 |

## 5. Decisions requiring owner input
Plain-language summaries; each has a recommendation. Optional comments welcome.
- **OD-01 Ongoing-event notification.** Android allows the prominent "Live Update" only for activities the user starts, and lists upcoming calendar events as inappropriate. *Recommendation:* progress inside the app always automatic; an optional automatic ordinary notification for the current event (default off, to avoid a persistent notification in every meeting); a "Track" button on reminders and event details that starts a Live Update for that event. *Alternative:* turn the automatic ordinary notification on by default.
- **OD-02 License holder.** Who is named as copyright holder in NOTICE (your name, a pseudonym, or "The Almanac Authors")? *Recommendation:* "The Almanac Authors" plus your name in an AUTHORS file; then add Apache-2.0 LICENSE and NOTICE in one commit.
- **OD-03 App ID and signing key.** The app ID is permanent. *Recommendation:* use a domain you own if you will buy one (see OD-05), else `io.github.information89.almanac`; you keep one release key offline with two backups; the same key signs alpha, beta and 1.0.
- **OD-04 Tester distribution.** *Recommendation:* Firebase App Distribution without any SDK (free, update notifications for testers; Google sees tester emails). *Alternative:* private GitHub repository releases.
- **OD-05 Domain for Google verification (recurring cost).** Google requires the homepage and privacy policy on a verified domain you own; it is unclear whether a free GitHub Pages address qualifies. *Recommendation:* buy a domain (small yearly fee) before submitting verification; *alternative:* try GitHub Pages first and accept possible delay.
- **OD-06 Name clearance.** Two iPhone apps already use "Almanac" in the calendar/events space. *Recommendation:* free desk search now (plan in RELEASE_PREFLIGHT.md §3), decide before 1.0; professional search only if you plan store distribution or trademark registration.
- **OD-07 Small custom image treatments.** Duotone/dither/halftone are a few small integer functions; no maintained library provides exactly these. RULES.md rule 1 requires your approval for the exception. *Recommendation:* approve.
- **Design collaboration (P06/P08).** Specimen sessions per DESIGN_DIRECTION.md §P06, including: contextual sentence wording, collapsed past-events row, tomorrow preview density, default widget redaction (proposed: time only), and palette/artwork/shape catalog counts (≥13 palettes, 13–20 bundled artworks).

## 6. Freeze options for the owner (unchanged in principle)
1. **Staged freeze** after P06 specimens are approved and OD-02/OD-03 are answered: authorize M1 only (foundation proof), plus M3-01 design tokens; everything else stays gated by its dependencies and evidence.
2. **Remain in M0** until P06/P08 visuals are fully approved and all OD items are answered.
Recommendation: option 1 once P06 is approved — every remaining non-visual blocker is empirical and can only be resolved by the M1 proof. Neither option allows bypassing a gate, merging without owner approval, paid services or publication.

## 7. Current owner decision
Remain in M0 (D139). Agents have completed all independently resolvable documentation; the remaining blockers are owner decisions (§5), P06/P08 design collaboration, and empirical gates (§4) that require later explicit authorization.

## 8. Owner follow-up (2026-12-05)
OD-01, OD-05 and OD-06 confirmed as D152–D154. OD-02/03 requested explanation; OD-04 intended testers are friends, channel still open; OD-07 requested comparison, see ARTWORK_TREATMENT_REVIEW.md (library-first hybrid recommended; no exception). Google auth 22.0.0 and explicit setAccount API documented, Android API 36 promotion confirmed; artifact and device tests remain. F11 account API uncertainty narrowed, F20 behavior decision closed, F13/F28 release/empirical gates remain. P06/P08 visual sessions remain pending; no freeze authorization. Earlier §5 recommendations for confirmed items are superseded by these decisions.

## 9. Second owner follow-up — 2026-12-05
OD-02 confirmed Marco García; LICENSE and NOTICE added (O-01 satisfied on planning branch, not merged). OD-04 confirmed Firebase App Distribution with no integrated SDK for friends; setup remains. OD-07 confirmed library-first hybrid with evidence-based narrowly scoped custom effects only; exact dependency/backend and specimens remain gates. OD-03: project-only app ID requested, app.almanac.calendar proposed, alternatives documented in RELEASE_PREFLIGHT.md. Selection, availability and owner-held signing plan not confirmed. Android's November 19, 2026 global developer-verification update adds package registration and limited/full distribution checks for GitHub/Firebase too; free limited-account candidate for private testers, no purchase or setup. P06/P08 remain collaborative; no freeze or coding authorization. Earlier pending labels for OD-02/04/07 are superseded by D157–D159.

## 10. P06/P08 session 1 — owner confirmation
All seven OD decisions recorded. OD-03 confirmed app.almanac.calendar and one owner-held securely backed-up release key; O-02 setup/registration remains unperformed. D162–D164 supersede earlier Schedule art-header and expanded summary proposals: integrate art into page, subtle tint, single compact sentence, four palette families. Month/widget art unchanged. Exact placement, specimens, approved catalog and tokens remain P06/P08 work. No freeze approval or implementation authorization.

## 11. P06/P08 session 2 — owner confirmation
D165–D168 recorded: all three integrated art placements, subtle decorative texture, bold Archivo date/compact month/year, compact fully colored event cards, Month art behind full grid with contrast protection, curated creative variation. Contextual Schedule paragraph supersedes single sentence (D163), exact copy deferred. Existing widget summary treatment unchanged. Detailed UI specimens, shape/palette/artwork catalog, type/spacing tokens and explicit freeze remain open. No implementation authorization.

## 12. P06/P08 session 3 — owner confirmation
D169–D173 recorded: connected external-time timeline, minimized past dots/count reveal, expanded ongoing progress marker with concise metadata, tomorrow 2–3-event preview plus richer paragraph, adaptive Month handle/panel expansion and full-view art, stable functional card shape. Optional collapse setting considered, not finalized. Exact progress geometry, gesture arbitration, panel anchors, editor/toolbar, paragraph copy, palette/asset/token specimens and explicit freeze remain open. No implementation authorization.

## 13. P06/P08 session 4 and Haze — owner confirmation
D174–D177 recorded: aligned timeline, ongoing vertical pill/end-time emphasis strictly after halfway; auto-collapse default on/disable setting, downward reveal before paging; Month two anchors, persistent toolbar and continuous art. Haze restored as planned UI dependency for translucent overlapping surfaces, minimal stable blur preferred and accessibility/performance fallback mandatory. Exact effect tokens, version/modules, empirical compatibility, toolbar/editor specimens, paragraph copy and catalog remain open. No freeze or code authorization.

## 14. Haze latest-version and unified material review
D178–D179 confirmed owner direction. TRANSLUCENT_MATERIAL.md evaluates Haze 2.2.0, shared transparent blur style and Android 17 QPR2 native backdrop vs portable sources. Exact shared visual tokens and dependencies/empirical performance/contrast/privacy gates remain. No implementation authorization.

## 15. P06/P08 session 5
D181–D183 recorded. Icon-only persistent toolbar, top-corner settings/search, restrained tinted editor with clearer containment and inline advanced options confirmed. Group B recommended, owner preference tentative; C optional effect only. Official Material 3 Expressive research documented, proposed grouped editor awaits owner review. Exact components/geometry, remaining design specimens, copy/catalog and empirical gates open. No implementation authorization.

## 16. Session 6 and event color follow-up
D184–D186: grouped B toolbar and editor confirmed. Event detail sheet preference tentative; no final transition approval. Google modern event labels documented (EVENT_COLORS.md), narrow metadata read scope and bounded extra calls, unknown preservation and color fixtures C41–C46. Existing label display/assignment in MVP, custom definition management proposed in M4-02 pending UX approval. Real provider migration/role/conditional-write proof, design tokens/specimens and freeze open. No implementation authorized.

## 17. Session 7 confirmation
D187–D189: expandable translucent detail sheet with event-color title/tonal groups; full provider palette, custom RGB creation in M4-02 and separate calendar indicator confirmed. Expanded-swatch print reference recorded as deferred inspiration, not final picker. Settings/account, contextual paragraph, widget and catalog specimens/tokens and real provider proof remain pending. No implementation authorization.

## 18. Session 8 confirmation
D190–D191: quick translucent calendar panel, account grouping, immediate local visibility, separate Settings, calendar-set switcher at M4-09; categorized tinted Material settings, system appearance default/manual override. Contextual paragraph, widgets, exact picker/catalog/token specimens and empirical gates remain. No implementation authorization.

## 19. Session 9 and holiday follow-up
D192–D194: adaptive contextual summary, granular occasions/meetings/status and holiday calendar recognition; CONTEXTUAL_SUMMARY.md and C47–C52. Exact detail preference, thresholds and optional calendar classification remain proposals; Tasks integration deferred. Widget review, picker/catalog/token specimens and empirical gates open. No implementation authorized.

## 20. Session 10 confirmation and session 11 proposal
D195–D196 confirm widgets and time-only default, summary detail preference and manual holiday calendar classification. D197 palette/shape/artwork study is provisional. Actual rights-verified catalog, tokens, exact picker/remaining specimens, copy thresholds and runtime evidence remain open. No implementation authorization.

## 21. Session 11 confirmation and initial curation
D198–D200: actual Wada combinations and approved editorial direction; WADA_PALETTE_REVIEW.md source/license and 13 sample combinations, ARTWORK_CANDIDATES.md four museum objects marked Public Domain. No final palette order, asset acquisition, comprehensive rights clearance, contrast tests or catalog approval. Remaining P06/P08 specimens/tokens and explicit freeze open.

## 22. Session 12 confirmation and shared design-language handoff
D201–D203 confirm Wada/curation/provenance approach, SHARED_DESIGN_LANGUAGE.md portable baseline for eventual Commonplace review; no shared library or other repo mutation. Additional public-domain-labeled NGA shortlist, typography/material specimens pending. Final 13–20 assets, rights/contrast, token/geometry approval and explicit freeze remain open.

## Owner direction — device-first review (D304)

D304 (owner direction, 2026-12-07): suspend further speculative visual design sessions until a working Almanac product is running on the owner's physical Android phone. Preserve all confirmed design decisions and retain unapproved candidates, including session 42 artwork review, as deferred rather than approved or discarded. Prioritize readiness for a device-first development milestone and defer optional design refinements until hands-on feedback. This changes the review sequence, not the approved product scope, license, privacy/security/quality requirements or release gates. The owner has not explicitly authorized a freeze, merge, implementation, dependency changes, CI or live provider access in this turn; those gates remain in force. Prepare a staged execution proposal for explicit approval.
See [DEVICE_FIRST_PLAN.md](DEVICE_FIRST_PLAN.md) for a proposed staged freeze, M1 proof and early phone slice. The prior staged freeze prerequisite for fully approved P06 specimens would need explicit owner revision for this route. No freeze approved.

## Staged approval — D305
D305 (owner approval, 2026-12-07): approve staged M1 foundation development and device-first sequencing following the verified merge of planning PR #1 into main (1b8d087becfeec116a3ff2a20cab5615c6ebd2cf). The M1-01 through M1-05 work packages are authorized subject to their existing prerequisites, task briefs, dependency, security/licensing, verification and merge gates. Deferred P06/P08 artwork, typography tokens, motion refinements and widget design do not block M1. This is not a full MVP freeze or authorization for M2–M7, M3-01 production visual acceptance, real provider calls, release signing/registration, publication or paid services. Prepare a separate early functional fixture-only phone slice with explicit dependency and acceptance criteria for owner review; do not implement that slice or reorder existing M2/M3 packages until its task brief is accepted. Preserve all confirmed requirements; resume speculative visual refinement only after a meaningful working calendar runs on the owner's phone. The M1 diagnostic APK is a foundation proof, not a complete calendar. No application work or checks have been performed in this approval-recording change.
