---
title: "Group Contrastive Policy Optimization: Learning Beyond the Self-Exploration Limit with Golden Answers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.07790"
tags: ["GCPO", "对比策略优化", "RLVR"]
---

# Group Contrastive Policy Optimization: Learning Beyond the Self-Exploration Limit with Golden Answers

提出GCPO，在整组rollout全零奖励时启用金标轨迹与失败回答的近端对比目标，在10个数学推理基准上优于SFT与RLVR基线。

[阅读原文](https://arxiv.org/abs/2510.07790)

## 内容

arXiv:2510.07790v2 Announce Type: replace
Abstract: Reinforcement learning with verifiable rewards (RLVR) has become a powerful paradigm for improving the reasoning abilities of large language models, yet group-based methods lose their learning signal when every sampled response receives zero reward. We propose Group Contrastive Policy Optimization (GCPO), a hybrid objective that preserves standard on-policy optimization for informative rollout groups and activates a proximal contrastive objective only when exploration completely fails. The auxiliary objective pairs an offline golden reasoning trajectory with the current policy's failed responses, thereby providing a reliable positive reference and prompt-specific hard negatives without treating the golden trajectory as an on-policy rollout. Its old-policy token probabilities are evaluated through teacher forcing and used solely to constrain the update, rather than as an importance-sampling correction for the teacher distribution. A first-order analysis shows that the resulting update increases a length-normalized likelihood margin between reliable reasoning and observed failures. Experiments across two model scales and 10 core mathematical reasoning benchmarks demonstrate that GCPO improves training efficiency and final reasoning performance over competitive supervised and RLVR baselines.
