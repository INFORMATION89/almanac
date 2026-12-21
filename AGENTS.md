# Almanac agent instructions

Read [RULES.md](RULES.md), [CONTINUE.md](CONTINUE.md), and [docs/PREPLAN.md](docs/PREPLAN.md) first. D305 approves staged M1 foundation only. Follow docs/M1_HANDOFF.md; further visual design is paused. Treat confirmed decisions as binding and proposals as unresolved. Record changes in the decision log. Do not interpret a planning PR merge as permission to begin coding.

During implementation (only after explicit freeze approval), read the assigned task and only its relevant specification sections. Work on a branch, not main. Do not merge without owner authorization. Make coherent commits, test against acceptance criteria, update docs and handoff, disclose unverified behavior. Sign PR descriptions with "Made by ChatGPT" when authored by ChatGPT. Do not claim a test passed unless it ran successfully.

Default coding agent: Claude Sonnet. Opus is optional for difficult second-pass architecture/debugging reviews, never a default prerequisite. Prefer concise handoffs and bounded context. No real calendar data or credentials in agent prompts, logs or fixtures.

The mandatory anti-vibe-coding policy and task/PR gates in RULES.md are binding. Before implementation verify approved testable acceptance criteria, task scope, reuse opportunities and relevant contracts. Stop on missing authorization or material architectural changes. Include compliance evidence in PRs; do not bypass tests or CI requirements. These rules apply to every agent.

Owner delegates routine technical planning decisions as defined in RULES.md; record rationale and evidence, escalate material product/design/UX/privacy/cost/architecture/compatibility tradeoffs only. No implementation authorization before explicit freeze.

Read docs/IMPLEMENTATION_PLAN.md, docs/RELEASE_PLAN.md, docs/RELEASE_PREFLIGHT.md and docs/FREEZE_REVIEW.md for the task graph and gates; CONTINUE.md lists the source-of-truth document per topic. M1 is authorized under D305; begin M1-01 after the approval record is merged and prerequisites verified. Later packages remain blocked until separately authorized; no task may bypass dependencies or evidence gates. Desktop planning only during Android development.

D305 (owner approval, 2026-12-07): approve staged M1 foundation development and device-first sequencing following the verified merge of planning PR #1 into main (1b8d087becfeec116a3ff2a20cab5615c6ebd2cf). The M1-01 through M1-05 work packages are authorized subject to their existing prerequisites, task briefs, dependency, security/licensing, verification and merge gates. Deferred P06/P08 artwork, typography tokens, motion refinements and widget design do not block M1. This is not a full MVP freeze or authorization for M2–M7, M3-01 production visual acceptance, real provider calls, release signing/registration, publication or paid services. Prepare a separate early functional fixture-only phone slice with explicit dependency and acceptance criteria for owner review; do not implement that slice or reorder existing M2/M3 packages until its task brief is accepted. Preserve all confirmed requirements; resume speculative visual refinement only after a meaningful working calendar runs on the owner's phone. The M1 diagnostic APK is a foundation proof, not a complete calendar. No application work or checks have been performed in this approval-recording change.

## Writing

Before writing any prose (README, docs, comments, commit messages, PR descriptions, app text), read [docs/WRITING.md](docs/WRITING.md) and follow it. A README follows [docs/README_TEMPLATE.md](docs/README_TEMPLATE.md). Both files are copies from INFORMATION89/writing-guide; change them there, not here.
