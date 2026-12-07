# Contextual paragraph specimens — session 24 proposal

2026-12-07 · M0 / P06. Design only; synthetic calendar facts. D168, D192–D196, D206, D215 and D230 remain binding. No new data collection, implementation or feature scope. Schedule uses the dominant day numeral, adjacent date metadata, and a Roboto Flex contextual paragraph with selective same-family emphasis; no artwork, separate summary heading, badge, card or routine info button. Preserve Compact/Adaptive/Detailed (Adaptive default), EN/ES, deterministic templates and disable setting. Avoid repeated information already obvious in the visible timeline when a more useful supported fact fits.

## Proposed voice and fact priority

Plain, natural and informative, without greeting every day, generic motivational copy, AI claims, or implying actual attendance/free time/completion. Prefer direct time-relative scheduling facts; occasional names only when authorized and classification supports them. Use correct local date and time labels. State coverage limitations when relevant even if Compact is selected.

| Synthetic state | Adaptive English candidate | Adaptive Spanish candidate |
|---|---|---|
| Morning, three timed events, first at 9, long gap 10–13 | You have **3 events** today, starting at **9 AM**. There’s a three-hour gap in your schedule after 10. | Hoy tienes **3 eventos**; el primero empieza a las **9:00**. Hay un hueco de tres horas en tu agenda a partir de las 10:00. |
| Midday, two remaining timed events, next at 14, reliable online meeting metadata | You have **2 events left** today. Your next is an online meeting at **2 PM**. | Te quedan **2 eventos** hoy. El siguiente es una reunión en línea a las **14:00**. |
| Final timed event remaining at 16; tomorrow has three timed events starting at 8 | Your last event today starts at **4 PM**. Tomorrow you have **3 events**, starting at 8 AM. | Tu último evento de hoy empieza a las **16:00**. Mañana tienes **3 eventos**, a partir de las 8:00. |
| Last scheduled timed commitment ended; tomorrow has three events, first 8, last ends 15, gap 11–13 | There are no more timed events today. Tomorrow you have **3 events**, from **8 AM to 3 PM**, with a two-hour gap around midday. | Ya no tienes más eventos con horario hoy. Mañana tienes **3 eventos**, de **8:00 a 15:00**, con un hueco de dos horas al mediodía. |
| Known empty selected day, no informational occasions | You have nothing scheduled today. | No tienes nada programado para hoy. |
| Future selected day, two events and a reliably classified observance | Friday is an observance: [authorized occasion name]. You have **2 events**, starting at **10 AM**. | El viernes se conmemora [nombre autorizado]. Tienes **2 eventos**, a partir de las **10:00**. |
| Past selected day | You had **3 events scheduled** that day, from 9 AM to 5 PM. | Ese día tenías **3 eventos programados**, de 9:00 a 17:00. |
| Incomplete data, one cached event tomorrow | Your saved calendar shows **one event** tomorrow. Some calendars haven’t updated. | Tu calendario guardado muestra **un evento** mañana. Algunos calendarios no se han actualizado. |

Examples are full localized sentence candidates, not frozen strings. Honor user 12/24-hour preference in either language. The empty claim requires complete known visible-calendar coverage. If blocking all-day commitments remain, avoid generic finished-day claims; distinguish timed events from all-day/status items. Past tense refers to scheduled events, not attendance.

## Open owner choices

1. Tomorrow introduction: retain proposed final-timed-event-remaining OR last scheduled timed end within two hours (recommended); alternatively final event ended only. When tomorrow coverage is unknown, qualify or omit unsupported facts. On finished-day preview, prioritize tomorrow rather than repeat a full current-day summary. Do not switch the selected date.
2. Meaningful gaps: propose >=60 min strictly between applicable occupied intervals, choose one most useful gap in Adaptive, more in Detailed only when useful. Alternative >=120 min. No claim of personal availability, and do not suggest free time when coverage is incomplete. Free informational events do not occupy time. No day-edge gap counted as a between-event gap.
3. Paragraph density: recommend next-action-first wording with selective emphasis and additional supported context only when useful; alternate editorial fact-rich wording that includes a broader daily span and occasion detail earlier. Compact/Adaptive/Detailed remain user-configurable; avoid arbitrary fixed text length and never drop essential coverage warnings.
 
No permanent new labels or info icons. Exact templates, pluralization, missing/unknown event data, date/zone rollover, accessibility and typography remain review/verification gates; C47–C52 retained. No tests run.
