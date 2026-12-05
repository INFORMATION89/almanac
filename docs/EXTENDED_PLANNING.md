# Extended M0 planning — owner decision Block 17
2026-12-05. Owner explicitly selected continue planning, not staged freeze. No code, prototype/spike, builds, dependency installation, CI, credentials, live provider calls or publication. Earlier staged-freeze recommendation is not authorization. All 40 implementation packages remain blocked.

## Planning work packages (documentation only)
| ID | Scope | Required exit evidence | State |
|---|---|---|---|
| P01 | Domain model and API boundary | Logical record definitions, identity, time, coverage, error and command semantics; dependency-independent contract examples | Logical baseline and examples recorded; physical proof deferred |
| P02 | Synchronization and durability | Pull/push state tables, commit points, recovery, conflicts, access loss, side effects, concrete fixture catalog | Logical transition/recovery baseline recorded; operation-specific proof deferred |
| P03 | Toolchain and licensing | Source-backed compatible candidate set, feature/API availability, license matrix, native packaging plan, list of empirical gates | Partial: TOOLCHAIN_CANDIDATE.md baseline; exact Rust/native releases and Compose/Kotlin review pending |
| P04 | Google account and provider feasibility | Scope-to-feature table, OAuth project setup checklist, rate/cost model, user-visible auth and revocation states; no real test calls | Candidate scope/account/quota plan recorded in GOOGLE_AUTHORIZATION.md; provider proof deferred |
| P05 | Time and recurrence semantics | RFC/provider behavior matrix; exceptions, DST, unsupported rules, editing and recovery test vectors | Recurrence/time matrix and expanded fixtures recorded; corpus/provider proof deferred |
| P06 | MVP design specification | Owner-reviewed Schedule, Month, editor and settings specimens, type/shape/color/motion tokens, initial artwork rights and accessible states | Pending |
| P07 | Notifications, widgets and directions | API eligibility/fallback matrix, state transitions, permission and privacy behavior, launcher test plan | Pending |
| P08 | Editorial identity | Catalog schema, stable selection and fallback rules, cache/rights policy and approved initial visual specimens | Pending |
| P09 | Release preflight | Repository license/holder confirmation, name clearance plan, private distribution and signing strategy, acceptance matrix and evidence templates | Pending |
| P10 | Consistency review | Reconcile decisions, scope, task dependencies, design and technical contracts; classify documentary versus empirical gates; prepare second owner freeze review | Pending |

## Order and authority
P01/P02/P05 together first; P03/P04/P07 research may progress independently. P06/P08 need owner visual collaboration; present small representative specimens and ask only consequential questions with optional comments. P09 includes owner-specific license and distribution details. P10 depends on completed document-level gates. Do not equate research with actual runtime proof: compile/link/encryption/device/provider tests require explicit later implementation authorization. If an empirical uncertainty cannot be resolved from documentation, document the risk, evidence needed and earliest authorized gate. Owner will decide whether to authorize a staged proof after document-level review; do not repeatedly request freeze while documentary work remains.

All decisions must distinguish previously approved requirements, delegated logical choices and provisional candidates. No new feature scope or custom framework. No new paid service. Continue editing planning PR only; no merge. Update CONTINUE.md and decision log with each coherent batch.
