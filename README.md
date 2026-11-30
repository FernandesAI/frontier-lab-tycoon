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
| **Floor types (9 buildable)** | Open Office, Server Farm, Prompt Engineering Pit (1.8x tokens), Deep Research Lab (2.6x tokens), Espresso Bar (efficiency buff), Cooling Tower, PR/Hype Dept, **Legal/Compliance** (cuts incident damage 40% per floor, +alignment), **Investor Boardroom** (VC injections pay +40%, 25% faster cooldown), Executive Penthouse |
| **Buildings (4 tiers)** | HQ Tower → Data Center (2.4x compute) → Quantum Lab (4.5x) → Mega-Campus (8x) |
| **World events (8)** | GPU shortage, viral demo, power surge, all-hands, **funding winter** (income halved), **government AI grant** (+$250K, +12 PF), **talent raid** (10s counter-offer choice on your best researcher), **weights leak** (token revenue -30%, blocked by 2+ Legal floors) |
| **Rival labs & espionage** | 4 parody rivals (ClosedAI, Anthro-Panic, Goggle DeepMindless, Meta-Llama-Drama) grow compute & valuation in the background; toggleable **Rivals / Market Share** leaderboard; rival **spies** in trench coats sneak onto server floors—HR/Safety escorts award a $100K bounty, successful spies siphon compute |
| **Milestones (8)** | Seed Round → Series A–D → Mega-Campus Era → IPO Day → The Singularity |
| **Prestige** | Spin Off at 35 floors: reset the tower, keep a permanent +25% hype multiplier per spin-off |
| **Research tree** | Spend 💡 breakthroughs on 5 permanent upgrades (max Lv 5 each, cost ladder 4→20): **RAG Hallucination Suppressant** (−40% hallucination chance/lvl), **Aggressive Term Sheets** (+25% VC injection/lvl), **Espresso Overclocking** (+25% buff duration/lvl), **Compute Scheduler** (+15% compute output/lvl), **PR Ambassador Network** (+4 alignment/lvl). Upgrades persist through spin-offs |
| **Achievements (10)** | Lifetime absurd-stat tracker: 🏆 panel with unlock toasts, confetti & milestone SFX — **First Blood HR** (fire an agent), **Efficiency Enthusiast** (25 fires), **Revolving Door** (100 hires), **Paperclip Maximizer** (500 paperclips ordered in one incident), **AGI (Citation Needed)** (50 papers), **Token Printer Go Brrr** (1M tokens), **Serial Spinner** (spin-off), **Counter-Intel Unit** (3 spies caught), **Incident Survivor** (5 alignment incidents), **Unicorn Ranch** ($10M valuation). Lifetime stats survive spin-offs |
| **Alignment incidents** | Below 15% alignment, incidents burn 10% of funding per hit—mitigated by Legal/Compliance floors |
| **HUD** | Live funding, **income/s readout**, compute, alignment bar, headcount, floors, breakthroughs, tokens, hype |
| **Agent inspection** | Click any agent: status, efficiency %, hallucination count, espresso buff, personal drone |
| **Localization** | Full **EN / PT-BR** toggle (start screen + HUD flags) |
| **Audio** | Procedural WebAudio SFX (build, cash, milestone, blip), mute toggle |
| **Saving** | Autosaves to `localStorage` every 20s; Continue button on the title screen |
| **Offline progress** | Agents keep grinding while the tab is closed: on load you earn **40% of your live income & token rates** for the time away, capped at **8 hours**. Catch-up toast + Slack report show exactly what your lab produced while you were gone (short absences <1 min earn nothing) |
| **Agent cap** | 140 agents |

### Controls
- **Drag:** Pan camera across the campus
- **Scroll / pinch:** Zoom in / out
- **Click agent:** Inspect
- **Space:** Pause · **B:** Build menu
- **HUD:** Simulation speed (`1x`–`10x`), auto-build toggle, VC funding injection, HR agent spawn, rivals widget, research panel, achievements panel, sound, language, reset, spin-off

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

### Roadmap (brainstorm)
Ideas under consideration, roughly in priority order:

- ~~Rival labs~~ ✅ **Shipped** — 4 parody rivals, market-share leaderboard, talent raids, weights leaks, trench-coat spies
- ~~Research/upgrade tree~~ ✅ **Shipped** — spend breakthroughs on 5 permanent multipliers (persist through spin-offs)
- ~~Achievements panel~~ ✅ **Shipped** — 10 achievements tracking absurd lifetime stats (agents fired, hires, paperclips ordered, papers published, tokens, spies caught, incidents survived, peak valuation)
- ~~Offline progress~~ ✅ **Shipped** — agents grind at 40% efficiency while the tab is closed (8h cap), with a catch-up toast + Slack report on return
- **Save export/import** — copy-paste save codes for sharing runs
- **More languages** — the i18n layer is ready for a third locale
- **Event weighting** — bias world events by day/night cycle and company era

---

### License
[MIT](./LICENSE)
