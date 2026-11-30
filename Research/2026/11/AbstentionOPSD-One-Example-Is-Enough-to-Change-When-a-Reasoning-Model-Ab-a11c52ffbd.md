---
title: "AbstentionOPSD: One Example Is Enough to Change When a Reasoning Model Abstains"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36016"
tags: ["AbstentionOPSD", "拒答校准", "Qwen3"]
---

# AbstentionOPSD: One Example Is Enough to Change When a Reasoning Model Abstains

论文提出AbstentionOPSD，用单个无标注不可答样例做在策略反向KL自蒸馏，十步梯度更新即在Qwen3系列七个基准上校准拒答行为。

[阅读原文](https://arxiv.org/abs/2611.36016)

## 内容

arXiv:2611.36016v1 Announce Type: new
Abstract: When a reasoning model encounters a problem with a missing premise, its chain of thought often diagnoses the missing information explicitly -- yet overrides that diagnosis, invents a convenient assumption, and commits to a fabricated answer. Prompting the model to abstain helps only partially at inference time, while conventional post-training assumes that calibrating abstention in weights requires curated datasets of answerable and unanswerable queries. We challenge this assumption with AbstentionOPSD, on-policy reverse-KL self-distillation from a frozen, abstention-prompted copy of the model itself on a single unlabeled unanswerable example. Across the Qwen3 reasoning family, ten gradient updates on one arithmetic problem with zero ground-truth labels unlock calibrated abstention across seven benchmarks spanning mathematics, history, and graduate-level science, cutting unanswerable reasoning length roughly in half and outperforming full-dataset training over more than a thousand examples on Qwen3-4B and Qwen3-8B. Controlled ablations and mechanistic analyses reveal why: the single-example update concentrates into a low-rank subspace orthogonal to deduction and safety refusal, leaving latent premise detection intact while collapsing override unfaithfulness nearly ten-fold.
