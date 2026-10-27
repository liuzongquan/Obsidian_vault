---
title: "Loop the Loopies!"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.16051"
tags: ["Loopie", "循环Transformer", "MoE"]
---

# Loop the Loopies!

发布开源循环MoE模型Loopie（20B-A2B与6B-A0.6B），同算力下显著优于普通Transformer基线。

[阅读原文](https://arxiv.org/abs/2607.16051)

## 内容

arXiv:2607.16051v3 Announce Type: replace
Abstract: We present Loopie, the most powerful open-source looped Transformer to date. The Loopie series consists of two Mixture-of-Experts (MoE) models: a 20B-parameter model with 2B active parameters and a 6B parameter model with 0.6B active parameters. Looped Transformers have long faced a challenge: given an N-fold pre-training compute, increasing the parameter count by a factor of N usually outperforms looping N times. Loopie addresses this challenge. Extensive ablation studies, including comparisons with a vanilla 30B-A3B model, show that Loopie substantially outperforms vanilla Transformer baselines trained with the same compute budget. With a novel post-training method, Loopie develops strong reasoning abilities and achieves frontier-level reasoning performance.
