# quantitative-game-balance

[English](./README.en.md) | [中文](./README.md)

> A **Four-Pillar Quantitative Game Balance & Enemy Mechanics Agent Skill** for AI Coding Agents (Antigravity, Claude Code, Codex, Cursor, etc.).

Stop tuning game numbers by guesswork. This skill turns game balance design into a **calculable, reproducible, 10,000-run automated closed-loop workflow** built on four battle-tested frameworks:

1. **Queueing Theory Steady-State ($M/M/1$)**: Controls combat load via utilization $\rho = \lambda / \mu$ across mow-down, high-pressure, and bounded burst-overload zones, classifying every enemy into four non-redundant operators (*Queue Filler*, *Arrival Amplifier*, *Service Disrupter*, *Time-Limited Priority Task*).
2. **Weber-Fechner Law**: Uses Just Noticeable Difference (JND) to pair **logarithmic-damped continuous scaling** with **discrete milestone jumps** and **constant-ratio stage difficulty ladders**—so every early upgrade feels punchy without late-game power inflation.
3. **Valve AI Director Sawtooth Pacing**: Structures stages into *Build-up → Peak → Release → Rest* sawtooth waves, enforces pre-boss silence & phase-shift breathers, and adds a lightweight real-time pressure governor (with shield-break protection and gentle fail-streak relief).
4. **Monte Carlo Closed-Loop Verification**: Externalizes all parameters into pure `data/*.json` files and runs a zero-dependency **10,000-campaign offline simulator** across 3 player personas (*Casual / Core / Hardcore*) against 6 automated KPI guardrails. When any KPI fails, **only tune `data/*.json`** and re-run until all checks pass!

---

## Repository Layout

```text
quantitative-game-balance/
├── SKILL.md                                  # Main Skill SOP (Chinese edition)
├── references/
│   └── four_pillars_formulas.md              # Formulas & cross-genre guide (Chinese)
├── en/
│   ├── SKILL.md                              # Standalone English edition Skill SOP
│   └── references/
│       └── four_pillars_formulas.md          # Formulas & cross-genre guide (English)
├── README.md                                 # Chinese documentation
├── README.en.md                              # English documentation (this file)
└── LICENSE                                   # MIT License
```

---

## Installation

### Option 1: Install via `skills` CLI
```bash
npx skills add a492445391/quantitative-game-balance
```

### Option 2: Clone as a Global Skill (Full Bilingual Repo)
```bash
git clone https://github.com/a492445391/quantitative-game-balance.git ~/.agents/skills/quantitative-game-balance
```

### Option 3: Install Only the Standalone English Edition
```bash
git clone --depth 1 https://github.com/a492445391/quantitative-game-balance.git /tmp/qgb && \
cp -r /tmp/qgb/en ~/.agents/skills/quantitative-game-balance && \
rm -rf /tmp/qgb
```

Windows PowerShell (English Edition):
```powershell
git clone --depth 1 https://github.com/a492445391/quantitative-game-balance.git "$env:TEMP\qgb"
Copy-Item -Recurse -Force "$env:TEMP\qgb\en" "$HOME\.agents\skills\quantitative-game-balance"
Remove-Item -Recurse -Force "$env:TEMP\qgb"
```

---

## Usage Example

Works across shoot-'em-ups, roguelites, survivor-likes, tower defense, deckbuilders, and ARPGs. Simply prompt your agent:

> "Use the `quantitative-game-balance` skill to redesign our game's progression curve, difficulty ladder, and enemy mechanics using Queueing Theory steady-state, Weber-Fechner Law, Valve AI Director sawtooth pacing, and a 10,000-run Monte Carlo closed-loop validator."

---

## License

Released under the [MIT License](./LICENSE). Contributions and adaptations are welcome.
