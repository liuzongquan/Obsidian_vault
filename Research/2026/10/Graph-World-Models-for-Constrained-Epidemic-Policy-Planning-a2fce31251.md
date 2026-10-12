---
title: "Graph World Models for Constrained Epidemic Policy Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.35545"
tags: ["EpiMind", "图世界模型", "疫情规划"]
---

# Graph World Models for Constrained Epidemic Policy Planning

提出EpiMind图世界模型框架，用于跨区域疫情政策规划，入院RMSE降低29%并保证共享预算可行性。

[阅读原文](https://arxiv.org/abs/2609.35545)

## 内容

arXiv:2609.35545v2 Announce Type: replace-cross
Abstract: Epidemic policy planning often requires coordination between geographical regions, taking into account mobility-driven spillovers and how to make use of limited resources. Existing methods either lack action-conditioned models of coupled dynamics or cannot guarantee per-period feasibility. We present EpiMind, a graph world model framework for constrained epidemic policy planning across regions. A graph-factored recurrent state-space model generates joint policy-conditioned rollouts from regional latent beliefs, while graph-temporal ADMM optimizes regional interventions, enforces shared-resource feasibility through projection, and evaluates temporal specifications under the learned model. EpiMind reduces admission RMSE by 29% relative to graph-free dynamics modeling, plans within 1-5% of the best feasible constant policy with guaranteed shared-budget feasibility, and outperforms all deployable baselines across three resource budgets in real-context evaluation. These results demonstrate that graph-structured policy imagination with explicit constrained coordination supports effective epidemic interventions from learned dynamics.
