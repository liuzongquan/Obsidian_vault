---
title: "Patch-wise semantic enrichment via residual rotation for vision-language models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.37685"
tags: ["RotaFuse", "视觉语言模型", "残差旋转"]
---

# Patch-wise semantic enrichment via residual rotation for vision-language models

提出逐图块融合框架RotaFuse，用共享正交变换旋转跨编码器残差，在五个语言骨干和四类任务上改善正确性并降低幻觉。

[阅读原文](https://arxiv.org/abs/2609.37685)

## 内容

arXiv:2609.37685v4 Announce Type: replace
Abstract: Language-aligned and self-supervised visual encoders offer complementary semantic and spatial cues. Integrating these representations poses a geometric challenge: direct interpolation toward a shared aggregate contracts distances between local features. We introduce RotaFuse, a patch-wise fusion framework that separates cross-encoder feature aggregation from geometry-constrained residual updates. Using DINOv3 patch features as the spatial base, RotaFuse jointly allocates and aggregates SigLIP features at each base position. A shared, learnable orthogonal transform rotates each aggregate--base residual before it is scaled and added back, preserving residual geometry up to uniform scaling. For fixed base and aggregate features, we show that under shared aggregation, rotation adds a nonnegative term to the squared feature distance obtained by direct interpolation, and derive a rotation-aware separability bound for general aggregates. We further establish function-class equivalence to direct interpolation under unrestricted affine content projections and linear matching maps with the allocation rule and residual scale fixed, identifying explicit rotation as a geometry-constrained training parameterization. With both visual encoders and the language model frozen, RotaFuse learns a 196-token visual interface through answer generation supervision. Across five language backbones (2B--27B) and four datasets spanning image description and visual question answering, it improves judge-assessed correctness over both matched single-encoder interfaces in 19 of 20 settings and reduces judge-assessed hallucination severity in all 20. On Qwen3.5-2B and 9B, RotaFuse outperforms the strongest evaluated fusion or token-compression baselines by 2.94 correctness score points on average, and leads the included comparators in judge-independent multiple-choice evaluation at 2B.
