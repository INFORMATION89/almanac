# Semantic color and editorial typography study — P06/P08

2026-12-07. D212–D214 approve color behavior, not specific hex values. The following is a design-only specimen study.

## Roles and ownership

| Role | Direction |
|---|---|
| Page, surface, container, outline | Subtly tinted neutral monthly roles; separate light/dark sets |
| Primary/on-primary, selected state | Derived from current monthly palette; independently accessible in both appearances |
| On-surface, secondary text | Contrast-safe monthly neutral/ink; readable labels and metadata |
| Error, warning, status, focus | Semantic meaning independent of editorial variation; validate contrast and non-color cues |
| Event and calendar colors | Preserve approved provider/local semantics; independently calculate legible foreground and markers |
| Editorial accents | Curated daily subset/related accents; do not change functional controls |
| Translucent layers | Existing shared material resolves tint/opacity against backdrop; validate composited contrast, not only solid token values |

Retain actual Wada source colors and IDs unchanged. Derived roles are Almanac's adaptation. No runtime arbitrary palette generation or automatic dark inversion; use curated light/dark role data. Exact values, mapping to native Material roles and behavior at month rollover await representative specimens. For selected dates and events, distinguish selection/today/calendar identity with text or shape semantics rather than color alone.

## Illustrative contrast samples

The two combinations below use source-backed Wada IDs (329, 281). Background and foreground values are illustrative proposals, not source swatches or approved tokens. Ratios calculated for opaque sRGB pairs using WCAG relative luminance. All samples meet the existing 4.5:1 normal text target; this does not validate any unlisted role, rendered Haze layer, artwork backdrop, font size, event color or real screen.

| Candidate | Role pair | Background | Foreground | Contrast |
|---|---|---|---|---:|
| 329 light | Page / primary text | #F3EDF0 | #501345 | 11.96:1 |
| 329 light | Primary action / on-primary | #501345 | #FFFFFF | 13.81:1 |
| 329 dark | Page / primary text | #211C25 | #F3EDF0 | 14.46:1 |
| 329 dark | Primary action / on-primary | #FDBF68 | #211C25 | 10.20:1 |
| 281 light | Page / primary text | #F5F4EC | #173638 | 11.74:1 |
| 281 light | Primary action / on-primary | #006B65 | #FFFFFF | 6.38:1 |
| 281 dark | Page / primary text | #19292A | #E5EFE8 | 12.82:1 |
| 281 dark | Primary action / on-primary | #96D1AA | #173638 | 7.40:1 |

## Session 16 proposal — date typography and shapes

Compare compact editorial date compositions without artwork on Schedule. Use the same functional content, calendar colors, toolbar, summary and event density across variants; preserve the collapsible date header and existing one-day paging. No new full-page banner.

- A: dominant Archivo day numeral with weekday and month/year in adjacent stacked metadata. Recommended baseline for expressive date identity without consuming too much vertical space.
- B: horizontal Archivo day and weekday heading on one line, month/year beneath; efficient on wider screens, reflow for narrow/large-text layouts.
- C: day numeral within a restrained curated decorative shape, weekday/month metadata beside it; may work for selected dates or widgets but avoid obscuring date or suggesting a tappable control when none exists.

Use daily Archivo width/weight variations within the approved hierarchy, never change the location or semantic meaning of functional controls. Month selection can use compatible native shape variants while today, selected date and event dots stay independently distinguishable. Retain stable event-card shape and accessibility. Decorative shapes are not catalog artwork; artwork remains Month-only pending owner references. Exact font axes, sizes, spacing, shape presets and contrast await visual review and device validation. No implementation authorization.

## Session 16 confirmation

D215 (session 16, 2026-12-07): owner selects composition A as the Schedule date baseline: dominant Archivo day numeral, weekday and compact month/year in adjacent stacked metadata. Preserve daily curated Archivo width/weight variation, Roboto Flex functional text and summary, stable functional spacing, no artwork on Schedule, collapsible header and one-day paging. Reflow for narrow screens, localized dates, RTL and large text without clipping; collapse retains readable date identity. B/C are unapproved alternate Schedule compositions, not automatic daily variants. Exact font axes, scale, dimensions and compact collapsed appearance remain open; no implementation authorization.

Session 25: [TYPOGRAPHY_SPACING_STUDY.md](TYPOGRAPHY_SPACING_STUDY.md) proposes editorial rhythm and type hierarchy specimens; D236 editorial overview is the approved paragraph direction. Exact metrics and font rendering remain pending.

Session 25 (D237–D239): D237–D239 (session 25, 2026-12-07): approve open editorial spacing rhythm, with additional negative space around the date and contextual paragraph while keeping functional event-card padding, timeline spacing, toolbar and touch targets stable. Schedule weekday uses expressive Archivo alongside the dominant day numeral; month/year metadata remains compact Roboto Flex. Contextual paragraph uses selective bold Roboto Flex emphasis, not color-only distinction or a second headline. Preserve D206/D207/D215/D236, no artwork on Schedule, large-text reflow, localization and native-first components. Earlier compact editorial rhythm and Roboto Flex weekday options are not the baseline. Exact dp/sp values, font axes/weights, font assets and motion values remain unapproved. No implementation authorization.
