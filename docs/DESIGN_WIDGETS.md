# Design · Widgets

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. Widgets are 1.0 scope (M4-05). Retained candidates are not final layouts, sizes and native feasibility are unverified, and nothing here authorizes implementation. Precedence: [DECISIONS.md](DECISIONS.md), then [PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md) §4 and [CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md), then the studies, then this page.

Read this before work on any home-screen widget or the widget configuration flow.

## Rules for every widget

- **Six families:** Editorial date, Next event, Daily schedule, Month, Contextual paragraph and Progress. No new widget type without owner approval (D195).
- **Identity:** the shared monthly editorial identity with expressive compositions and internal shapes inside the launcher-owned outer bounds. No artwork on widgets for now (D195, D210, D243).
- **Color source:** the curated Wada palette by default, or Material You dynamic color per widget. Event and calendar colors keep their own meaning (D253).
- **Background:** Solid by default. An optional Translucent setting uses launcher-native blur only where the platform truly supports it, then a readable translucent tint, then an opaque monthly surface. No wallpaper capture, extra permission, screenshot sampling or Haze (D251, D281–D284).
- **Privacy:** time-only by default, with per-widget redaction and calendar filters that are independent of the app (D195).
- **Refresh:** use the refresh mechanisms Android supports. Never show stale data or a stale clock as live; show an "as of" or coarser value instead. No background polling or continuous service (D118).
- **Resizing:** adapt within the same widget type and keep the user's chosen composition. Never stretch a square composition, change the widget type or drop the chosen style (D247, D257).
- **Agenda rows:** neutral rows with calendar-color accents, not the fully colored cards of the app (D248).
- **Overflow:** complete visible rows plus `+N` when the count is known. Qualify incomplete coverage and never invent counts (D258–D260).
- **Opening an event:** detail first, with a calendar icon into full Schedule on that date ([Events](DESIGN_EVENTS.md), D249–D252).
- **No permanent explainers:** no default legends or explanatory prose; keep essential labels, accessible descriptions and conditional coverage notes (D230, D269–D272).

## Families

| Family | Compositions | Default | Notes |
|---|---|---|---|
| Editorial date | A Editorial poster, C Graphic editorial, D Minimal date | A (typography-led) | Square only. Fixed typography per composition and a two-digit day numeral 01 to 31 (D246, D254–D257). |
| Daily schedule | S1 Standard agenda, S2 Split/modular agenda, S3 Two-column agenda | Provisional | S2's secondary region offers S2a Contextual overview (no visible heading), S2b Month overview (date taps update the widget's own agenda only) or S2c World clocks. Compact selected-day context, no large date block (D258–D268). |
| Next event | N1 Event-led, N2 Countdown-led, N3 Split layout | Provisional | Retained for refinement (D258–D260). |
| Month | M1 Classic calendar, M2 Month and selected-day agenda, M3 Month intensity | M1 | M1 and M3 date taps open that day in Almanac; M2 selects locally. Optional calendar-color dots on M1 and M2. M3 depends on the shared occupied-time calculation (M4-09) (D269–D272). |
| Contextual paragraph | C1 Editorial paragraph, C2 Expressive paragraph, C3 Editorial split | C1 | Date folded naturally into the paragraph. Density follows the widget's bounds, with no separate setting. C3 adds next-event timing when supported (D277–D280). |
| Progress | P1 Typographic countdown, P2 Linear progress, P3 Matrix progress | P3 | Remaining scheduled duration first, remaining percentage second and labeled. Moves automatically between ongoing, next and finished-day states. A finished day shows tomorrow's next event and a known count of additional events (D116, D273–D276). |

### World clocks (S2c)

Analog or digital appearance, chosen by the user. An analog module can also show the digital time as another compact line, left-aligned under the UTC offset in the metadata column, without changing the clock's size. All clocks use the current time and the selected IANA zone, handle DST and day rollover, and are capability-gated. No location permission, polling, new provider or standalone clock widget (D264–D272).

## Configuration

- Two steps: choose a compatible primary layout, then customize content and appearance with a preview. Choices persist across steps as a draft, commit only on Add or Save, and Cancel changes nothing. Appearance is set per widget; there are no app-wide widget defaults (D281–D284).
- **Layout gallery:** a horizontal Cover Flow-inspired carousel. The settled center preview becomes the draft layout. Finite, no looping, only the focused composition's name visible, no arrows, dots or select buttons; accessible scroll and selection actions remain. Never commit on browsing. Previews keep their real aspect ratio. F1 Layered Cover Flow is preferred and F3 Equal footprint is the alternative (D285–D293).
- The step-two preview scrolls with the settings (D285–D289).
- **Editing an existing widget** opens customization directly with a Change layout action, in the same draft transaction (D285–D289).
- **Management:** native launcher reconfiguration where available, plus an in-app list of compact thumbnail rows naming family and composition only, with no nicknames or event content (D284, D285–D289).

## Open (do not decide silently)

- Daily schedule and Next event defaults, default S2 module, clock count and the digital-time default.
- Carousel F1 or F3, depth and perspective; configuration control placement.
- Sizes, layout dimensions, font metrics, matrix cell quantization and launcher rendering for every family.
- Global versus per-widget defaults for the background and color source.

## Evidence

[PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md) §4 · [WIDGET_COMPOSITION_STUDY.md](WIDGET_COMPOSITION_STUDY.md) · [EDITORIAL_DATE_WIDGET_STUDY.md](EDITORIAL_DATE_WIDGET_STUDY.md) · [DAILY_NEXT_EVENT_WIDGET_STUDY.md](DAILY_NEXT_EVENT_WIDGET_STUDY.md) · [MONTH_WIDGET_STUDY.md](MONTH_WIDGET_STUDY.md) · [CONTEXTUAL_WIDGET_STUDY.md](CONTEXTUAL_WIDGET_STUDY.md) · [PROGRESS_WIDGET_STUDY.md](PROGRESS_WIDGET_STUDY.md) · [WIDGET_CONFIGURATION_STUDY.md](WIDGET_CONFIGURATION_STUDY.md) · [WIDGET_CAROUSEL_STUDY.md](WIDGET_CAROUSEL_STUDY.md) · sessions 10 and 28 to 38 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)
