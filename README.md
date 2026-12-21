# Almanac

A native, offline-first, open-source calendar app. Android comes first, built on a shared Rust core with native interfaces for later platforms.

**Status:** planning. The owner approved starting the M1 foundation on 2026-12-07 ([D305](docs/DECISIONS.md)), but there is no application code yet. Visual design is paused until a working calendar runs on a phone.

## What it does

These are the plans, not working features yet:

- An offline-first calendar, with Google Calendar as the first provider.
- No separately hosted server.

## Platforms

Android first. Other platforms will reuse the Rust core with their own native interface.

## Documentation

| If you want to… | Read |
| --- | --- |
| Understand the product | [Pre-plan](docs/PREPLAN.md) · [Architecture](docs/ARCHITECTURE.md) |
| See what has been decided | [Decision log](docs/DECISIONS.md) |
| See what is being built next | [Handoff](CONTINUE.md) · [M1 handoff](docs/M1_HANDOFF.md) · [Implementation plan](docs/IMPLEMENTATION_PLAN.md) |
| Work on the design | [Design direction](docs/DESIGN_DIRECTION.md) |
| Change the code | [AGENTS.md](AGENTS.md) · [RULES.md](RULES.md) |

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
