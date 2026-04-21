---
name: make-it-fun
description: Game design audit — elicits designer intent per design topic, diagnoses the gap between intent and the current game (repo or verbal description), outputs an effort-sized (S/M/L) fix list with references to games that did each fix well. Use when asked to "make it fun", "make my game fun", "audit my game", "is this fun", or "review my game design". Proactively suggest when the user is iterating on a game and asking what's missing or not landing. Two input modes — repo (reads the code) or description (Socratic). Four game-type forks with ultra-popular examples (Subway Surfers / Candy Crush / Minecraft / unsure). Standalone — no dependencies on other skill systems. For non-game products use /gamify instead.
---

# /make-it-fun

Game design audit. Elicits designer intent topic-by-topic, diagnoses the gap vs. current state, outputs an effort-sized fix plan.

## Hard gate

- No code. No scaffolding. Output is a design audit document.
- Saves to `~/.pgs/audits/{slug}/{datetime}-make-it-fun.md`. Create the directory with `mkdir -p ~/.pgs/audits/{slug}/` before writing.
  - `{slug}` derives from (first non-empty wins):
    1. `basename $(git remote get-url origin 2>/dev/null | sed 's/\.git$//')` (repo name)
    2. `basename "$(pwd)"` (CWD basename)
    3. `"standalone"` (fallback)
  - `{datetime}` format: `YYYY-MM-DD-HHMM`.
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

For **(d)**, run **Phase 2a — Scoping** below before Phase 3. For a/b/c, skip directly to Phase 3.

## Phase 2a — Scoping sub-mode (only if user picked mode d)

Three questions, **asked one at a time** via AskUserQuestion.

**S1. What's fun about this game in the first 10 seconds?**
Free-form. If the user can't answer, record it in the output doc as a red flag (*"No stated 10-second hook"*) and continue.

**S2. How long is a single session expected to be?**
- Under 2 minutes → mode **a** signal (snack)
- 3–15 minutes → mode **b** signal (collector)
- 30+ minutes → mode **c** signal (systems)
- Don't know → weak signal; rely on S3

**S3. What pulls someone back tomorrow?**
- Nothing yet / haven't thought about that → mode **a** signal
- A new level or episode → mode **b** signal
- They want to get better at a specific skill → mode **c** signal
- They want to see what happens next in a story → mode **c** signal
- Their friends are playing → any mode (social)
- A daily reward or limited event → mode **b** signal

**Recommend a mode** based on the majority signal across S2 + S3. Re-present Q1 with the recommendation pre-selected. If the user picks a different mode than recommended, note the discrepancy in the output doc as a "Reviewer Concern" but respect the choice.

Proceed to Phase 3 with the chosen mode's topic subset.

## Phase 3 — Intent elicitation

Per-mode topic subset:

| Mode | Topics asked |
|------|--------------|
| a (snack) | T2, T3, T4, T5, T6, T8 |
| b (collector) | T1, T2, T5, T7, T8, T9 |
| c (systems) | T1, T2, T3, T4, T5, T7, T8, T9 |

**Ask ONE topic at a time** via AskUserQuestion.

### Personalization gate

Before presenting a topic, verify: **can you generate ≥4 game-specific sub-options from Phase 1 evidence?**

- **Yes:** present personalized sub-options labeled by the specific system/feature/file from the repo or description, alongside generic umbrellas.
- **No:** loop back to Phase 1 and ask targeted questions — *"What's the core verb? The theme? The main obstacle/enemy/goal? What's already implemented?"* — until you can generate ≥4 specific options. **Do not proceed with only generic boxes.**

### Describe-the-feel fallback

Every topic's sub-option list ends with:

> **❓ I don't know what these mean — describe them by what they feel like.**

If the user picks this, switch to **describe-the-feel mode** for that topic: present a multi-select of plain-language *experience* descriptions, each tagged with the game-dev term and one example game. This lets non-game-dev users describe intent without knowing terminology.

**Example — T4 (tension) in describe-the-feel mode:**

> *Describe what tension should feel like in your game — pick any that apply:*
> - A sudden moment where stakes jump and so does the reward *(→ Fever mode, e.g. Helix Jump)*
> - A choice where going harder pays out more *(→ High-risk lane, e.g. aquapark.io)*
> - A branch in the path that's harder but has shortcuts *(→ Shortcut, e.g. Subway Surfers rail segments)*
> - A ticking clock that makes you rush *(→ Time pressure, e.g. Overcooked)*
> - Limited resources so you have to choose carefully *(→ Scarcity, e.g. XCOM ammo)*
> - Commitment moments — you pick and you're stuck with it *(→ Commitment, e.g. Slay the Spire relic choice)*
> - *Other: [write your own]*

The same translation pattern applies to T1–T9. **Always include at least one real game example per feel-description** — the example teaches the term.

### Mode-switch escape hatch

If **three or more intents in a row conflict with the chosen mode** (e.g., user picked mode **a** but keeps picking mode-c-shaped intents like long-term narrative, deep skill expression, 30-minute session shapes), **pause elicitation** and ask:

> *"The intents you're picking look more like mode {X} than mode {Y} — {specific reason}. Should we:*
> - *(1) switch modes and re-ask from T1,*
> - *(2) keep going in the current mode and flag the mismatch in the output, or*
> - *(3) let me describe what I actually want and you'll re-classify?"*

If the user picks (3), re-enter Phase 2a. Otherwise proceed accordingly.

### Topics

**T1. How does fun accrue over time?**
Generic umbrella → personalize from Phase 1:
- Progression (stats / levels / power)
- Collection (things to gather)
- Environmental variety (new biomes / worlds signal progress)
- Skill growth (player becomes more skillful, game gets easier in their hands)
- Narrative (story unfolds)
- Social (leaderboards, friends, competition)
- *Other*
- **❓ I don't know what these mean — describe them by feel**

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
- **❓ I don't know what these mean — describe them by feel**

**T3. What does a single action feel like?**
- Juice — screen shake, squash/stretch, particles per action
- Sound — distinct layered audio per action
- Hit-stop — brief pause on impact for weight
- Combo chains — visual cascade for sequences
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T4. Where does tension come from in a run?**
- Voluntary risk paths — shortcut, fever, high-reward lane
- Push-your-luck — keep going or bank
- Commitment — make a choice, live with it
- Time pressure
- Resource scarcity
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T5. What does losing feel like?**
- Instant restart, no penalty (Flappy Bird)
- Death-as-narrative (Hades — story acknowledges failure)
- Meaningful punishment (Dark Souls — dropped progress, run back)
- Soft retry with help
- Meta-progression survives (roguelike permanent unlocks)
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T6. What does the first 60 seconds teach?** (mostly mode a)
- 7-second concept read — playable in a muted ad clip
- Tutorial-as-play (Portal)
- Thrown in (Mario 1-1 — level teaches you)
- Hook first, explain later
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T7. How do good players stand out?**
- Speedrun / time optimization
- Hidden tech / advanced mechanics to discover
- Style points / combos / scoring
- Social visibility — streams, leaderboards, clips
- Optional challenges — no-hit, minimum-turn
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T8. What emotion should players feel overall?**
- Power / dominance
- Calm / zen
- Tension / thrill
- Curiosity / wonder
- Connection / community
- Humor / silliness
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T9. What's the meta loop?** (modes b/c only)
- Shop + currency sink
- Equipment / stats
- Character customization
- Live ops / seasonal events
- Social features — clans, friends, co-op
- No meta — the core carries everything
- *Other*
- **❓ I don't know what these mean — describe them by feel**

### Elicitation rules

- ONE topic at a time via AskUserQuestion.
- **Personalization gate:** ≥4 game-specific sub-options required, else loop back to Phase 1.
- **Describe-the-feel fallback** available on every topic.
- **Mode-switch escape hatch** triggers after 3 mismatched intents in a row.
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

Ensure save directory exists: `mkdir -p ~/.pgs/audits/{slug}/` before writing.

Write to `~/.pgs/audits/{slug}/{datetime}-make-it-fun.md`.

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

## Reviewer Concerns
(Only if Phase 6 surfaced any. Omit otherwise.)

## Next
Implement the fix list. If you have an execution skill (e.g. `/work`, `/blueprint`, or your own workflow), hand off to it. Otherwise work the list manually.
```

## Phase 6 — Review loop

Dispatch an Agent (general-purpose subagent) with **fresh context** to score the output doc 1-10 on:

1. **Intent elicited clearly** — each topic has a specific, non-category answer.
2. **Fixes tied to stated intent** — no orphan fixes.
3. **Fixes concrete** — file paths + S/M/L effort size.
4. **Pushback happened where needed** — abstract picks challenged, mismatches flagged.

Prompt the reviewer with only the output doc — not the brainstorming conversation. Fresh context ensures genuine independence.

Max 3 iterations. If reviewer returns the same issues on consecutive iterations, persist them as "Reviewer Concerns" at the end of the doc and ship as DRAFT.

**Advisory, not gating.** Even if review fails, the doc ships.

## Phase 7 — Handoff

End the doc with:

> **Next:** implement the fix list. If you have an execution skill (e.g. `/work`, `/blueprint`, or your own workflow), hand off to it. Otherwise work the list manually.

Do not auto-chain. User decides when/how to execute.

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
- **Assume the user knows game-dev terminology** — always offer the describe-the-feel fallback.
- **Present only generic sub-options** — if Phase 1 context is thin, loop back and ask before eliciting.
- Depend on any other skill system (gstack, plugins, etc.) — this skill is standalone.
