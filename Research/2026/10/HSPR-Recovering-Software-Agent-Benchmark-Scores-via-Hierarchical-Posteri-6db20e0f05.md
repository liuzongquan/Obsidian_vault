---
title: "HSPR: Recovering Software-Agent Benchmark Scores via Hierarchical Posterior Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24611"
tags: ["HSPR", "软件Agent", "基准分数恢复"]
---

# HSPR: Recovering Software-Agent Benchmark Scores via Hierarchical Posterior Inference

提出HSPR分层后验推断方法，用10%任务预算恢复软件Agent基准分数并降低误差。

[阅读原文](https://arxiv.org/abs/2610.24611)

## 内容

arXiv:2610.24611v1 Announce Type: new
Abstract: Evaluating software agents on a full benchmark is expensive. A small task subset can preserve agent rankings while yielding inaccurate scores. Historical responses provide useful structure, but tasks with identical source responses can have different outcomes for a new target agent. We introduce Hierarchical Score Posterior Recovery (HSPR), which combines source-fitted response factors with uncertain group success rates. Observed target outcomes update the posteriors over the target latent state and group rates; posterior-guided acquisition selects subsequent tasks. Its score-based criterion equals the expected one-step reduction in full-score posterior variance. Observed successes and posterior-predictive counts for unqueried tasks yield a full-score posterior. The final estimate uses its median with source-selected calibration. At a 10% task budget on four task banks from the SWE-bench family, HSPR achieves the lowest mean absolute error (MAE) on three banks and the lowest maximum absolute error (MaxErr) on all four among the methods compared. Removing group uncertainty or replacing adaptive queries increases macro MAE in the respective controls. Macro MAE decreases across 5-20% budgets.
