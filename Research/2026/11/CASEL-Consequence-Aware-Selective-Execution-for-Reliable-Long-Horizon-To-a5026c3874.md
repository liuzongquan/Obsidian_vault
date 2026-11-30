---
title: "CASEL: Consequence-Aware Selective Execution for Reliable Long-Horizon Tool-Using Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36570"
tags: ["CASEL", "工具调用安全", "后果感知"]
---

# CASEL: Consequence-Aware Selective Execution for Reliable Long-Horizon Tool-Using Agents

提出模型无关的运行时分配策略CASEL，按失败概率、后果、可逆性等选择直接执行/验证/沙箱/审批，模拟中将有害副作用轨迹比例从14.75%降至7.02%。

[阅读原文](https://arxiv.org/abs/2610.36570)

## 内容

arXiv:2610.36570v2 Announce Type: replace
Abstract: Tool-using language agents increasingly modify external systems, yet most runtime safeguards allocate scrutiny by generic uncertainty scores or coarse mutation heuristics. We introduce CASEL (Consequence-Aware Selective Execution Layer), a model-agnostic runtime allocation policy that combines calibrated failure probability, state-dependent consequence, reversibility, ambiguity, and evidence freshness to choose, for each proposed tool call, among direct execution, verification, sandboxing, clarification, approval, and abstention by minimizing a per-mode cost. We formalize direct execution as selective prediction and state and test the validity conditions of a finite-sample threshold and a trajectory risk ledger. In a controlled simulation over 20 seeds with 120,000 test actions each, in which every method has the same intervention menu and the same compute cost, CASEL reduces harmful-side-effect trajectories from 14.75 percent for an uncertainty-ranked gate to 7.02 percent and mean normalized harm from 0.184 to 0.123. A gate ranked by the product of failure probability and consequence reaches similar harm (5.82 percent, 0.120) but sends 45 percent more actions to human approval, and removing reversibility-aware routing raises the rate to 15.53 percent. A trajectory-level risk budget, in contrast, increases harm at equal cost (11.82 percent). Intervention effectiveness is assumed, not measured: the results rank allocation rules under the simulator's assumptions and do not establish deployment effectiveness.
