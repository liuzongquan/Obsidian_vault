---
title: "BODHI: Do LLMs Branch Out and Discover Heterogeneous Inferences?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.02867"
tags: ["RLVR", "推理多样性", "BODHI-TREEs"]
---

# BODHI: Do LLMs Branch Out and Discover Heterogeneous Inferences?

通过迷宫与BODHI-TREEs分析RLVR，发现训练后模型语义续写偏好熵更低，策略集中降低推理分支多样性。

[阅读原文](https://arxiv.org/abs/2608.02867)

## 内容

arXiv:2608.02867v2 Announce Type: replace-cross
Abstract: Although reinforcement learning with verifiable rewards (RLVR) has improved the reasoning performance of large language models (LLMs), whether it expands reasoning capabilities or primarily improves sampling efficiency remains debated. In this paper, we investigate the nature of test-time exploration in RLVR-trained LLMs by employing controlled maze-solving experiments and BODHI-TREEs, a reusable representation that groups mathematical reasoning segments based on semantic equivalence. These probes help delineate preferences between stylistic variations and semantically distinct continuations. We show that RLVR-trained models exhibit lower candidate preference entropy between semantically distinct continuations than their distilled counterparts, and complementary sampling experiments show lower empirical semantic entropy and fewer observed branches under equal sampling budgets. Thus, policy concentration extends beyond stylistic choices and reduces observed semantic diversity. This reduction coexists with improved constraint adherence and backtracking in mazes, and improved recovery from distracting steps in mathematical reasoning. We conjecture that improved trace validity drives RLVR's sampling-efficiency gains, while policy concentration reduces rollout diversity. Our findings identify a central challenge for RLVR: preserving diverse reasoning trajectories alongside improved trace validity.
