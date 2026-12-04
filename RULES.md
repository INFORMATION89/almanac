# Development rules

- Planning freeze: no application code, architecture scaffolding, dependency installation, CI setup or technical spikes until the owner approves the frozen MVP specification. Research first.
- Maintainability: prefer standard platform APIs and maintained libraries. Do not reinvent existing systems, add speculative abstractions or hardcode configuration, UI values, localization or business limits. Use platform design tokens and resource conventions; explain justified constants.
- Native, offline-first, provider-neutral core; no mandatory servers, no in-app generative AI. Integrations are optional. Preserve offline edits and account isolation.
- Security: least privilege, secure platform credential storage, no embedded secrets or real user data in tests/logs. Review dependency licenses and security. Do not circumvent platform notification policies.
- Scope: technical details within approved constraints may be decided and documented; escalate changes to product behavior, major architecture, privacy, compatibility, recurring cost or release scope with plain-language pros/cons.
- Verification: use deterministic fixtures, local targeted checks first, one full CI run per coherent batch when needed, ask before unnecessary additional runs, never weaken test coverage to save cost. No live provider calls without a justified budget and explicit test setup.
- Git: use branches and PRs, batch related changes, do not force-push or merge without authorization. Documentation changes must describe actual state. Update CONTINUE.md and affected specs. ChatGPT PR descriptions end with "Made by ChatGPT".
- Design: first functional Material 3 Expressive prototype; final design later with Motion UI. Use native animation APIs and standard spacing. Real licensed artwork only; AI may assist icons, mockups and suggestions. Keep accessibility and reduced motion in scope.
- AI efficiency: Sonnet default, bounded tasks and context, Opus only for difficult cases. No vibe coding. No blind fixes; inspect evidence and document tradeoffs.
