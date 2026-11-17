---
title: "Infrathon: Benchmarking Language Agents for Real-World, Long-Horizon AI Infra Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11995"
tags: ["Infrathon", "长时程优化", "KV缓存压缩"]
---

# Infrathon: Benchmarking Language Agents for Real-World, Long-Horizon AI Infra Optimization

提出AI基础设施长时程优化基准Infrathon，Claude Opus 5.5将KV缓存压缩比从6.82倍提升至19.86倍。

[阅读原文](https://arxiv.org/abs/2611.11995)

## 内容

arXiv:2611.11995v2 Announce Type: replace-cross
Abstract: In this work, we study whether frontier agents can continually improve real-world AI infrastructure over long horizons. We introduce Infrathon, a benchmark of diverse, long-horizon AI infrastructure optimization tasks across different levels. We evaluate six models across 150 runs with 24-hour budgets, totaling over 10,000 GPU-hours. Our results show that model rankings vary with the evaluation horizon, while 135 of the 150 runs achieve further improvements during the second half of their budgets. These findings indicate that shorter evaluations can overlook both optimization gains and changes in relative model performance. We also find agents can discover solutions that outperform human-designed baselines: Claude Opus 5.5 increases the mean KV-cache compression ratio from $6.82\times$ with the human-designed Quant-VideoGen codec to $19.86\times$. Analysis of agent trajectories identifies task violations, unreliable testing, and premature completion as barriers to sustained improvement. Together, our Infrathon framework provides resources for constructing long-horizon tasks, evaluating frontier agents, and discovering good infrastructure solutions. Code is available at https://github.com/InfrathonX/Infrathon
