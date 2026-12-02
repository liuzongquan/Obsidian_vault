---
title: "World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00802"
tags: ["World Decision Model", "Agent监控", "长期任务"]
---

# World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents

提出决策感知世界模型监控框架，WDM-27B在四组轨迹基准上AUROC达91.03%。

[阅读原文](https://arxiv.org/abs/2612.00802)

## 内容

arXiv:2612.00802v1 Announce Type: new
Abstract: In long-horizon coding and computer-use workflows, actions that appear benign in isolation can combine across steps into data exposure or scope violations. Reviewing every action creates an approval bottleneck. We introduce the World Decision Model (WDM), an actor-independent runtime monitoring framework grounded in decision-aware world modeling. World represents task context as a Decision-Sufficient State (DSS) capturing decision-relevant entities, provenance, and authorization scope; Dynamics updates DSS and predicts candidate-action effects via parallel typed decision queries; and Decision evaluates the predicted state in a single behavioral-decision call. Across consecutive agent steps, Chain-of-Decision (CoD) propagates DSS and observed tool outcomes without requiring extra post-execution model calls. We train WDM-4B and WDM-27B via two-stage general decision training and step-level state-risk training on agent trajectories, and integrate them into an isolated sidecar scaffold supporting both offline trajectory-level audit and online pre-action step-level monitoring. Across four archived-trajectory benchmarks, WDM-27B leads all evaluated closed-source and open-weight baselines on all six macro-averaged metrics, achieving 91.03% AUROC and 73.81% TPR at FPR $\le 5\%$. Ablations and failure analysis show how monitoring depends on available environmental evidence and where missing information limits judgments from offline trajectories, motivating online evaluation with environment probing.
