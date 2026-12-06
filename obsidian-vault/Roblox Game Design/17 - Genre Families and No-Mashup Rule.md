---
tags: [roblox, game-design, genres, rules]
snapshot: 2026-12-06
---

Back to [[00 - Home]] · Rules: [[01 - My Design Rules]]

# Genre Families: native loops and the no-mashup rule

> Snapshot: **6 Dec 2026**. Live numbers come from the Roblox public APIs (`games.roblox.com/v1/games`, `/votes`, omni-search). Loop descriptions come from guide sites and game descriptions [C]. They're for learning, never for copying (principle 10).

**Why this file exists:** each genre has its **own native loop**. Every step in it is just what naturally happens in that fantasy. Ideas fail when the formula of one family gets bolted onto the theme of another. Examples the user rejected on 6 Dec 2026: "throw parts into a PC and they roll a rarity", "tackle runaway robots who then get jobs", "whack broken gadgets and they come back Rainbow". Each read as "separate ideas mashed together".

**Rule:** pick **one** family, use its native loop, and make the twist come from **inside** that fantasy. Two families may only combine when the combination is *one natural sentence* (see the Mashup test at the bottom).

---

## Family 1: Physical-verb collector ("Steal / Snipe / Throw / Fish for ___")
**Native loop (3 steps + upgrade):** do the verb → get a creature/egg → it hatches/sits at your base and earns → train the one stat → reach the next zone.

| Game (6 Dec 2026) | Playing | Like % | Loop |
|---|---|---|---|
| Steal An Egg | ~540K (5 Dec) | | Train Speed (treadmill) → steal egg from a guarded nest → carry home → hatch → pet earns. Speed decides which biome you can reach and whether you outrun the guard. Base upgrades = more pet slots |
| Snipe For Animals | ~160K (5 Dec) | | Shoot an animal from the ledge → **dice roll sets that catch's luck** → it hatches with size + mutation (Silver, Rainbow, Gold; "Gold Whale Large ×80") → place it on your plot, it earns → train Range on dummies → Range gates zones (e.g. Dino needs 10M) |
| Throw Food For Animals | ~98K (5 Dec) | | Throw food → catch the animal → place at base → earn → train |
| Fish It | high | | Cast → reel → sell → better rod |

**Why it's fun:** you can't mess it up. One action, an instant result, a surprise on every catch, and **one number** to make bigger. The user's read on Snipe For Animals: it took off with no real ads "because of the effects". The hit, the dice roll and the hatch reveal are juicy.
**Native variety:** rarity, size and mutation rolls, luck multipliers, new zones, secret spawns, weather.
**Don't add:** customers, shops, recipes, jobs, managers. That's another family.

## Family 2: Shop / store builder ("Build a Gaming PC", "Run a ___ Stand", Supermarket-style)
**Native loop:** make or stock a product → a customer comes in and buys it → spend the money on **better products** → unlock **bigger areas** → hire **workers** (sellers) → **restockers** (you tell them what to restock) → **managers** (auto-buy the best stock you can afford) → expand.
**Natural depth late game (user's observation):** product **tiers** and customer **budgets**. Most customers buy **low-end**, only some can afford **high-end**, so you must keep a mix. That's real, natural complexity that appears *later*, not in minute one.
- Examples: PC-building store sims (Steam: PC Building Simulator; Roblox: Gaming PC Building Simulator, Custom PC Tycoon 109M visits / 62 playing in 2026), Run a Christmas Tree Lot (~37K, Nov 2026), Hot Cocoa Stand (ours).
- **Why it's fun:** watching a small shop become a big busy one. Every hire removes a chore, so the game *feels* like it's growing.
- **Our Cocoa lesson still applies:** restocking is a chore **until a worker does it**. Unlock the first restocker/worker early (~5–8 min), before the chore gets boring. No ordering computer in the first 30 s.
**Native variety:** rich customers, rush hours, new product tiers, new areas, decorations raising customer flow.
**Don't add:** stealing, egg hatching, rarity rolls on the products you make.

## Family 3: Company / empire design ("Build a ___ Empire")
**Native loop:** design a product (pick parts/features + price) → launch it → critics' score + sales → research new tech → hire staff → bigger office → next era.

| Game (6 Dec 2026, live API) | Playing | Like % | Visits | Created |
|---|---|---|---|---|
| 📱 Build a Phone Empire | 993 | 88% | 20.1M | 22 Sep 2026 |
| 🎮 [CO-OP] Build a Console Empire | 886 | 75% | 0.59M | 3 Nov 2026 |
| 🎮 Build A Game Empire | 294 | 72% | 1.05M | 29 Oct 2026 |
| Build a Company | 336 | 96% | 0.23M | 17 Nov 2026 |
| [🖥️] Build a PC Empire | 39 | 78% | 1.19M | 5 Oct 2026 |

- These "Empire" games share an almost identical description template: start in a garage/bedroom in year X → **design** every product → set the price → **hire your Roblox friends** as staff → build the office → **research** → launch on stage, read critics' scores → climb charts → prestige. Console Empire adds eras (1980→2100), 31 console types and an R&D lab that works while you're away.
- **Why it's fun:** "my own company" fantasy, your own product design, launch-day suspense (the score reveal is this family's rarity roll).
- **Ceiling so far:** ~1K CCU each. These are menu-heavy (design screens). That's the "Start an AI Company" risk: a great concept with weak execution because of **no movement / all menus**.
**Native variety:** eras, competitor launches, chart battles, collections of product types.
**Don't add:** physical collector verbs or theft.

## Family 4: Factory / conveyor tycoon
**Native loop:** buy a machine → product flows on belts → it sells automatically → buy more/better machines → bigger factory.
- Examples: Candy Factory (ours), Build a Company (conveyors + workers), classic factory tycoons.
**Native variety:** new product lines, machine upgrades, rush orders.

## Family 5: Classic button tycoon
**Native loop:** step on buttons → droppers make money → buy more of the base → finish the base → rebirth.
- Examples: Custom PC Tycoon (2021, 109M visits, 62 playing now), Youtuber Tycoon (1,139 playing). An aging format. Long tail, low new demand.

## Family 6: Job / hero role sim ("Lifeguard Sim", "Patrol Sim")
**Native loop:** wait for or spot an incident → go there → do the job (rescue, arrest, treat) → XP/rank up → unlock vehicles/gear.

| Game (6 Dec 2026) | Playing | Like % | Created |
|---|---|---|---|
| Lifeguard Sim 🌊 | **30,080** | 86% | 12 Nov 2026 |
| [UPD] Patrol Sim 🚓 | 11,026 | 95% | 27 Sep 2026 |
| My Ambulance 🚑 | ~4.4K | | |

- Lifeguard Sim: scan the water with binoculars → paddle out → rescue → CPR/AED → HQ calls (kayaks, lilos, kitesurfers) → **big server incidents** (yacht capsize, plane down, shark) → storms/heatwaves change the beach → 10 ranks to head lifeguard with vehicles at each. Play with friends for +10% XP.
- **Why it's fun:** a hero fantasy, constant movement, and the world creates the variety.
- **Hot right now:** a 3-week-old game at 30K. Expect a clone wave (F15).
**Native variety:** incident types, weather, big server events, ranks, vehicles.

## Family 7: Repair sim ("Fix ___")
**Native loop:** broken item comes in → find the fault → open it, swap parts, screw, plug → test/benchmark → customer pays → better tools/shop.
- Examples: [UPD] Fix PCs! (592 playing, 86%, 1.9M visits), Fix a Console (160), Fix My Phone, Fix & Restore.
- Satisfying but step-heavy. Audience so far ~hundreds of CCU.

## Family 8: Grow / farm
**Native loop:** buy seed → plant → it grows → harvest → sell → better seeds. Variety from weather and mutations. Example: Grow a Garden.

## Family 9: RNG / roll
**Native loop:** roll → get an aura/item → equip/collect → buy luck → roll again. Example: Sol's RNG.

## Family 10: Round-based, one rule
**Native loop:** join round → random role/situation → survive/win → earn → cosmetics. Examples: MM2, Evade, Blade Ball, Natural Disaster Survival, Dress To Impress. Needs full servers.

## Family 11: Co-op survival
**Native loop:** gather by day → build camp → survive the night → unlock classes. Examples: 99 Nights in the Forest, 100 Miles Down the River.

## Family 12: Physics sandbox
**Native loop:** spawn → mess around with physics/ragdolls/crashes → laugh. Examples: Hyper Realistic Ragdoll, Crash Engine. Huge spikes, weak retention (F2).

## Family 13: Obby / tower
**Native loop:** climb a course → checkpoint → finish → next stage/tower. Examples: Tower of Hell.

## Family 14: Stealing / raiding base game
**Native loop:** get items (buy/conveyor) → they earn at your base → steal from others / defend with locks → rebirth. Example: Steal a Brainrot. (Overlaps Family 1 but the core is **player-vs-player theft**.)

## Family 15: Strategy / nation control
**Native loop:** grow territory → build an army/weapons → attack rivals → survive. Example: ARMAGEDDON. Older audience, longer loops.

---

## The Mashup test (hard rule, every idea)
Two families may combine **only if the combined game is one natural sentence a kid would say, where each step causes the next.**

| Combination | Verdict | Why |
|---|---|---|
| Steal an egg → it hatches → pet earns (stealer + hatch) | ✅ natural | Stealing an egg *naturally* leads to hatching it |
| Snipe an animal → it hatches with a luck roll | ✅ natural | The catch *is* the collectible |
| Build PCs → sell to customers → hire workers | ✅ one family | All shop-builder steps |
| Steal PC parts to build a PC | ❌ mashup | Stealer + shop builder. Two games |
| Steal robots to run a company | ❌ mashup | Stealer + company + jobs. Extra complication |
| Throw parts into a PC case, the PC rolls rarity | ❌ mashup | Thrower + rarity bolted onto a builder |
| Whack broken gadgets, they come back Rainbow | ❌ mashup | Repair + collector rarity. Why would a fixed phone be Rainbow? |
| Drill down, then defend your base | ❌ mashup | No reason to defend when you can stay underground |
| [UPD 7] Build a PC: "Roll PC Parts → Build your PC → Steal Eggs and Get Pets → Pets boost" | ❌ live example | Roll + build + steal + pets in one description. ~950 playing, 83% (6 Dec 2026) |

**Quick questions:**
1. Which family is this? If you need two names, it's probably a mashup.
2. Is every step something that *naturally happens* in this fantasy?
3. Would a kid explain it in one sentence without saying "and also"?
4. Does the title say the whole game? ("Build a Gaming PC" ✓, "Steal an Egg" ✓, "Snipe for Pets" ✓, "Lifeguard Sim" ✓)
