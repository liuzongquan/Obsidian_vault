---
title: "Unlearning by Extrapolating a Shrink-and-Heal Lookahead"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00374"
tags: ["SHIFT", "机器遗忘", "TOFU"]
---

# Unlearning by Extrapolating a Shrink-and-Heal Lookahead

提出SHIFT遗忘方法，以外推收缩-愈合前瞻逼近重训模型，TOFU上比次优方法接近oracle 3.7倍。

[阅读原文](https://arxiv.org/abs/2611.00374)

## 内容

arXiv:2611.00374v1 Announce Type: cross
Abstract: Unlearning aims to make a large language model behave like one retrained without its forget set. Prevailing likelihood-suppression objectives, however, lack an explicit forgetting target: they continually reward lower forget-set likelihood, making forgetting sensitive to the optimization budget. We address this limitation by estimating the direction toward the oracle without training it. Our key idea is to shrink the fine-tuned model toward its pre-fine-tuning weights and briefly re-learn the retain set, thereby removing the forget-specific contribution; in the linearized regime, this shrink-and-heal lookahead moves the model a fixed fraction of the way to the retrained model, its unique fixed point. Our method, SHIFT, extrapolates the lookahead's per-token changes into distillation targets and iteratively refines them. Evaluated against eleven baselines under a unified OpenUnlearning protocol, SHIFT achieves the highest aggregate score across all TOFU settings and the closest oracle alignment, 3.7x closer on average than the next-best method; on MUSE, it preserves the most retain knowledge. Under larger optimization budgets, baselines overshoot the oracle, while SHIFT remains near it, even under relearning attacks.
