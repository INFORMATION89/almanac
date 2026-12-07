# Typography and spacing specimen study — session 25 proposal

2026-12-07 · M0/P06/P08 · Design-only, no numeric tokens approved. D206–D207 fix Archivo for editorial display and Roboto Flex for functional UI, daily curated display variation and stable functional spacing. D215 fixes the Schedule day-number composition, D224–D226 fix Month panel behavior, D236 fixes the editorial paragraph voice. D210 artwork only in Month, D232 equal swatch size; art treatment and picker motion remain deferred.

## Candidate Schedule rhythm

Use the same approved date composition, synthetic editorial paragraph, all-day section when present, external time labels, continuous timeline, solid colored cards and persistent grouped toolbar for both samples. No artwork, summary card or added explanatory headings.

A — Compact rhythm: slightly closer editorial date-to-paragraph spacing and compact event groups; keep a distinct break between paragraph and timeline. Suggested design-study nominal spacing 8/16/24dp for within-group, between related sections, and editorial-to-timeline break; not final tokens. More timeline visible at normal font scale. Recommended for everyday Schedule density.

B — Open editorial rhythm: more negative space after the date and between paragraph and timeline; same functional event-card padding, tap targets and timeline row spacing as A. Suggested nominal 16/24/32dp editorial gaps only; not final tokens. More page-like, but less schedule content immediately visible.

Both use role-based spacing rather than hardcoded screen-specific dimensions. Existing Material tokens where suitable; retain >=48dp interactive targets, large-text reflow, no fixed header height and no clipping. Typographic roles (not actual font rendering or frozen sizes): expressive Archivo day numeral, compact weekday/month metadata; Roboto Flex paragraph/body and event titles/metadata; tabular times where supported. Preserve semantic heading/date, readable contrast and selective emphasis. Daily variation may alter editorial display width/weight, not the layout's core roles, event card shape, time rail or toolbar position. Compact collapsed header remains accessible.

Next owner choice: editorial spacing rhythm, whether to make weekday typography expressive Archivo or stable Roboto Flex (both keep day numeral Archivo and month/year metadata Roboto Flex), and paragraph emphasis treatment (same-family medium weight vs stronger bold, no extra color-only semantic emphasis). These are specimen choices, not authorization to implement fonts or values. Actual fonts, metrics, locale wrapping, 200% font scale, RTL, dense/empty states, light/dark and device verification remain gated. No dependencies, assets, tests or builds.

## Session 25 confirmation

D237–D239 (session 25, 2026-12-07): approve open editorial spacing rhythm, with additional negative space around the date and contextual paragraph while keeping functional event-card padding, timeline spacing, toolbar and touch targets stable. Schedule weekday uses expressive Archivo alongside the dominant day numeral; month/year metadata remains compact Roboto Flex. Contextual paragraph uses selective bold Roboto Flex emphasis, not color-only distinction or a second headline. Preserve D206/D207/D215/D236, no artwork on Schedule, large-text reflow, localization and native-first components. Earlier compact editorial rhythm and Roboto Flex weekday options are not the baseline. Exact dp/sp values, font axes/weights, font assets and motion values remain unapproved. No implementation authorization.
Next: [SCHEDULE_HEADER_STUDY.md](SCHEDULE_HEADER_STUDY.md).
