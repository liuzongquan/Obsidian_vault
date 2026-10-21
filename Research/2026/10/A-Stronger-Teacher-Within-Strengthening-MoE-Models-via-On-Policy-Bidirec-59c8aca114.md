---
title: "A Stronger Teacher Within: Strengthening MoE Models via On-Policy Bidirectional Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23185"
tags: ["MoEvolve", "MoE蒸馏", "激活预算扩展"]
---

# A Stronger Teacher Within: Strengthening MoE Models via On-Policy Bidirectional Distillation

提出MoEvolve先扩展MoE激活预算得到更强教师再反向蒸馏回低k模型，平均提升最高22.2分且优于同预算RLVR。

[阅读原文](https://arxiv.org/abs/2610.23185)

## 内容

arXiv:2610.23185v2 Announce Type: replace-cross
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) has substantially improved Mixture-of-Experts (MoE) LLMs, but its outcome-level rewards provide only sparse supervision. On-Policy Distillation offers dense token-level feedback, yet requires a stronger compatible teacher, while on-policy self-distillation relies on hand-designed privileged information. We observe that the MoE architecture itself offers a way to resolve this dilemma, as increasing the activation budget per token exposes latent expert capacity and yields a potentially stronger teacher within the model. However, naive expansion degrades performance because newly co-activated experts are not optimized to work together. We therefore propose MoEvolve, a bidirectional distillation framework following a recovery-then-improvement strategy: we first restore the activation-expanded high-$k$ model and further strengthen it by exploiting its additional active capacity, then reverse the direction of distillation to transfer the enhanced capabilities back into the original low-$k$ configuration, retaining its inference-time activation budget. Across diverse MoE models and benchmarks, MoEvolve improves the initial models by up to $22.2$ domain-average points and outperforms same-budget RLVR baselines by up to $6.5$ points. Notably, the final low-$k$ models often surpass their activation-expanded teachers.
