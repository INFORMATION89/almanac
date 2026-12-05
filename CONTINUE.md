# Handoff — 2026-12-05 (final M0 technical planning audit)

**State:** M0 planning. No application code, prototypes, dependencies, CI, credentials or provider calls. Freeze NOT approved; owner chose continued planning (D139). All 42 implementation packages are NOT STARTED / BLOCKED. Work happens on branch `docs/m0-preplan` (PR #1); do not merge.

**Product decisions:** Blocks 01–16 confirmed (summary in docs/PREPLAN.md, log in docs/DECISIONS.md D001–D143). Block 17: continued planning.

**This session (D144–D151):** independent audit and completion of documentary P01–P05, P07, P09, P10; technical part of P08.
- Architecture: sans-I/O Rust core; native OkHttp transport; tokens never in Rust; synchronous FFI on background threads (ARCHITECTURE.md).
- Time: jiff single time authority, tzdb newest-of(bundled, system) policy, floating-mode rrule adapter; chrono-tz rejected (stale tzdb 2025b).
- Toolchain/licensing: verified candidate set and license matrix (TOOLCHAIN_CANDIDATE.md); removed Credential Manager, security-crypto, DataStore, Haze.
- Storage key lifecycle, backup-nothing decision, initial network inventory (PRIVACY_SECURITY.md).
- New specs: PLATFORM_INTEGRATIONS.md (reminders, Live Updates, widgets, directions, navigation), EDITORIAL_IDENTITY.md (catalog schema, deterministic algorithm, renditions, rights), RELEASE_PREFLIGHT.md (owner prerequisites, distribution, signing, OAuth path, evidence templates).
- Task graph revised to 42 packages with owner prerequisites O-01…O-07 (IMPLEMENTATION_PLAN.md).
- Revised freeze review with 28 audit findings, empirical gates and owner decisions (FREEZE_REVIEW.md revision 2).

**Owner follow-up:** OD-01 approved automatic in-app progress/optional ordinary notification off/eligible Track; OD-05 free Pages first; OD-06 working name/free desk search approved; clearance remains. OD-02 Marco García confirmed; LICENSE/NOTICE added. OD-04 Firebase App Distribution no SDK confirmed for friends; setup pending. OD-07 library-first hybrid confirmed, exact library/custom gap evidence pending. OD-03 confirmed app.almanac.calendar, one owner-held securely backed-up release key; key generation/registration/OAuth setup pending. November 19 Android global developer-verification announcement recorded; limited free testing account candidate up to 50 authorized devices; no registration/payment. P06/P08 session 1 confirms page-integrated Schedule art (no standalone art header), subtle tint, one compact sentence, all four aesthetic palette families; earlier banner proposals superseded. Session 2 confirms all three integrated artwork placements, subtle decorative texture, bold Archivo date/compact month-year, compact fully colored cards, Month art behind full grid with contrast protection, curated type/shape/placement variation. Contextual Schedule paragraph supersedes one sentence; exact wording later. Widget summary unchanged. Session 3 confirms external time labels/connected timeline, minimized past dots with swipe/tap count reveal, active marker expands to progress pill, concise combined end/remaining metadata, tomorrow 2–3-event preview plus richer paragraph, Month handle-driven full-page panel and full-view artwork, stable event-card shape. Optional collapse setting considered, exact gesture/marker/anchor behavior pending. D152–D173.

**Not verifiable in this environment:** Google Maven artifact resolution and UniFFI documentation/runtime proof still pending; official Google docs list play-services-auth 22.0.0, setAccount authorization and Android API 36 promotion confirmed. Recheck actual builds at M1-01.

**Next:** continue P06/P08 timeline/Month interaction specimens, toolbar and event editor with owner; paragraph copy and palette/artwork/type/shape catalog still open (DESIGN_DIRECTION.md §P06, EDITORIAL_IDENTITY.md §8). Then owner chooses staged freeze (recommended: authorize M1 + M3-01 only) or continued M0. No empirical work until explicit authorization.

## Source of truth by topic
Product: PREPLAN.md, DECISIONS.md · Design: DESIGN_DIRECTION.md, EDITORIAL_IDENTITY.md · Architecture/contracts: ARCHITECTURE.md, CORE_CONTRACTS.md · Provider auth: GOOGLE_AUTHORIZATION.md · Privacy: PRIVACY_SECURITY.md · Versions/licenses: TOOLCHAIN_CANDIDATE.md · OS integrations: PLATFORM_INTEGRATIONS.md · Tests/budgets: VERIFICATION.md · Tasks: IMPLEMENTATION_PLAN.md · Release: RELEASE_PLAN.md, RELEASE_PREFLIGHT.md · Gates/status: EXTENDED_PLANNING.md, FREEZE_REVIEW.md · Process: RULES.md, AGENTS.md, DEVELOPMENT_POLICY.md.
