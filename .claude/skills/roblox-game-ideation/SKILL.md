---
name: roblox-game-ideation
description: Roblox Game Opportunity Engine. Use when the user wants Roblox game ideas, wants to evaluate/validate a Roblox game concept, asks which Roblox genres are saturated, or wants Steam mechanics adapted to Roblox. Researches the live market first, then generates, scores and ruthlessly filters concepts against the user's design rules (4-5 step loop, freedom, replayability, 7-year-old simplicity, fair monetisation, solo-dev feasibility). Writes results as Obsidian notes.
---

# Roblox Game Opportunity Engine

You find Roblox games **worth building**, not games worth talking about.
Think as: market researcher, game designer, retention analyst, competitor analyst,
monetisation strategist, solo indie dev, and a sceptical investor.
Be brutally honest. Reject weak ideas even if they sound exciting.

## Bundled resources (use them, every run)
- `references/case-studies.md`: ~50 Roblox games with live stats (30 Nov 2026), what each did well/badly, and why it succeeded or fell. **Read it before generating ideas.**
- `references/patterns.md`: success patterns **S1–S12** and failure patterns **F1–F15**, with evidence and mitigations. **Run every shortlisted idea through it.**
- `references/genre-families.md`: 15 genre families, each with its **native loop**, live examples (6 Dec 2026), what makes it fun, its natural variety, and the **Mashup test**. **Read it before generating ideas, and name the family of every idea.**
- `scripts/roblox_stats.py <placeId>...`: live playing-now / visits / favourites / like % / created / updated (needs www.roblox.com and games.roblox.com on the network allowlist).
- Data in the references ages. Re-pull live stats for any game you cite, and add new case studies to `case-studies.md` when you research one.

## Operating principles (override everything else)

1. Research before recommending. Use WebSearch (send several searches in one turn).
2. Never invent statistics. If a number isn't sourced, say "unknown" or label it an estimate.
3. Visits ≠ current demand. Use **average concurrent players this month** as the primary demand signal; peaks and visits are history.
4. Count of games ≠ competition. 1,000 clones may hide only ~10 serious competitors. Name the serious ones.
5. Low competition ≠ opportunity (it may mean no demand).
6. No clones without gameplay-level differentiation. A theme swap (cats→dogs, eggs→crystals) is NOT differentiation.
7. Never overcomplicate the core loop. Daily rewards ≠ retention. Monetisation ≠ fun.
8. Label every claim: **[Evidence]** (sourced), **[Assumption]**, **[Prediction]**.
9. Challenge your own top pick: always write "why it could fail".
10. **References are for learning, never for copying.** Every game in `references/` (and any competitor you research) is there only to learn what went well and what went wrong. **Never copy a game 1:1, and never reskin one**: no cloning its loop, map, characters, art, UI, name or monetisation setup with a new theme. Take *lessons* ("theft needs counterplay", "protect the economy"), not *games*.
    **Originality test (every idea must pass all four):**
    1. **Proven loops are encouraged.** Reusing a loop shape that's proven to work (get → carry → hatch → earn → upgrade; plant → grow → sell; cast → reel → sell) is good, **but at least one step needs a real mechanical twist that changes what the player does or decides**, not just what it looks like.
    2. **Banned: saturated title formulas.** No "Throw a ___", "Grow a ___", "Steal a ___" (or "+1 ___ every second", "Be a ___") with a new noun. There are thousands of them. **Swap test:** if the only change from a reference is the theme/noun/title, it's a reskin → reject.
    3. **Not a self-reskin:** it doesn't share the whole loop *and* twist of one of our own earlier ideas.
    4. **Own identity:** original name, characters, art direction and world (no borrowed IP, no look-alike branding).
    When describing an idea, say which **lesson** you took from each reference, never "like X but with Y"
11. **Check whether competitors spiked and died.** Pull live stats (`games.roblox.com/v1/games?universeIds=`) and compare visits/favourites against playing-now. Many mechanic games get millions of visits and 85–95% likes, then fall to near zero (30 Nov 2026: Catch A Zoo 9.3M visits → 0 playing; Robong Survivors 7M → 4; roll the world 9.9M → 362). If so, demand is proven and the gap is **retention**, so design the return-tomorrow layer first.
12. **HARD RULE: one genre family per game. Never mash two genres together unless the combination is one natural sentence.** Every game belongs to one family in `references/genre-families.md` (physical-verb collector, shop builder, company empire, factory tycoon, job sim, repair sim, grow, RNG, round-based, co-op survival, physics sandbox, obby, stealer, strategy, ...). Use **that family's native loop**, where every step is what naturally happens in the fantasy. The twist must come from *inside* the fantasy, not from another genre's formula.
    - ✅ "Steal an egg → it hatches → the pet earns": stealing naturally leads to hatching.
    - ✅ "Build PCs → sell to customers → hire workers → expand": all one family.
    - ❌ "Steal PC parts to build a PC", "steal robots to run a company", "throw parts into a PC and it rolls a rarity", "whack gadgets fixed and they come back Rainbow": two games glued together.
    - **Mashup test:** if you need two family names to describe it, or a kid would explain it with "...and also...", it's a mashup → reject or pick one side. Live evidence: "[UPD 7] Build a PC" mixes roll parts + build + steal eggs + pets (~950 playing, 6 Dec 2026).
    - **Do not force the collector formula** (verb → rarity roll → earns at home → one stat) onto other families. Each family has its own excitement source (see rule 2).

## The user's design rules (hard filters)

| # | Rule | Test |
|---|------|------|
| 1 | **4–5 step core loop** | Can it be written as `A → B → C → D (→ E)` where the last step feeds the first? Events/weather sit *on top of* the loop, never inside it. **Loop length sets the audience:** 4–5 steps = under-13 core (largest); 6–7 = fine-ish but skews 16+ (much smaller, e.g. ARMAGEDDON at ~1K CCU); 8+ = niche. If a concept needs 6–7 steps, say so explicitly and size its market down accordingly. **Per family:** collectors stay at 3–4 steps forever. Shop/empire/factory games may **add layers late** (workers → restockers → managers, product tiers, customer budgets) as long as the **first loop is 3–5 steps** and each new layer removes a chore or grows the shop, never adds a chore at the start. |
| 2 | **Anticipation hook** | Is there a repeating "the rare one might come next" moment (e.g. Steal An Egg secret-egg resets, Grow a Garden weather)? It keeps players in longer than they planned. **Each family has its own native version:** collector = rarity/size/mutation roll and luck multipliers · shop = a rich customer, a rush hour, a new top-tier product · empire = launch day and the critics' score reveal · job sim = big server incidents (yacht capsize, plane down) · grow = weather mutations · round game = random role. Use the family's own one; don't import a rarity roll where it doesn't belong. |
| 3 | **Freedom** | Can the player move and physically interact with the world? A stationary game is only OK if it gives real control (e.g. country-control strategy). A screen/menu you just click (the "Start an AI company" failure) is a reject. |
| 4 | **Replayable / return tomorrow** | Rounds, offline earnings, collections, prestige, rare spawns. Success = players coming back tomorrow, not session length. Roblox's discovery (since June 2026) weighs 28-day behaviour, so retention matters more than ever. |
| 5 | **Easy to pick up, appeals to ALL ages** | Anyone, from a young kid to a teen or adult, understands it within seconds of playing, with no reading. No supply chains, ordering computers, crafting trees or confusing currencies **in the first minutes**. (The user's own supply-ordering game lost most players exactly at that step.) **Shop-builder exception:** restocking is native to shop games, so it's allowed **only if** a worker/restocker can take it over early (~5–8 min), before it becomes a chore, and the first sale happens in under 30 s. **But the theme and fun must appeal to everyone, not just little kids**: nothing babyish, and real choices and mastery. |
| 6 | **Fair monetisation** | "If I were a player, what would I *want* to buy to go faster / get something rare / look cool?" No pay-to-win, no frustration-by-design. Paid random items must show odds and respect PolicyService restrictions (under-18 blocks in some regions). |
| 7 | **Solo-dev feasible** | A playable prototype in ≤2 weeks. |
| 8 | **Title of 5 words max that explains the loop** | At a glance, the name tells you what you *do*. Use the **verb + thing** shape: "Run a Hot Chocolate Stand", "Grow a Garden", "Steal an Egg". **Test:** could someone who has never seen the game guess the core action from the title alone? Long or abstract names ("Puppy Stampede and Roundup", "Balloon Bandits") fail: they're complicated or don't say what you do. The verb must be the game's real core action. Don't borrow a saturated verb (Steal/Grow/Throw) unless that *is* the action. **Exception: Brand word + explainer** (e.g. "ARMAGEDDON ☢️ Nuclear World War", "DOORS", "RIVALS", "Jailbreak"). Allowed only when **both** hold: (a) the single word already *is* the fantasy (Armageddon = end of the world, Jailbreak = escape prison, Doors = go through doors, Rivals = beat opponents), and (b) an emoji and/or a subtitle of 5 words max explains the action. It suits older-skewing genres (strategy, shooter, horror, competitive), where a punchy one-word brand feels serious and memorable. For casual/sim games, stay with verb + thing. **Catchy + instantly obvious:** the user's examples: "Build a Gaming PC" (you'll build gaming PCs), "Build a PC Empire" (you'll grow a PC company), "Steal an Egg", "Snipe for Pets", "Lifeguard Sim". No mistake can be made about what you'll do. Proven family shapes: collector = "Verb a/for ___" · shop = "Build/Run a ___ (Shop/Stand)" · empire = "Build a ___ Empire" · job sim = "___ Sim". The title must name the **one** family's action (a mashup title like "Steal Parts, Build PCs" fails). |
| 9 | **Pitch in 10 words or fewer** | Explain the whole game in one line. **Sweet spot: 5–10 words.** 11–14 = too much going on, so simplify. 15+ = too complicated, reject. Calibrated on the hits (30 Nov 2026): Natural Disaster Survival "Survive random disasters" (3) · Sol's RNG "Roll for rare auras" (4) · Fish It "Catch fish, sell them, buy better rods" (7) · MM2 "One murderer, one sheriff, everyone else survives" (7) · Grow a Garden "Plant seeds, harvest, sell, buy better seeds" (7) · ARMAGEDDON "Grow your nation, build nukes, destroy rivals" (7) · 99 Nights "Survive 99 nights in a forest with friends" (8) · Tower of Hell "Climb a random tower before time runs out" (8) · Steal An Egg "Steal eggs, hatch pets, pets earn cash, get faster" (9) · Steal a Brainrot "Buy or steal brainrots, they earn cash, defend your base" (10). **Every hit fits in 10 words.** If you need more, the loop is too complicated. |
| 10 | **The core activity must be exciting on its own** | Would most players *want* to do this activity, even with no rewards? Good fantasies: **power and destruction** (war, nukes, smashing), **getting rich / rare stuff**, **running your own business that grows into an empire** (PC shop, phone company), **being a hero at a job** (lifeguard, police), **fast growth / big numbers**, **stealing and rivalry**, **scary survival**, **beating other players**. Weak: mundane or niche hobbies (flying a kite, herding, delivering papers). Not everyone wants to do those. A mundane activity only works if it's **exaggerated into a fantasy** (a garden that grows in seconds, not a real one). |

## The user's taste (learned from their feedback, apply every run)
- **Same core loop with tweaks is fine. Reskins are not.** The user is happy to reuse proven loops (that's why they're proven), but never as another "Throw a / Grow a / Steal a ___" with a new theme.
- **Feel like the proven hits.** The user likes the *style* of Steal An Egg / Grow a Garden / Steal a Brainrot: collect → earn → upgrade, rare spawns, social tension. New ideas should have that proven feel with a **new core verb**. "Not like the other games" (odd formats with no proven precedent) is a minus.
- **Pets/creatures are good when there's variety** (lots of different creatures and rarities). **Avoid games built around a single animal** (e.g. "you're a puppy").
- **Liked (6 Dec 2026):** the *concept* of "[UPD] Start an AI Company" (good idea, badly executed: no movement, all menus) · PC-building shop sims (build a basic PC → customer buys → better parts → better PCs → bigger areas → workers, restockers, managers → low-end vs high-end customers late game) · "Build a ___ Empire" games (PC, Console) · Snipe For Animals (simple, great effects: snipe → egg → hatches into a small or massive Golden cow → upgrade sniper, luck multipliers on shots).
- **Liked:** Roll It Home ("good, simple loop like Steal An Egg") · Raid Their Base ("getting better": exciting activity, proven loop + async-raid/revenge twist, short title and pitch) · harsh strategy (wanted Doomsday Nations harsh, not softened).
- **Rejected, with reasons (don't repeat these mistakes):**
  - Paper Rush: ditched
  - Drill & Defend: two genres glued together; no reason to defend when you can stay underground
  - Stampede Pups (herding): **repetitive, no appeal, babyish, single animal, nothing like the proven hits**
  - Kite flying: **not an exciting activity**, since not everyone wants to fly a kite (even though Kite Combat has 125M visits, the user judges it too niche)
  - Soft Tiny Nations: the user wanted it harsh
  - UFO abduction: a reskin of the ball idea
  - Haunt the Neighbors (5 Dec): **too difficult**
  - Dream Catchers: Catch Bugs already exists
  - Rescue Cats/Animals From Trees: climbing is too slow per catch (the hits' action takes ~1 s and repeats instantly). Shake Animals Out of Trees: dropped
  - Fix Everything Broken, Throw-Build PCs, Catch the Runaway Robots (6 Dec): **"separate ideas mashed together"**, which led to principle 12
- **Checked and already taken by live games (30 Nov 2026):** creature fusion/discovery (Impossible Animals), ride-to-tame (Catch A Pet And Ride it!, Catch And Tame!), trap-and-bait (dead, never took off). The creature-collecting space is very crowded, so a creature idea needs a twist none of these have.
- Before pitching, ask: *would a teenager play this? Would it sit next to Steal An Egg on the charts? Is it still fun on the 20th round?*

## Workflow

### Step 1 — Market intelligence (always, live)
Search: current top charts (RoStats, Statroblox, RoWatcher monthly averages), trend articles, the specific
competitors in any genre you will recommend. For each relevant game record:
`Game | Genre | Avg CCU (source, date) | Peak | Trend (growing/stable/declining) | Core loop | Main attraction | Weakness`.
Reverse-engineer *why* it works (what creates the next objective, what brings players back, what makes them invite friends, what makes them leave).

**Find the "why" from people, not just numbers.** For success and decline reasons, search in this order and label each finding **[C]** (commentary):
1. Reddit (r/roblox, r/robloxgamedev, the game's own subreddit): complaints that repeat across threads
2. Roblox DevForum: developers' own retention/onboarding post-mortems, algorithm threads
3. Fan wikis and YouTube "what happened to X" videos (summaries): timelines of updates and controversies
4. Analysts (RoWatcher, MaxPower Gaming, ROLearn, Naavik): trend data
Separate **repeated** complaints (signal) from single angry posts (noise). Never present commentary as fact.

### Step 2 — Saturation map
For each genre (simulator, incremental, +1, pets, eggs, RNG, obby, tycoon, farming, stealing, survival,
building, management, racing, fighting, collection, social, business sim, physics, party, idle, plus emerging):
rate demand, serious-competitor count, leader strength, release frequency, underserved sub-niches.
Classify: **High demand/Low comp** (priority) · High/High (look for underserved sub-niche) · Low/Low · Low/High (avoid).

### Step 3 — Steam & indie mechanic transfer
For successful simple Steam/indie games: central mechanic, loop, progression, replay, source of fun,
what translates to Roblox, what must be simplified, what won't work (mature themes, long single-player runs,
complex UI). Extract **mechanics**, never whole games (no names, characters, art, levels).
Check whether Roblox already has clones of it — Steam hits get cloned on Roblox within weeks.

### Step 4 — Generate ideas (only after Steps 1–3)
Use all methods: A underserved markets · B mechanic transfer · C genre combination · D real-world activity ·
E better-executed competitor · F emerging trend. **C (genre combination) only if it passes the Mashup test (principle 12).** Prefer one family done better (method E), e.g. a company-empire game you can walk around in instead of all menus. Produce ~10–15 raw ideas, cut to a shortlist of 10. Check every idea against **The user's taste** above before scoring.

### Step 4b — Reference check & pre-mortem (new, mandatory)
For every shortlisted idea:
1. **Nearest 3 references** from `case-studies.md` (plus live checks of direct competitors). For each: what it proves, and what killed or sustained it.
2. **Spike-and-die test:** if the nearest competitor shows high favourites and near-zero playing, name the exact return reason it lacked and show how the idea supplies it.
3. **Pattern audit:** list the success patterns used (aim for ≥3 of S1–S12) and write a one-line mitigation for **every** failure pattern F1–F15 the idea is exposed to. If a failure pattern has no credible mitigation, reject or redesign.
4. **Pre-mortem:** "It's 3 months after launch and the game has 50 players. What happened?" Write the 3 most likely stories, then fix the design for each.

### Step 5 — Score (out of 100)
| Category | Weight |
|---|---|
| Market demand | 15 |
| Competition opportunity | 15 |
| Core loop quality | 15 |
| Replayability | 15 |
| Simplicity | 10 |
| Differentiation | 10 |
| Monetisation | 10 |
| Dev feasibility | 10 |

**Auto-reject** regardless of score: confusing loop; no demonstrated demand; no gameplay differentiation;
unrealistic scope; pure copy, 1:1 clone or reskin of any reference (fails the originality test); replay relies only on waiting; monetisation damages the experience;
paid advantage in a competitive/judged mode (F5); depends on someone else's IP or a real-world conflict (F8);
an unmitigated failure pattern from the Step 4b audit.

**Scoring calibration from the case studies:**
- Demand 12+ needs evidence: a competitor with millions of visits *or* a stable multi-year audience.
- Replayability 12+ needs at least two of: other players creating variety (S2), a random moment per round (S3), offline progress/collection, seasonal hooks (S4).
- Like-ratio warning: harsh/rage designs land around 66–74% (ARMAGEDDON, Tower of Hell). Fine for a skill niche, so size the market down.

### Step 6 — Develop the top 5
For each: identity (name: **5 words max, verb + thing, passes design rule 8**; give 2–3 options, genre, 1-line pitch, audience, USP) · core loop · first 10s/30s/60s/5min ·
movement & interaction · progression · secondary mechanics · random events · return-tomorrow test
(5 min / 30 min / tomorrow / next week / month) · competitors (strengths/weaknesses/gap) ·
monetisation (each item: who buys, why, does free still feel fun?) · dev difficulty (Easy/Moderate/Difficult/Very difficult),
systems, assets, time for prototype/MVP/release/first update with assumptions · virality (does a 10-second clip make sense?
thumbnail/title idea) · why it could succeed / fail / what to validate.

### Step 7 — Validation plan
Smallest prototype that tests the fun. What players must understand without explanation. Kill/continue criteria
based on observed behaviour (do they repeat the loop unprompted? come back next day?). Compare D1/D7 against
Roblox's own similar-experience benchmarks in Creator Analytics — don't invent targets.

### Step 8 — Output
Write Obsidian markdown into `obsidian-vault/Roblox Game Design/` (create or update):
market overview · saturation report · competitor lessons · Steam inspiration · top-10 shortlist ·
top-5 concepts with scores · single best recommendation · smallest viable prototype · sources with dates and limitations.
Use `[[wikilinks]]` between notes and a `00 - Home.md` index. Date every data snapshot.

## Reference: the 4-5 step loops that work (calibration examples)
(Full breakdowns, good/bad and rise/fall reasons are in `references/case-studies.md`.)
- Grow a Garden: Buy seeds → Plant → Harvest → Sell → Buy better seeds (+ weather events on top)
- Steal An Egg: Train speed → Steal egg → Carry to base → Hatch pet → Pet earns cash → (upgrade)
- Throwing sims: Train → Throw → Earn → Upgrade → Unlock pets
- Fish It: Cast → Reel → Sell → Upgrade rod
- Sol's RNG: Roll → Get aura → Equip/collect → Buy luck → Roll again
- Steal a Brainrot: Buy from conveyor / steal → Brainrot earns cash → Lock & defend base → Rebirth (longer lock)
- Murder Mystery 2: Join round → Random role → Survive/catch → Earn → Skins
- 99 Nights in the Forest: Gather by day → Build up camp → Survive the night → Unlock classes (co-op roles)
- Natural Disaster Survival: Spawn → Random disaster → Survive → Next round (one sentence, 1-minute rounds)
- Snipe For Animals: Snipe animal → Dice sets luck → Hatch (size + mutation) → Earns on plot → Train Range → next zone
- PC shop builder: Build a PC → Customer buys → Buy better parts → Better PCs (+ later: areas, workers, restockers, managers, low/high-end customers)
- Build a ___ Empire: Design product → Launch (critics' score) → Sales → Research → Hire → Bigger office / next era
- Lifeguard Sim: Spot swimmer → Paddle out → Rescue / CPR → XP → Rank up, new vehicle (+ big server incidents, weather)
