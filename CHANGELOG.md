# Changelog

All notable changes to Prithvi's Gaming Stack will be documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] — 2026-04-21

### Fixed
- **`/make-it-fun` Phase 2(d) dead branch.** The skill referenced "run Scoping
  sub-mode first" for mode d (unsure) but the sub-mode body was undefined.
  Added Phase 2a with three scoping questions — 10-second fun test, session
  length, return hook — that recommends a mode before re-entering Phase 3.
- **Personalization gate.** The promise "never present the generic list alone"
  was unenforceable — the model could fall back to generic sub-options when
  Phase 1 context was thin. Added a gate: if <4 game/product-specific
  sub-options are available, loop back to Phase 1 and ask clarifying questions
  before eliciting.
- **`/gamify` T7 dark-pattern catalog.** T7 forced users to name a risk but
  didn't seed the list, assuming they already knew what dark patterns were.
  Added a starter catalog of 10 dark-pattern categories with plain-language
  descriptions (extrinsic-kills-intrinsic, loss aversion, FOMO, vulnerable-
  population targeting, pay-to-advance gatekeeping, etc.).
- **Mid-run mode switch.** No path existed for correcting the mode after
  elicitation had started. Added an escape hatch: if three intents conflict
  with the chosen mode, the skill pauses and offers (1) switch modes and
  re-ask, (2) keep going and flag the mismatch, or (3) re-describe and
  re-classify.

### Added
- **Describe-the-feel fallback** on every topic. Users who don't know
  game-dev or gamification terminology can pick from plain-language experience
  descriptions (e.g. *"a ticking clock that makes you rush"*) which the skill
  maps back to industry terms with example games or products. Every topic's
  sub-option list now ends with *"❓ I don't know what these mean — describe
  them by feel."*

### Changed
- **Standalone — no gstack dependency.** Output path moved from
  `~/.gstack/projects/{slug}/{user}-{branch}-{skill}-{datetime}.md` to
  `~/.pgs/audits/{slug}/{datetime}-{skill}.md`. `{slug}` derives from the
  git remote name, CWD basename, or falls back to `standalone`.
- **Handoff language is now optional.** Removed hard references to `/work`
  and `/blueprint`. They're mentioned as examples only — the skill doesn't
  require any specific execution skill to exist.
- **README updated** to reflect standalone install (no gstack or plugin
  system required) and new output path convention.
- **`VERSION`** bumped to 0.1.1.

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

[Unreleased]: https://github.com/prithvi-bharadwaj/prithvi-gaming-stack/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/prithvi-bharadwaj/prithvi-gaming-stack/releases/tag/v0.1.1
[0.1.0]: https://github.com/prithvi-bharadwaj/prithvi-gaming-stack/releases/tag/v0.1.0
