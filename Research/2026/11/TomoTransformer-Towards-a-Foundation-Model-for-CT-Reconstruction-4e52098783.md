---
title: "TomoTransformer: Towards a Foundation Model for CT Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37605"
tags: ["TomoTransformer", "CT重建", "基础模型"]
---

# TomoTransformer: Towards a Foundation Model for CT Reconstruction

提出在反投影空间按投影token建模的Transformer，单一模型可在任意投影数、角度与探测器尺寸下重建。

[阅读原文](https://arxiv.org/abs/2609.37605)

## 内容

arXiv:2609.37605v3 Announce Type: replace
Abstract: Supervised deep learning has advanced sparse-view tomographic reconstruction. However, conventional models, which typically map filtered back-projection (FBP) images or sinograms to clean reconstructions, are brittle under distribution shifts. Because they require retraining whenever projection counts and angles, detector resolutions, or data distributions change, their deployment in real-world applications remains limited. To address this, we introduce TomoTransformer, a transformer-based architecture that treats each local filtered projection as an individual token and predicts missing views via self-attention. Crucially, TomoTransformer operates in a back-projection space that separates projections across spatial locations, making view interpolation geometrically well-posed and invariant to detector size. This design yields a single foundation model that can process any number of input projections, at arbitrary angular locations and detector dimensions, and query any number of target angles without retraining. Trained on a large-scale dataset spanning diverse medical CT anatomies and natural images, TomoTransformer generalizes effectively across anatomies, materials, and resolutions. We further introduce ray-consistent stitching, an inference procedure that combines the predictions of all patches crossed by the same ray into a single filtered projection, enforcing global consistency over the entire image without any retraining. Because TomoTransformer predicts projections, it can also be adapted to a new scan by self-supervised fine-tuning on the measured projections alone, without ground truth. Finally, TomoTransformer demonstrates strong generalization to real experimental nanoscale brain and chip data acquired at an X-ray synchrotron, showcasing its practical utility for real-world applications.
