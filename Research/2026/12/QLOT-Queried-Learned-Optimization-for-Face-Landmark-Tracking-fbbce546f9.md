---
title: "QLOT: Queried Learned Optimization for Face Landmark Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04692"
tags: ["QLOT", "人脸关键点", "移动端"]
---

# QLOT: Queried Learned Optimization for Face Landmark Tracking

QLOT将人脸对齐建模为查询条件的学习式迭代优化，兼顾精度与时间稳定性，200万参数可实时移动端运行。

[阅读原文](https://arxiv.org/abs/2612.04692)

## 内容

arXiv:2612.04692v1 Announce Type: new
Abstract: Facial landmark detection is a mature field, with tracking approaches capable of real-time inference on mobile devices. Yet most applications treat tracking as a post-processing problem, applying classical filters for jitter suppression. We propose QLOT (Queried Learned Optimization for Tracking), which treats face alignment as an iterative, query-conditioned learned optimization process rather than single-shot inference. Incorporating ideas from RAFT, a recurrent optical flow estimator, QLOT fuses per-landmark correlation features with temporal context carried by a recurrent hidden state, exchanged across landmarks through a low-rank Write-Mix-Read block. A composite objective of decoupled spatial and temporal Gaussian negative log-likelihood terms supervises directional uncertainty and the temporal derivatives of the error. QLOT achieves competitive accuracy to the state-of-the-art while improving temporal stability, staying efficient enough for real-time mobile deployment (2M parameters, 0.65G MACs/frame). To evaluate tracking, we generalize Normalized Mean Flicker to a multi-timescale stability profile based on the Allan variance.
