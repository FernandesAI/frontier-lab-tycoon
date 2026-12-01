# Frontier Lab Tycoon: Infinite Compute

> Watch a garage startup full of unhinged AI agents hallucinate, burn VC cash, and build an endless procedural skyscraper empire.

**[▶ Play Live in Browser](https://fernandesai.github.io/frontier-lab-tycoon/)**

![Gameplay Preview](./preview.gif)

---

### What is this?
A zero-dependency, 2D pixel-art autonomous sandbox built in a single HTML file. You don't micromanage—you just watch.

- **Autonomous Agents:** Researchers ship broken code, Infra agents put out server fires, Safety agents get ignored, and the **AI HR Agent** patrols the building to hire new bots or zap inefficient ones on the spot.
- **Endless Procedural Architecture:** Starts in a cramped basement office and expands upward and outward into a sprawling megacorp campus as compute scales.
- **Live Internal Comms:** Real-time speech bubbles and a Slack-style ticker capturing peak AI lab brainrot.
- **100% Procedural Pixel Art:** Every sprite, floor, and UI element is drawn via HTML5 Canvas pixel arrays. No external assets, no build steps, no frameworks.

---

### Current state of the game

| System | Details |
|---|---|
| **Agent roles** | Researcher (tokens & breakthroughs), Infra/GPU (rack cooling), AI HR (hires & fires), Safety/Alignment (rack taping) |
| **Floor types (15 buildable)** | Open Office, Server Farm, Prompt Engineering Pit (1.8x tokens), Deep Research Lab (2.6x tokens), Espresso Bar (efficiency buff), Cooling Tower, PR/Hype Dept, **Legal/Compliance** (cuts incident damage 40% per floor, +alignment), **Investor Boardroom** (VC injections pay +40%, 25% faster cooldown), **Shipping Dock** (auto-orders GPU shipments), **GPU Warehouse** (+300 stock capacity), **Server Hotel** (+2 racks; idle agents recover morale 2x faster), **Agent Daycare** (+2 desks; working agents lose 30% less morale), **Solar Array** (+50 power capacity), Executive Penthouse |
| **Buildings (4 tiers)** | HQ Tower → Data Center (2.4x compute) → Quantum Lab (4.5x) → Mega-Campus (8x) |
| **World events (8, weighted)** | GPU shortage, viral demo, power surge, all-hands, **funding winter** (income halved), **government AI grant** (+$250K, +12 PF), **talent raid** (10s counter-offer choice on your best researcher), **weights leak** (token revenue -30%, blocked by 2+ Legal floors). Event odds are **weighted by the day/night cycle and your company era**: viral demos spike at night, all-hands by day; mature labs (post-spin-off) face more GPU shortages and funding winters, while AI grants favor young labs |
| **Rival labs & espionage** | 4 parody rivals (ClosedAI, Anthro-Panic, Goggle DeepMindless, Meta-Llama-Drama) grow compute & valuation in the background; toggleable **Rivals / Market Share** leaderboard (auto-deduped: if you name your lab after a rival, the rival gets suffixed "(real)"); rival **spies** in trench coats sneak onto server floors—HR/Safety escorts award a $100K bounty, successful spies siphon compute |
| **Milestones (8)** | Seed Round → Series A–D → Mega-Campus Era → IPO Day → The Singularity |
| **Prestige** | Spin Off at 35 floors: reset the tower, keep a permanent +25% hype multiplier per spin-off |
| **Research tree** | Spend 💡 breakthroughs on 5 permanent upgrades (max Lv 5 each, cost ladder 4→20): **RAG Hallucination Suppressant** (−40% hallucination chance/lvl), **Aggressive Term Sheets** (+25% VC injection/lvl), **Espresso Overclocking** (+25% buff duration/lvl), **Compute Scheduler** (+15% compute output/lvl), **PR Ambassador Network** (+4 alignment/lvl). Upgrades persist through spin-offs |
| **Achievements (16, tier I + II)** | Lifetime absurd-stat tracker: 🏆 panel with unlock toasts, confetti & milestone SFX. Tier I: **First Blood HR**, **Efficiency Enthusiast** (25 fires), **Revolving Door** (100 hires), **Paperclip Maximizer**, **AGI (Citation Needed)**, **Token Printer Go Brrr** (1M tokens), **Serial Spinner**, **Counter-Intel Unit** (3 spies), **Incident Survivor**, **Unicorn Ranch** ($10M). Tier II: **Soylent Green HR** (100 fires), **Bullpen Titan** (250 hires), **Decacorn Rancher** ($1B), **Exponential Growth Curves** (100M tokens), **Serial Founder** (5 spin-offs), **Ghost in the Racks** (10 spies). Lifetime stats survive spin-offs |
| **Agent morale (Needs 2.0)** | Every agent has a hidden-then-visible **morale meter**: it decays while grinding, recovers on breaks, and gets a big boost from espresso sips. Below 30% agents emit 😤 mood bubbles and their token output drops up to 25%; happy agents run at full speed |
| **Agent traits** | 35% of new hires spawn with one of 5 personality **traits**: **workaholic** (morale decays at half speed), **caffeine fiend** (espresso buffs last 2× longer), **diva** (morale decays 2× faster but outputs +15% tokens), **night owl** (+10% efficiency drift at night), **lucky** (2× breakthrough chance). Traits show in the agent inspection panel, persist in the save, and are fully localized in EN/PT-BR/ES |
| **GPU supply chain** | Racks & researchers drain a shared **GPU stock** (visible in the HUD, turns red when low). Run dry and compute output collapses to 25%. The **Shipping Dock** auto-orders replenishments (~$60K+ per shipment, cost scales with prestige); each **GPU Warehouse** adds +300 storage capacity and bigger shipments — a mid-game bottleneck puzzle |
| **Espresso bean supply chain** | Every **Espresso Bar** drains a shared ☕ **bean stock** (caffeinated sips burn beans; each bar drains more, buffs increase drain). Bars add +80 storage each, and the campus auto-orders bean shipments (~$8K+, scales with prestige) that arrive after a 12s transit. Run dry and the espresso machine is decorative: sips fall back to hot water (+10 morale, no efficiency buff), and tours stop scoring the espresso point. HUD readout turns red below 15% |
| **Token pricing** | Cycle **Undercut → Fair → Premium** from the HUD price button: **Undercut** = −20% income & token rate but rivals grow 10% slower and superfans love it; **Premium** = +25% income & token rate but rivals grow 15% faster, VCs rate you higher and superfans dock a star. Pricing feeds directly into tour scores, rival growth, and the HUD readout |
| **Power grid** | Every rack, espresso bar, hotel, daycare, and penthouse draws ⚡ **power** against a 100-unit base grid; each **Solar Array** adds +50 capacity. Overload the grid and a **BROWNOUT** hits: compute output −40%, red HUD readout, warning toast — and an overloaded grid can spark the **Grid Blackout** crisis chain. A Factorio-style capacity puzzle that scales with your campus |
| **Lab Manager (automation)** | Hire a 👔 **Lab Manager** ($250K, +$100K per spin-off) and stop micro-managing HR: they **auto counter-offer talent raids** at a 20% discount (no 10s decision box — your best researcher just stays) and alignment incidents hit **60% less often** (40s vs 25s cooldown). One-time hire per run; the manager resigns on spin-off |
| **Campus tours** | Every few minutes a visitor arrives to rate your lab: **VC** (funding payout scaled by score), **journalist** (press coverage → funding or alignment hit), **regulator** (alignment swings ±6), **superfan** (whole-lab morale swings), **influencer** (a great review pays $30K × stars and triggers a 60s **viral window** with +20% income; a roast costs −3 alignment — they love Premium pricing and a Penthouse). Score is rated 1–5 stars on alignment, taped racks, hot-rack count, bean-stocked espresso, and your token pricing (VCs reward Premium, superfans reward Undercut). Tour review toasts now render their localized review text for all 5 roles (fixed a regression that showed raw message keys) |
| **Era progression** | The campus grows through 4 eras — **Garage → Startup → Public Corp → Megacorp** (5/12/35 floors) — with transition banners, confetti & milestone SFX and era-specific campus decorations (food truck → rooftop flags → flickering neon). Each era shifts the event deck: mature eras attract more GPU shortages and funding winters, young eras get more grants |
| **Endgame mega-goal** | Reach **500 PF compute on 50 floors** to achieve ⭐ **INFINITE COMPUTE**: golden badge in the HUD, confetti storm, and a permanent **Institutional Knowledge** bonus (+10% compute per completion) that persists across spin-offs — the Factorio "now I know what to do" rebuild effect |
| **Financial dashboard** | 📈 **Finance** panel: live income sparkline graph (last 40 samples), full valuation breakdown (funding / compute / headcount / floors / breakthroughs / hype → $), and active synergy bonuses (hype multiplier, scheduler levels, espresso buffs, era, knowledge, starvation & crisis warnings) |
| **Throughput overlay & needs panel** | 📊 **Overlay** draws per-floor logistics tags (rack heat, dock ETA, GPU stock, desk occupancy × mult, caffeinated agents); 🧠 **Needs** panel lists every agent below 50% morale sorted by burnout risk; 📞 **Invite Tour** schedules a visitor on demand |
| **Expeditions** | Dispatch a squad of your 3 best researchers on risky timed missions to 6 parody regions (**Server Boneyard Raid**, **Patent Vault Heist**, **Palo Alto GPU Auction**, **Rival Dumpster Dive**…). Success pays funding/compute/breakthroughs/GPUs, partial pays half, failure sends the squad home humbled (-20 morale) |
| **Crisis chains** | 3 multi-stage emergent crises with a red alert banner: **Rogue Model Containment** (alignment <35), **PR Blowup**, **Grid Blackout** (3+ hot racks, starved GPU stock, or an overloaded power grid). Each stage suppresses income/compute on a timer — pay a **🧯 Mitigate** cost backed by the right floors/staff (Safety, PR, Cooling) to suppress it early |
| **Alignment incidents** | Below 15% alignment, incidents burn 10% of funding per hit—mitigated by Legal/Compliance floors |
| **HUD** | Live funding, **income/s readout**, compute, **GPU stock / capacity**, **☕ bean stock / capacity**, **token pricing badge**, **⚡ power draw / capacity**, **era badge**, **seasonal deck badge**, **weekly-challenge timer & target**, alignment bar, headcount, floors, breakthroughs, tokens, hype |
| **Responsive UI (Phase 4)** | 💻 The whole HUD auto-adjusts to your resolution: the canvas backing store resizes with **devicePixelRatio** (capped at 2×) and 5 CSS media-query tiers re-scale type, buttons, panels, and topbar spacing for small viewports — verified across 15 common desktop resolutions from **1024×768 up to 1920×1080** (1920×1080, 1680×1050, 1600×1200, 1600×1024, 1600×900, 1440×1080, 1366×768, 1360×768, 1280×1024, 1280×960, 1280×800, 1280×768, 1280×720, 1152×864, 1024×768). Side panels are height-capped with clean scrollbars so nothing ever runs off-screen |
| **Agent inspection** | Click any agent: status, efficiency %, **morale %**, hallucination count, espresso buff, personal drone |
| **Localization** | Full **EN / PT-BR / ES** toggle (start screen + HUD flags), including agent chatter and achievement names |
| **Audio** | Procedural WebAudio SFX (build, cash, milestone, blip), mute toggle |
| **Saving** | Autosaves to `localStorage` every 20s; Continue button on the title screen; **⬆ Export / ⬇ Import base64 save codes** to back up or share runs with friends |
| **Crunch mode (micromanage)** | Toggle 💥 **Crunch** for +30% income & token rate — but working agents burn morale **2× faster**. A pure risk/reward dial: pair it with espresso, Daycare floors, or a quick 🍕 **Team Lunch** when the meter dips |
| **Team Lunch (active ability)** | 🍕 Buy everyone lunch: **+14 morale instantly** for the whole staff, cost scales with headcount ($2K/agent, $10K min), 90s cooldown. The emergency response to crunch fatigue, raid aftermath, or a rough crisis |
| **Best Desk reassign (micromanage)** | 🎯 Click any researcher and hit **Best Desk**: they’ll move to the highest-multiplier free desk on campus (Prompt Pit 1.8×, Deep Research Lab 2.6×) instead of idling on a plain office chair |
| **Ops AI (automation hub)** | 🤖 Hire the **Ops AI** ($400K, +$150K per spin-off) to unlock three toggleable bots: **☕ Sip Bot** (pipes espresso straight to working desks — buffs refresh without the walk, still burns beans), **💰 Price Bot** (auto-cycles token pricing every 20s: undercut when a rival is within 25%, premium while you lead, fair otherwise), and **🛡 Mit Bot** (auto-pays crisis mitigation whenever you can afford it and have the staff/floors). One-time hire per run; resigns on spin-off |
| **Blueprint sharing (Phase 4)** | 📐 **Export Layout** copies your whole campus — every leased building and its floor stack — into a shareable base64 blueprint code; **Import Layout** pastes a friend’s code and rebuilds the missing floors at normal build cost (existing matching floors are kept free of charge, unaffordable plans are rejected whole, floors in buildings you haven’t leased yet are skipped with a notice). Share your Mega-Campus megabuild — the layout never leaks your funding, agents, or stats. Every export is auto-archived to the **Blueprint Gallery** (Community panel) for one-click re-apply |
| **Seasonal decks & weekly challenge (Phase 4)** | 🎄 The real-world calendar drives a **seasonal deck**: 🎄 **Holiday GPU Shortage** (Dec–Feb: GPU shipments +25%, tour rewards +25%), 🌱 **Fresh Funding Season** (Mar–May: VC injections +25%, rivals grow 10% slower), ☀ **Brain-Drain Season** (Jun–Aug: morale decays 25% faster, espresso buffs last 50% longer), 🎃 **Hacktober Raid Season** (Sep–Nov: incidents 25% more frequent, spy bounty doubled to $200K). Every week also seeds a 🎯 **Weekly Challenge** — 4 rotating scenarios (Garage to Glory, Hyper Rivals, Underdog, Morale Sprint) with a valuation target and a **best-time leaderboard** stored locally; complete it to bank a record |
| **Community: lab cards & blueprint gallery (Phase 4)** | 👥 A **Community panel** with two halves: a **Lab Card leaderboard** — export your lab as a shareable 🚪 card code (company, valuation, compute, floors, era) and import friends' cards to rank against them locally (deduped by name, top 20 kept) — and a **Blueprint Gallery** that auto-archives your last 10 exported layouts with one-click **Apply** / delete buttons |
| **Offline progress** | Agents keep grinding while the tab is closed: on load you earn **40% of your live income & token rates** for the time away, capped at **8 hours**. Catch-up toast + Slack report show exactly what your lab produced while you were gone (short absences <1 min earn nothing) |
| **Agent cap** | 140 agents |

### Controls
- **Drag:** Pan camera across the campus
- **Scroll / pinch:** Zoom in / out
- **Click agent:** Inspect
- **Space:** Pause · **B:** Build menu
- **HUD:** Simulation speed (`1x`–`10x`), auto-build toggle, VC funding injection, HR agent spawn, token pricing cycler, **lab-manager hire**, **crunch toggle**, **team lunch**, **Ops AI hire + sip/price/mit bots**, rivals widget, research panel, achievements panel, **expeditions panel**, **agent-needs panel**, **financial dashboard**, **throughput overlay**, **tour invitations**, **weekly-challenge panel**, **community panel** (lab cards + blueprint gallery), campus **layout export/import** (blueprint codes), save export/import, sound, language, reset, spin-off

### Stack
`HTML5 Canvas` · `Vanilla JS` · `State-Machine AI` · `Vibes`

---

### Run Locally
```bash
git clone https://github.com/FernandesAI/frontier-lab-tycoon.git
cd frontier-lab-tycoon
open index.html
```

---

### Development Roadmap

A phased plan modeled on the proven retention loops of top tycoon/sim titles — **Planet Coaster 2** & **Theme Park Tycoon 2** (creative building), **Two Point Museum** & **Jurassic World Evolution 3** (expeditions & crisis management), **Big Ambitions** & **Game Dev Tycoon** (rags-to-empire progression), **Factorio** & **Retail Tycoon 2** (supply-chain logistics), **Planet Zoo** & **RollerCoaster Tycoon Classic** (agent needs & review feedback), **Idle Miner Tycoon** (prestige & offline hooks), and Roblox tycoons (social & replayability hooks).

#### Phase 1 — Core Loop Prototype ✅ **COMPLETE (current build)**
| | |
|---|---|
| **Core Mechanics** | Autonomous agent sandbox (4 roles with state-machine AI), buildable floors & 4 building tiers, funding/compute/token economy, milestones, prestige spin-offs, world events, offline progress, save export/import |
| **Content Deliverables** | 9 floor types, 4 parody rival labs with espionage, 8 weighted world events, 5-track research tree, 10 achievements, EN/PT-BR/ES localization |
| **UI/UX Priorities** | Single-canvas HUD with toggleable panels (Rivals / Research / Achievements), one-click actions, live Slack ticker, agent inspection |
| **Retention Goals** | Autosave + offline earnings = zero-friction return hook; lifetime achievements survive prestige for long-horizon goals |

#### Phase 2 — Depth & Systems (Early Access) ✅ **COMPLETE**
| | |
|---|---|
| **Core Mechanics** | ✅ **Agent Needs 2.0** (Planet Zoo/RCT Classic): agents now carry a live **morale meter** — decays while grinding, recovers on breaks, boosted by espresso — with mood bubbles below 30% and up to 25% productivity loss. ✅ **Supply Chain Lite** (Factorio/Retail Tycoon 2): shared **GPU stock** drained by racks/researchers, HUD readout with low-stock alert, starvation cuts output to 25%; the **Shipping Dock** auto-orders shipments (~$60K+) and each **GPU Warehouse** adds +300 capacity. ✅ **Espresso bean supply chain (slice 2)**: Espresso Bars drain shared bean stock, +80 capacity each, auto-ordered shipments with transit time, dry-machine fallback (hot water, no buff). ✅ **Token pricing feedback loop (slice 2)**: Undercut/Fair/Premium cycles income & token rates ±, shifts rival growth ±, and tilts tour reviews. ✅ **Power grid (slice 3)**: racks & amenities draw power vs a 100-unit base grid, **Solar Arrays** add +50 each, brownouts cut compute 40% and can spark the Grid Blackout crisis. ✅ **Lab Manager (slice 3)**: one-time hire that auto counter-offers raids at a discount and cuts incident frequency 40% — first rung of the automation ladder. ✅ **Investor & Press Tours**: 5 visitor archetypes (**VC**, journalist, regulator, superfan, influencer) walk your tallest building and rate alignment, tape discipline, hot racks, beans, and pricing 1–5 stars, with per-role rewards/penalties. ✅ **Agent Traits (slice 4)**: 35% of hires roll 1 of 5 traits (workaholic / caffeine fiend / diva / night owl / lucky) that tweak morale decay, espresso buffs, output, night efficiency, and breakthrough odds — visible in agent inspection and persisted per-agent |
| **Content Deliverables** | ✅ Shipping Dock + GPU Warehouse floors, ✅ 5 visitor archetypes with pixel-art suits & role badges, ✅ agent traits + influencer tour strings in EN/PT-BR/ES, ✅ per-agent morale & mood dialogue in EN/PT-BR/ES · ✅ Server Hotel + Agent Daycare floors, ✅ throughput overlay data, ✅ bean supply chain + pricing UI in EN/PT-BR/ES, ✅ Solar Array floor + brownout events, ✅ Lab Manager hire |
| **UI/UX Priorities** | ✅ GPU stock readout in resources panel, ✅ morale % in agent inspection, ✅ post-tour review toasts/Slack reports · ✅ floor-level logistics overlay, ✅ agent needs panel, ✅ ☕ bean stock + pricing badge in HUD with one-click cycle, ✅ ⚡ power draw/cap readout, ✅ one-click manager hire, ✅ trait line in agent inspection panel, ✅ influencer badges on tour visitors |
| **Retention Goals** | ✅ Second optimization layer for veterans (supply/stock balancing), ✅ tour cadence gives a reason to check in regularly · ✅ on-demand tour invitations, ✅ pricing dilemma (revenue vs. rival growth vs. reviews) as an ongoing micro-decision, ✅ automation purchase as a power milestone (Rags-to-Empire ladder), ✅ trait lottery makes every hire a tiny loot drop, ✅ influencer viral windows as shareable spike moments |

#### Phase 3 — Polish & Endgame (1.0 Launch) ✅ **COMPLETE**
| | |
|---|---|
| **Core Mechanics** | ✅ **Expeditions** (Two Point Museum/JWE3): send your 3 best researchers on timed, risk-rolled missions (success / partial / failure with morale damage) to 6 parody regions, unlocked by campus size. ✅ **Crisis Chains**: 3 two-stage emergent crises (Rogue Model, PR Blowup, Grid Blackout) gated by real campus conditions, each stage suppressing income/compute on a timer with a paid **Mitigate** action backed by Safety/PR/Cooling resources. ✅ **Era Progression** (Big Ambitions/Game Dev Tycoon): Garage → Startup → Public Corp → Megacorp transitions with banners/confetti, plus era-weighted event decks |
| **Content Deliverables** | ✅ 6 expedition regions, ✅ 3 crisis chains with alert-center banner, ✅ 4 eras with per-era event weighting · ✅ era-specific decoration sets, ✅ endgame "Infinite Compute" mega-goal (500 PF × 50 floors → permanent knowledge bonus) |
| **UI/UX Priorities** | ✅ Expeditions panel (risk/duration/rewards per region), ✅ crisis alert banner with live timer + mitigate button, ✅ era badge in HUD · ✅ financial dashboard (income sparkline, valuation breakdown, synergy bonuses) |
| **Retention Goals** | ✅ Push-your-luck expedition loop for veterans, ✅ crisis management keeps late-game labs alert · ✅ completion meta (achievement tier II, 16 total), 1.0 rebuild-from-knowledge run (Institutional Knowledge persists across spin-offs) |

#### Phase 4 — Live-Ops & Community (Post-Launch) 🚀 **IN PROGRESS — five slices shipped in current build**
| | |
|---|---|
| **Core Mechanics** | ✅ **Blueprint Sharing**: 📐 Export Layout / Import Layout buttons encode the full campus (buildings + floor stacks) as a base64 blueprint code and rebuild missing floors at normal build cost on import — extends the save-code system. ✅ **Responsive UI/HUD**: DPR-aware canvas scaling + 5 media-query tiers keep the HUD clean and auto-fitted on every desktop resolution from 1024×768 to 1920×1080. ✅ **Seasonal Decks + Weekly Challenge** (Idle Miner Tycoon appointment mechanics): calendar-driven seasonal modifiers touch GPU costs, VC money, morale, espresso, incidents, and spy bounties — plus a weekly-seeded challenge scenario with a local best-time leaderboard; the rival roster now rotates weekly from a pool of 8 parody labs. ⬜ **Async Social** (Roblox tycoons): ✅ **lab cards** — shareable snapshot codes feed a local valuation leaderboard in the Community panel (no server needed) — ⬜ weekly valuation leaderboards with friends’ rolling snapshots. ✅ **Seasonal Decks**: themed events (holiday GPU shortage) and rotating rival rosters |
| **Content Deliverables** | ✅ micromanagement + automation pack (crunch mode, team lunch, best-desk reassign, Ops AI with 3 bots) · ✅ responsive UI layer (media-query tiers + panel constraints, tested at 15 resolutions) · ✅ 4 seasonal decks + 4 weekly challenge templates + 8-lab rival pool, all localized EN/PT-BR/ES · ✅ lab cards + community leaderboard + blueprint gallery · ⬜ quarterly content packs (building themes, rival packs), challenge seeds, workshop integration if greenlit to Steam |
| **UI/UX Priorities** | ✅ one-tap layout export/import via prompt dialogs · ✅ clean, auto-adjusting HUD for 15 supported resolutions (constrained scrollable panels, tiered typography, scrollbars) · ✅ weekly-challenge panel with best-time leaderboard + seasonal badge & live challenge timer in the HUD · ✅ blueprint gallery (auto-archived layouts with one-click apply) · ⬜ in-game news feed, challenge browser |
| **Retention Goals** | ✅ creator loop (blueprint codes + gallery + lab cards) for word-of-mouth growth · ✅ appointment mechanics (weekly challenges + seasonal decks) for long-tail UGC · ⬜ async social for long-tail UGC |

---

### License
[MIT](./LICENSE)
