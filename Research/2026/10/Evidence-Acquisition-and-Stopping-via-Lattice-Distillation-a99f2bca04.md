---
title: "Evidence Acquisition and Stopping via Lattice Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.09433"
tags: ["SLD", "证据获取", "子集格蒸馏"]
---

# Evidence Acquisition and Stopping via Lattice Distillation

提出Subset Lattice Distillation，用掩码预测器给证据子集打分并经代价敏感反向规划蒸馏为停止策略，在流感监测上F1更高且成本更低。

[阅读原文](https://arxiv.org/abs/2606.09433)

## 内容

arXiv:2606.09433v2 Announce Type: replace
Abstract: Sequential evidence acquisition requires deciding what to observe and when to stop from partial information. We introduce a complete-record view of policy supervision: each fully observed training instance defines a lattice of evidence subsets, with a stop/query decision at every node. For a modest number of evidence groups, this structure can be enumerated even when individual groups contain rich representations. Our method, Subset Lattice Distillation (SLD), scores subsets with a shared masked predictor, constructs multi-step decision targets by cost-sensitive backward planning, and distills them into an observed-history controller. Uniformly resampled masks train the student across the subset space, while combinatorial planning remains offline. Separating subset scores from acquisition prices allows the predictor to be reused when the policy is replanned for new costs. Our analysis identifies action-margin conditions under which privileged supervision preserves optimal online decisions. On retrospective influenza monitoring, SLD achieves higher phase F1 at lower acquisition cost than both the closest-cost adaptive baselines and the fixed full-evidence model. A geographic and seasonal holdout, price perturbations, and ablation studies provide further evaluation.
