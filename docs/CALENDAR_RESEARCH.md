# Calendar client research — 2026-12-04

Status: owner reviewed; selected additions approved for 1.0, others deferred as marked. Research based on published product documentation, store listings and independent comparisons; not hands-on benchmarks or a global ratings ranking.

## Reference applications
- [Fantastical](https://flexibits.com/fantastical) and [iOS listing](https://apps.apple.com/us/app/fantastical-calendar/id718043190): calendar sets, templates, natural-language input, consolidated duplicates, favorite time zones, travel alerts, weather, scheduling proposals.
- [BusyCal iOS](https://apps.apple.com/us/app/busycal-calendar-tasks/id1035689743) and [Mac](https://apps.apple.com/us/app/busycal-calendar-reminders/id1173663647): saved groups, metadata, join actions, travel time, localization, free/busy, native integrations.
- [Timepage](https://apps.apple.com/us/app/timepage-calendar-planner/id989178902?platform=mac): condensed secondary calendars, timeline, heatmap, day/event weather, one-tap conference links.
- [Notion Calendar](https://www.notion.com/product/calendar): desktop keyboard commands, time zones, availability sharing, linked context. Study desktop later, not replicate architecture.
- [aCalendar](https://play.google.com/store/apps/details?hl=en_US&id=org.withouthat.acalendar): Android widgets, profiles, sharing ICS. [Business Calendar 2](https://play.google.com/store/apps/details?gl=us&hl=en&id=com.appgenix.bizcal): rich widgets, move/copy workflows. Both use Android calendar backend; not a reason to reverse the direct Google API decision.
- [TimeTree](https://play.google.com/store/apps/details?gl=US&hl=en_US&id=works.jubilee.timetree): shared-calendar workflows; avoid building a competing chat or cloud service.
- Independent comparisons: [Zapier Android](https://zapier.com/blog/best-android-calendar-apps/), [Zapier iPhone](https://zapier.com/blog/best-iphone-calendar-apps/). [US Play snapshot Nov 27](https://phemeresearch.com/keywords/android/calendar?sort=ratingCount): Business Calendar 2 4.5/274.8K ratings, aCalendar 4.3/100.8K. Ratings fluctuate by region/device. [Community widget example](https://www.reddit.com/r/androidapps/comments/1uh2sjm/looking_for_a_calendar_app_with_a_widget/) and [natural-language example](https://www.reddit.com/r/todoist/comments/1qupbtk/calendar_app_with_natural_language_input_like/): anecdotal, not representative.

## Candidate additions — owner disposition
| Feature | Allocation | Implementation/validation notes |
|---|---|---|
| Manual named calendar sets | 1.0 | Local visibility presets, no geofencing; account-safe IDs; widget/filter interactions specified later. |
| Event templates | 1.0 | Local reusable fields; do not copy stale conferencing credentials, event identifiers or implicitly send invitations. |
| One-tap join | 1.0 | Use existing validated meeting URLs and platform handlers; no additional conferencing provider integration. |
| Duplicate display consolidation | 1.0 (approved) | Non-destructive; use provider identity evidence, including iCalUID and occurrence identity, not title/time alone; preserve account-specific copies and explicit edit target; never suppress uncertain matches. |
| Condensed secondary calendars | 1.0 design phase (approved) | Optional per-calendar density; preserve accessibility and details. |
| ICS event sharing | 1.0 (approved) | Standard library, privacy preview, omit private fields by default as appropriate; no independent local calendar provider. |
| Month heatmap | 1.0 / M4-09 (approved) | D217–D219: intensity-only default at delivery, dots-only and both modes selectable; union busy time, Wada-derived tonal scale, accessible legend; thresholds and exact presentation pending. |
| Favorite time zones | Deferred | Reuse timezone library; preserve event timezone and calendar day boundaries. |
| Daily briefing | Deferred | Optional local summary, no AI, separate from Solstice weather; notification timing/privacy in Block 09. |
| Natural language entry | 1.0 (approved; supersedes earlier deferral) | Research deterministic maintained English/Spanish parsers, confirmation preview; no cloud LLM. |
| Event weather and travel estimates | Post-1.0 | Weather via optional Solstice/Meridian, Open-Meteo fallback per approved direction; route estimates need provider coverage, consent, pricing and API review. Directions handoff remains first-release plan. |
| Keyboard shortcuts | Desktop | Later native design freeze. |
| Availability sharing | Future | Local copy/share text may use cached data or Google free/busy; no public booking backend without new scope decision. |

Provider references: [Google Events](https://developers.google.com/workspace/calendar/api/v3/reference/events), [Freebusy](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query), [Events import](https://developers.google.com/workspace/calendar/api/v3/reference/events/import) (conference reuse warning). Validate actual provider capabilities and permission constraints before specification.

## Avoid
Mandatory accounts beyond calendar provider, custom booking servers, automatic AI scheduling, chat/task system duplication, excessive view modes or configuration, custom routing infrastructure. Maintain two main views and offline-first design. User comments and store descriptions are hypotheses for usability tests, not verified performance claims. Freeze detailed acceptance criteria before implementation; no code or dependency pins during M0.

## Month intensity reference follow-up (2026-12-07)
Owner requests color intensity for busy dates. See MONTH_EVENT_DENSITY_STUDY.md for official Timepage, BusyCal and Fantastical findings, candidate hybrid with dots and union busy-time scoring; no additional feature or implementation authorization.

Session 18 confirms D217–D219 (2026-12-07, session 18): measure Month intensity by union of occupied scheduled time, not event count; default to Intensity only once the heatmap feature is delivered, with local persistent selection of Intensity, Calendar dots, or Both. Curated tonal variations of each monthly Wada-derived palette, separate light/dark roles, no permanent traffic-light gradient. Preserve independent today outline, selected-date fill, provider event colors in day detail, accessible busy duration and coverage semantics, and Month-only artwork. Exact band boundaries, selected-date heat placement, dot identity/overflow and legend layout remain under review. Existing M4-09/1.0 allocation retained; MVP colored-dot display before heatmap delivery, no premature settings. No implementation authorization.
