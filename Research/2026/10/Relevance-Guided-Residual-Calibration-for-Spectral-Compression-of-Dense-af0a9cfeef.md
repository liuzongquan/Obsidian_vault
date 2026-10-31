---
title: "Relevance-Guided Residual Calibration for Spectral Compression of Dense Retrieval Embeddings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37707"
tags: ["谱压缩", "稠密检索", "相关性校准"]
---

# Relevance-Guided Residual Calibration for Spectral Compression of Dense Retrieval Embeddings

提出相关性引导残差校准RRC，用相关性判断调整谱压缩方向权重，BRIGHT上768维平均提升2.34 nDCG@10。

[阅读原文](https://arxiv.org/abs/2610.37707)

## 内容

arXiv:2610.37707v1 Announce Type: cross
Abstract: Spectral compression reduces the storage and scoring costs of dense retrieval by projecting embeddings onto a smaller principal subspace. However, its corpus-derived weighting rules tie all retained directions to a shared spectral trend, without directly accounting for their individual contributions to relevance. To address this, we propose Relevance-Guided Residual Calibration (RRC), a closed-form method for refining spectral weights using relevance judgments. RRC estimates margin-based weights from the means and variances of positive--negative score contributions along each retained direction. It retains directions with positive estimated weights, decomposes their log weights into a fitted power-law trend and a residual, and adds the residual to the compressor's log weights on this support. This allows relevance judgments to adjust individual directions while preserving the compressor's overall spectral trend. RRC applies to PCA, Whitening, and SpecTemp, and incorporates the corrections into the existing transformation shared by documents and queries, without iterative model training or an additional inference stage. Experiments with three encoders on nine datasets covering conventional and reasoning-intensive retrieval show that SpecTemp + RRC achieves the highest mean effectiveness among tested compressors on the BEIR group and BRIGHT at every target dimension. On the five evaluated BRIGHT datasets, it improves over SpecTemp by an average of 2.34 nDCG@10 points at 768 dimensions. The gains also persist under scalar and product quantization, improving the trade-off between per-document storage and retrieval effectiveness. Our code is available at: https://anonymous.4open.science/r/rrc-spectral-compression-B5CE/
