---
title: "WMem: Learning to Remember by Modeling Memory Dynamics with World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41270"
tags: ["WMem", "记忆世界模型", "智能体记忆"]
---

# WMem: Learning to Remember by Modeling Memory Dynamics with World Models

提出WMem通过世界模型与步级预测反馈学习记忆更新策略，在PersonaMem等基准显著提升。

[阅读原文](https://arxiv.org/abs/2611.41270)

## 内容

arXiv:2611.41270v1 Announce Type: new
Abstract: Large language model (LLM) agents require persistent memory for extended interactions, yet existing memory-update methods struggle to preserve useful information reliably. Heuristic strategies may discard valuable memories, while learning-based approaches discover update policies through trial-and-error feedback. Even successful policies can mistakenly remove important information during individual updates, with such errors going unnoticed when the discarded memories happen not to be needed for downstream answers. Without assessing memory changes at each update, methods struggle to provide fine-grained feedback for reliable memory evolution. To address these challenges, we introduce WMem, a framework that learns memory-update policies through world modeling and step-level predictive feedback. WMem comprises three complementary components: World Modeling for Memory Dynamics, Step-Level Predictive Feedback, and Memory Damage Check. The Memory World Model shares parameters with the policy and predicts whether information will be preserved, revised, or absent after the next update, using supervision from observed trajectories. Step-Level Predictive Feedback leverages prediction accuracy to guide the policy toward more appropriate update decisions for individual memory units, weighting guideline scores by the likelihood of observed memory dynamics. Memory Damage Check assesses changes against dialogue evidence and penalizes unsupported revisions, unjustified omissions, and loss of contextual conditions. Experiments on PersonaMem, PrefEval, and PersonaBench demonstrate substantial overall improvements over strong baselines across extended interaction histories and noisy contexts.
