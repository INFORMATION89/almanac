# Almanac agent instructions

Read [RULES.md](RULES.md), [CONTINUE.md](CONTINUE.md), and [docs/PREPLAN.md](docs/PREPLAN.md) first. M0 planning is active; no implementation is authorized. Treat confirmed decisions as binding and proposals as unresolved. Record changes in the decision log. Do not interpret a planning PR merge as permission to begin coding.

During implementation (only after explicit freeze approval), read the assigned task and only its relevant specification sections. Work on a branch, not main. Do not merge without owner authorization. Make coherent commits, test against acceptance criteria, update docs and handoff, disclose unverified behavior. Sign PR descriptions with "Made by ChatGPT" when authored by ChatGPT. Do not claim a test passed unless it ran successfully.

Default coding agent: Claude Sonnet. Opus is optional for difficult second-pass architecture/debugging reviews, never a default prerequisite. Prefer concise handoffs and bounded context. No real calendar data or credentials in agent prompts, logs or fixtures.

The mandatory anti-vibe-coding policy and task/PR gates in RULES.md are binding. Before implementation verify approved testable acceptance criteria, task scope, reuse opportunities and relevant contracts. Stop on missing authorization or material architectural changes. Include compliance evidence in PRs; do not bypass tests or CI requirements. These rules apply to every agent.

Owner delegates routine technical planning decisions as defined in RULES.md; record rationale and evidence, escalate material product/design/UX/privacy/cost/architecture/compatibility tradeoffs only. No implementation authorization before explicit freeze.

Read docs/IMPLEMENTATION_PLAN.md, docs/RELEASE_PLAN.md, docs/RELEASE_PREFLIGHT.md and docs/FREEZE_REVIEW.md for the task graph and gates; CONTINUE.md lists the source-of-truth document per topic. All implementation tasks remain blocked until explicit owner authorization and merged approved baseline; no task may bypass its dependencies or evidence gates. Desktop planning only during Android development.
