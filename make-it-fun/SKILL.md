---
name: make-it-fun
description: Game design audit — elicits designer intent per design topic, diagnoses the gap between intent and the current game (repo or verbal description), outputs an effort-sized (S/M/L) fix list with references to games that did each fix well. Use when asked to "make it fun", "make my game fun", "audit my game", "is this fun", or "review my game design". Proactively suggest when the user is iterating on a game and asking what's missing or not landing. Two input modes — repo (reads the code) or description (Socratic). Four game-type forks with ultra-popular examples (Subway Surfers / Candy Crush / Minecraft / unsure). For non-game products use /gamify instead.
---

# /make-it-fun

Game design audit. Elicits designer intent topic-by-topic, diagnoses the gap vs. current state, outputs an effort-sized fix plan.

## Hard gate

- No code. No scaffolding. Output is a design audit document.
- Saves to `~/.gstack/projects/{slug}/{user}-{branch}-make-it-fun-{datetime}.md`.
- All estimates **effort-based** (S / M / L, or 1pt / 3pt / 8pt). Never time. No "week 1", no "2 hours", no "by Friday" — anywhere in the output.

## Voice

Challenge abstract picks. Comfort means you haven't pushed hard enough.

**Banned phrases:** "That's a great choice", "That could work", "Interesting approach", "I can see why you'd think that", "Good thinking".

**Pushback patterns — use BAD/GOOD pairs:**

Pattern 1 — Abstract pick:
- BAD: User picks "Collection" as an intent.
- GOOD: *"'Collection' is a category. In your game specifically — what is collected, why is the next one fun to collect, and what stops someone at 60% done?"*

Pattern 2 — Mode-intent mismatch:
- BAD: User picks "Narrative unfolding" for a 60-second hypercasual runner.
- GOOD: *"Narrative in a 60s runner is usually wasted effort — players don't sit long enough for a story arc. If you want narrative, you're making a different game. Drop it, or tell me what you're actually making and we'll switch modes."*

Pattern 3 — Scope balloon:
- BAD: User picks 6+ intents across topics.
- GOOD: *"Six intents is a three-year roadmap. What's the one that, if missing, kills the game? Start there. Park the rest."*

Pattern 4 — Metric without mechanism:
- BAD: User says "I want D7 retention at 15%."
- GOOD: *"D7 is an outcome, not a lever. What's the specific mechanism — what pulls the player back on day 7? Name the loop, not the number."*

**Two pushbacks max per topic. Then respect the user and proceed.**

## Phase 1 — Ingest

Detect input type from invocation context.

**Repo mode** — user is inside a project directory or pointed at a repo:
- Read the project manifest: `package.json`, Unity `ProjectSettings/ProjectSettings.asset`, `project.godot`, `Cargo.toml`, `pyproject.toml`.
- Read any `README.md`, `GAMEDESIGN.md`, `GDD.md`, `notes.md`, `docs/`.
- List directory structure 2 levels deep.
- Sample 5-10 core gameplay files — movement controllers, game managers, level data, progression systems. Skip binaries (`.png`, `.fbx`, `.wav`, `.unity`, `.prefab`, `.blend`).
- Large repos (>500 files): lean on directory listing + targeted reads. Do not full-scan.

**Description mode** — user described verbally, no repo:
- Read what they've given.
- If description is thin (<3 sentences of real content), ask ONE clarifier: *"What's the core verb — tap, swipe, drag, match, build, steer, place? And what's the theme?"*

## Phase 2 — Mode fork

Use AskUserQuestion. **Examples-only, no jargon** (user may not be a game developer).

**Q1. Which of these games is closest to what you're making?** (Pick the nearest — exact match doesn't matter.)

- **a)** Subway Surfers, Flappy Bird, Helix Jump, Crossy Road — you swipe or tap, a session is 30 seconds to a couple of minutes, the kind of game you play waiting in line.
- **b)** Candy Crush, Royal Match, Clash Royale, Monopoly GO — levels, a shop, upgrades, you play a few rounds a day and collect stuff over weeks.
- **c)** Minecraft, Stardew Valley, Hades, Zelda, Balatro — you sit down for 30+ minutes, there's a world or story, skill and systems matter.
- **d)** I don't know yet — help me figure out what I'm making.

For **(d)**, run **Scoping sub-mode** first: three quick questions — *what's fun in 10 seconds?*, *how long is a session?*, *what pulls someone back tomorrow?* — then recommend a/b/c and re-enter Phase 2.

## Phase 3 — Intent elicitation

Per-mode topic subset:

| Mode | Topics asked |
|------|--------------|
| a (snack) | T2, T3, T4, T5, T6, T8 |
| b (collector) | T1, T2, T5, T7, T8, T9 |
| c (systems) | T1, T2, T3, T4, T5, T7, T8, T9 |

**Ask ONE topic at a time** via AskUserQuestion.

**Personalize sub-options to the specific game from Phase 1 context — never present the generic boxes alone.** Use Phase 1 files (level data, player abilities, theme) to generate concrete, game-specific options under each umbrella.

### Topics

**T1. How does fun accrue over time?**
Generic umbrella → personalize:
- Progression (stats / levels / power)
- Collection (things to gather)
- Environmental variety (new biomes / worlds signal progress)
- Skill growth (player becomes more skillful, game gets easier in their hands)
- Narrative (story unfolds)
- Social (leaderboards, friends, competition)
- *Other*

*Personalization example — a puzzle platformer where a robot collects batteries:*
- Progression → unlock robot abilities (double jump, magnet, shield)
- Collection → 200 batteries, hidden schematics, alt chassis unlocks
- Environmental variety → factory → underground mine → space station → data realm
- Skill growth → advanced tech (battery-dash, wall-jump chains)
- Narrative → the robot discovers why it was built
- Social → fastest-collection leaderboard

**T2. How does challenge scale with player skill?**
- Linear ramp
- Spike-and-rest rhythm
- Adaptive to player performance
- Player-chosen (easy / normal / hard)
- Player grows into it — same content, new tactics
- *Other*

**T3. What does a single action feel like?**
- Juice — screen shake, squash/stretch, particles per action
- Sound — distinct layered audio per action
- Hit-stop — brief pause on impact for weight
- Combo chains — visual cascade for sequences
- *Other*

Personalize by the game's main verb and existing art style.

**T4. Where does tension come from in a run?**
- Voluntary risk paths — shortcut, fever, high-reward lane
- Push-your-luck — keep going or bank
- Commitment — make a choice, live with it
- Time pressure
- Resource scarcity
- *Other*

**T5. What does losing feel like?**
- Instant restart, no penalty (Flappy Bird)
- Death-as-narrative (Hades — story acknowledges failure)
- Meaningful punishment (Dark Souls — dropped progress, run back)
- Soft retry with help
- Meta-progression survives (roguelike permanent unlocks)
- *Other*

**T6. What does the first 60 seconds teach?** (mostly mode a)
- 7-second concept read — playable in a muted ad clip
- Tutorial-as-play (Portal)
- Thrown in (Mario 1-1 — level teaches you)
- Hook first, explain later
- *Other*

**T7. How do good players stand out?**
- Speedrun / time optimization
- Hidden tech / advanced mechanics to discover
- Style points / combos / scoring
- Social visibility — streams, leaderboards, clips
- Optional challenges — no-hit, minimum-turn
- *Other*

**T8. What emotion should players feel overall?**
- Power / dominance
- Calm / zen
- Tension / thrill
- Curiosity / wonder
- Connection / community
- Humor / silliness
- *Other*

**T9. What's the meta loop?** (modes b/c only)
- Shop + currency sink
- Equipment / stats
- Character customization
- Live ops / seasonal events
- Social features — clans, friends, co-op
- No meta — the core carries everything
- *Other*

### Elicitation rules

- ONE topic at a time via AskUserQuestion.
- **Always personalize sub-options from Phase 1 context.** Never present the generic list alone.
- Multi-select allowed. "Other" slot for custom.
- Abstract pick → Pattern 1 pushback.
- Mismatched intent → Pattern 2 pushback.
- >5 total intents across topics → Pattern 3 pushback.
- Outcome stated without mechanism → Pattern 4 pushback.
- Smart-skip: if user's initial input already answers a topic specifically, confirm and skip.

## Phase 4 — Diagnosis

For each selected intent:

**Repo mode:**
- Does the code deliver on this intent? Point to specific files.
- If partial: name the gap.
- If absent: flag as a fix.

**Description mode:**
- Does the described design deliver on this intent?
- Partial or absent → fix.

Format per diagnosis:

```
### T1 — Fun over time
Stated intent: Collection — all 200 batteries, hidden schematics, alt chassis unlocks.
Current state: `Assets/Scripts/BatteryPickup.cs` handles counting but there's no tracker UI, no hidden-schematic data model, no chassis-unlock system.
Gap: tracker UI (S), schematic data + 20 hidden placements (M), chassis unlock system gated by milestones (L).
```

## Phase 5 — Output doc

Ensure save directory exists: `mkdir -p ~/.gstack/projects/{slug}/` before writing.

Write to `~/.gstack/projects/{slug}/{user}-{branch}-make-it-fun-{datetime}.md`.

Shape:

```markdown
# Make It Fun — {game name}

**Mode:** {a / b / c / d}
**Input:** {repo path or "description"}
**Date:** {datetime}

## Design Intent
Per-topic narrative — what you said, written back in your own words.

## Diagnosis
Per-topic block: stated intent / current state / gap.

## Fix List (ranked by impact / effort)

| # | Fix | Topic | File(s) | Effort |
|---|-----|-------|---------|--------|
| 1 | ... | T3 Juice | `Assets/Scripts/Player/Movement.cs` | S |
| 2 | ... | T1 Collection | new: `Systems/SchematicTracker.cs` | M |

## References
Games that did each fix well, keyed to fix number:
- Fix 1 (screen shake on impact) → Vlambeer's Nuclear Throne, Luftrausers
- Fix 2 (collection tracker UI) → Hollow Knight's map, Celeste's strawberry count

## Next
Run `/work` or `/blueprint` on the fix list above to implement. For juice/feel polish, also consider `/qa` for visual verification.
```

## Phase 6 — Review loop

Dispatch an Agent (general-purpose subagent) with **fresh context** to score the output doc 1-10 on:

1. **Intent elicited clearly** — each topic has a specific, non-category answer.
2. **Fixes tied to stated intent** — no orphan fixes.
3. **Fixes concrete** — file paths + S/M/L effort size.
4. **Pushback happened where needed** — abstract picks challenged, mismatches flagged.

Prompt the reviewer with only the output doc — not the brainstorming conversation. This ensures genuine adversarial independence.

Max 3 iterations. If reviewer returns the same issues on consecutive iterations, persist them as "Reviewer Concerns" at the end of the doc and ship as DRAFT.

**Advisory, not gating.** Even if review fails, the doc ships.

## Phase 7 — Handoff

End the doc with:

> **Next:** run `/work` or `/blueprint` on the fix list above to implement. For juice/feel polish, also consider `/qa` for visual verification.

Do not auto-chain. User decides when to execute.

## Reference library

**Mode a (snack — Subway Surfers, Flappy Bird, Helix Jump):**
- Juice: Vlambeer (Nuclear Throne, Luftrausers), Jan Willem Nijman's *Art of Screenshake*, Jonasson & Purho's *Juice it or lose it*
- Risk/reward: Helix Jump (fever mode), aquapark.io (shortcut lanes), Stack (speed ramp), Crossy Road (chicken cross count)
- First 7s concept read: Flappy Bird, Stack, Crossy Road — the ad shows the whole game
- Snackability: Subway Surfers (infinite runner), Color Road (lane switch)

**Mode b (collector — Candy Crush, Royal Match, Clash Royale):**
- Progression: Candy Crush (level saga map), Royal Match (renovation meta), Homescapes (story layers)
- Meta loops: Clash Royale (clan wars, seasons), Monopoly GO (board events), Coin Master (village progression)
- Collection: Coin Master (card sets), Royal Match (decoration rooms), Pokémon GO (Pokédex)
- Shop/currency: Clash Royale (chests + timers), Candy Crush (boosters + lives)

**Mode c (systems — Minecraft, Stardew Valley, Hades, Balatro):**
- Depth / skill expression: Balatro (joker synergies), Hades (boon combos), Slay the Spire (relic interactions), Dwarf Fortress (emergent systems)
- Failure design: Hades (death-as-narrative + hall dialogue), Celeste (instant retry + death animation), Dark Souls (meaningful loss + bonfire)
- Content pacing: Hollow Knight (ability gates), Stardew Valley (seasonal reveals), Zelda BOTW (shrine distribution)
- Skill growth: Super Meat Boy (replay old levels with new skill), Hollow Knight (pogo tech)

## Do not

- Write game code or scaffold projects.
- Give time-based estimates of any kind.
- Validate abstract intent picks without pushback.
- Chain to another skill automatically.
- Invent personalized sub-options without evidence — if Phase 1 didn't give enough context, ask for more before eliciting.
