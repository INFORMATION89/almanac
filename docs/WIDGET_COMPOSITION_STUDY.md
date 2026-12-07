# Widget editorial composition — session 28 proposal

2026-12-07 · M0/P06/P08 · Design only. Refines D195, D206–D211, D212–D214 and D243–D245, not new widget features. PLATFORM_INTEGRATIONS.md §4 and existing widget privacy/refresh/navigation contracts remain authoritative. Six widgets are 1.0/M4-05 scope. No widget catalog artwork, live backdrop blur, custom launcher framework, palette override or additional widget type.

## Editorial date widget
A — Type-led (recommended initial composition): dominant Archivo day numeral, weekday/month metadata, monthly accent and optionally one small compatible internal shape, with negative space. Compact formats keep the most important date elements; larger formats give the numeral and shape more breathing room.
B — Shape-led: same date identity, dominant internal monthly shape as a colored surface around the numeral; weekday and month metadata remain readable, shape never becomes an implied control. Both may be selectable when compatible with actual launcher size. Respect launcher outer clipping and preserve date readability. Editorial font support is unverified; existing fallback order applies, functional text remains accessible.

## Daily and next-event widgets
Propose content-first resizing: smallest compatible sizes show one upcoming/ongoing event with its permitted timing; larger next-event sizes add permitted metadata; daily widget adds additional complete event rows within available space and preserves approved previous/next/today controls where compatible. No artificial filler, truncated essential labels or hidden navigation. Calendar identity remains independent of monthly accent; keep native role-based functional containers. On resize, use a compatible layout of the selected widget type and composition, do not silently turn a Daily widget into a Next event widget. A compact Daily may show one row and continuation count if coverage supports it. When scope is incomplete qualify counts. Compare an automatic compatible reflow vs forcing users to choose layouts manually on every resize; recommended automatic with persistent explicit style preference and reversible fallback if the chosen composition is unavailable at the new size.

## Privacy-aware information hierarchy
Default time-only as approved D195: display generic event label, time, duration/count if permitted, but no title, occasion classification, location or other private details in pixels, semantics or cache. No new privacy exceptions for decorative graphic or color. Use existing redaction contract including hidden level and full detail by explicit choice. Avoid redundant explanatory text. No implication of free time, actual attendance or completion. Never let decorative shapes obscure functional controls.
 
## Proposed decisions
- Default editorial date composition: type-led or shape-led; preserve the other as a selectable compatible composition where feasible.
- Widget resize policy: automatically adapt content/layout within same widget type and keep explicit preference, or manual layout selection only.
- Agenda visual treatment: compact fully colored event surfaces with privacy-safe identity cues where allowed, or restrained neutral rows with permitted calendar-color accents. Both follow redaction, actual provider color contracts and contrast. At default time-only use neutral fallback wherever a color would disclose hidden calendar/occasion identity; verify against approved privacy rules rather than creating a new exception.

Illustrative specimen palette and geometry only. No exact launcher grid dimensions, typography tokens, supported size thresholds, font rendering, component availability or performance claim. Existing M4-05 verification must include redaction, resize/rotation, launcher differences, 200% text, contrast, accessibility, independent filters, stale/offline coverage and refresh accuracy. Progress and Month widget specimens follow in separate review. No code, assets, builds, CI, dependencies, freeze or implementation authorization.

## Session 28 confirmation

D246–D249 (session 28, 2026-12-07): approve typography-led default editorial date widget, with other compatible compositions selectable; automatic size-compatible adaptation within the same widget type while retaining the user's preferred composition; neutral agenda rows with permitted calendar-color accents rather than fully colored cards (widget-specific, in-app solid event cards unchanged). Preserve time-only default, redaction, independent filters, launcher bounds and truthful refresh. Owner requires an obvious route into the full Almanac calendar after opening an event from a widget; do not trap users in isolated event detail or require relaunch from launcher. Exact event-detail navigation/affordance awaits review. Owner will provide calendar-widget references; defer further widget visual composition, including progress/Month, until these are reviewed. No implementation authorization.
Next: [EXTERNAL_EVENT_ENTRY_STUDY.md](EXTERNAL_EVENT_ENTRY_STUDY.md). Progress/Month and other widget visual specimens deferred pending owner references.

## Preliminary references and translucency request

D251 (widget appearance follow-up, 2026-12-07): owner requests a widget translucency setting using Android-native blur where genuinely supported. Treat this as a capability-dependent preference, not a guaranteed effect on every Android version or launcher. Native launcher-hosted backdrop blur is preferred; when unavailable, provide contrast-safe translucent tint if readable, otherwise opaque monthly surface. No fake wallpaper capture, wallpaper permission, screenshot sampling, custom launcher, Haze dependency in RemoteViews, or hidden/system-only API. Per-widget versus global setting, default and opacity choices remain proposed. Widget reference images were supplied as preliminary ideas alongside existing standard layouts; their specific contents could not be retrieved from the current file surface and have not been characterized or copied. Further widget layout decisions remain open.

Official documentation reviewed 2026-12-07:
- https://developer.android.com/reference/android/view/Window.html — background blur operates on an app window; cannot be assumed to target a launcher-hosted widget.
- https://developer.android.com/reference/android/view/WindowManager.html — cross-window blur availability can change and requires fallback.
- https://developer.android.com/develop/ui/views/appwidgets — widgets run in the launcher host; standard RemoteViews constraints apply.
- https://developer.android.com/reference/android/widget/RemoteViews.html — no public widget backdrop-blur contract identified in the reviewed reference.
- https://developer.android.com/develop/ui/views/appwidgets/enhance — standard widget background integration, not proof of live blur support.

M4-05 gate: recheck current public Android/Glance and launcher contracts before selecting an implementation. Test blur support and loss, light/dark wallpapers, contrast, resize, privacy, performance and launcher matrix. Do not use live blur in a widget unless the supported host API provides it; distinguish transparency from actual backdrop blur. Proposed per-widget appearance setting with Solid / Translucent (use native blur when available), no unnecessary controls; owner has not yet selected exact setting scope or default. No implementation or device proof.
