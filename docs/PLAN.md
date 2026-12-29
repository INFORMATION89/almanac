# Plan

Almanac is a calendar for Android that works offline. What it is, block by block, is in the [preplan](PREPLAN.md), and the order of work is in the [implementation plan](IMPLEMENTATION_PLAN.md).

## Must stay true

Going against one of these is always the owner's decision. Each one was already in the [rules](../RULES.md) or the [decision log](DECISIONS.md).

- **Native Android,** with Compose and Material 3 Expressive, and a shared Rust core.
- **Works offline.** Offline edits are never lost, and accounts stay apart.
- **No mandatory server.** Google Calendar and others are optional connections.
- **No generative AI in the app,** and no AI-made production artwork.
- **Private.** Least access, safe storage for sign-ins, and nobody's real data in logs or tests.
- **No new recurring cost** without the owner.
- **Clear without explaining.** No tutorials or info icons to make up for unclear design (D230).
