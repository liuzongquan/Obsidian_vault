---
title: "Fail-Visible Real-Time Heart Rate From Facial Video: A Backbone-Agnostic Reliability Layer, Cross-Backbone Fusion and Cross-Fitted Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00063"
tags: ["rPPG", "可靠性层", "隐马尔可夫"]
---

# Fail-Visible Real-Time Heart Rate From Facial Video: A Backbone-Agnostic Reliability Layer, Cross-Backbone Fusion and Cross-Fitted Distillation

提出可失败可见的心率估计可靠性层，用前向HMM过滤任意网络输出，融合系统在转头视角MAE为1.92 bpm。

[阅读原文](https://arxiv.org/abs/2612.00063)

## 内容

arXiv:2612.00063v1 Announce Type: cross
Abstract: Remote photoplethysmography loses accuracy under head rotation, and most methods leave unreliable estimates unmarked. To make estimates fail-visible, a causal reliability layer filters any network's heart-rate posterior with a forward hidden Markov model whose emissions are tempered by a reliability signal, so weak evidence defers to the temporal prior. Every estimate carries a three-state flag. We apply the layer to a 75,000-parameter patch network and to RhythmFormer, a 3.3-million-parameter transformer, fuse both within it and distill patch-network pools into single networks with cross-fitted teachers. After design by cross-validation on 143 participants of the three-camera MCD-rPPG dataset, one-shot tests followed on 118 further participants and, after retraining on all 261 non-reserved ones, on 339 withheld from the outset. On the primary endpoint (head-turned views, reference rate 60 to below 100 beats per minute), the fused system's person-averaged mean absolute error was 1.92 bpm, against 10.87 bpm for training-free CHROM. All eight pre-specified comparisons were significant in both tests after Holm correction. The layer reduced RhythmFormer's primary error by 0.61 bpm, and fusion by another 0.17 bpm. One distilled network, at about 17 ms per update, outperformed an undistilled one by 0.18 bpm. Unflagged errors above 20 bpm affected 0.56% of the fused system's windows. The layer improved both networks and flagged most large errors as they occurred, but the final test covered only adults aged 18 to 29, 81% of them women. Fail-visible estimates could make contactless monitoring safer, pending validation in broader populations.
