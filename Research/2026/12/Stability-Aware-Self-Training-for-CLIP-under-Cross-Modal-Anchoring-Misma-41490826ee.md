---
title: "Stability-Aware Self-Training for CLIP under Cross-Modal Anchoring Mismatch"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40942"
tags: ["SAST", "CLIP适配", "伪标签稳定性"]
---

# Stability-Aware Self-Training for CLIP under Cross-Modal Anchoring Mismatch

提出SAST稳定性感知自训练，用稳定样本构建图像原型，缓解CLIP跨模态锚点失配。

[阅读原文](https://arxiv.org/abs/2611.40942)

## 内容

arXiv:2611.40942v1 Announce Type: new
Abstract: Self-training is a practical way to adapt CLIP under limited supervision, but its performance is highly sensitive to pseudo-label reliability. We identify a key failure mode in CLIP adaptation: temporal prediction instability, in which a target sample repeatedly switches its prediction across epochs. We offer a perspective based on cross-modal anchoring mismatch: the decision geometry induced by pre-trained text anchors can deviate from the local visual cluster structure of target domain. This mismatch can make ambiguous target samples susceptible to prediction switches during adaptation, whereas target-aligned anchoring can produce more stable pseudo-labels. Motivated by this observation, we propose Stability-Aware Self-Training (SAST), centered on Stability-Weighted Image Prototypes (SWIP). SWIP builds class-wise visual anchors from temporally stable target samples to provide more reliable adaptation references. We further add a lightweight text-side refinement to reduce confusion-induced instability and combine the two streams with an adaptive fusion rule. Across six benchmarks and three adaptation settings, SAST consistently outperforms strong baselines. The results suggest that explicitly modeling temporal stability is an effective route to robust CLIP adaptation under self-training. Our code is available at https://github.com/lsy-2003/SAST.
