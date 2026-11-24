---
title: "SafeRank-ReID: Candidate-Conditioned Re-Ranking under Identity Conflicts for Multimodal Person Re-Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30314"
tags: ["SafeRank", "多模态重识别", "身份冲突"]
---

# SafeRank-ReID: Candidate-Conditioned Re-Ranking under Identity Conflicts for Multimodal Person Re-Identification

SafeRank-ReID用候选条件证据仲裁与回退门控，提升多模态行人重识别对身份冲突的鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.30314)

## 内容

arXiv:2611.30314v1 Announce Type: new
Abstract: Multimodal Person Re-Identification (ReID) exploits complementary identity cues from different sensing modalities to mitigate the performance degradation caused by challenging imaging conditions. Existing methods typically estimate Modality Reliability at the query level, making it difficult to identify conflicting inputs that retain normal visual quality but correspond to an incorrect identity. Such inputs may receive high confidence, promote irrelevant gallery candidates, and lead to negative fusion. To address this issue, we propose SafeRank-ReID, a candidate-conditioned safe re-ranking framework for Multimodal Person Re-Identification (ReID). To capture the varying support of the same modality for different candidates, we introduce a candidate-conditioned evidence arbitration mechanism that integrates unimodal retrieval evidence, input quality, and cross-modal consistency to estimate trust and conflict logits for each modality-candidate pair. Together, these logits contribute to the normalized modality weights, allowing support strength to vary across modalities and candidates while reducing the contribution of potentially unreliable evidence. A candidate-set refinement module subsequently applies self-attention to jointly model candidate representations and predicts residual scores from their competitive relations, thereby refining the initial fused ranking. For fusion results that remain uncertain after refinement, a query-level fallback gate estimates an interpolation coefficient from the overall conflict level and cross-modal uncertainty, adaptively combining the fused scores with those of the most reliable unimodal branch. Experiments on RGBNT201 and MSVR310 show that SafeRank-ReID maintains competitive clean-input retrieval while improving robustness to Identity Conflicts across person and vehicle benchmarks.
