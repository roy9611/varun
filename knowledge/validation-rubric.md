# Kata Business Model Validation & Update Protocol

Use this protocol whenever the user provides a business model, pitch, GTM plan, product spec, or company strategy and asks to **validate**, **stress-test**, **audit**, or **update** it.

---

## Step 1: Extract & Ground-Truth Inputs
Before scoring, parse the business model into concrete facts (never guess missing numbers—flag them as `[UNVERIFIED — RUN AI TEST]` per **Kata 3**):
1. **Offerings & Simplicity**: What are the exact products/services? (Count them.)
2. **Target Buyer & Wealth Zone**: Who pays? Which Liquid Net-Worth Zone (₹1 Cr / ₹10 Cr / ₹100 Cr / ₹1,000 Cr / Mass Consumer) and ticket size?
3. **Acquisition & Distribution Engine**: How do leads arrive? (Paid ROAS vs. Owned Content vs. Inbound/Referral vs. Bottom-Up.)
4. **Unit Economics & Cash Buffer**: CAC, LTV/gross margin, time-to-first-revenue, runway buffer, product-vs-marketing cash split.
5. **Moat & Innovation Ratio**: What is copied (90%) vs. new (10%)? Why won't AI or white-label clones wipe it out?
6. **Team, Delegation & R&D Scope**: Which departments are Sure Shot vs. R&D? Team size, ownership/incentives, ATL visibility.

---

## Step 2: Score the 7 Kata Stress-Test Pillars (0–10 Scale)

| Pillar | Katas | Pass (8–10) | Warn (4–7) | Fail / Fatal (0–3) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Market, Timing & Variance** | Kata 1, 9, 15 | Player 2–4 in uncrowded niche; 18–24 mo head start; Mule (90/10); Lollapalooza tailwinds. | Mild competition or unclear Mule ratio; some market education needed. | Crowded 9-player table; Player 1 burning cash to educate; Player 50; reinventing solved chassis. |
| **2. Distribution & Attribution** | Kata 6, 10 | 7-11-4 & 30-touchpoint math matches ticket size; founder-led organic engine; qualitative attribution + high-intent proxies (Shares, ≥15% YoY branded search). | Heavy reliance on paid ads for >₹400 ticket without organic funnel, or tracking via checkout surveys/coupons. | ROAS Death Spiral (>₹400 ticket expecting instant ROAS); zero owned distribution; agency vanity views. |
| **3. Unit Economics, Risk & Wealth Fit** | Kata 1, 3, 9, 13, 14 | Month 1–3 self-funded survival; 2× runway buffer; 80–90% safe / 10% ring-fenced moonshot; 80% marketing / 20% product cash; AI-Test ground-truthed numbers; exact Wealth Zone alignment. | Optimistic timelines (no 2× buffer); unverified AI/blog cost estimates; mixed Wealth Zone messaging. | "Medium Risk" (exact runway = best-case revenue date); moonshot can bankrupt core; cold-DMing ₹100 Cr+ buyers; no cash shock absorber. |
| **4. World-Building & AI Moat** | Secret Kata #2, 15 | Clear contradiction premise ("Yes, but..."); defined archetypes, lingo, rituals, shaming norms; Story Machine; outside-in credibility; captures free cash flow. | Aesthetic/logo exists, but String-of-Pearls drops or heavy exposition; weak exit penalties. | Pure commodity + logo; AI can one-shot it in 1–2 prompts; creates value for competitors to capture. |
| **5. Simplicity & PMF Truth** | Kata 11, 12 | ≤4 offerings (passes Toilet Model 0.2% test); 1 working core feature before scaling sales; ≤1–2 R&D bets; off-the-shelf/wrapper over custom infra. | >4 offerings or feature creep while core sales lag; 3 R&D bets. | Building 10 features to fix weak PMF (Scenes trap); >2 R&D departments; premature custom infra. |
| **6. Execution, Org & Delegation** | Kata 2, 3, 8, 12, Del. | Two-pizza pods (6–10) with 1 goal; 1 person = 1 task; known ATLs + Manager Clocks; Alpha vertical slices before scaling org; Avengers + Watch-Them-Prompt hiring; anti-gaming KPIs. | Unclear ATLs or juniors assigned open-ended Exploration; vague written briefs. | Scaling org chart before Alpha locks shape; >10% task drop; full-time hires for "maybe roles"; toxic/silent clock-jammers. |
| **7. Founder Conviction & Culture** | Kata 4, 7, 14, SK#1 | High-Scouter skin-in-the-game; 1 committed compounding vehicle; Type 1 ladder; positive-sum serotonergic safety + transparent rubrics. | Split focus across 2–3 side bets; occasional blame/RSD friction. | 5-bet "Confusion"; zero personal downside; fear/stack-ranking culture; repeating failed loops without updating model. |

---

## Step 3: Diagnose Fatal Traps
Explicitly flag any triggered **Kata Anti-Patterns**:
- **ROAS Death Spiral** (Kata 6 / 10)
- **Medium-Risk Runway Trap** (Kata 9)
- **Weak-PMF Feature Crutch** (Kata 11)
- **Premature Org-Shape Lock** (Kata 12)
- **Player 1 Value-Creation / Zero-Capture Trap** (Kata 15)
- **Commodity / AI One-Shot Vulnerability** (Secret Kata #2)
- **Confusion Disguised as Diversification** (Kata 7 / 14)
- **Unreliable Narrator / Unverified AI Math** (Kata 3)
- **Wealth-Zone Blinking Mismatch** (Kata 13)
- **Clock-Jamming / Exploration-to-Junior Error** (Delegation / Kata 2)

---

## Step 4: Update & Rewrite the Business Model
When updating a business model (either in-place in a file or as a complete revised specification):
1. **Preserve what passes**; surgically replace every `Warn` or `Fail` section using the exact Kata remedies.
2. **Enforce Simplicity**: Collapse offerings to ≤4 clear stories; freeze non-core features.
3. **Install the Barbell & Bento Box**: Separate the 80–90% cash-flowing core (services/wrappers/proven niche) from the ≤10% ring-fenced moonshot, and add a 2× runway buffer + 80/20 marketing-to-product cash allocation.
4. **Upgrade Distribution & World-Building**: Define the 4-platform 7-11-4 content engine (5 value : 1 pitch), qualitative attribution loop, contradiction premise, rituals, and shaming norms.
5. **Add an Alpha Execution & AI-Test Plan**:
   - List every unverified assumption that needs a real-world phone call / walk-in (**AI Test**, Kata 3).
   - Define the next **30/60/90-day Vertical Alpha Slices** (max 1–2 R&D bets) with exact **Kill / Pivot / Double-Down** thresholds (≥50% approval, 5–6% buy intent, 10% engagement, etc.).
   - Map **Clocks, Owners, and Anti-Gaming KPIs**.
