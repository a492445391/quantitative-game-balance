# Four-Pillar Quantitative Game Balance Reference Manual

Mathematical models, parameter baselines, and cross-genre mappings for the `quantitative-game-balance` skill.

---

## 1. Queueing Theory Steady-State ($M/M/1$) & Genre Mapping

Under an $M/M/1$ steady-state approximation:
* Load utilization: $\rho = \frac{\lambda}{\mu}$
* Expected steady-state queue length (backlog): $L = \frac{\rho}{1 - \rho}$
* Effective player service rate: $\mu = \text{Theoretical DPS} \times \eta$, where $\eta$ is the real uptime/accuracy efficiency under dodging, aiming, reload, or cooldown constraints.

### Target Utilization Zones
| Pacing Phase | Target $\rho$ | Expected Backlog $L$ | Intended Feel |
| :--- | :--- | :--- | :--- |
| Mow-Down / Release | `0.55 – 0.72` | `1.2 – 2.6` waves | Snappy, cathartic clear; warm-up and post-peak reward |
| High-Pressure Near-Steady | `0.78 – 0.92` | `3.5 – 11` units | Tense, demanding; precision play keeps the screen under control |
| Time-Bounded Overload | `1.05 – 1.25` (≤12s) | Short divergence | Priority-target rush; forces killing Arrival Amplifiers or spending a screen-clear cooldown |

### Cross-Genre $(\lambda, \mu, \eta)$ Mapping
* **Shoot-'Em-Up (Shmup / Bullet Hell)**: $\lambda$ = incoming enemy EHP/s & bullet rate; $\eta \in [0.55, 0.85]$ = firing alignment while weaving through bullets.
* **Survivor-Like / Horde Roguelite**: $\lambda$ = spawn EHP/s; $\mu$ = effective AOE clear rate; sustained $\rho > 1.0$ beyond ~8s causes encirclement.
* **Tower Defense**: $\lambda$ = path enemy EHP/s; $\mu$ = effective DPS across tower coverage; queue overflow equals leaked enemies.
* **Turn-Based Deckbuilder / Spire-Like**: Replace seconds with turns—$\lambda$ = net incoming enemy intent/threat per turn; $\mu$ = player's sustainable block + kill output per turn.

---

## 2. Weber-Fechner Law Modeling

Perceived subjective intensity $S$ scales logarithmically with physical stimulus $I$:
$$S = k \cdot \ln\left(\frac{I}{I_0}\right), \qquad \text{JND: }\frac{\Delta I}{I} = c$$

### Dual-Track Scaling Templates
1. **Log-Damped Skill / Stat Multiplier**:
   $$M(L) = 1 + a \cdot \ln\big(1 + b \cdot (L - 1)\big) + \sum_{m \in \text{Milestones}} \mathbb{I}(L \ge m) \cdot \delta_m$$
   - Recommended starting bounds: $a \in [0.18, 0.30]$, $b \in [1.8, 2.5]$, milestone bonus $\delta_m \in [0.04, 0.08]$.
   - Keeps early level-ups comfortably above JND (`10%–18%`) while converging smoothly at high levels so endgame bosses still get to play their phases.
2. **Constant-Ratio Stage Difficulty Ladder**:
   $$D_n = D_1 \cdot r^{n - 1} \quad (\text{typical } r \in [1.35, 1.45])$$
   - Insert an intentional dramatic step (e.g., $r_{\text{twist}} \approx 1.55$) across major act or biome transitions.
3. **Sensory Log Convergence**: High-frequency hit audio gain, particle brightness, and combo pitch escalation should converge logarithmically or climb bounded musical scales (e.g., pentatonic steps) to avoid late-game sensory fatigue.

---

## 3. Valve AI Director Sawtooth Structure

### Standard Four-Beat Stage Wave
1. **Build-up**: Introduce baseline Queue Fillers; ramp $\rho$ from `0.55` toward `0.85`.
2. **Peak**: Layer Service Disrupters + Arrival Amplifiers or a Time-Limited Priority Task; allow a brief overload spike ($\rho \approx 1.10$ for ≤12s).
3. **Release**: Spawn fragile swarms or rich resource pickups to vent accumulated tension into satisfying carnage ($\rho \approx 0.55$).
4. **Rest**: Enforce `3–5s` of bullet-free silence before Boss arrival; on Boss phase shifts, clear lingering bullets and grant a `1.2–2.0s` transformation spectacle window.

### Lightweight Dynamic Pressure Director
Compute real-time stress $P(t) \in [0, 100]$ from recent hit/shield-break events, active hazard density, and queue backlog $L$:
* **Overload Guard ($P(t) > 85$)**: Delay the next wave spawn by `2–3s` and temporarily suppress lethal sniper/area-denial operators.
* **Anti-Lull Acceleration ($P(t) < 35$ & empty screen $> 1.5s$)**: Pull the next wave forward to keep momentum crisp for strong builds.
* **Gentle Fail-Streak Relief**: After $\ge 3$ consecutive deaths on the same stage, subtly boost loot tier or soften reroll thresholds so casual players steadily earn power instead of hitting a wall.

---

## 4. Monte Carlo Closed-Loop Validation Template

### Standard Three Player Personas
| Persona | Efficiency $\eta$ | Strategy & Resource Usage | Primary Check |
| :--- | :--- | :--- | :--- |
| `Bot-A Casual` | `0.58 – 0.64` | Intuitive picks, conservative risk | Reaches true ending within target campaign cap at $\ge 90\%$ rate |
| `Bot-B Core` | `0.70 – 0.76` | Uses core synergies, moderate mastery | Steady-state $\rho$, first-key-power P50/P90, and Boss TTK all hit golden bands |
| `Bot-C Hardcore` | `0.84 – 0.90` | Maximizes skill rewards & high-risk catalysts | Fastest `P10` clear stays above minimum run floor (so narrative/systems unfold) |

### Six Automated KPI Guardrails
1. **Steady-State $\rho$ Bounds**: Core persona median $\rho$ on key mid/late stages stays inside `[0.60, 0.98]`.
2. **RNG Fairness (P50 / P90)**: First marquee upgrade/mutation hits target P50 and stays bounded at P90 (no extreme bad-luck dead ends).
3. **Boss TTK Windows**: Early/mid Boss median TTK lands in `25–65s`; late multi-phase Bosses land in `55–110s`.
4. **Endgame Build Diversity**: All top-tier builds/archetypes maintain balanced endgame share across 10,000 runs (e.g., `10%–26%` each for 6 archetypes), flagging overpowered crutches or dead builds immediately.
5. **Casual Completion Floor**: Casual persona achieves $\ge 90\%$ completion within the long-term run budget.
6. **Hardcore Pacing Floor**: Hardcore fastest `P10` completion stays above the minimum runs required for full narrative/system pacing.

### Closed-Loop Discipline
* Always use a seeded deterministic PRNG (e.g., Mulberry32) so any config snapshot reproduces identical metrics.
* **Tune only `data/*.json`**—never fudge simulator assumptions to fake green checks.
* Re-run `N = 10,000` after every edit until all KPIs return Exit Code `0`, then sync final numbers back to docs and ADRs.
