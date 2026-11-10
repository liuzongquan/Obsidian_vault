---
title: "Teacher-Guided Policy Optimization for On-Policy Reasoning Distillation under Large Policy Divergence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13230"
tags: ["策略蒸馏", "推理蒸馏", "TGPO"]
---

# Teacher-Guided Policy Optimization for On-Policy Reasoning Distillation under Large Policy Divergence

提出教师引导策略优化TGPO，在师生策略差异大时用token级教师引导提升推理蒸馏效果。

[阅读原文](https://arxiv.org/abs/2605.13230)

## 内容

arXiv:2605.13230v3 Announce Type: replace-cross
Abstract: On-policy distillation (OPD) has become a promising paradigm for reasoning-oriented post-training of large language models (LLMs), especially when combined with reinforcement learning from verifiable rewards (RLVR). Existing OPD methods rely on reverse KL (RKL)-based teacher supervision over trajectories sampled from the student policy. However, we identify a critical limitation: under large teacher--student policy divergence, RL-driven exploration often produces trajectories outside the teacher distribution, resulting in uninformative negative feedback. To address this, we propose Teacher-Guided Policy Optimization (TGPO), an on-policy reasoning distillation method that remains effective under large policy divergence settings. Rather than relying solely on evaluative supervision, TGPO uses teacher to directly guide token level generation conditioning on student-generated contexts; together with RLVR-style trajectory level rewards, TGPO steers exploration toward improved continuations. Experiments on reasoning benchmarks show that TGPO consistently outperforms existing RKL-based OPD methods and remains robust across different teacher models.
