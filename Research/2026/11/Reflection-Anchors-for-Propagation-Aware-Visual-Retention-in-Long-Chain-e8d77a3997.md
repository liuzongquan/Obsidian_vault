---
title: "Reflection Anchors for Propagation-Aware Visual Retention in Long-Chain Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.09614"
tags: ["RAPO", "反思锚点", "视觉推理"]
---

# Reflection Anchors for Propagation-Aware Visual Retention in Long-Chain Multimodal Reasoning

从信息论推导单步视觉干预下界，提出RAPO策略优化，选取高熵反思锚点增强长链多模态推理中的视觉依赖。

[阅读原文](https://arxiv.org/abs/2605.09614)

## 内容

arXiv:2605.09614v2 Announce Type: replace
Abstract: Long chain-of-thought (CoT) reasoning improves large vision--language models, but visual information often fades during generation, limiting long-horizon multimodal reasoning. Existing methods either re-inject vision at inference or train policies for stronger grounding, but where to intervene relies on perception heuristics rather than principled gain analysis, and how local visual influence propagates remains implicit. We study this problem from an information-theoretic standpoint and derive a lower bound on the downstream visual gain of a one-step intervention, which suggests two factors: local branching room (token entropy) and downstream visual propagation potential (suffix divergence from a vision-marginalized reference). Guided by this analysis, we propose reflection-anchor policy optimization (RAPO), a GRPO-based policy optimization method that selects high-entropy reflection anchors and optimizes a chain-masked finite-window KL surrogate for downstream visual dependence. Experiments on reasoning-intensive and general-domain benchmarks show that RAPO delivers substantial gains over strong baselines across multiple LVLM backbones. Mechanism analyses further indicate that reflection anchors are enriched for visually sensitive decision points and that RAPO increases contrastive visual-dependence signals along generated trajectories.
