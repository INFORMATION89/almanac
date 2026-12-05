# Block 17 — Final freeze review
Status: owner chose CONTINUE PLANNING on 2026-12-05; NOT APPROVED. See EXTENDED_PLANNING.md for documentary gates. Product decisions through Block 16 are recorded. This review distinguishes requirements ready for approval from unproven implementation assumptions. No code, dependency install, CI or provider calls authorized.

## Ready to freeze as product requirements
- Android 14+ native first; Rust shared core; direct Google Calendar multi-account, offline durable edits, native UI, no independently hosted server or telemetry. Desktop planning concurrent, implementation after Android 1.0.
- Schedule one-day vertical paging, Month adaptive split, shared date, approved card/toolbar/editor interactions, contextual sentence, collapse past and inline tomorrow preview. Calendar data colors independent of artwork.
- Approved editorial identity: Archivo/Roboto Flex, curated month/daily palettes and shape families, non-AI licensed art, coherent tints, supported processing, interruptible motion, reduced motion and accessible controls. Basic identity MVP, progressive refinement before release.
- MVP vs 1.0 allocation in RELEASE_PLAN; private alpha and beta; first public GitHub release at 1.0, Play evaluation separate. No reliability/scope compromise to meet arbitrary date.
- Privacy, security, provider-policy, dependency review, anti-vibe-coding and bounded CI gates. No automatic universal promoted Live Updates promise; supported fallback mandatory.
- Task graph and separate acceptance gates documented.

## Not yet validated or frozen as exact implementation
| Item | Required resolution | Gate |
|---|---|---|
| Exact toolchain/library versions and license notices | Compatible pins; actual transitive/native/font rights audit; Apache-2.0 repository license text and copyright holder confirmation | Before dependency adoption/M1-01; license text before code distribution |
| Encrypted Rust/Android storage and FFI | Build proof, key lifecycle, no plaintext fallback, versioned schema/signatures | M1-05 |
| Serverless Google auth | Owner-controlled project/signing/test accounts, verify account identity, renewal, scopes, consent and access loss | M2-04/M2-09; production verification M6-03 |
| Sync/recurrence detailed contracts | Schema/command/retry and conflict fixtures, provider semantics, side-effect recovery, cache/undo budgets | M1-05 and relevant M2 tasks before implementation |
| Visual specifics | Owner-approved specimens/tokens, initial rights-cleared art, editor controls, shape/gesture decisions | M3-01 before UI coding, final M5-03 |
| Reminders/Live Updates/widgets | Actual permission/policy, refresh and launcher constraints; safe fallback | M3-06/M4-04/M4-05 |
| Performance targets | Measure on named hardware, confirm/refine budgets without relaxing correctness | M3-07/M6-01 |
| Release readiness | Private distribution, signing, name clearance, notices, OAuth production consent, data policy and quota | Before tester sharing / M6-03 / M7 |
| Desktop | Separate platform order and UX freeze; no code in Android milestones | D-01–03, M8-01 |

## Owner review decision
Prior recommendation (not selected): **staged freeze**: approve the product requirements and milestone/task graph; authorize only M1 foundation/proof after planning PR merge and repository license clarification. This is not a claim that all exact technical or visual contracts are frozen. M1-05 is a mandatory review of concrete M2 contracts; no production integration until proof passes, and no UI implementation without M3-01 design review. Alternative: retain M0 and resolve all document-level issues before granting any coding authority. Neither route permits bypassing a gate, direct main pushes, unapproved costs, merges, production credentials or publishing. A material change returns for owner decision. Owner must explicitly authorize; merge of planning PR alone does not count.

## Current owner decision
Remain in M0. Complete document-level planning P01–P10 and prepare a revised freeze review. No proof/build or coding authorization. Empirical gates remain untested and require later explicit permission.
