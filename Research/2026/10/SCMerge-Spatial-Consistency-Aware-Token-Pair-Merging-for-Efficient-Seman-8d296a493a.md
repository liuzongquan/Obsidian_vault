---
title: "SCMerge: Spatial-Consistency-Aware Token Pair Merging for Efficient Semantic Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21642"
tags: ["SCMerge", "Token合并", "语义分割"]
---

# SCMerge: Spatial-Consistency-Aware Token Pair Merging for Efficient Semantic Segmentation

论文提出SCMerge，融合特征相似性与空间一致性进行免训练Token合并，提升分割效率。

[阅读原文](https://arxiv.org/abs/2610.21642)

## 内容

arXiv:2610.21642v1 Announce Type: new
Abstract: Vision Transformer architectures have showcased impressive performance on semantic segmentation, yet their quadratic attention complexity hinders practical applications. Recent works have focused on merging tokens to reduce sequence length and thus improve transformer efficiency. However, existing token merging methods primarily rely on feature similarity to identify similar tokens, overlooking spatial consistency, which may introduce segmentation errors in semantic segmentation. In this work, we propose SCMerge, a training-free token merging method that jointly considers feature similarity and spatial consistency in pairing similar tokens. The pairwise tokens are then merged within the encoder, and the resulting token sequences are reconstructed onto the original patch grid after decoding. The proposed method is flexible and can be plugged into existing vision Transformer-based semantic segmentation pipelines. Extensive experiments on the benchmark datasets ADE20K, Pascal Context, and Cityscapes show that SCMerge consistently achieves a better trade-off between segmentation accuracy and efficiency than baseline methods.
