---
title: "JANUS: Foreseeing Latent Risk for Long-Horizon Agent Safety"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.19913"
tags: ["Janus", "Vanguard", "智能体安全"]
---

# JANUS: Foreseeing Latent Risk for Long-Horizon Agent Safety

提出Janus前瞻式智能体安全框架，联合预测风险与裁决，守卫模型Vanguard使保护提升15.9个百分点。

[阅读原文](https://arxiv.org/abs/2607.19913)

## 内容

arXiv:2607.19913v2 Announce Type: replace
Abstract: Agent safety is moving from content moderation toward preventing operational failures before tool-using agents act. We propose Janus, a foresight-oriented framework for long-horizon agent safety that trains guards to anticipate delayed risks from partial trajectories. Janus synthesizes diverse agent trajectories via multi-agent simulation and learns a shared policy with two coupled tasks: an anticipation task that forecasts safety-relevant futures and an adjudication task that decides safety from both the observed prefix and anticipated future. The two tasks are jointly optimized with CoAA-RL, which rewards forecasts by their utility for downstream safety judgment. The resulting guard model, Vanguard, blocks unsafe actions before execution. Across four agent-safety benchmarks, Vanguard improves average protection by 15.9 percentage points over baseline guards while increasing benign task completion by 5.1 percentage points.
