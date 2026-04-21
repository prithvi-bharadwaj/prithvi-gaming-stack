# Changelog

All notable changes to Prithvi's Gaming Stack will be documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] — 2026-04-21

### Added
- **`/make-it-fun`** — game design audit skill with four mode forks
  (snack / collector / systems / unsure, using ultra-popular game examples
  Subway Surfers / Candy Crush / Minecraft). Intent elicitation with
  game-specific personalized sub-options, office-hours-style BAD/GOOD
  pushback patterns, effort-sized (S/M/L) fix lists, fresh-context reviewer
  loop (advisory, max 3 iterations), and a game reference library keyed to
  each fix recommendation (Vlambeer, Hades, Balatro, Helix Jump, etc.).
- **`/gamify`** — gamification audit skill for non-game products with four
  mode forks (Duolingo / LinkedIn / GitHub / Robinhood). Includes a
  **mandatory anti-gamification audit** on every run (T7, never skippable)
  to catch dark patterns before they ship. Product reference library with
  dark-pattern callouts (Robinhood confetti, pay-to-recover streaks, loot-box
  shopping rewards).
- Shared foundation across both skills:
  - Repo OR description input modes
  - Intent-elicitation flow with context-personalized sub-options (never
    generic boxes)
  - Office-hours BAD/GOOD pushback patterns and banned-phrase lists
  - **Effort-based estimates only** — S/M/L or points, never time
  - Output to `~/.gstack/projects/{slug}/{user}-{branch}-{skill}-{datetime}.md`
  - Handoff to `/work` or `/blueprint` (no auto-chaining)
- Repository scaffold: README.md, LICENSE (MIT), VERSION, .gitignore,
  CHANGELOG.md

### Known gaps
These are deliberate v0.1.0 omissions — tracked for future releases:
- No `SKILL.md.tmpl` templating (skills are standalone hand-written)
- No `gstack-telemetry-log` hooks
- No Codex/OpenAI shadow copies in `.agents/skills/`
- No cross-linking to prior designs (no office-hours Phase 2.5 equivalent)
- No analytics mode (Type 1 fun — CPI/D1/D7 tuning loop)

[Unreleased]: https://github.com/prithvi-bharadwaj/prithvi-gaming-stack/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/prithvi-bharadwaj/prithvi-gaming-stack/releases/tag/v0.1.0
