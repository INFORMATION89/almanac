# Widget layout carousel — session 38 proposal

2026-12-07 · M0/P06/P08 · Design only. D281–D289 govern widget configuration. Cover Flow inspiration applies to step-one layout selection; it is not a request to reproduce Apple's implementation, import a framework or add custom drawing code. D232 remains independently binding for event color swatches.

## Visual treatments
Compare the same three square Editorial date specimens A/C/D, with A initially selected for new widget. The illustration may use synthetic colors and simplified typography; actual card dimensions, fonts and rendering not verified. For existing widget, initialize to its saved composition. Landscape/tall families must retain their intrinsic aspect ratio inside available bounds, not be stretched into square previews.

- F1 Layered Cover Flow: full-size central preview; angled or perspective-inspired side previews with restrained overlap/depth. Side previews stay recognizable, are selectable, and do not obscure the focused preview. No artificial reflections.
- F2 Flat focus: central full-size preview and smaller flat neighboring previews with spacing rather than tilt. Cover Flow-like emphasis through scale and position; native-first fallback candidate.
- F3 Equal footprint: central and neighboring previews use the same scale; partial offscreen previews and selected emphasis through surface/outline. Minimal motion treatment.

Focus and selection proposals: center settled item becomes draft selection automatically (recommended), or explicit confirmation separate from focus; never commit a widget just by browsing. Tap visible side preview or use accessible previous/next actions to bring it into focus; support keyboard/TalkBack; do not require swipe. Label for focused composition sits below the preview; optional compact position dots versus no extra indicators, with accessible selected index always. Finite three-item sequence is proposed, not cyclic duplication. At edges keep focused alignment, no phantom selectable items. Continue advances to customization; Back/cancel and existing editing preserve uncommitted choices as per prior decisions.

Motion: interactive horizontal movement, predictable snap, interruptible settling, preserve current position/velocity where supported, avoid unnecessary decorative rotation; reduced-motion preference uses flat/no extra transform fallback. Prefer maintained Compose pager/carousel and supported transitions; no exact library/version or guaranteed perspective API in this design-only review. Select closest native achievable treatment after explicit implementation authorization and verification, rather than build a custom framework. No repeated bitmap generation or production assets. Preview content synthetic/redacted, stable, not live widget renderer proof. No custom shadow/reflection or gesture framework. Exact scaling, tilt, z-order, size, labels, accessibility and performance remain pending.

## Owner review
Choose F1/F2/F3; automatic selection on centered item vs explicit selection; focused label with/without position indicator; finite vs looping sequence. These are design proposals, not requirements yet. Once configuration visual design is settled, review remaining visual tokens and Month artwork treatments, color picker, widget native capability/delivery gates. No code, tests, builds, dependencies or CI authorized.
