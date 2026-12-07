# Contextual paragraph specimens — session 24 proposal

2026-12-07 · M0 / P06. Design only; synthetic calendar facts. D168, D192–D196, D206, D215 and D230 remain binding. No new data collection, implementation or feature scope. Schedule uses the dominant day numeral, adjacent date metadata, and a Roboto Flex contextual paragraph with selective same-family emphasis; no artwork, separate summary heading, badge, card or routine info button. Preserve Compact/Adaptive/Detailed (Adaptive default), EN/ES, deterministic templates and disable setting. Avoid repeated information already obvious in the visible timeline when a more useful supported fact fits.

## Proposed voice and fact priority

Plain, natural and informative, without greeting every day, generic motivational copy, AI claims, or implying actual attendance/free time/completion. Prefer direct time-relative scheduling facts; occasional names only when authorized and classification supports them. Use correct local date and time labels. State coverage limitations when relevant even if Compact is selected.

| Synthetic state | Adaptive English candidate | Adaptive Spanish candidate |
|---|---|---|
| Morning, three timed events, first at 9, long gap 10–13 | You have **3 events** today, starting at **9 AM**. There’s a three-hour gap in your schedule after 10. | Hoy tienes **3 eventos**. El primero empieza a las **9:00**. Hay un hueco de tres horas en tu agenda a partir de las 10:00. |
| Midday, two remaining timed events, next at 14, reliable online meeting metadata | You have **2 events left** today. Your next is an online meeting at **2 PM**. | Te quedan **2 eventos** hoy. El siguiente es una reunión en línea a las **14:00**. |
| Final timed event remaining at 16; tomorrow has three timed events starting at 8 | Your last event today starts at **4 PM**. Tomorrow you have **3 events**, starting at 8 AM. | Tu último evento de hoy empieza a las **16:00**. Mañana tienes **3 eventos**, a partir de las 8:00. |
| Last scheduled timed commitment ended; tomorrow has three events, first 8, last ends 15, gap 11–13 | There are no more timed events today. Tomorrow you have **3 events**, from **8 AM to 3 PM**, with a two-hour gap around midday. | Ya no tienes más eventos con horario hoy. Mañana tienes **3 eventos**, de **8:00 a 15:00**, con un hueco de dos horas al mediodía. |
| Known empty selected day, no informational occasions | You have nothing scheduled today. | No tienes nada programado para hoy. |
| Future selected day, two events and a reliably classified observance | Friday marks [authorized occasion name]. You have **2 events**, starting at **10 AM**. | El viernes se conmemora [nombre autorizado]. Tienes **2 eventos**, a partir de las **10:00**. |
| Past selected day | You had **3 events scheduled** that day, from 9 AM to 5 PM. | Ese día tenías **3 eventos programados**, de 9:00 a 17:00. |
| Incomplete data, one cached event tomorrow | Your saved calendar shows **one event** tomorrow. Some calendars haven’t updated. | Tu calendario guardado muestra **un evento** mañana. Algunos calendarios no se han actualizado. |

Examples are full localized sentence candidates, not frozen strings. Honor user 12/24-hour preference in either language. The empty claim requires complete known visible-calendar coverage. If blocking all-day commitments remain, avoid generic finished-day claims; distinguish timed events from all-day/status items. Past tense refers to scheduled events, not attendance.

## Open owner choices

1. Tomorrow introduction: retain proposed final-timed-event-remaining OR last scheduled timed end within two hours (recommended); alternatively final event ended only. When tomorrow coverage is unknown, qualify or omit unsupported facts. On finished-day preview, prioritize tomorrow rather than repeat a full current-day summary. Do not switch the selected date.
2. Meaningful gaps: propose >=60 min strictly between applicable occupied intervals, choose one most useful gap in Adaptive, more in Detailed only when useful. Alternative >=120 min. No claim of personal availability, and do not suggest free time when coverage is incomplete. Free informational events do not occupy time. No day-edge gap counted as a between-event gap.
3. Paragraph density: recommend next-action-first wording with selective emphasis and additional supported context only when useful; alternate editorial fact-rich wording that includes a broader daily span and occasion detail earlier. Compact/Adaptive/Detailed remain user-configurable; avoid arbitrary fixed text length and never drop essential coverage warnings.
 
No permanent new labels or info icons. Exact templates, pluralization, missing/unknown event data, date/zone rollover, accessibility and typography remain review/verification gates; C47–C52 retained. No tests run.

## Session 24 confirmation and style comparison

D233–D235 (session 24, 2026-12-07): introduce tomorrow facts when only the final eligible timed event remains or the last scheduled timed end is within the next two hours. At finished-day state prioritize tomorrow, without changing selected date. Meaningful gaps are at least 60 elapsed minutes between merged occupied intervals, not day-edge gaps. Respect visibility, availability, coverage and civil-day/zone semantics. Owner selects upcoming commitments first with additional context when useful, and requests a side-by-side comparison with the richer editorial overview; this selection stands unless owner revises it. No colons or semicolons as sentence punctuation in generated paragraph templates; prefer natural sentences. Preserve locale/user clock formatting (e.g. 14:00) and literal authorized names rather than stripping their punctuation; this is a formatting interpretation, not a change to the time preference. Compact/Adaptive/Detailed remain unchanged. No implementation authorization.

Same synthetic facts for both options. Today is Monday at 11 AM; one timed event ended at 10 AM; two remain, an online meeting 2–3 PM and studio review 4–5 PM. There is a four-hour gap between 10 AM and 2 PM and a one-hour gap between the two remaining events. Today is also Maya's birthday (authorized visible occasion). Complete visible-calendar coverage. No claim about personal availability.

**A — Upcoming commitments first (superseded)**
- EN: You have **2 events left** today. Your next is an online meeting at **2 PM**. It's also Maya's birthday.
- ES: Te quedan **2 eventos** hoy. El siguiente es una reunión en línea a las **2 de la tarde**. También es el cumpleaños de Maya.

**B — Richer editorial overview (owner selected)**
- EN: It's Maya's birthday today. You have **3 scheduled events**, spanning 9 AM to 5 PM. Two remain, with a **one-hour gap** between your afternoon commitments.
- ES: Hoy es el cumpleaños de Maya. Tienes **3 eventos programados**, de 9 de la mañana a 5 de la tarde. Te quedan dos, con **una hora de intervalo** entre los eventos de la tarde.

Both use the same supported facts and can adapt to detail preference. A prioritizes the next commitment and B gives a wider view of the day. No mandatory extra clause, greeting or standalone summary card. Examples are proposed localized wording, not frozen strings. Clarification: the ended morning event began at 9 AM. The current schedule gap is not described as guaranteed availability. Preserve actual user clock preferences when rendering. The owner may revise the selected emphasis after this comparison. Next visual review after feedback: remaining typography/spacing/shape specimens, without assuming artwork or picker motion approval.

## Owner revision

D236 (session 24 follow-up, 2026-12-07): owner changes contextual paragraph direction to B, the richer editorial overview, superseding D235's upcoming-commitments-first ordering only. Compose a natural localized overview of relevant occasions, overall scheduled span/count, remaining commitments and meaningful gaps as supported and useful; vary the lead according to the day state, not a fixed birthday-first formula. Next-event timing can still be included when useful. Adaptive remains default; Compact prioritizes the most useful supported facts and Detailed adds context without filler. Finished-day tomorrow priority, final-event/two-hour trigger, >=60-minute gap rule, no colon/semicolon prose punctuation, coverage and privacy safeguards, deterministic local EN/ES templates, and Roboto Flex selective emphasis remain binding. Exact strings remain illustrative. No implementation authorization.
