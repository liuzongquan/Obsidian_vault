---
title: "Entropy Is Invariant, Codelength Is Not: Representation and Conditional Factorization in Neural Lossless Image Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37312"
tags: ["无损图像压缩", "残差编解码", "条件熵"]
---

# Entropy Is Invariant, Codelength Is Not: Representation and Conditional Factorization in Neural Lossless Image Compression

分析神经无损图像压缩中表示与条件分解对码长的影响，提出基础引导渐进残差编解码器。

[阅读原文](https://arxiv.org/abs/2611.37312)

## 内容

arXiv:2611.37312v1 Announce Type: new
Abstract: The coding efficiency of neural lossless image compression is determined not only by the architecture of the probability model, but also by the prediction problem induced by the representation and conditional factorization. We investigate how invertible representations can improve coding efficiency while preserving image information. Our analysis decomposes expected ideal residual codelength into conditional entropy and two excess terms arising from independent within-group prediction and imperfect model fitting. Guided by this perspective, we develop a base-guided progressive residual codec that combines integer-reversible color decorrelation with modular residuals relative to a transmitted low-resolution base. A deterministic block-raster plan organizes residual recovery into successive groups, exposing exact decoded values as context alongside multi-scale base features. Training directly targets the conditional distributions required by this recovery process, and the resulting codec reconstructs every RGB value exactly. On a controlled 256-image development set, color-residual coordinates reduce complete-file rate by 8.71% relative to direct RGB prediction under the same base, grouping, and training protocol. Evaluation on 226 original-resolution images shows lower complete-file rates than JPEG XL at effort 11 on DIV2K and both CLIC2020 subsets. These results connect information-preserving representation design and conditional organization to measurable reductions in actual coding cost.
