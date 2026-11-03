---
title: "FLEG: Feed-Forward Language Embedded Gaussian Splatting from Any Views via Compact Semantic Representation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.17541"
tags: ["FLEG", "语言嵌入", "高斯泼溅"]
---

# FLEG: Feed-Forward Language Embedded Gaussian Splatting from Any Views via Compact Semantic Representation

提出FLEG前馈网络，从任意视角重建语言嵌入3D高斯，用稀疏语义高斯降低存储。

[阅读原文](https://arxiv.org/abs/2512.17541)

## 内容

arXiv:2512.17541v3 Announce Type: replace
Abstract: We present FLEG, a feed-forward network that reconstructs language-embedded 3D Gaussians from multi-view images. Previous feed-forward language-embedded Gaussian reconstruction methods are restricted to a fixed number of input views and typically attach a language-aligned semantic embedding to each Gaussian, resulting in impractical input settings and semantic redundancy. In contrast, we introduce a geometry-semantic dual-branch distillation framework that supports a variable number of uncalibrated and unposed multi-view images as input. We also propose a novel-view-based distillation strategy during training that mitigates overfitting to input views. In addition, we observe that semantic representations are significantly sparser than geometric ones, and per-Gaussian language embedding is unnecessary. To exploit this sparsity, we design a decoupled language embedding strategy that represents language information with a sparse set of semantic Gaussians, rather than attaching embeddings to every Gaussian. Compared with dense pixel-aligned per-Gaussian embedding schemes, our method uses only 5% of the language embeddings while maintaining comparable semantic fidelity, effectively reducing storage costs. Extensive experiments demonstrate that FLEG outperforms state-of-the-art feed-forward reconstruction and language-embedded Gaussian methods in both reconstruction quality and language-aligned semantic representation.
