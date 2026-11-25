---
title: "STAIRS-Former: Spatio-Temporal Attention with Interleaved Recursive Structure Transformer for Offline Multi-task Multi-agent Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.11691"
tags: ["STAIRS-Former", "离线MARL", "多智能体"]
---

# STAIRS-Former: Spatio-Temporal Attention with Interleaved Recursive Structure Transformer for Offline Multi-task Multi-agent Reinforcement Learning

提出STAIRS-Former时空分层Transformer与token dropout，在SMAC、MPE等离线多任务MARL基准达SOTA。

[阅读原文](https://arxiv.org/abs/2603.11691)

## 内容

arXiv:2603.11691v2 Announce Type: replace
Abstract: Offline multi-agent reinforcement learning (MARL) with multi-task datasets is challenging due to varying numbers of agents across tasks and the need to generalize to unseen scenarios. Prior works employ transformers with observation tokenization and hierarchical skill learning to address these issues. However, they underutilize the transformer attention mechanism for inter-agent coordination and rely on a single history token, which limits their ability to capture long-horizon temporal dependencies in partially observable MARL settings. In this paper, we propose STAIRS-Former, a transformer architecture augmented with spatial and temporal hierarchies that enables effective attention over critical tokens while capturing long interaction histories. We further introduce token dropout to enhance robustness and generalization across varying agent populations. Extensive experiments on diverse multi-agent benchmarks, including SMAC, SMAC-v2, MPE, and MaMuJoCo, with multi-task datasets demonstrate that STAIRS-Former consistently outperforms prior methods and achieves new state-of-the-art performance.
