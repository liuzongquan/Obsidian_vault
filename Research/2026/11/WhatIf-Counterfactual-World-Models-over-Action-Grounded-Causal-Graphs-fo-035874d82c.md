---
title: "WhatIf: Counterfactual World Models over Action-Grounded Causal Graphs for Robotic Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33745"
tags: ["WhatIf", "反事实世界模型", "机器人操作"]
---

# WhatIf: Counterfactual World Models over Action-Grounded Causal Graphs for Robotic Manipulation

提出反事实世界模型WhatIf，通过共享潜在物理耦合候选未来，并给出反事实优势规划以约束有害动作概率。

[阅读原文](https://arxiv.org/abs/2611.33745)

## 内容

arXiv:2611.33745v1 Announce Type: new
Abstract: World models predict what happens under an action, but choosing between actions requires comparing their outcomes in the same physical situation. Factual transitions alone determine action-wise marginal futures and average effects, but not individual effects or the probability that switching actions causes harm. We introduce WhatIf, a counterfactual world model for manipulation that couples candidate futures through shared latent physics and transition noise inferred from factual history. Each candidate action induces a sparse object-factor causal graph describing the physical pathways it activates. Rolling out these graphs under the shared situation anchors predictions to observed outcomes and confines action contrasts to the objects each action reaches. Shared type-conditioned functions support varying numbers of objects, while a round-trip loss enforces action-invariant abduction without counterfactual labels. We show that replacing an individual effect with its conditional mean incurs mean-squared error equal to its conditional variance, motivating comparisons between coupled futures. Building on these comparisons, Counterfactual Advantage Planning (CAP) ranks plans by their advantage over an incumbent within shared situations and constrains the probability of harm. Paired advantages reduce estimator variance by a factor of $1-\rho$, where $\rho$ is the correlation between branch outcomes, and cancel model errors shared by both branches. Each executed transition provides hindsight advantages to update the physics posterior, the next plan, and an amortized policy without a learned critic. We further establish when observational transitions identify interventional dynamics. Paired simulator interventions evaluate counterfactual accuracy, graph recovery, compositional generalization, and decision quality.
