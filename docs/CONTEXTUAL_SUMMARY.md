# Contextual summary and event classification — Session 9
2026-12-05. D192–D194. Planning only; no private calendar/task calls or implementation.

## Presentation
Natural conversational localized EN/ES copy, default on with disable setting, adaptive generally 1–3 sentences and longer when useful. Owner asks about more detail: D196 confirms Compact/Adaptive/Detailed preference, default Adaptive. Dynamically choose useful facts, meaningful gaps and gradual introduction of tomorrow, then richer tomorrow summary alongside 2–3-event preview at end of day. Selective semantic emphasis on key counts/times/dates. No AI, fixed sentence count or arbitrary truncation.

## Classification
Google Events.eventType supports birthday, default, focusTime, fromGmail, outOfOffice, workingLocation. Preserve original types and unknown future values; classification never writes provider data.
- Birthday: use birthdayProperties.type to distinguish birthdays, self, anniversaries and other significant dates. Use authorized visible event title/name when reliable, else generic occasion. No inferred age, Contacts/People API scope or extra lookups.
- Holidays: owner supplied Notion holiday calendar screenshot as UI inspiration, not evidence of Notion's internal implementation. Use existing CalendarList subscription identity and authorized events. Google documents en.usa#holiday@group.v.calendar.google.com; known provider IDs/provenance may identify holiday calendars, pattern alone is not a guaranteed schema. Do not depend on localized calendar title alone. D196 confirms local user classification for additional holiday subscriptions (UX pending); store account/calendar-scoped preference and permit reset to automatic; never mutate the provider calendar. Use event title as occasion name; do not imply every observance is a statutory holiday or day off. No location permission, third-party feed, additional scope or per-event fetch. Verify actual IDs and availability on authorized test calendars. Honor visibility, read-only access and coverage. Exclude holidays/birthdays from ordinary timed-event count; show separately. Screenshot is reference only, not copied production asset.
- Online meetings: structured conferenceData/video entry point/hangoutLink is strong evidence; recognized valid HTTPS Zoom/Meet/Teams/Webex meeting links in location/description support cautious inference. Parse locally, validate hosts/subdomains and meeting path, never follow links or send contents externally. Attendees alone or generic location/title insufficient; ordinary event fallback when uncertain. In-person meeting only with reliable explicit information. No attendance inference.
- Focus time/out of office/working location: native types, distinguish status from timed commitment. fromGmail indicates origin not a guaranteed travel/reservation type; describe subtype only with explicit reliable information. Unknown types generic.
- Local category provenance distinguishes native/recognized calendar/metadata inference/unknown; no extra data collection or classification writes.

## Facts and copy
Use distinct visible eligible occurrences, exclude cancelled/declined, respect tentative and transparency status, separate informational occasions/all-day/timed commitments. Meeting count is subset of events, not extra events. Merge occupied intervals for gaps, clip multi-day intervals to day, respect display zone and partial/stale coverage. Never imply actual free time, attendance or completion. Proposed gap threshold >=60 min between applicable occupied intervals; tomorrow introduction when final timed event remains or last scheduled end within 2 hours. Thresholds are design proposals pending owner review. Recompute at relevant boundaries, edits, filters, sync and zone changes; no constant background polling. Use named occasions in unlocked app when visible/authorized; preserve lock/preview redaction and widget-specific filters. Do not log names/links. Widget templates independently size-adaptive.
Synthetic examples: "Tomorrow is Labor Day. You have one online meeting at 11 AM and two other events." "You have two events left today. Tomorrow is John's birthday." "That's everything scheduled for today. Tomorrow starts at 8 AM, with a two-hour gap around midday." "Your saved calendar shows one meeting tomorrow; some calendars haven't updated." Localized full templates, not English word concatenation.

## Google Tasks research — deferred
Calendar REST Events does not expose Tasks as native event type. Separate Tasks REST v1 supports lists, CRUD, completion, title/notes, hierarchy/position and scheduled date (due), not scheduled time read/write; schema lacks recurrence and scheduled duration. due is scheduled date, not necessarily deadline. Separate tasks.readonly/tasks scope; paging, hidden/completed/deleted/assigned restrictions and deletion side effects need design if approved. New Tasks MCP exposes richer scheduled date/time/deadline/recurrence fields, but user-delegated OAuth client must be designated for AI-powered agent. Do not misrepresent non-agent Almanac or use MCP as bypass. Keep existing deferral; no task data, scopes, implementation or release changes. Candidate future optional date-based read-only Tasks REST first then safe CRUD, separate identity/sync and summary clauses, never invent time or duration. Recheck official API capabilities if scope approved.
Sources:
https://developers.google.com/workspace/calendar/api/v3/reference/events
https://developers.google.com/workspace/calendar/api/guides/event-types
https://developers.google.com/workspace/calendar/api/v3/reference/calendarList
https://developers.google.com/workspace/calendar/api/v3/reference/events/list
https://developers.google.com/apps-script/reference/calendar/calendar-app
https://support.google.com/calendar/answer/13748345
https://developers.google.com/workspace/tasks/reference/rest/v1/tasks
https://developers.google.com/workspace/tasks/reference/rest/v1/tasks/list
https://developers.google.com/workspace/tasks/reference/mcp/tools_list/list_tasks
https://developers.google.com/workspace/tasks/guides/configure-mcp-server

## Fixtures (not executed)
C47 birthday/self/anniversary/custom/unknown and missing names/redaction. C48 recognized holiday subscription vs misleading name or unknown ID, user classification/reset, observance not assumed day off. C49 conference metadata and valid link vs spoofed/ordinary host/attendees-only, never fetch. C50 mixed all-day/status/overlap/tentative/declined/multi-day, correct counts/gaps. C51 selected dates, midnight, zone, filters, today/tomorrow partial coverage and redaction. C52 EN/ES pluralization/name formatting, semantic emphasis, adaptive length and visibility. M2-09 authorized provider proof, M3-05 summary and M4-05 widget gates. No tests run.

Session 10: Compact limits to the highest-priority facts; Adaptive generally 1–3 sentences and expands when useful; Detailed includes more relevant supported facts without filler. Exact template budgets and thresholds remain pending; widget text size/privacy independently bound. No fixed truncation of required incomplete-data warnings.

## Session 24 copy review proposal

See [CONTEXTUAL_COPY_STUDY.md](CONTEXTUAL_COPY_STUDY.md) for synthetic EN/ES examples across morning, midday, final-event, finished, empty, future, past and partial-coverage states; proposed tomorrow trigger, gap threshold and fact-priority review. Existing confirmed summary contracts are unchanged. No implementation or new product decision.
