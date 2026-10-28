---
title: "Posterior-First Neural PDE Simulation: Inferring What Downstream Tasks Need from a Single Field"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.03247"
tags: ["神经PDE", "后验优先", "不确定性"]
---

# Posterior-First Neural PDE Simulation: Inferring What Downstream Tasks Need from a Single Field

提出后验优先神经PDE仿真框架，PDEBench上汇总nRMSE由0.175降至0.132。

[阅读原文](https://arxiv.org/abs/2605.03247)

## 内容

arXiv:2605.03247v2 Announce Type: replace-cross
Abstract: Neural PDE simulators often receive only a single observed field at deployment. In this setting, a field-to-future predictor can collapse distinct latent problem states into the same deterministic interface, losing the ambiguity needed for reliable rollout and downstream decisions. We propose posterior-first neural PDE simulation, a task-to-target-to-interface paradigm: the declared downstream tasks determine the minimal task-sufficient problem state to infer, and the posterior over that state conditions the rollout and downstream queries. This posterior can be supplied by amortized posterior estimators, including simulation-based inference with learned summaries; our contribution is the target, the interface, and their theory. We show that Bayes downstream values factor through this posterior, proper scoring rules on refinement labels identify it as their population-risk minimizer, and deterministic collapse incurs an ambiguity barrier whenever the true posterior is non-Dirac. Synthetic exact-ambiguity experiments show that point-versus-posterior gaps track the predicted barrier. On metadata-hidden PDEBench tasks, posterior recovery reduces pooled rollout nRMSE from 0.175 to 0.132, closing 59.4% of the direct-to-oracle gap. Matched controls attribute the gains to task-aligned targeting and posterior deployment, and the gains persist with a latent-diffusion backbone. These results suggest that single-observation neural PDE simulation should be posterior-first rather than monolithic field-to-future prediction.
