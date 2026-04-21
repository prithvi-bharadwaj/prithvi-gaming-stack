# Prithvi's Gaming Stack

Opinionated Claude Code skills for making games fun and gamifying products without slipping into dark patterns.

## Skills

### `/make-it-fun`
Game design audit. Elicits your design intent topic-by-topic, diagnoses the gap between intent and the current game (repo or description), outputs an effort-sized (S/M/L) fix list with references to games that did each fix well.

**Four modes by game type** — Subway Surfers / Candy Crush / Minecraft / unsure.
**Two input modes** — repo (reads the code) or description (Socratic).

Trigger phrases: *"make it fun"*, *"make my game fun"*, *"audit my game"*, *"is this fun"*, *"review my game design"*.

### `/gamify`
Gamification audit for non-game products (fitness, learning, productivity, social, finance, dev tools). Same flow as `/make-it-fun` but with product-centric topics and a **mandatory anti-gamification audit** on every run to catch dark patterns before they ship.

**Four modes by product type** — Duolingo / LinkedIn / GitHub / Robinhood.
Default: Duolingo-shaped (health / habit / learning).

Trigger phrases: *"gamify"*, *"gamify this"*, *"add game mechanics"*, *"make this habit-forming"*.

## Shared foundation

Both skills share:
- Repo OR description input
- Intent-elicitation flow with game/product-specific sub-options (never generic boxes)
- Office-hours-style BAD/GOOD pushback on abstract picks, scope balloons, or dark-pattern asks
- All estimates **effort-based** (S/M/L, or 1pt/3pt/8pt) — never time-based
- Fresh-context reviewer subagent, advisory (max 3 iterations)
- Output to `~/.gstack/projects/{slug}/{user}-{branch}-{skill}-{datetime}.md`
- Handoff to `/work` or `/blueprint` for execution (no auto-chaining)

## Design principles

Built from an opinionated framework on what makes games fun:

- **Flow state** — challenge proportional to player skill
- **Risk & reward** — voluntary, not mandatory; rewards tied to the main gameplay, not meta
- **Progression** — practical rewards (gameplay-altering) + ancillary rewards (juice/feel) + new experiences (variety every 2-3 levels)
- **Juice / game feel** — screen shake, squash/stretch, hit-stop, sound layering; the delta between alive and dead
- **Snackability** for short games, **systems depth** for long ones
- **Never gamify to manipulate** — extrinsic rewards kill intrinsic motivation; dark patterns hurt users

## Install

This repo lives at `~/.claude/skills/prithvi-gaming-stack/` and skills are surfaced via symlinks at `~/.claude/skills/{make-it-fun,gamify}`.

To rebuild the symlinks:

```sh
cd ~/.claude/skills
ln -sf prithvi-gaming-stack/make-it-fun make-it-fun
ln -sf prithvi-gaming-stack/gamify gamify
```

## Roadmap

- **v0.1.0** — `/make-it-fun` and `/gamify` v1 (this release)
- **v0.2.0** (candidate) — `SKILL.md.tmpl` templating, gstack-telemetry hooks, Codex/OpenAI shadow copies
- **v0.3.0** (candidate) — analytics mode for post-launch games (CPI / D1 / D7 tuning loop, Type 1 fun from the design doc)
- **v0.4.0** (candidate) — `/level-design` skill (per-level churn analysis, difficulty curve tuning)

## Contributing

This is Prithvi's personal skill pack. Issues and PRs welcome if you're using it and want to help.

## License

MIT
