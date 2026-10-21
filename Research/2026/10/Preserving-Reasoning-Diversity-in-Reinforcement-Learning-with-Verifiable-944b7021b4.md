---
title: "Preserving Reasoning Diversity in Reinforcement Learning with Verifiable Rewards via Adaptive Replay"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24236"
tags: ["TAR", "RLVR", "推理多样性"]
---

# Preserving Reasoning Diversity in Reinforcement Learning with Verifiable Rewards via Adaptive Replay

论文分析 RLVR 抑制推理模式多样性的有限样本动力学，提出 TAR 自适应回放机制，在六个数学基准与两个 Qwen2.5 规模上兼顾性能与多样性。

[阅读原文](https://arxiv.org/abs/2610.24236)

## 内容

arXiv:2610.24236v1 Announce Type: new
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) improves the reasoning capabilities of large language models, but often reduces the diversity of their reasoning behaviors. We study this phenomenon from the perspective of finite-sample learning dynamics and show that limited on-policy rollouts can progressively suppress semantically distinct but equally rewarded reasoning modes. Once a mode becomes sufficiently under-sampled, standard on-policy RLVR rarely recovers it. Motivated by this observation, we propose TAR, a Targeted Adaptive Replay framework that preserves diverse correct reasoning behaviors already present in the base policy. TAR constructs a compact memory bank of diverse base-model solutions and selectively replays them through an adaptive mechanism that activates only when stored behaviors are being suppressed during RLVR. Across six mathematical reasoning benchmarks and two Qwen2.5 model scales, TAR consistently achieves a better balance between reasoning performance and diversity preservation than existing diversity-preserving post-training methods, while substantially reducing the forgetting of correct base-model solutions. Code is available at https://github.com/wenzhilics/tar.
