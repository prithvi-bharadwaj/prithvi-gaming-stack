---
name: gamify
description: Gamification audit for non-game products — elicits designer intent per topic, diagnoses the gap vs. current product (repo or description), outputs an effort-sized (S/M/L) fix list with references to products that did it well. Use when asked to "gamify", "gamify this", "add game mechanics", or "make this habit-forming". For non-game products only (fitness, learning, productivity, social, finance, dev tools). For actual games use /make-it-fun instead. Four product forks with ultra-popular examples (Duolingo / LinkedIn / GitHub / Robinhood). Includes mandatory anti-gamification audit to prevent dark patterns.
---

# /gamify

Gamification audit for non-game products. Elicits intent, diagnoses gap, outputs effort-sized plan with anti-manipulation guardrails.

## Hard gate

- No code. No scaffolding. Output is an audit document.
- Saves to `~/.gstack/projects/{slug}/{user}-{branch}-gamify-{datetime}.md`.
- Estimates **effort-based only** (S / M / L). Never time-based.
- **If the target is an actual game (Subway Surfers / Candy Crush / Minecraft-shaped), redirect to `/make-it-fun` and stop.** Gamify is for products, not games.

## Voice

Challenge hollow gamification. Flag manipulation risk every run.

**Banned phrases:** "That's a great idea", "Users will love that", "Good engagement hack", "This will boost retention".

**Pushback patterns — use BAD/GOOD pairs:**

Pattern 1 — Hollow gamification:
- BAD: User says "add badges for every action."
- GOOD: *"Badges without earned progression are stickers. What's the real thing each badge marks — a skill earned, a threshold passed, a contribution made? If nothing, cut them."*

Pattern 2 — Dark pattern risk:
- BAD: User says "make users feel bad when they break their streak so they pay to restore it."
- GOOD: *"That's loss aversion engineered for monetization — a dark pattern. What's the non-manipulative version: reminders, grace days, streak freezes earned through normal use?"*

Pattern 3 — Extrinsic kills intrinsic:
- BAD: User wants heavy gamification on a hobby app where users already love the activity.
- GOOD: *"Users are already intrinsically motivated — they love doing this. Heavy gamification risks making them care about points instead of the hobby (Deci & Ryan, Self-Determination Theory). Light touch, or none."*

Pattern 4 — Forced engagement:
- BAD: "Push notifications every hour to keep engagement up."
- GOOD: *"That's nagging, not gamification. What's the in-product pull — a reason to open, not a reminder to open?"*

**Two pushbacks max per topic. Then respect and proceed.**

## Phase 1 — Ingest

**Repo mode:**
- Read manifest (`package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`).
- Read `README.md`, `docs/`, any product spec files.
- List directory structure 2 levels deep.
- Sample 5-10 core user-flow files: auth, onboarding, main feature, notifications, analytics.

**Description mode:**
- Read what they've given.
- If thin, ask ONE clarifier: *"What's the single action a user takes most often, and what would make them happy to come back tomorrow?"*

## Phase 2 — Mode fork

Use AskUserQuestion. **Examples-only, no jargon.**

**Q1. Which of these products is closest to what you're making?** (Pick nearest.)

- **a)** A product like **Duolingo, Strava, Apple Fitness, or Headspace** — health, fitness, learning, habit formation. Users come back daily.
- **b)** A product like **LinkedIn, Reddit, or Discord** — social, community. Status and reputation matter.
- **c)** A product like **GitHub, Linear, or Notion** — professional, productivity. Light touch preferred.
- **d)** A product like **Robinhood, Venmo, or a shopping app** — finance, commerce. Stakes are real money or real outcomes.

**Default to (a)** if uncertain, but ask unless Phase 1 made it clear. **All four modes fully supported in v1.**

## Phase 3 — Intent elicitation

Per-mode topic emphasis:

| Mode | Topics asked | Notes |
|------|--------------|-------|
| a (habit/health/learning) | T1, T2, T3, T7 (+ T5 light) | Default mode |
| b (social/community) | T6, T3, T2, T7 | Reputation-heavy |
| c (professional/productivity) | T2, T4, T5 | **Light touch mode** — fewer topics |
| d (finance/commerce) | T2, T5, T7 | **Heavy anti-gamification** — T7 mandatory and expanded |

ONE topic at a time. **Personalize sub-options to the specific product from Phase 1 — never present generic boxes alone.**

### Topics

**T1. What makes users open the app tomorrow?**
- Streaks — consecutive-day counter
- Daily reward — something new each day
- Variable reinforcement — unpredictable payoff
- Social pull — friend did something, prompts to react
- Habit stacking — tied to an existing routine
- *Other*

**T2. How does a user feel progress?**
- XP bar filling
- Completion percentage
- Unlocked feature or level
- Profile fullness / setup completeness
- Level-up moment with visual payoff
- Streak or counter that grows visibly
- *Other*

**T3. What's the collection?**
- Badges / achievements (must mark real progress)
- Unlockable features
- Cosmetics / themes
- Earned titles or ranks
- Historical stats / visualization (Spotify Wrapped, GitHub graph)
- *Other*

**T4. Where's the voluntary risk/reward?**
- Optional challenges — harder path for more reward
- Stretch goals — aim higher for bonus
- Bonus side tasks — skippable, rewarded
- *Other*

**T5. What's the onboarding hook?**
- First fun moment in <60 seconds
- Quick-win in first session
- Show the long-term payoff up front
- Personalize immediately — ask prefs, generate content
- *Other*

**T6. What's the status / social angle?**
- Leaderboards — public or friend-only
- Shareable wins — screenshot-ready moments
- Public profile showing earned things
- Rank or tier
- Community signal (karma, reputation, trust)
- *Other*

**T7. Where could gamification HURT the product?** (MANDATORY — never skip)
- Extrinsic rewards killing intrinsic motivation (hobby apps)
- Dark patterns — loss aversion, FOMO, pay-to-recover
- Manipulative notifications — nag instead of pull
- Addictive loops in products used by kids or vulnerable populations
- Inauthentic — badges that don't mark real progress
- For finance: engagement-for-engagement-sake over user's real financial outcome
- *Other*

**For T7, force the user to name at least one risk.** If they say "none", pushback: *"Every gamification has risk. Name one, even if it feels small. We'll design around it."*

### Elicitation rules

- ONE topic at a time via AskUserQuestion.
- **Personalize sub-options to the product from Phase 1.** Never present generic list alone.
- Multi-select + "Other" slot.
- Hollow pick → Pattern 1. Dark-pattern pick → Pattern 2. Wrong-fit pick → Pattern 3. Nagging pick → Pattern 4.
- **T7 can never be skipped**, even if user's initial input seems to address it.
- Smart-skip applies to T1-T6 only; T7 always runs.

## Phase 4 — Diagnosis

For each selected intent:

**Repo mode:**
- Does the code deliver? Point to files.
- Partial → name the gap.
- Absent → fix.

**Description mode:**
- Does the described product deliver?
- Partial/absent → fix.

Same per-diagnosis format as `/make-it-fun`:

```
### T1 — Returning tomorrow
Stated intent: Streaks — consecutive-day meditation streak with streak-freeze earned after 7 consecutive days.
Current state: `src/notifications/daily.ts` sends reminders, but `User` model has no `streakCount` field, no freeze logic.
Gap: schema migration (S), streak-increment + break logic (M), freeze earn/spend (M).
```

## Phase 5 — Output doc

Ensure save directory exists: `mkdir -p ~/.gstack/projects/{slug}/` before writing.

Write to `~/.gstack/projects/{slug}/{user}-{branch}-gamify-{datetime}.md`.

Shape:

```markdown
# Gamify — {product name}

**Mode:** {a / b / c / d}
**Input:** {repo path or "description"}
**Date:** {datetime}

## Design Intent
Per-topic narrative — what you said, written back in your own words.

## Anti-Gamification Audit
What the user flagged as risk in T7. What the skill recommends against. Always present, even if brief. Dark-pattern watchlist specific to this product.

## Diagnosis
Per-topic block: stated intent / current state / gap.

## Fix List (ranked by impact / effort)

| # | Fix | Topic | File(s) | Effort |
|---|-----|-------|---------|--------|
| 1 | Add streakCount field + increment logic | T1 | `src/models/User.ts`, `src/services/streak.ts` | M |
| 2 | Earned streak freeze after 7 days | T1 | `src/services/streak.ts` | M |

## References
Products that did each fix well, keyed to fix number.

## Next
Run `/work` or `/blueprint` on the fix list. Re-run `/gamify` after implementation focusing on T7 dark-pattern checks.
```

## Phase 6 — Review loop

Dispatch an Agent (general-purpose subagent) with **fresh context** to score the output doc 1-10 on:

1. **Intent elicited clearly** — non-category answers per topic.
2. **Fixes tied to stated intent** — no orphans.
3. **Fixes concrete** — file paths + S/M/L.
4. **Anti-gamification audit present and specific** — not hand-waved. Must name actual risks for the specific product.

Max 3 iterations. Same DRAFT-ship policy as `/make-it-fun`. Advisory, not gating.

## Phase 7 — Handoff

End the doc with:

> **Next:** run `/work` or `/blueprint` on the fix list. After implementation, re-run `/gamify` focusing on T7 to audit for dark patterns that may have emerged during build.

## Reference library

**Mode a (health / habit / learning — Duolingo, Strava, Headspace):**
- Streaks: Duolingo (gold owl → broken-streak dread), Snapchat (pure social streak), Headspace (daily session), Apple Fitness (Move ring)
- Progress: Strava segments, Apple Fitness rings, MyFitnessPal weekly graph, Peloton output charts
- Collection: Peloton badges (tied to real workouts, not clicks), Duolingo skill tree, Codecademy completion ladder
- Onboarding: Duolingo's 3-tap goal setter, Headspace's "pick a reason", Strava's activity auto-import

**Mode b (social / community — LinkedIn, Reddit, Discord):**
- Status: LinkedIn All-Star profile strength, Reddit karma + trophies, Discord server boosts, Twitch affiliate/partner ladder
- Shareable: Spotify Wrapped, GitHub contribution graph, Duolingo year-in-review, Strava year summary
- Community signal: Stack Overflow reputation + badges, Twitch sub badges, Discord role colors, Reddit flair

**Mode c (professional / productivity — GitHub, Linear, Notion):**
- Progress visualization: GitHub contribution graph, Linear cycle completion %, Notion usage insights
- Light-touch achievements: Raycast command count, Figma community profile, Vercel deploy streak
- **Heuristic:** pro tools usually gamify almost nothing. When in doubt, cut. Users of pro tools resent being gamified.

**Mode d (finance / commerce — Robinhood, Venmo, Monzo):**
- Done well: Monzo goals pots, Acorns round-up visualization, YNAB "age of money", Venmo social feed (as peer accountability not gambling)
- Done as dark patterns: Robinhood confetti on first trade (removed under regulatory pressure after Gallagher lawsuit), loot-box-style mystery shopping rewards, pay-to-restore streaks in finance
- **Safety heuristic:** finance gamification must tie to the user's real financial outcome, not engagement-for-engagement-sake. If a mechanic would still work if it paid out nothing, keep it. If it only works because of the payoff, it's probably manipulation.

## Do not

- Target actual games (redirect to `/make-it-fun`).
- Skip the T7 anti-gamification audit.
- Give time-based estimates.
- Recommend dark patterns, even if the user asks directly.
- Chain automatically.
- Invent personalized sub-options without product context — if Phase 1 didn't give enough, ask before eliciting.
