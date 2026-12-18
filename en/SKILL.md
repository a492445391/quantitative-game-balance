---
name: quantitative-game-balance
description: >-
  Systematic quantitative design and automated verification for game numbers,
  progression curves, difficulty ladders, and differentiated enemy mechanics
  using Queueing Theory steady-state, Weber-Fechner Law, Valve AI Director
  sawtooth pacing, and Monte Carlo closed-loop simulation. Use when the user
  asks to design or rebalance game economy/progression, plan difficulty curves,
  architect enemy roles, build a Monte Carlo balance validator, or explicitly
  mentions Queueing Theory, Weber-Fechner Law, Valve sawtooth pacing, or
  Monte Carlo closed-loop simulation.
---

# Four-Pillar Quantitative Game Balance & Enemy Mechanics Workflow

This skill replaces guesswork number-tuning with a deterministic engineering loop: **Mathematical Modeling → Pure Data Configs → 10,000-Run Simulation → Data-Only Closed-Loop Calibration**. For detailed formulas, operator tables, and genre-specific mappings, read [references/four_pillars_formulas.md](./references/four_pillars_formulas.md).

---

## Execution Steps

### Step 1: Audit Context & Anchor Core Baselines
1. Inspect existing design docs, item/skill tables, and stage structures (for greenfield projects, ask 2–3 concise questions to establish genre, target run length, and progression axes).
2. Lock 3 intuitive baseline rulers that every subsequent number derives from:
   - **Baseline player output** (e.g., `baseDps = 100/s` or base damage per turn);
   - **Player survivability scale** (prefer crisp integer hit counts / armor pips over noisy 4-digit HP bars when appropriate);
   - **Clear separation between in-run temporary power vs. meta/permanent progression**.

### Step 2: Architect Enemy Mechanics via Queueing Theory Steady-State
1. Define the genre-appropriate arrival rate $\lambda$ (incoming effective HP / threat per unit time), effective player service rate $\mu = \text{Theoretical Output} \times \eta$ (where $\eta$ accounts for dodging, aiming, or action downtime), and load utilization $\rho = \lambda / \mu$.
2. Partition combat into three operating zones: **Mow-Down Steady Zone** ($\rho \in [0.55, 0.72]$), **High-Pressure Near-Steady Zone** ($\rho \in [0.78, 0.92]$), and **Time-Bounded Overload Burst** ($\rho \in [1.05, 1.25]$, strictly capped at 10–15s).
3. Assign every enemy archetype to one of four Queueing Theory operators so each stage fields a complementary, non-redundant roster:
   - **A. Queue Filler** (supplies steady baseline $\lambda$);
   - **B. Arrival Amplifier** (spawners, death-bursts, or accelerators that push $\lambda > \mu$ into collapse unless prioritized);
   - **C. Service Disrupter** (area-denial lasers/hazards that slash $\eta$, or shields/decoys/armor that depress effective $\mu$);
   - **D. Time-Limited Priority Task** (TTL-bounded high-value targets that force priority switching under pressure).

### Step 3: Build Progression & Stage Ladders via Weber-Fechner Law
1. Design dual-track progression anchored to the Just Noticeable Difference (JND, typically `10%–15%` for action/roguelite DPS & threat):
   - **Continuous logarithmic damping**: $M(L) = 1 + a \cdot \ln(1 + b(L - 1))$ so early upgrades clearly exceed JND while late levels converge gracefully without trivializing endgame bosses;
   - **Discrete milestone jumps**: Inject new sensory/mechanical dimensions at fixed level breakpoints (extra projectiles, wider beams, chain jumps, heavier audio harmonics) to counter diminishing numeric returns.
2. Structure stage/floor difficulty as a **constant-ratio Weber ladder** (e.g., `×1.35 – ×1.45` per stage), optionally inserting an intentional larger step (e.g., `×1.55`) at major narrative or biome turning points.
3. When designing difficulty tiers, tie them to meaningful mechanical visibility, loot risk/reward, and diegetic UI/narrative hooks rather than flat HP sponges.

### Step 4: Pace Combat with Valve AI Director Sawtooth Waves
1. Choreograph each stage/run into repeatable **Build-up → Peak → Release → Rest** sawtooth cycles.
2. Enforce two mandatory pressure-flush breathers: a **3–5s bullet-free silence window before Boss entry**, and a **clean bullet-clear / transformation breather on Boss phase transitions**.
3. Specify a lightweight **Dynamic Pressure Director** tracking instantaneous player stress $P(t) \in [0, 100]$, providing overload spawn deferral (preventing unfair shield-break instakills), empty-screen acceleration for skilled players, and gentle fail-streak relief so casual players can still finish the story.

### Step 5: Externalize Pure Data & Build the Monte Carlo Closed-Loop Validator
1. **Strict data-logic separation**: Write all baselines, curve coefficients, stage $\lambda$, boss HP, drop weights, director thresholds, and KPI guardrails into pure data files (e.g., `data/balance.json`).
2. Implement a zero-dependency, deterministic-seed simulation script (e.g., `tools/sim-balance.cjs` or `tools/sim_balance.py`) modeling at least **3 player personas** (*Casual*, *Core*, *Hardcore*) over **`N = 10,000`** runs/campaigns.
3. Assert **5–6 automated KPI guardrails** (steady-state $\rho$ bounds, key build/drop P50 & P90 percentiles, Boss TTK windows, endgame build diversity balance, casual clear-rate floor, and hardcore speed-clear floor), exiting with a non-zero code on any failure.

### Step 6: Run Closed-Loop Calibration & Deliver
1. Execute the 10,000-run simulator live.
2. **Calibration rule**: If any KPI fails, **never weaken assertions or hack the simulation logic**—diagnose the root cause, **tune only `data/*.json`**, and re-run until all KPIs pass green (`Exit Code 0`).
3. Sync final calibrated numbers back into design docs (e.g., `docs/BALANCE_CURVE.md`), architecture decision records (ADR), and project status files. Summarize clearly for the user: what issues Pass 1 exposed, which config numbers were tuned, and the verified final 10,000-run metrics.

---

## Delivery Checklist
- [ ] Every enemy has an explicit Queueing Theory operator role; no redundant reskins.
- [ ] Growth curves and difficulty ladders satisfy Weber-Fechner Law (log-damped scaling + discrete milestone jumps, zero endgame blowup).
- [ ] Stages include explicit Valve sawtooth pacing, pre-boss silence, and lightweight director guardrails.
- [ ] All balance parameters live in pure `data/*.json` configs with zero hardcoded magic numbers.
- [ ] The 10,000-run Monte Carlo validator has been executed with **all KPIs passing (`Exit Code 0`)**, and docs match JSON 100%.
