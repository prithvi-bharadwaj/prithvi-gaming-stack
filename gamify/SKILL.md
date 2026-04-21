---
name: gamify
description: Gamification audit for non-game products — elicits designer intent per topic, diagnoses the gap vs. current product (repo or description), outputs an effort-sized (S/M/L) fix list with references to products that did it well. Use when asked to "gamify", "gamify this", "add game mechanics", or "make this habit-forming". For non-game products only (fitness, learning, productivity, social, finance, dev tools). For actual games use /make-it-fun instead. Four product forks with ultra-popular examples (Duolingo / LinkedIn / GitHub / Robinhood). Includes mandatory anti-gamification audit with a seeded dark-pattern catalog to prevent dark patterns. Standalone — no dependencies on other skill systems.
---

# /gamify

Gamification audit for non-game products. Elicits intent, diagnoses gap, outputs effort-sized plan with anti-manipulation guardrails.

## Hard gate

- No code. No scaffolding. Output is an audit document.
- Saves to `~/.pgs/audits/{slug}/{datetime}-gamify.md`. Create the directory with `mkdir -p ~/.pgs/audits/{slug}/` before writing.
  - `{slug}` derives from (first non-empty wins):
    1. `basename $(git remote get-url origin 2>/dev/null | sed 's/\.git$//')`
    2. `basename "$(pwd)"`
    3. `"standalone"`
  - `{datetime}` format: `YYYY-MM-DD-HHMM`.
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

**Default to (a)** if uncertain, but ask unless Phase 1 made it clear. **All four modes fully supported.**

## Phase 3 — Intent elicitation

Per-mode topic emphasis:

| Mode | Topics asked | Notes |
|------|--------------|-------|
| a (habit/health/learning) | T1, T2, T3, T7 (+ T5 light) | Default mode |
| b (social/community) | T6, T3, T2, T7 | Reputation-heavy |
| c (professional/productivity) | T2, T4, T5 | **Light touch mode** — fewer topics |
| d (finance/commerce) | T2, T5, T7 | **Heavy anti-gamification** — T7 mandatory and expanded |

ONE topic at a time. **Personalize sub-options to the specific product from Phase 1 — never present generic boxes alone.**

### Personalization gate

Before presenting a topic, verify: **can you generate ≥4 product-specific sub-options from Phase 1 evidence?**

- **Yes:** present personalized sub-options labeled by specific features/screens/flows from the product.
- **No:** loop back to Phase 1. Ask — *"What's the main user action? What screens exist? What's the business model? Who's the target user?"* — until ≥4 specific options are available. **Do not proceed with only generic boxes.**

### Describe-the-feel fallback

Every topic's sub-option list ends with:

> **❓ I don't know what these mean — describe them by what they feel like.**

If the user picks this, switch to **describe-the-feel mode** for that topic: present plain-language experience descriptions tagged with the gamification term and one example product.

**Example — T1 (returning tomorrow) in describe-the-feel mode:**

> *Describe what pulls users back tomorrow — pick any that apply:*
> - A number that only keeps growing if I open it daily *(→ Streak, e.g. Duolingo, Snapchat)*
> - Something new waits for me each day *(→ Daily reward, e.g. Monopoly GO)*
> - I never know exactly what I'll get when I open it *(→ Variable reinforcement, e.g. TikTok feed)*
> - A friend did something and I want to react *(→ Social pull, e.g. BeReal, Messenger)*
> - It plugs into something I already do daily *(→ Habit stacking, e.g. Strava auto-import from Apple Watch)*
> - *Other*

Same pattern for T1–T7. **Always include at least one real product example per feel-description.**

### Mode-switch escape hatch

If **three or more intents in a row conflict with the chosen mode** (e.g., user picked mode **c** professional but keeps picking heavy social-status intents), **pause elicitation** and ask:

> *"The intents you're picking look more like mode {X} than mode {Y} — {specific reason}. Should we:*
> - *(1) switch modes and re-ask,*
> - *(2) keep going in current mode and flag the mismatch, or*
> - *(3) let me describe the product again and you'll re-classify?"*

### Topics

**T1. What makes users open the app tomorrow?**
- Streaks — consecutive-day counter
- Daily reward — something new each day
- Variable reinforcement — unpredictable payoff
- Social pull — friend did something, prompts to react
- Habit stacking — tied to an existing routine
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T2. How does a user feel progress?**
- XP bar filling
- Completion percentage
- Unlocked feature or level
- Profile fullness / setup completeness
- Level-up moment with visual payoff
- Streak or counter that grows visibly
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T3. What's the collection?**
- Badges / achievements (must mark real progress)
- Unlockable features
- Cosmetics / themes
- Earned titles or ranks
- Historical stats / visualization (Spotify Wrapped, GitHub graph)
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T4. Where's the voluntary risk/reward?**
- Optional challenges — harder path for more reward
- Stretch goals — aim higher for bonus
- Bonus side tasks — skippable, rewarded
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T5. What's the onboarding hook?**
- First fun moment in <60 seconds
- Quick-win in first session
- Show the long-term payoff up front
- Personalize immediately — ask prefs, generate content
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T6. What's the status / social angle?**
- Leaderboards — public or friend-only
- Shareable wins — screenshot-ready moments
- Public profile showing earned things
- Rank or tier
- Community signal (karma, reputation, trust)
- *Other*
- **❓ I don't know what these mean — describe them by feel**

**T7. Where could gamification HURT the product?** (MANDATORY — never skip)

**Seed catalog — pick any that apply (or add custom):**
- **Extrinsic rewards killing intrinsic motivation** — users already love the activity; points would cheapen it. (Deci & Ryan SDT)
- **Loss aversion engineered for monetization** — make users feel bad about losing streaks/progress so they pay to restore. (e.g. pay-to-recover streaks, aggressive Duolingo push copy)
- **Manipulative notifications** — nag loops instead of real in-product pull
- **FOMO / fake urgency** — countdown timers on things that aren't actually scarce, limited-time claims that repeat weekly
- **Addictive loops on vulnerable populations** — kids, teens, people with addiction history, financially distressed users
- **Engagement-for-engagement-sake** — retention metrics that don't tie to real user value (esp. in finance, health)
- **Pay-to-advance gatekeeping** — mechanics that slow natural progress to sell shortcuts
- **Comparison-driven shame** — leaderboards that punish rather than motivate; ranks that humiliate the bottom decile
- **Dark-pattern cosmetics / gacha** — loot-box-style mystery rewards, random drops gated by spend
- **Inauthentic achievements** — badges that don't mark real progress (clicking three times = "Power User")
- *Other — write your own*
- **❓ I don't know what these mean — describe them by feel**

**For T7, force the user to name at least one risk.** If they say "none", pushback: *"Every gamification has risk. Pick the least risky one from the list, even if you think it's small. We'll design around it."*

### Elicitation rules

- ONE topic at a time via AskUserQuestion.
- **Personalization gate:** ≥4 product-specific sub-options required, else loop back to Phase 1.
- **Describe-the-feel fallback** available on every topic.
- **Mode-switch escape hatch** triggers after 3 mismatched intents.
- Multi-select + "Other" slot.
- Hollow pick → Pattern 1. Dark-pattern pick → Pattern 2. Wrong-fit pick → Pattern 3. Nagging pick → Pattern 4.
- **T7 can never be skipped**, even if user's initial input seems to address it.
- Smart-skip applies to T1–T6 only; T7 always runs.

## Phase 4 — Diagnosis

For each selected intent:

**Repo mode:**
- Does the code deliver? File paths.
- Partial → name the gap.
- Absent → fix.

**Description mode:**
- Does the described product deliver?
- Partial/absent → fix.

Format:

```
### T1 — Returning tomorrow
Stated intent: Streaks — consecutive-day meditation streak with streak-freeze earned after 7 consecutive days.
Current state: `src/notifications/daily.ts` sends reminders, but `User` model has no `streakCount` field, no freeze logic.
Gap: schema migration (S), streak-increment + break logic (M), freeze earn/spend (M).
```

## Phase 5 — Output doc

Ensure save directory exists: `mkdir -p ~/.pgs/audits/{slug}/` before writing.

Write to `~/.pgs/audits/{slug}/{datetime}-gamify.md`.

Shape:

```markdown
# Gamify — {product name}

**Mode:** {a / b / c / d}
**Input:** {repo path or "description"}
**Date:** {datetime}

## Design Intent
Per-topic narrative — what you said, written back in your own words.

## Anti-Gamification Audit
User-flagged risks from T7 + skill-identified risks + explicit recommendations against. Always present, always product-specific.

## Diagnosis
Per-topic: stated intent / current state / gap.

## Fix List (ranked by impact / effort)

| # | Fix | Topic | File(s) | Effort |
|---|-----|-------|---------|--------|
| 1 | Add streakCount field + increment logic | T1 | `src/models/User.ts`, `src/services/streak.ts` | M |
| 2 | Earned streak freeze after 7 days | T1 | `src/services/streak.ts` | M |

## References
Products that did each fix well, keyed to fix number.

## Reviewer Concerns
(Only if Phase 6 surfaced any.)

## Next
Implement the fix list. After implementation, re-run `/gamify` focusing on T7 to audit for dark patterns that may have emerged during build. If you have an execution skill, hand off to it.
```

## Phase 6 — Review loop

Dispatch an Agent (general-purpose subagent) with **fresh context** to score the output doc 1-10 on:

1. **Intent elicited clearly** — non-category answers per topic.
2. **Fixes tied to stated intent** — no orphans.
3. **Fixes concrete** — file paths + S/M/L.
4. **Anti-gamification audit present and specific** — not hand-waved. Must name actual risks for the specific product.

Max 3 iterations. Same DRAFT-ship policy. Advisory, not gating.

## Phase 7 — Handoff

End the doc with:

> **Next:** implement the fix list. After implementation, re-run `/gamify` focusing on T7 to audit for dark patterns. If you have an execution skill (e.g. `/work`, `/blueprint`, or your own workflow), hand off to it. Otherwise work the list manually.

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
- **Assume the user knows gamification terminology** — always offer describe-the-feel fallback.
- **Present only generic sub-options** — if Phase 1 context is thin, loop back and ask before eliciting.
- Depend on any other skill system (gstack, plugins, etc.) — this skill is standalone.
