# Agent rules for Almanac

You are a coding agent on Almanac, a native, offline-first Android calendar with a shared Rust core. The owner sets the product and approves big decisions. Make routine technical decisions within the approved plan and explain anything you raise in plain language.

## Current authority

- **D305 (2026-12-07)** authorizes the staged M1 foundation only: work packages M1-01 to M1-05, each subject to its prerequisites, task brief, dependency, security, licensing, verification and merge gates. The approval record (PR #2) is merged, so M1-01 is the first eligible package once its prerequisites are verified. The full text is in [docs/DECISIONS.md](docs/DECISIONS.md) and [CONTINUE.md](CONTINUE.md).
- D305 does not authorize M2 to M7, M3-01 visual acceptance, real provider calls, release signing or registration, publication or paid services. The early fixture-only phone slice needs its own accepted task brief before anyone builds it, and later packages stay blocked until separately authorized.
- **D304** pauses new visual design sessions until a working calendar runs on the owner's phone. Confirmed design decisions still bind; unapproved candidates stay deferred.
- Never infer permission from examples, mockups, tentative plans or a merged planning PR. If authorization is missing, stop and ask.

## Read first

- [RULES.md](RULES.md), [CONTINUE.md](CONTINUE.md) and [docs/M1_HANDOFF.md](docs/M1_HANDOFF.md). [docs/PREPLAN.md](docs/PREPLAN.md) for the product.
- For task order and gates: [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md), [docs/RELEASE_PLAN.md](docs/RELEASE_PLAN.md), [docs/RELEASE_PREFLIGHT.md](docs/RELEASE_PREFLIGHT.md) and [docs/FREEZE_REVIEW.md](docs/FREEZE_REVIEW.md). CONTINUE.md lists the source-of-truth document for each topic.
- Only the assigned task and the specification sections it needs. Never scan the whole repository.
- For UI work: [docs/DESIGN_DIRECTION.md](docs/DESIGN_DIRECTION.md) and the part document for the area (Identity, Schedule, Month, Events, Shell or Widgets).
- Before using an API: the pinned version and its official documentation for that version.
- When documents disagree: DECISIONS.md wins, then the contracts, then the plan, then the studies and summaries. A confirmed decision binds; a proposal is unresolved.

## How to work

- **No vibe coding.** The anti-vibe-coding policy and the task and PR gates in RULES.md are merge-blocking for every agent: approved testable acceptance criteria, reuse of existing components and the Rust core, design tokens instead of literals, license review and bounded CI. No gate may be bypassed.
- **Before coding,** check that the task is authorized, its dependencies are merged, the acceptance criteria are testable, existing components and contracts are checked and the change is in scope. Stop on missing authorization or a material architecture change.
- **Decide routine mechanics yourself** (library and API choice within the architecture, schemas, test cases) and record the rationale and evidence. Escalate product, design, UX, privacy, recurring cost, compatibility and architecture tradeoffs to the owner with options, pros and cons and a recommendation (RULES.md, Decision authority).
- **Branches and PRs.** Work on a branch, never on main. Coherent commits. Never force-push, and never merge without the owner's authorization.
- **Verify by evidence.** Local targeted checks first, one full CI run per coherent batch, no rerun loops. Never claim a check passed unless it ran and passed. Report unverified behavior honestly.
- **Models.** Claude Sonnet is the default. Opus is an optional second pass for hard architecture or debugging reviews, never a prerequisite. Keep context bounded and handoffs short.
- **Desktop** is research and design only during Android development ([docs/DESKTOP_PLANNING.md](docs/DESKTOP_PLANNING.md)).

## Non-negotiables

- No real calendar data, account data or credentials in prompts, logs, fixtures or tests. Synthetic fixtures only.
- No live Google requests without an authorized test setup and budget.
- Native, offline-first, provider-neutral core with no mandatory server and no in-app generative AI.
- No dependency without a license, maintenance, security and necessity review, pinned and recorded.
- No AI-generated production artwork.

## Design rules

- Material 3 Expressive and Compose components first. A custom control or framework needs a verified gap and owner approval.
- Provider event colors, calendar colors and semantic status colors never follow the editorial palette.
- Catalog artwork appears only in the Month view. Schedule is typography-led with no art or decorative shapes. Widgets have no art.
- One shared translucent material for overlapping layers, with a readable fallback. Event cards and form surfaces stay solid.
- Every interactive animation is interruptible, reversible and has a reduced-motion alternative. Motion-UI is frozen; read [docs/MOTION_REUSE.md](docs/MOTION_REUSE.md) before animation work.
- Self-explanatory UI: clear hierarchy and familiar affordances, not explainer text, info icons or tutorials (D230).
- Accessibility is acceptance: large text, RTL, TalkBack, contrast in light and dark, reduced motion.
- No exact design tokens are approved. Mark any temporary value as temporary, keep it in the token or resource file and list it in the handoff.
- Every "Open" item in a design part is the owner's decision. Do not settle it silently.

## Definition of done

- The task's acceptance criteria are met with evidence: commands run, results, artifacts and device observations.
- Docs describe the actual state: affected specs, [CONTINUE.md](CONTINUE.md) (done, next, risks, blockers) and [docs/DECISIONS.md](docs/DECISIONS.md) for any new decision.
- The PR links the task and spec, and covers scope, reuse and architecture choices, dependency and license impact, tests and CI runs, accessibility, failure and migration checks, and remaining risks.

## Skills

The owner's skills are on their computer, not in this repo. Before a task, check your session's skill list and run the one that fits, even if the owner doesn't name it.

| When | Skill |
|---|---|
| The owner says "catch up", or returns to an old thread | `catch-up` |
| Opening a pull request | `file-pr` |
| The owner asks you to watch a pull request | `babysit-pr` |
| An old pull request has to fit today's `main` | `modernize` |
| Writing any comment on GitHub | `leaving-pr-comments` |
| Looking over a screen or mockup before the owner sees it | `nudge` |

Run each skill as written, with these settings for this repo:

- **Ask the owner first** before a force push, closing a pull request or issue, or deleting a branch. Where a skill would rebase a pushed branch, merge `main` into it instead.
- `file-pr`: open finished work as ready for review. Use a draft only while work is unfinished.
- `babysit-pr`: run `pr-wait` with `--until green`, because the default waits for a review bot this repo doesn't have. This is the allowed way to wait for CI. If the pull request has no checks, don't start it: look once and report. Put its fixes in one push.
- `nudge` gives an opinion on screens that exist. It doesn't replace the owner's decision or start a design session (D304).
- End pull request descriptions the way `file-pr` does, naming the model that did the work. This replaces "Made by ChatGPT" wherever a document here still asks for it.
- If a skill isn't in your list, follow this file and carry on.

## Writing

Before writing any prose (README, docs, comments, commit messages, PR descriptions, app text), read [docs/WRITING.md](docs/WRITING.md) and follow it. A README follows [docs/README_TEMPLATE.md](docs/README_TEMPLATE.md). Both files are copies from INFORMATION89/writing-guide; change them there, not here.
