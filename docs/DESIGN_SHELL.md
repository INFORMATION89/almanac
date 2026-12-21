# Design · Shell (navigation, settings, material, motion)

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. Exact positions, material values and motion tokens are open, and nothing here authorizes implementation or a dependency. Precedence: [DECISIONS.md](DECISIONS.md), then [TRANSLUCENT_MATERIAL.md](TRANSLUCENT_MATERIAL.md) and [MOTION_REUSE.md](MOTION_REUSE.md), then this page.

Read this before work on the toolbar, top-corner actions, the calendar panel, Settings, any translucent surface, or any animation and gesture.

## Toolbar

- One shared bottom toolbar on Schedule and Month, visible in every state including the expanded Month panel. No auto-hide (D113, D176, D181).
- Destinations and actions: Schedule, Month, Today and Add, using Material Symbols and native icons. No bespoke icon set (D113).
- Icon only, with localized accessible names, selected-state semantics and tooltips where appropriate (D181).
- Grouped composition "B": Schedule, Month and Today grouped as navigation, Add as a visually distinct primary action in the same toolbar assembly. No detached floating action button. Use Material `HorizontalFloatingToolbar` and standard icon controls where compatible (D183, D184). Composition "C" (merging during transitions) is optional motion research only (D184).
- Selection uses native expressive indicator and shape transitions (D122).

## Top-corner actions

Settings and calendar access, and search, are separate actions in the top corners (D181). Search keeps its existing release allocation.

## Calendar panel

- A quick panel in the shared translucent material, with calendars grouped by account. Toggling a calendar applies at once, keeps the selected date and recomputes the visible events and contextual facts (D190).
- It never unsubscribes, deletes data or changes reminder and widget filters, which are set separately.
- Settings and account management are separate routes with explicit actions and the existing pending-change and access safeguards. A calendar-set switcher joins the panel at M4-09, with no placeholder before then (D190).

## Settings

- Categorized pages: Accounts and calendars; Calendar preferences; Appearance; Schedule; Notifications; Widgets; Privacy and security; Storage and synchronization; About Almanac (D191).
- Restrained monthly tint and grouped native Material 3 Expressive containers.
- Appearance follows the system by default, with a manual Light or Dark override. The editorial identity stays the same in both, and there are no extra themes (D191, D097).
- Hide controls for features that are not available yet.

## Translucent material

[TRANSLUCENT_MATERIAL.md](TRANSLUCENT_MATERIAL.md) holds the binding requirements, candidates and verification. In short:

- Every app-owned overlapping layer uses one transparent-with-blur material, with Android 17's restrained backdrop blur as the visual reference: toolbar, Month panel, event detail sheet, calendar panel, menus and dialogs where appropriate (D177, D178).
- Tint and opacity resolve from context within one shared optical identity; never a different recipe per component (D207).
- Text and icons on the material stay sharp. Ordinary event cards and form surfaces stay solid (D178, D207).
- Planned stack: Haze 2.x with explicitly captured sources and a central theme style. The native API 37.2 backdrop route stays off until a separate review shows a benefit. No Glass or refraction module by default; masks, progressive blur, grain and Glass merging may be evaluated where meaningful (D179, D180). Android 14 (API 34) remains the minimum.
- Every use needs a tint, scrim or opaque fallback for contrast, low-performance devices and privacy-sensitive content.
- Haze is a planned dependency only. Adoption still needs the dependency review in [RULES.md](../RULES.md). Widgets do not use Haze ([Widgets](DESIGN_WIDGETS.md)).

## Motion and gestures

[MOTION_REUSE.md](MOTION_REUSE.md) holds the portable interaction rules and the native-first candidate map.

- Native Compose and Material 3 Expressive animation first. Motion-UI is frozen and is not a dependency; no app-local general animation framework. Extract shared code only after two real apps need it and the owner approves (D094, D205).
- Every interactive animation is interruptible, reversible and retargets from the current rendered state, keeping velocity where it is meaningful. New input is never blocked or queued behind stale transitions (D091, D119).
- Gesture-driven paging with natural resistance and settling, and explicit nested-scroll ownership (D119).
- Artwork, palette and shape transitions follow navigation and retarget when interrupted (D120).
- Shared-element detail expansion and interruptible predictive back where the platform supports it, with an accessible fallback (D122).
- Subtle native haptics for meaningful interactions and page selection, never during continuous motion, always respecting system settings (D123).
- Central motion tokens through Compose and Material APIs; respect the system animation setting and provide reduced-motion alternatives (D124).
- Check on physical devices: rapid repeated input, reversal, gesture takeover, pager boundaries, interrupted back, data updates during motion, artwork cache miss, resizing, focus, large text and reduced motion. There is no 120 FPS promise; frame-pacing budgets live in [VERIFICATION.md](VERIFICATION.md) (D124).

## Open (do not decide silently)

- Exact toolbar positions and narrow-screen adaptation; top-corner action placement.
- Material blur radius, tint, opacity and edge tokens, set from one shared visual specimen.
- Spring and duration tokens, gesture thresholds and predictive-back compatibility.

## Evidence

[TRANSLUCENT_MATERIAL.md](TRANSLUCENT_MATERIAL.md) · [MOTION_REUSE.md](MOTION_REUSE.md) · [DEPENDENCY_RESEARCH.md](DEPENDENCY_RESEARCH.md) · [TOOLCHAIN_CANDIDATE.md](TOOLCHAIN_CANDIDATE.md) · Block 10F and sessions 4 to 8 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)
