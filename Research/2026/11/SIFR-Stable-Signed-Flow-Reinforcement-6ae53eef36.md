---
title: "SIFR: Stable Signed Flow Reinforcement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09175"
tags: ["SIFR", "流模型RL", "奖励微调"]
---

# SIFR: Stable Signed Flow Reinforcement

提出SIFR，用带符号优势替代奖励权重并约束速度漂移，稳定流模型强化学习微调。

[阅读原文](https://arxiv.org/abs/2611.09175)

## 内容

arXiv:2611.09175v1 Announce Type: cross
Abstract: Reward-based fine-tuning of flow models requires effectively promoting high-reward and suppressing low-reward samples, while maintaining training stability over many rounds of iterative updates. Iterative reward fine-tuning provides a simple starting point, but the positive reward weights give no explicit unfitting signal, and repeated reweighting concentrates the distribution and causes collapse. We propose Stable Signed Flow Reinforcement (SIFR), which replaces the reward weights by signed advantages to supply the missing unfitting signal, and constrains the velocity drift from a reference model to stabilize the updates, with a Lagrange multiplier that adapts the regularization strength to a prescribed drift budget. We further show that existing flow RL methods fall within this framework: they implicitly minimize the signed loss, differing in their regularization choices. We validate SIFR on SD3.5 Medium (2.5B) and FLUX.2 Klein (9B) and scale it to Cosmos 3 Super Text2Image (64B): across all 12 backbone--reward pairs with preference and rule-based rewards, it matches or exceeds existing methods, reaches their peak rewards much faster, and keeps improving over long training where they plateau or collapse.
