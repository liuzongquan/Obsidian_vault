---
title: "De Novo Generation of Odorant Molecules with Targeted Olfactory Receptor Activation Patterns"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30509"
tags: ["气味分子生成", "嗅觉受体", "强化学习"]
---

# De Novo Generation of Odorant Molecules with Targeted Olfactory Receptor Activation Patterns

论文提出按目标嗅觉受体激活谱从头生成气味分子的框架，用强化学习优化选择性损失。

[阅读原文](https://arxiv.org/abs/2611.30509)

## 内容

arXiv:2611.30509v2 Announce Type: replace-cross
Abstract: Odor perception arises from a combinatorial code in which each molecule activates a specific subset of olfactory receptors (ORs), and the resulting activation pattern determines the perceived smell. We present a framework for de novo generation of molecules predicted to match target multi-receptor activation profiles. We first construct a panoramic binding matrix over 20 ORs, then cluster it to discover representative activation patterns, and finally formulate a structured selectivity loss, combining pairwise ranking, distribution matching, and complexity constraints, to steer a molecular generator via reinforcement learning. Across nine target profiles of varying complexity, our method achieves high predicted selectivity within 18000 oracle calls and provides the largest gains on profiles that are rare under the prior, especially broad-spectrum and sparse-activator targets.
