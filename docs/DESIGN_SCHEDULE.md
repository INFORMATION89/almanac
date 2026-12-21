# Design · Schedule

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. Exact dimensions, thresholds, copy and tokens are open, and nothing here authorizes implementation. Precedence: [DECISIONS.md](DECISIONS.md), then [CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md) and [CORE_CONTRACTS.md](CORE_CONTRACTS.md), then the studies, then this page.

Read this before work on the day view. Shared rules for color, type and shape are in [Identity](DESIGN_IDENTITY.md); toolbar, material and motion are in [Shell](DESIGN_SHELL.md).

## The page

One selected day per page, with one-day paging. The surface is neutral with the subtle monthly tint; there is no artwork and no decorative shape on Schedule, so the page is typography-led (D210, D212, D245). From top to bottom:

1. **Date header.** A dominant Archivo day numeral with an expressive Archivo weekday beside it, and compact Roboto Flex month and year metadata (D215, D238). Open editorial spacing around the date and the paragraph (D237).
2. **Contextual paragraph** below the date (see below).
3. **All-day section**, compact and separate, above the timed events when there are any (D111).
4. **Timeline** of timed events.
5. **Shared toolbar** at the bottom ([Shell](DESIGN_SHELL.md)).

### Header on scroll

Scrolling pins a compact date strip: a contracted Archivo numeral with weekday, month and year beside it. The contextual paragraph scrolls away with the full header and has no shortened copy in the strip. Returning to the top restores the full header. Daily Archivo variation continues in the strip within stable measured bounds (D240–D242). Preserve date identity, actions, coverage and error messages, focus and scroll position.

## Timeline and event cards

- External time labels and one continuous connected rail. The rail is chronological, not a proportional time scale (D169, D174).
- Compact cards, fully colored with the event's calendar or event color, with contrast-safe text, state and non-color cues. One consistent functional card shape (D111, D166, D169). Cards are solid, never translucent (D178).
- **Ongoing event:** its dot becomes a vertical progress pill on the rail; no second bar in the card. One concise metadata line combines scheduled end and remaining time. The end-time label gains emphasis (weight or contrast, not color alone) only once the unrounded elapsed fraction is above 0.5 (D170, D174). Progress is scheduled time, never attendance.
- Overlapping ongoing events keep distinct markers and cards; exact overlap appearance is open.

## Past events

- On today's page, past timed events collapse automatically. Each keeps its dot in the same rail column, and one count row beside them summarizes the hidden cards (D098, D171, D174).
- Reveal by tap, by an accessibility action, or by swiping down on or near the collapsed region. That swipe reveals before it pages to the previous day; paging needs a separate gesture at a valid boundary (D120, D171, D175).
- Auto-collapse is on by default with a Settings switch to turn it off. Manual reveal always works (D175).
- Never collapse an event being read or edited, and keep reading position and focus (D121).

## End of the scheduled day

When the last scheduled event ends, today collapses and a labeled tomorrow preview shows the next two or three events as space allows, plus an action to open tomorrow. The selected date does not change (D117, D121, D172). "Finished" means no more scheduled commitments, not completed tasks. Do not call tomorrow empty unless coverage supports it.

## Contextual paragraph

From MVP (D099), on by default with a setting to turn it off (D192). [CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md) is the authority for facts, eligibility and coverage; this is the presentation summary.

- A natural, localized editorial overview built from deterministic English and Spanish templates, never generative AI. It covers relevant occasions (birthdays, holidays, meetings where supported), the scheduled span and count, remaining commitments and meaningful gaps. The lead varies with the state of the day (D168, D192, D193, D236).
- Roboto Flex with selective bold emphasis; not a headline, not color-only emphasis (D206, D239).
- **Tomorrow:** facts about tomorrow start when only the final timed event remains or the last scheduled end is within two hours. On a finished day, tomorrow leads (D233).
- **Gaps:** at least 60 elapsed minutes between merged occupied intervals, not gaps at the day's edges (D234).
- **Punctuation:** no colons or semicolons as sentence punctuation in templates. Keep the user's clock format and names as written (D233–D235).
- **Density:** Compact, Adaptive (default) and Detailed in Settings (D196). Manual local holiday classification is available (D195–D196).
- Never claim actual free time, attendance or completion. Qualify partial or stale data.

## Rules for agents

- Keep functional spacing, card padding, rail spacing and touch targets stable while editorial spacing varies.
- Gesture order matters: past-event reveal, then day paging; vertical scroll stays with the list.
- Large text, narrow screens, RTL and localized dates must reflow without clipping; the collapsed header keeps a readable date (D215).
- Show pending, conflict, offline and partial-coverage states on the page (P06 specimen list in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)).

## Open (do not decide silently)

- Font metrics, scroll thresholds, header geometry and animation values.
- Overlap appearance for simultaneous ongoing events, and the fill direction and geometry of the progress pill.
- Exact paragraph wording and fact priority within the rules above.
- Dense history layout for many collapsed past events (no invented count cap).

## Evidence

[CONTEXTUAL_SUMMARY.md](CONTEXTUAL_SUMMARY.md) · [CONTEXTUAL_COPY_STUDY.md](CONTEXTUAL_COPY_STUDY.md) · [SCHEDULE_HEADER_STUDY.md](SCHEDULE_HEADER_STUDY.md) · [TYPOGRAPHY_SPACING_STUDY.md](TYPOGRAPHY_SPACING_STUDY.md) · [SEMANTIC_COLOR_STUDY.md](SEMANTIC_COLOR_STUDY.md) · sessions 1 to 4 and 24 to 26 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)
