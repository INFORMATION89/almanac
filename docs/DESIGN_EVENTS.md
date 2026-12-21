# Design · Events (detail, editor, colors)

**Status:** Consolidated summary of confirmed decisions, 2026-12-21. Exact anchors, motion, geometry and tokens are open, and nothing here authorizes implementation. Precedence: [DECISIONS.md](DECISIONS.md), then [EVENT_COLORS.md](EVENT_COLORS.md), [CORE_CONTRACTS.md](CORE_CONTRACTS.md) and [PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md), then the studies, then this page.

Read this before work on event detail, the event editor, event colors or opening an event from a widget or notification.

## Event detail

- Opens as a sheet in the shared translucent material and expands to the full usable page. Both states show the same content and state (D185, D187).
- The title sits in a container colored with the event color, or the calendar color when the event inherits it. Information below sits in tonal groups on solid surfaces (D187).
- Keep the selected date and scroll position underneath. Accessible expand, collapse and dismiss; native back and predictive back where supported (D122, D187).
- Editing always happens in the full-screen editor, never inside the sheet.
- Directions and meeting-join buttons on the detail screen follow [PLATFORM_INTEGRATIONS.md](PLATFORM_INTEGRATIONS.md) §5.

## Event editor

- Full screen, restrained, with the subtle monthly tint and clear separation between controls and background through Material tonal containers (D182).
- Layout (D182, D184):
  - A filled **Save** at the top right; close or discard with lower emphasis.
  - A rounded tonal title field.
  - A time group: all-day switch, then separate start and end **date** and **time** buttons using native Material pickers. Multi-day events and all-day civil dates are supported.
  - Calendar selection showing the calendar's color indicator and the account name, with the Event color control beside it.
  - Location, description and reminders as contained or segmented rows.
  - An inline advanced section, showing recurrence, guests, conferencing, time zone and visibility only when their milestone supports them.
- Persistent field labels, visible errors, large-text reflow. No card per field and no nested clickable conflicts.
- Local draft recovery, guarded discard, permission and attendee guards, explicit writable calendar and account identity, and no silent invitation effects.
- Form surfaces are solid tonal. Translucency is only for overlapping bars, menus and dialogs (D178).

## Event colors

[EVENT_COLORS.md](EVENT_COLORS.md) is the contract. In short:

- Full Google event color support from the provider's dynamic palette, including custom labels, with no hardcoded subset. Existing colors can be selected and preserved from MVP; creating a custom RGB label arrives in M4-02 before 1.0 (D186, D188).
- An unknown current color is preserved and explained, never silently replaced.
- A calendar's local color override and an event's provider color are different things.
- An individually colored event shows a small independent calendar-color indicator, plus non-color calendar and account identity for accessibility (D188).

## Color picker

The direction after sessions 23, 39 and 40 (D231–D232, D294–D301):

- **Collapsed:** a horizontal rail of swatches with layered, Cover Flow-inspired motion (K2). Apparent size differences, overlap or perspective are allowed in the rail where supported and usable (D298–D301 supersede the equal-size rule for the rail).
- **Expanded:** drag down or activate a discreet Material-style handle, and the swatches move continuously into an equal-size grid in the same picker, not a new window (T1). Swatches in the grid are equal in size whatever is selected. Collapse reverses the motion (D298–D301).
- **Selection:** a check mark is the only visible selection indicator, with one label naming the selected color. No selection outline and no visible names per swatch; accessible names and state remain (D294–D297).
- Browsing or centering never changes the draft. Tapping a swatch changes the draft; Save in the editor commits it.
- Keep the calendar-default and reset distinction, stable provider, account, calendar and label identity, and access to the complete authorized palette.
- T1 is a visual goal, not a promise of interactive shared-element support. If native Compose and Material cannot do it, bring a simpler fallback to the owner rather than writing a custom animation framework.

## Opening an event from outside the app

- An event opened from a widget opens its detail first, as a full usable page, with a dedicated calendar icon that opens Schedule on the validated civil date of that occurrence (D249, D250, D252).
- Close and back stay distinct from opening Schedule. Never trap the user in isolated event detail.
- Keep widget filter isolation, privacy, authorized identity, the missing-target fallback, drafts and back-stack safeguards.

## Open (do not decide silently)

- Detail sheet anchors, animation, toolbar behavior and content density.
- Picker rail scale, tilt and stacking order, handle placement, swatch proportions and grid geometry.
- Exact calendar icon placement and warm-start behavior for external entry.

## Evidence

[EVENT_COLORS.md](EVENT_COLORS.md) · [EVENT_COLOR_PICKER_STUDY.md](EVENT_COLOR_PICKER_STUDY.md) · [EXTERNAL_EVENT_ENTRY_STUDY.md](EXTERNAL_EVENT_ENTRY_STUDY.md) · sessions 5 to 7, 23, 29 and 39 to 40 in [DESIGN_SESSIONS.md](DESIGN_SESSIONS.md)
