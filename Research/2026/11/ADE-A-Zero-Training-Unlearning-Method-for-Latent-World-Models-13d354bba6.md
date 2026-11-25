---
title: "ADE: A Zero-Training Unlearning Method for Latent World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31998"
tags: ["ADE", "潜世界模型", "遗忘学习"]
---

# ADE: A Zero-Training Unlearning Method for Latent World Models

提出免训练闭式遗忘算法ADE，用缓存矩做级联修正，MuJoCo后门触发消除比微调快4.4倍。

[阅读原文](https://arxiv.org/abs/2611.31998)

## 内容

arXiv:2611.31998v1 Announce Type: cross
Abstract: Latent world models learn compact recurrent dynamics from offline trajectories, yet deployed simulators can retain backdoor triggers or stale transitions from outdated physical regimes. Existing unlearning methods fail in autoregressive physics: gradient updates distort latent manifolds and compound rollout drift, naive output zeroing suppresses valid control responses on trigger onset, and single-step deletion leaves corruption inside recurrent hidden states. We propose Analytical Dynamics Excision (ADE), a deterministic, zero-training closed-form unlearning algorithm for latent world models. Using only cached pretraining moments, ADE recovers retain covariances via single-pass matrix downdating without raw retain data and cascades closed-form edits across the input bottleneck, hidden states, and downstream heads. Pairing orthogonal excision with whitened recurrent damping and mean-preserving affine calibration neutralizes out-of-manifold backdoors and realigns in-manifold shifts without variance collapse. Across four regimes on three MuJoCo benchmarks, ADE outperforms seven tuned baselines on DreamerV1, eliminating HalfCheetah and Hopper velocity-flip triggers $4.4\times$ faster than fine-tuning, and transfers zero-shot to DreamerV3.
