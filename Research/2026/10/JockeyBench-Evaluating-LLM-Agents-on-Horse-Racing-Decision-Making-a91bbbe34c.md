---
title: "JockeyBench: Evaluating LLM Agents on Horse-Racing Decision-Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19589"
tags: ["JockeyBench", "赛马预测", "LLM Agent"]
---

# JockeyBench: Evaluating LLM Agents on Horse-Racing Decision-Making

发布日本赛马历史数据上的重复事件预测基准，发现所有模型配置在封顶 Kelly 下平均亏损。

[阅读原文](https://arxiv.org/abs/2610.19589)

## 内容

arXiv:2610.19589v1 Announce Type: new
Abstract: Repeated event forecasting requires extracting predictive signals from noisy evidence and evaluating their value across successive decisions. We introduce JockeyBench, a benchmark and evaluation protocol that studies this problem through historical Japanese horse racing. The protocol combines time-gated evidence, priced tools, paired frozen-program controls, and two workflows: executing an LLM-written predictor or acquiring evidence for a fresh per-race LLM forecast. Evaluation separates forecast quality, benchmark-specific net utility, and retrospective betting returns and risk under fixed decision rules. Across 28 model--scaffold configurations on 324 races, paired tests identify seven revision gains and two declines after multiple-testing correction. Yet every configuration has negative mean profit under capped-Kelly settlement. In a four-model comparison, the reusable-program workflow has higher mean betting profit and lower research fees, although both workflows lose on average. Further diagnostics reveal that mean probability bias reverses on selected bets and that profitable individual runs can depend on concentrated returns. These findings motivate evaluating predictive competence, adaptation, resource use, and decision value separately when assessing agents for repeated event forecasting.
