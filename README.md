# quantitative-game-balance

[中文](./README.md) | [English](./README.en.md)

> 一套面向 AI Coding Agent（Antigravity / Claude Code / Codex / Cursor 等）的**四维量化游戏数值与敌人机制设计技能（Agent Skill）**。

告别“拍脑袋调数值”，通过四大工程模型把游戏数值规划做成**可计算、可复现、万局自动体检**的数据驱动闭环：

1. **排队论稳态（Queueing Theory）**：用负载率 $\rho = \lambda / \mu$ 划分割草 / 高压 / 限时超载区间，将敌人分工为“队列填充器 / 到达率放大器 / 服务率干扰器 / 限时高优任务”四大算子，彻底消灭换皮怪。
2. **韦伯-费希纳定律（Weber-Fechner Law）**：以最小可觉差（JND）锚定“连续对数阻尼 + 离散整点质变”双轨成长曲线与等比关卡难度阶梯，前期升 1 级就有爽感、后期绝不数值爆炸。
3. **V 社心流锯齿（Valve AI Director Sawtooth）**：编排“爬坡 → 峰值 → 泄压 → 喘息”标准锯齿波、Boss 战前寂静窗与轻量动态压力导演（含破盾防绝杀与连败温和救济）。
4. **蒙特卡洛闭环（Monte Carlo Closed-Loop）**：全部参数外置到 `data/*.json`，内置 3 类玩家画像（休闲 / 核心 / 硬核）跑 `10,000` 局离线仿真，自动验收 6 项 KPI 红线——亮红灯只调配置表重跑，直到全绿灯通过！

---

## 目录结构

```text
quantitative-game-balance/
├── SKILL.md                               # 主技能执行 SOP（中文版）
├── references/
│   └── four_pillars_formulas.md           # 四大模型数学公式与跨游戏品类换算手册（中文版）
├── en/
│   ├── SKILL.md                           # 独立英文版主技能 SOP（English Edition）
│   └── references/
│       └── four_pillars_formulas.md       # 四大模型数学公式与跨游戏品类换算手册（English Edition）
├── README.md                              # 中文项目介绍与安装指南
├── README.en.md                           # 英文项目介绍与安装指南
└── LICENSE                                # MIT 开源协议
```

---

## 安装方式

### 方式一：通过 Git 克隆到全局技能目录（通用）
```bash
git clone https://github.com/a492445391/quantitative-game-balance.git ~/.agents/skills/quantitative-game-balance
```

Windows PowerShell：
```powershell
git clone https://github.com/a492445391/quantitative-game-balance.git "$HOME\.agents\skills\quantitative-game-balance"
```

### 方式二：安装为单个项目的专属技能
```bash
git clone https://github.com/a492445391/quantitative-game-balance.git <你的项目根目录>/.agents/skills/quantitative-game-balance
```

### 方式三：使用 `skills` CLI 安装
```bash
npx skills add a492445391/quantitative-game-balance
```

---

## 使用示例

安装完成后，在任意游戏项目（弹幕射击、肉鸽、幸存者、塔防、卡牌、动作 RPG 均可）中直接对 Agent 说：

> “请使用 `quantitative-game-balance` 技能，结合排队论稳态、韦伯-费希纳定律、V社心流锯齿与蒙特卡洛闭环，帮我重新设计这款游戏的数值曲线、敌人机制并跑通 10,000 局仿真体检。”

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用与改进。
