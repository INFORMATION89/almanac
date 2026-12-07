# Motion reuse and portability audit

2026-12-05 · M0/P06/P08 · Planning only. No implementation, dependency pin, public API change or freeze approval. This supplements the approved D091, D094, D119–D122 motion direction and later Schedule/Month design decisions; it does not replace them.

## Active direction — 2026-12-07 (D205)

Motion-UI is frozen as a general-purpose framework ([decision / PR #37](https://github.com/INFORMATION89/Motion-UI/pull/37)); preserve its research and interaction principles as reference, not a dependency or upstream implementation queue. Almanac owns specialized interactions and uses native Compose, Material 3 Expressive and reviewed Haze facilities first. Do not add a Motion dependency, resume the framework audit, copy inherited code or propose routine Motion upstream work. Verify behavior and licensing in the app. Extract a small independent reusable solution only after at least two actual apps demonstrate the same unmet need and the owner approves the scope. Existing design/verification requirements and M0 no-implementation gate remain binding.

The candidate Motion API column below is historical reference only. The earlier upstream workflow is superseded.

## Source review

- [Solstice motion](https://github.com/INFORMATION89/Solstice/blob/main/docs/MOTION.md), [morph study](https://github.com/INFORMATION89/Solstice/blob/main/docs/MORPH_STUDY.md), [toolbar proposal](https://github.com/INFORMATION89/Solstice/blob/main/docs/TOOLBAR_MOTION_PLAN.md) and [rules](https://github.com/INFORMATION89/Solstice/blob/main/docs/RULES.md): reusable interaction requirements, not permission to copy inherited source.
- [Motion principles](https://github.com/INFORMATION89/Motion-UI/blob/main/docs/MOTION.md), [rules](https://github.com/INFORMATION89/Motion-UI/blob/main/docs/RULES.md), [Core API inventory](https://github.com/INFORMATION89/Motion-UI/blob/main/motion/README.md), [style architecture](https://github.com/INFORMATION89/Motion-UI/blob/main/docs/MOTION_UI_STYLE_ARCHITECTURE.md), [consumer adoption guide](https://github.com/INFORMATION89/Motion-UI/blob/main/docs/AI_CONSUMER_ADOPTION.md) and [handoff](https://github.com/INFORMATION89/Motion-UI/blob/main/CONTINUE.md): existing Android Compose work. The Core README describes source consumption, not a published release. Handoff records a Motion Lab toolbar prototype, not an available public toolbar API.
- Almanac has no runtime code or Motion pin at M0. This is a documentation/API-inventory review, not a source-level compatibility, licensing, CI or device-validation audit. Before adoption verify exact dependency SHA, public API, tests, license/provenance and platform/toolchain compatibility.

## Portable motion rules

1. Use standard Material 3 Expressive controls and Compose transitions, gestures, pager and nested-scroll facilities first. Use spring-driven spatial movement where physical interaction warrants it; opacity, color and blur must not overshoot. Preserve appropriate standard Material effects and explicit timed-effect exceptions. Do not impose a blanket ban on native timing curves. 
2. Use centralized semantic motion roles (control, container, content, dismiss, settle, page, effects) mapped onto platform tokens. Existing Motion tokens are reference candidates, not approved numeric values. No per-screen spring constants, arbitrary delays or duplicated physics. Choreograph gesture-driven parts from a shared progress rather than competing curves.
3. Direct manipulation follows the finger. Catch ongoing movement at its current rendered position; preserve meaningful velocity on release/retargeting, choose appropriate anchors, and use restrained resistance at boundaries. Cancel obsolete work so the latest user intent wins. Keep unrelated input responsive.
4. When a control truly becomes a surface, retain the source relationship, return to it where available, and maintain coherent material, bounds and shape. Do not force a morph on unrelated content. Choreograph readable text/icons and interior content with the container, avoiding squashed or double-readable text. Keep fallback behavior for unavailable anchors and reduced motion.
5. Explicitly assign gesture/state ownership; no competing drag handlers or animation completion gates. Keep navigation/domain state separate from visual progress. Preserve accessibility semantics, alternate tap actions, focus, RTL, large text and reduced-motion preferences; reduce decorative travel/overshoot/blur without removing meaning or direct manipulation.
6. Keep animation reads in layout/draw where practical; avoid broad per-frame recomposition and gratuitous ambient animation. Haptics use approved semantic native feedback only, respecting settings and never replacing visual/semantic feedback.
7. Behavior, style and application configuration are independent. Almanac owns editorial identity, artwork/palette selection, calendar colors, schedule semantics and navigation policy. Specialized mechanics stay app-owned unless a separately approved extraction meets the active direction. Android APIs are not presumed portable to desktop/iOS.

## Candidate map (no new API or dependency approved)

| Almanac interaction | Native first | Existing Motion reference / possible fallback | Ownership |
|---|---|---|---|
| Vertical day/month paging and settle | VerticalPager, nested scroll, native fling/animation | pageSpringFling, springToPage, PageOvershoot, MotionPhysics | Calendar day/month selection app-owned; only verified generic gap upstream |
| Collapsible Schedule header, past-event reveal, Month two-anchor panel | nested scroll, layout/visibility animation, anchoredDraggable where compatible | MotionValue, motionDrag, MotionPhysics; changing rest points and velocity handoff | App owns gesture priority, content and anchor policy; generic mechanics Core candidates |
| Event card to expandable detail, reversible back | shared bounds/elements, native predictive back, supported sheet APIs | MorphHost, morphAnchor, Morph, MorphStyle, morphFrom, reveal/handOff | App owns event detail and material; generic morph behavior Core candidate |
| Toolbar, selected date and progress marker shape changes | Material controls, shared progress, Compose shape/animation APIs | MotionSpring / Motion tokens; Motion Lab toolbar study only | Material toolbar first; optional future reusable toolbar only after public contract |
| Artwork/palette transitions and end-of-day/tomorrow reveal | Compose transition/AnimatedContent, non-bouncing effects, stable keys | Content/reveal principles, not calendar-specific APIs | Almanac editorial and time-driven logic; not upstream |
| Reduced motion, press feedback and blur | Native system motion settings, Material feedback and approved Haze plan | rememberReducedMotion, semantic Haptic, edgeBlur only if needed | Native first; blur not required for essential interaction |

The Solstice moon dial, weather windows, custom toolbar bud, weather-specific motion and inherited source are not transferred into Almanac. Solstice behavior studies may inform general interaction contracts. Any actual code reuse requires verified origin and compatible licensing; no inherited Breezy implementation or consumer assets may be copied into Motion.

## Later implementation and reuse

After explicit freeze/implementation authorization, evaluate native APIs at actual Almanac call sites, measure behavior, and document a narrowly scoped application-owned implementation only where maintained libraries fall short. Motion Lab and existing source are reference material; no framework migration, dependency or upstream work is required. Any later extraction follows D205. Commonplace may reuse portable behavior rules subject to native platform mapping and its own review.

## Verification gates

Before accepting an interaction: rapid taps/retargeting, reversal while opening/closing, drag takeover during settle, momentum handoff, nested scrolling at boundaries, header/panel/pager arbitration (history reveal before previous-day paging), interrupted back, source removed or resized, event updates during motion, day rollover without stealing focus, reduced motion, TalkBack/focus, text scaling/RTL, and frame pacing/performance on real Android devices. Verify the existing agreed interaction behavior rather than introduce new visual effects. Use focused tests and one coherent CI batch later; exact tokens, performance budgets, dependencies and device results are pending. No code or tests run at M0.

## Event color picker motion (D231)

Native Material carousel and Compose anchored expansion/shared-bounds candidates; no Motion-UI dependency. See EVENT_COLOR_PICKER_STUDY.md for gesture ownership, visible swatch identity continuity, interruption, limitations and later verification. No implementation authorized.

D232 (session 23 clarification, 2026-12-07): owner supplies a carousel reference with rounded adjacent cards and clarifies that the only mandatory visual requirement at this stage is consistent swatch size. Keep color swatches equal in size; do not enlarge the selected swatch or assign different sizes according to carousel position. This supersedes D231's earlier size-hierarchy/expanded-swatch proposals. Preserve existing color identity, selection and accessibility contracts. Cover Flow-inspired motion, downward expansion into a grid, handle, exact geometry and transition treatment are exploration directions, not frozen implementation requirements; revisit later with owner. No text-heavy explanation, no copied reference asset, no code or implementation authorization.

## Schedule header collapse (D240–D242)

D240–D242 (session 26, 2026-12-07): confirm A, the compact pinned editorial date strip on Schedule scroll, with contracted Archivo day numeral and adjacent weekday/month/year. Contextual paragraph scrolls away with expanded content; no abbreviated duplicate summary. Restore the full editorial header at the top; preserve date identity, existing actions, coverage/error information, focus and scroll position, daily paging and past-event reveal. Retain restrained daily Archivo width/weight variation in compact state within stable measured bounds, with accessible reflow. Use native scroll/motion and shared translucent material only for overlapping layers, with contrast-safe fallback. Exact font metrics, scroll thresholds, geometry, animation and physical validation remain pending. No implementation authorization.
Native-first, interruption-safe scroll-linked transition; do not introduce a general motion framework. No implementation.
