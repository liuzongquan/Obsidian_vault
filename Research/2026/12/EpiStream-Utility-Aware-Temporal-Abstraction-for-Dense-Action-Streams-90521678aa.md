---
title: "EpiStream: Utility-Aware Temporal Abstraction for Dense-Action Streams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40515"
tags: ["EpiStream", "密集动作流", "情节记忆"]
---

# EpiStream: Utility-Aware Temporal Abstraction for Dense-Action Streams

提出面向密集动作流的效用感知情节形成框架，改善实时建议与玩家意图预测等下游任务。

[阅读原文](https://arxiv.org/abs/2611.40515)

## 内容

arXiv:2611.40515v1 Announce Type: cross
Abstract: Video understanding is commonly built on action-triggered responses or scene-level aggregation, implicitly assuming clear temporal boundaries. This assumption breaks in dense-action streams such as gameplay and sports, where overlapping actions induce continuous latent dynamics without explicit transitions. The challenge is further amplified in streaming settings, where models operate under strict causal constraints and must progressively construct episodic memory for downstream reasoning. Existing segmentation-based strategies therefore often produce fragmented or semantically mixed episodes, leading to degraded understanding. We present EpiStream, an online framework for utility-aware semantic episode formation in dense-action streams. Instead of detecting event boundaries, EpiStream learns when an evolving video prefix should be committed into an episode unit that maximizes downstream utility under limited memory budgets. The framework consists of three steps: (i) utility function design for semantic coherence, inter-episode distinctiveness, and downstream objectives; (ii) utility-optimal commit advantage construction from teaching signals; and (iii) peak-aware advantage learning for training a causal online commitment policy from prefix-only observations. Extensive experiments show that EpiStream substantially improves temporal semantic coherence and consistently benefits challenging downstream tasks, including real-time advice and player intention prediction.
