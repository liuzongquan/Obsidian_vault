---
title: "The Geometry of Learning: Read-Write Asymmetry Across Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16600"
tags: ["读写不对称", "残差流", "训练几何"]
---

# The Geometry of Learning: Read-Write Asymmetry Across Training

在残差流坐标系分析预训练与对齐的权重更新方向，揭示读梯度与写梯度的几何不对称。

[阅读原文](https://arxiv.org/abs/2605.16600)

## 内容

arXiv:2605.16600v2 Announce Type: replace-cross
Abstract: Pretraining and alignment update the same transformer weights, and we ask in which directions each stage changes them. The residual stream gives every matrix a shared coordinate system, in which a weight change can be compared with the principal subspace of the activations the matrix reads and with the prediction subspace of the unembedding. In this frame, alignment updates to the query and key matrices are enriched in the principal input subspace, while its updates to the output matrices are close to random relative to the prediction subspace, and the same signature appears in late pretraining and under every objective we apply to one checkpoint, so it is a property of the training stage rather than of the objective. The gradient of a linear map is a sum of outer products $\delta\_t a\_t^\top$, and the residual stream enters this product through the activation $a\_t$ for matrices that read from it and through the upstream gradient $\delta\_t$ for matrices that write into it. Read gradients therefore inherit the spectrum of the activations, which is the same under every objective, while write gradients inherit the geometry of the upstream gradients, which point into the prediction subspace only early in pretraining, when the output matrices acquire their prediction geometry. The raw read gradient follows the activation spectrum, the optimiser attenuates the concentration it inherits, and cancellation between tokens sets the scale of the update but not its direction. A write direction derived from the unembedding still changes predictions after alignment, and adaptation restricted to any single group of matrices remains effective, so the signature describes where training places its updates, not which matrices can carry them.
