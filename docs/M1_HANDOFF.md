# M1 development handoff — approved staged foundation

Owner approval D305; planning PR #1 merged at 1b8d087becfeec116a3ff2a20cab5615c6ebd2cf. Begin only after the approval-record PR is merged. No code or builds have yet been produced.

## First eligible work
- M1-01: inventory actual repo/toolchain and coherent candidates in TOOLCHAIN_CANDIDATE.md. Establish exact paths, supported versions, pins, licenses/transitives, maintenance/security and native compatibility; verify Google Maven auth candidate without authenticating. No unapproved dependencies. Produce a bounded task brief and reproducible build/lint commands. Check O-01 LICENSE/NOTICE on main.
- M1-02 follows accepted M1-01: minimal Android native shell and fixture-only Rust/UniFFI boundary per ARCHITECTURE.md and CORE_CONTRACTS.md; no provider traffic. arm64/x86_64, 16 KB native packaging/runtime evidence, R8, background FFI and timezone data proof as specified. Produce private debug APK for physical-phone startup verification. Record limitations, commands, exact artifact and install result; do not claim phone proof until observed.
- M1-03 follows M1-02: encrypted storage/key lifecycle; verify wrong/missing keys, encrypted files, migration, process death, backup exclusions and confirmed reset per PRIVACY_SECURITY.md.
- M1-04 follows M1-01: verification tooling and bounded CI per RULES.md and VERIFICATION.md. Local checks first, one coherent full CI where needed, no unnecessary runs or live provider calls.
- M1-05: stop and review actual evidence for M1-02/03/04. Physical schema/FFI/error contracts freeze only with accepted proof. Failed or unavailable evidence blocks dependents.

## Device-first next stage (planning only)
Draft an explicit early-slice task brief after foundation/domain prerequisites are understood: reusable native Compose/Material shell, shared date navigation, Schedule/Month and synthetic local event viewing/editing only when required domain/storage contracts exist. Isolate synthetic fixtures from production. Document temporary design-token choices using shared resources, not hardcoded values or throwaway architecture. Current M2/M3 dependencies remain binding; no silent rearrangement. Submit proposed sequencing and acceptance criteria for owner approval. A working calendar is distinct from foundation diagnostics.

## Execution rules
Read AGENTS.md, RULES.md, CONTINUE.md and relevant task specs; follow exact existing acceptance criteria. Sonnet default; Opus only for complex review. Branch/PR workflow, no direct main mutation/merge without owner approval. PR descriptions end Made by ChatGPT. Report actual checks, artifacts, risks, blockers and next task in CONTINUE.md. No new design sessions, scope expansion, real account data, credentials, live Google requests, public release or new custom framework. Device/SDK availability and actual build commands are unverified until inspected by the implementation agent. 
