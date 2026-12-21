# Design direction

**Status:** Hub for Almanac's design documents, reorganized 2026-12-21 from the chronological session log (now [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)). It records confirmed design direction and where the evidence lives; it does not authorize implementation. D305 authorizes the M1 foundation only, and D304 pauses new visual design sessions until a working calendar runs on the owner's phone.

Older documents that cite "DESIGN_DIRECTION.md" or "DESIGN_DIRECTION.md §P06" mean the session log, which is now [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md).

## How to use these documents

- Before UI work, read this page and the part document for the area you are touching. Read a study only when the part sends you there.
- Precedence: [DECISIONS.md](DECISIONS.md) wins, then the contracts ([CORE_CONTRACTS.md](CORE_CONTRACTS.md), [EVENT_COLORS.md](EVENT_COLORS.md), [CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md), [PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md), [TRANSLUCENT_MATERIAL.md](TRANSLUCENT_MATERIAL.md)), then the studies, then the part summaries. A proposal or a retained candidate is never a requirement.
- Every "Open" list names choices nobody has made yet. Do not decide them silently; bring them to the owner with options and a recommendation.
- When a new design decision is confirmed, record it in DECISIONS.md, then update the part document. Add the session itself to DESIGN_SESSIONS.md only if it needs a narrative.

## Parts

| Part | Read before work on | Detailed evidence |
|---|---|---|
| [Identity](DESIGN_IDENTITY.md) | Color roles, typography, spacing, shapes, artwork, the monthly and daily editorial recipe | [EDITORIAL_IDENTITY.md](EDITORIAL_IDENTITY.md), palette, shape, pairing and artwork studies |
| [Schedule](DESIGN_SCHEDULE.md) | The day view: date header, contextual paragraph, timeline, event cards, past events, end of day | [CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md), [SCHEDULE_HEADER_STUDY.md](SCHEDULE_HEADER_STUDY.md), [CONTEXTUAL_COPY_STUDY.md](CONTEXTUAL_COPY_STUDY.md) |
| [Month](DESIGN_MONTH.md) | Month grid, date indicators, dots and intensity, selected-day panel, Month artwork | The eight `MONTH_*` and `SELECTED_DAY_TIME_STUDY.md` studies |
| [Events](DESIGN_EVENTS.md) | Event detail, the editor, event colors and the color picker, opening an event from outside the app | [EVENT_COLORS.md](EVENT_COLORS.md), [EVENT_COLOR_PICKER_STUDY.md](EVENT_COLOR_PICKER_STUDY.md), [EXTERNAL_EVENT_ENTRY_STUDY.md](EXTERNAL_EVENT_ENTRY_STUDY.md) |
| [Shell](DESIGN_SHELL.md) | Toolbar, top-corner actions, calendar panel, Settings, translucent material, motion and gestures | [TRANSLUCENT_MATERIAL.md](TRANSLUCENT_MATERIAL.md), [MOTION_REUSE.md](MOTION_REUSE.md) |
| [Widgets](DESIGN_WIDGETS.md) | The six home-screen widget families and their configuration | [PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md) §4 and the `*_WIDGET_*` studies |
| [Desktop](DESKTOP_PLANNING.md) | Windows and macOS planning (research only during Android development) | [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) D-01 to D-03 |

## Principles

These come from confirmed decisions and apply to every part. A later confirmed decision can change one; nothing else may.

1. **Native first.** Jetpack Compose with Material 3 Expressive components, standard shape, spacing, accessibility and interaction. A custom control or framework needs a verified gap and owner approval (D094, D205, RULES.md).
2. **Content and data colors keep their meaning.** Calendar and event colors from the provider, local calendar overrides and semantic error or status colors stay independent of the editorial palette (D105, D212–D214).
3. **Editorial and functional are separate layers.** Editorial elements (date display, month identity, art, widget compositions) may vary by month and day. Functional elements (controls, spacing, event cards, touch targets, positions) stay stable (D207, D237).
4. **Art only where approved.** Catalog artwork appears in the Month view only for now. Schedule and widgets use palette, typography and native shapes without art (D209–D211). No AI-generated production art (RULES.md).
5. **One translucent material.** Every app-owned overlapping layer uses the same transparent-with-blur material with a readable fallback. Ordinary event cards stay solid (D178, D207).
6. **Motion explains and never blocks.** Interruptible, reversible, retargetable native motion with a reduced-motion alternative (D091, D119–D122, D205).
7. **Self-explanatory interfaces.** Clear hierarchy and familiar affordances instead of explainer text, info buttons or tutorials. Keep accessible names and the necessary error, privacy and coverage messages (D230).
8. **Honest data.** Show scheduled time, not attendance or completion. Qualify partial or stale coverage and never invent counts (D117, D172, D233).
9. **Accessibility is acceptance.** Large text reflow, RTL, localized dates, TalkBack semantics, contrast in light and dark, and reduced motion on every surface.
10. **Tokens, not literals.** Colors, type, shape, spacing and motion values live in central tokens and resources. No exact numeric token is approved yet (RULES.md anti-vibe-coding rule 2).

## Where the research lives

| Question | Source |
|---|---|
| What did we decide? | [DECISIONS.md](DECISIONS.md), always |
| What is being built next? | [CONTINUE.md](../CONTINUE.md), [M1_HANDOFF.md](M1_HANDOFF.md), [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md) |
| What should it look and feel like? | This page and the part documents |
| How did a decision come about? | [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md), then the study the session names |
| Which rules carry over to Commonplace? | [SHARED_DESIGN_LANGUAGE.md](SHARED_DESIGN_LANGUAGE.md) |
| Early research and references | [VISUAL_RESEARCH.md](VISUAL_RESEARCH.md), [CALENDAR_RESEARCH.md](CALENDAR_RESEARCH.md), [DEPENDENCY_RESEARCH.md](DEPENDENCY_RESEARCH.md) |
| What the owner has to approve before freeze | [FREEZE_REVIEW.md](FREEZE_REVIEW.md) |

## Paused and deferred

D304 suspends speculative visual sessions until Almanac runs on the owner's phone. Unapproved candidates stay deferred, not rejected. The next deferred items are the real artwork review ([MONTH_ARTWORK_REFERENCE_STUDY.md](MONTH_ARTWORK_REFERENCE_STUDY.md)), exact tokens for color, type, shape, spacing, material and motion, and the open items listed in each part. Visual refinement resumes from real screenshots and device feedback.
