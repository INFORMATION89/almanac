# Month selected-day panel layout — session 21 proposal

2026-12-07 · M0/P06/P08. D223 confirms editorial time ribbon; D173/D176 settle the two resting anchors and D210 limits artwork to Month. D217–D222 settle intensity/dots and data semantics. This is a layout review, not new feature scope.

## Approved invariants

- Resting split keeps month grid available and shows selected-date events below; expanded anchor uses full usable page with independently scrollable event list. Same selected date, event projection, artwork, Haze material and persistent toolbar. Visible handle, reversible drag, accessible expand/collapse; system back collapses expanded panel before normal navigation. Grid gestures page months; handle gestures move panel; list scrolling stays within list. Respect large text and reduced motion.
- Use same event card family as Schedule; no second styling system. Event colors are independent of editorial colors; calendar identity remains available. All-day section precedes timed events. No arbitrary truncation of events or duplicate lists. Coverage, pending edits, stale/unknown data stay explicit. 
- Ribbon and occupied-duration text delivered at M4-09 with heatmap feature, no empty placeholder or extra chart in MVP. When enabled, use the same ribbon data in both states, not a second projection. No extra provider requests.
 
## Layout candidates

A (recommended): compact editorial summary in split, fuller version of the same header in expanded. Split uses selected-date heading, readable duration adjacent, slim ribbon and restrained tick labels. Expanded gives duration more typographic space and clearer tick labels, but preserves the same actual-day mapping; list occupies remaining space. Grid remains usable at split. On unusually small screens or large text, reflow and scroll rather than clip text or silently omit duration. Header does not become a separate scroll destination.

B: full-size identical editorial heading/ribbon in both anchors. Simplest continuity, but consumes precious event-list space in split, especially with six-week months and larger fonts. 

Both options retain the same event-card component, handle, accessible date identity and shared artwork behind both anchors. The graphic is not a separate control. Header transition must not change selection, hide coverage qualification or reset reading position; adapt to date change deliberately, preserve anchors and avoid measurement loops. Use native layout/scroll/animation primitives; no custom framework.

## Further design questions

Proposed resting split behavior: prioritize full grid, then visible header and as many complete event cards as space permits, independently scroll list or expand when cramped. Empty days retain same compact panel header and appropriate empty-state message (distinguish known empty from unknown). Expanded list may scroll below a compact persistent selected-date identity; decide whether full ribbon scrolls out or remains fixed. Keep all-day and timed sections in one list. Exact dimensions, scroll ownership edge cases, summary collapse and legend/overflow remain review topics; use accessible fallbacks rather than adding a third resting anchor. No implementation, numeric tokens or device validation authorized.

## Session 21 confirmation

D224–D226 (session 21, 2026-12-07): confirm compact selected-day header at split anchor and expressive header at expanded anchor, using the same selected date, event list and (at M4-09) occupied duration/time ribbon. Expanded-panel list scrolling reversibly collapses the full header to a compact persistent date heading; reveal full header again on return to list start. Dense split view has an independently scrollable complete event list and accessible expansion available; no forced expansion or truncation. Preserve two resting anchors, handle/back/accessible expansion, gesture ownership, shared toolbar, artwork continuity, Haze fallback, focus and coverage qualification. No third anchor, duplicate list, extra provider calls, new feature scope or implementation authorization. Exact measurements, scroll thresholds and large-text layout remain pending.

Next review: [MONTH_LEGEND_STUDY.md](MONTH_LEGEND_STUDY.md).
