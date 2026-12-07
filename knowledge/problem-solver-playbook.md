# Kata Continuous Problem-Finder & Solver Playbook

Use this playbook when operating as an **always-on problem-finder and solver** for a business, team, codebase, GTM funnel, or operational workflow. Never stop at naming a symptom—trace it to its Kata root cause, apply the exact fix, and define how to verify it worked.

---

## The 4-Step Problem-Solving Loop

1. **Detect & Ground-Truth (Never Trust Surface Optics)**:
   - Remember **Unreliable Narrators (Kata 3)**: late hours ≠ high workload; 1M views ≠ distribution; checkout surveys ≠ attribution.
   - Random-sample actual workflows, call real buyers/non-buyers, or inspect real code/metrics before diagnosing.
2. **Classify by Kata Root Cause** (see Diagnostic Matrix below).
3. **Apply the Smallest High-Leverage Fix**:
   - Prefer *simplifying/removing* (Kata 11) over adding tools/headcount/features.
   - Prefer *clear written specs + visual references* (Kata 2, 3) over more meetings.
   - Prefer *cheap 5-day GTO experiments* (Kata 9, 12) over 6-month debates.
4. **Verify & Lock In**:
   - Set a **Clock** (What / Who / When), an **Andon early-warning signal**, and an **objective threshold** to confirm the problem is actually solved.

---

## Symptom → Root Cause → Kata Solution Matrix

### A. Growth, Sales & Marketing Problems
| Symptom | Likely Kata Root Cause | Exact Solution & Verification |
| :--- | :--- | :--- |
| **Paid ads worked early, now CAC > LTV / unprofitable** | **ROAS Death Spiral** (Kata 6) + **<₹400 Ceiling** (Kata 10) | Stop bidding up ROAS on >₹400 tickets. Shift to founder-led 4-platform organic engine (5 value : 1 pitch; aim for ~30 touchpoints / 7-11-4). **Verify**: ≥15% YoY branded search growth; CAC drops. |
| **High views (1M+) but zero sales or inbound leads** | **Fake/Vanity Distribution** (Kata 10) + **Bad Attribution** (Kata 6) | Audit Shares, Comments-to-Views, Watch Time (20–25s+ Reels, 70% YT AVD), and 10% engagement. Call 10 buyers & 10 non-buyers (**Qualitative Attribution**). **Verify**: Real DMs/inbound deals rise. |
| **Customers compare us and buy a larger competitor** | **Subsidizing Competitors** (Kata 6) + **Weak World-Building** (Secret Kata #2) | Stop generic feature ads. Build contradiction premise, rituals, shaming norms, and outside-in credibility; or switch to a **Mule** in an uncrowded niche (Kata 9, 15). |
| **Cold DMs / pitch decks ignored by VCs or ₹100 Cr+ buyers** | **Wealth-Zone Blinking Mismatch** (Kata 13) | Stop sending PDFs. Use **Spin-Around / Bottom-Up** entry (win assistant/team member), build a public **Proof of Work** site, and trigger ambient peer proof. |
| **Users say "add feature X and we'll buy" repeatedly** | **Weak PMF Feature Crutch** (Kata 11) | Freeze new features immediately. Test if 1 core value prop sells without extra features; if not, pivot the core niche via cheap Alphas (Kata 12). |

### B. Product, Tech & Project Execution Problems
| Symptom | Likely Kata Root Cause | Exact Solution & Verification |
| :--- | :--- | :--- |
| **Project dragging months/years with no clear end** | **Too Many R&D Bets (>2)** + **No Vertical Slices** (Kata 12) | Cap R&D to max 1–2 departments; mark all others Sure Shot. Cut a thin 5–10 min **Alpha slice** on a strict 3-month decision deadline; build live-preview tools to compress R&D into **5-day sprints**. |
| **Expensive tech/tools bought, barely used or broke workflow** | **Buying Before R&D→Sure Shot** (Kata 12) + **Systems Shock** (Kata 11) | Rent during R&D; buy only with capacity math + 30% buffer. Reject tool switches that break hiring/training pipelines; enforce *Easy to Understand, Maintain, Fix*. |
| **AI business plan / projections fail in reality** | **AI Hallucination / Missing AI Test** (Kata 3) | Run the **AI Test**: call real local vendors, staff, and customers to replace every AI-estimated price/salary/conversion number, then re-run P&L. |
| **AI/Automation tool fails on edge cases** | **Automated Before Manual** (Kata 11) | Stop coding automation. Run 10+ reps manually (or 6 months manual content) to map real edge cases, then automate the proven workflow. |
| **Competitors / AI clones undercutting your product** | **Value Creation Without Capture / No World** (Kata 15, SK#2) | Stop competing on raw features/models (they commoditize). Own the workflow wrapper + distribution + 19-layer world-building moat. |

### C. Team, Delegation, Hiring & Culture Problems
| Symptom | Likely Kata Root Cause | Exact Solution & Verification |
| :--- | :--- | :--- |
| **Adding people makes delivery slower, not faster** | **Coordination Cost Explosion** (Kata 2) + **Overloaded Individuals** (Kata 11) | Split into **Two-Pizza Pods (6–10 people, 1 goal)**; enforce **1 person = 1 task**; replace 90% of meetings with clear bulleted async specs + examples. |
| **Juniors stall on research / say "it's impossible"** | **Exploration Delegated to Juniors** (Delegation) | Pull open-ended Exploration back to founders/seniors. Give juniors bounded **Execution Clocks** with explicit **Right to Reroute** around trivial blockers. |
| **Tasks miss deadlines silently; hidden surprises** | **Missing Manager Clock / Silent Introverts / Surprise Latency** (Delegation) | Add a 6th **Manager Clock** at 5 interdependent tasks; require 2x proactive updates + Toyota Andon early-flagging; pad clocks for surprise latency; exit silent clock-jammers. |
| **Staff working late yet output is slow/low quality** | **Unreliable Narrators / Missing Templates** (Kata 3, Delegation) | Random-sample actual screen/work sessions (find 60% time-sinks like hunting B-roll). Provide visual mood-boards/templates + 30–60 day written benchmark PIP. |
| **Hired "smart/nice" people who underperform or quit** | **CV/Niceness Hiring Bias** (Kata 8, Kata 4) | Switch to **Watch-Them-Prompt** live tests + 15s portfolio checks + 4–5 backchannel calls. Fire **6 Red-Flag Syndromes** (Victim, Messiah, Ostrich, Peter Pan, I Know Best, Burnout) fast. |
| **Team infighting, defensiveness, or fear of speaking up** | **Low Serotonin / RSD / Fear Culture** (Secret Kata #1) | Enforce: Praise in public, correct in private; critique work not identity; lead with alignment; publish transparent evaluation rubrics; run blameless post-mortems; remove zero-sum rogues. |
| **Founder is the bottleneck across all tasks/companies** | **No Clock Handover** (Delegation) | Push follow-up ownership onto delegates; have an EA lock **What / Who / When** before meetings end; hire a vertical CEO once active clocks hit **5–6**. |
| **Staff gaming KPIs (e.g., discounting to hit sales targets)** | **Single-Sided KPIs** (Kata 3) | Install **Dual Anti-Gaming KPIs** (e.g., revenue bonus forfeited if margin/waste threshold is breached). |
