---
title: "Localized Dynamics-Aware Domain Adaptation for Off-Dynamics Offline Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.21072"
tags: ["LoDADA", "离线强化学习", "域自适应"]
---

# Localized Dynamics-Aware Domain Adaptation for Off-Dynamics Offline Reinforcement Learning

提出局部动力学感知域自适应LoDADA，通过簇级动力学差异估计选择性保留源域转移，优于现有离线RL方法。

[阅读原文](https://arxiv.org/abs/2602.21072)

## 内容

arXiv:2602.21072v2 Announce Type: replace-cross
Abstract: Off-dynamics offline reinforcement learning (RL) aims to learn a policy for a target domain using limited target data and abundant source data collected under different transition dynamics. Existing methods typically address dynamics mismatch either globally over the state space or via pointwise data filtering; these approaches can miss localized cross-domain similarities or incur high computational cost. We propose Localized Dynamics-Aware Domain Adaptation (LoDADA), which exploits localized dynamics mismatch to better reuse source data. LoDADA clusters transitions from source and target datasets and estimates cluster-level dynamics discrepancy via domain discrimination. Source transitions from clusters with small discrepancy are more likely to be retained compared with those from clusters with large discrepancy. This yields a fine-grained and scalable data selection strategy that avoids overly coarse global assumptions and expensive per-sample filtering. We provide theoretical insights and extensive experiments across environments with diverse global and local dynamics shifts. Results show that LoDADA consistently outperforms state-of-the-art off-dynamics offline RL methods by better leveraging localized distribution mismatch.
