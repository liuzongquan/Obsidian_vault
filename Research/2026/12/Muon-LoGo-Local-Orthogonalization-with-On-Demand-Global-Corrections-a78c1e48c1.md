---
title: "Muon-LoGo: Local Orthogonalization with On-Demand Global Corrections"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39929"
tags: ["Muon-LoGo", "正交化", "MoE训练"]
---

# Muon-LoGo: Local Orthogonalization with On-Demand Global Corrections

提出Muon-LoGo按需在分块与全局正交化间切换，MoE模型上全正交化通信减少65%且验证损失接近全Muon。

[阅读原文](https://arxiv.org/abs/2611.39929)

## 内容

arXiv:2611.39929v1 Announce Type: cross
Abstract: Muon orthogonalizes matrix updates, but full distributed orthogonalization requires full-matrix communication when matrices are sharded across devices. Blockwise Muon avoids this communication by orthogonalizing each shard independently, but ignores cross-shard structure. The missing cross-shard structure is especially relevant to sparse mixture-of-experts (MoE) models, where MoE token routing changes update statistics across experts and training steps. We present Muon-LoGo (Muon with on-demand LOcal-to-Global Orthogonalization), a method that chooses blockwise or full orthogonalization for each matrix. Muon-LoGo monitors the coefficient of variation of spectral norms across tensor-parallel shards. Muon-LoGo normalizes each observation using recent statistics for the same matrix and performs full orthogonalization only when the normalized score exceeds a threshold. We establish norm control, endpoint recovery, and per-matrix convergence for adaptive geometry switching. Under an explicit score-calibration assumption, we derive a threshold-dependent reference-error bound. We also give exact communication accounting for independent matrix-level decisions. Experiments on 0.4B-parameter dense and MoE language models show that Muon-LoGo improves over Blockwise Muon. On the MoE model, Muon-LoGo achieves a final validation loss within 0.5% of Full Muon while reducing full-orthogonalization communication by 65.0%.
