# Varun — Business Model Validator, Updater & Problem-Solver Agent/Skill

A first-principles **Claude Code Agent**, **Codex Skill**, and **Claude / Antigravity Skill** built from all **17 videos** in the [Katas YouTube Playlist](https://youtube.com/playlist?list=PLSAVyiM48sqvzLBEbPqD8TZpfu5UyzO9t).

**`varun`** operates with an unsentimental, numbers-first operator persona to:
1. **Validate & Update Business Models** — Audits any pitch, GTM plan, or business model across **7 Kata Stress-Test Pillars**, flags unverified assumptions (`[UNVERIFIED — RUN AI TEST]`), catches fatal traps, and rewrites/updates the business model with concrete unit economics, distribution plans, and 30/60/90-day Vertical Alpha slices.
2. **Continuously Find & Solve Problems** — Diagnoses growth, CAC/attribution, product/R&D, hiring, delegation, and team-culture bottlenecks from root-cause Kata patterns and prescribes/implements exact fixes with verification clocks.

---

## Repository Structure

```text
.
├── AGENTS.md                        # Codex project-level instructions
├── .claude/
│   ├── agents/varun.md              # Claude Code Agent definition
│   └── skills/varun/SKILL.md        # Claude Code Skill definition
├── .codex/
│   └── skills/varun/                # Codex Skill + bundled references
├── .agents/
│   └── skills/varun/SKILL.md        # Antigravity Skill definition
├── knowledge/
│   ├── kata-master-playbook.md      # Complete synthesis of all 17 Katas
│   ├── validation-rubric.md         # 7-pillar scoring rubric & rewrite protocol
│   └── problem-solver-playbook.md   # Symptom → Root Cause → Fix & Verification matrix
└── README.md
```

---

## What's Inside (All 17 Katas)

| # | Kata | Core Framework |
| :- | :--- | :--- |
| 1 | **Scaling with Zero Funding** | Bento Box Ecosystem (Talent, Media, Services, Wrappers), Scarce Resource, Lollapalooza Effects |
| 2 | **Why 90% Break After 50 People** | Coordination Cost Threshold, 4 Levers of Current, Clear Async Writing, 9 Human Blockages |
| 3 | **How I Use AI** | Literal Genie, 30% Rule, The "AI Test" (Human Ground-Truthing), Anti-Gaming Dual KPIs |
| 4 | **Why Indians Don't Attempt** | 5 Scouter Levels, "The Test", Model-Updating, Niceness Trap, Action Produces Information |
| SK#1 | **Social Pressure & Depression** | Serotonin as Social Safety, RSD, 6 Golden Safety Rules, Amygdala Habituation |
| 6 | **Why Startups Are Unprofitable** | ROAS Death Spiral, 30-Day Considered Journey, Qualitative Attribution (Call Buyers & Non-Buyers) |
| 7 | **Career Advice for the Lost** | Essentialism (9/10 Hell Yes), The One Thing, Confusion vs. Diversification, Rule of Three |
| 8 | **Get Hired Faster** | Avengers Model, Watch-Them-Prompt Test, CHAMPR, C-Free Zone, 6 Red-Flag Syndromes |
| 9 | **Take Risk Like Rich People** | 80–90% / 10% Barbell, 2× Runway (Avoid Medium Risk), 80/20 Marketing-to-Product Split |
| 10 | **Distribution 10x Your Luck** | Lightning Catcher, 7-11-4 Rule, ~30 Touchpoints, <₹400 ROAS Ceiling, 5:1 Value-to-Pitch |
| 11 | **Simplifying Everything** | Toilet Model (0.2% Attention), ≤4 Offerings, Two-Pizza Pods (6–10), 1 Person = 1 Task |
| 12 | **Manage Projects End to End** | Low-Res → High-Res, Vertical Alpha Slices, Max 1–2 R&D Bets, Rent for R&D / Buy for Scale |
| 13 | **Think Like Rich People** | 4 Liquid Wealth Zones (₹1Cr / ₹10Cr / ₹100Cr / ₹1000Cr), Blinking, Spin-Around Entry |
| SK#2 | **Most Valuable Skill After AI** | 19-Part World-Building Architecture, Story Machine vs. String of Pearls, Outside-In Credibility |
| 14 | **Why Belief Matters More** | Type 1 vs. Type 2 Crazy, Wright Brothers Wind-Tunnel Loop, Anti-Optionality, Vijay Mallya Risk |
| 15 | **Copying & Creativity** | The "Mule" Method (90% Same / 10% New), Player 2–4 Value Capture, Constraints & Cross-Context |
| Del | **Delegate Across Companies** | RTS Hourglass Clocks, Average Task Length (ATL), Manager Clocks, Exploration vs. Execution |

---

## Installation

### Project-Level (Automatic)
Clone this repository into your project or open it directly as your workspace. **Claude Code** (`.claude/`), **Codex** (`AGENTS.md` + `.codex/skills/varun/`), and **Antigravity** (`.agents/`) will discover `varun` automatically.

```bash
git clone https://github.com/roy9611/varun.git
```

### Global Installation (Available in Every Workspace)
Copy the agent, skills, and knowledge base to your global `~/.claude`, `~/.codex`, and `~/.gemini/config` directories:

```bash
git clone https://github.com/roy9611/varun.git ~/varun
mkdir -p ~/.claude/agents ~/.claude/skills/varun ~/.codex/skills/varun/references ~/.gemini/config/skills/varun
cp ~/varun/.claude/agents/varun.md ~/.claude/agents/varun.md
cp ~/varun/.claude/skills/varun/SKILL.md ~/.claude/skills/varun/SKILL.md
cp ~/varun/.codex/skills/varun/SKILL.md ~/.codex/skills/varun/SKILL.md
cp ~/varun/knowledge/*.md ~/.codex/skills/varun/references/
cp ~/varun/.agents/skills/varun/SKILL.md ~/.gemini/config/skills/varun/SKILL.md
```
*(In Codex, invoke with `$varun`. For Claude Code / Antigravity global installs, update `knowledge/` paths in the copied `varun.md` and `SKILL.md` to point to `~/varun/knowledge/`.)*

---

## Usage Examples

### 1. Validate & Update a Business Model
> *"Use `varun` to validate `business-model.md`, score it on all 7 Kata pillars, flag any fatal traps, and rewrite it with a 90-day Alpha plan."*

### 2. Find & Solve Problems
> *"Run `varun` on our GTM funnel — we're getting 500k views on Reels and spending ₹2L/mo on Meta ads for a ₹2,500 product, but conversions are flat."*

> *"Use `varun` to audit why our 25-person engineering/content team keeps missing deadlines and how to restructure our delegation clocks."*
