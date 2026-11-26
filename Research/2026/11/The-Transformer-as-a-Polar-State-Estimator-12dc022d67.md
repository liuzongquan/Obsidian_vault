---
title: "The Transformer as a Polar State Estimator"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.11007"
tags: ["Polar Transformer", "状态估计", "旋转编码"]
---

# The Transformer as a Polar State Estimator

把注意力、残差、归一化与旋转编码统一为球面方向的状态估计问题，并提出Polar Transformer。

[阅读原文](https://arxiv.org/abs/2605.11007)

## 内容

arXiv:2605.11007v5 Announce Type: replace-cross
Abstract: We show that the core components of the Transformer---attention, residual connections, normalization, and rotary encodings---arise from a single state-estimation problem. We treat each token as a noisy reading of a rotating direction on the hypersphere, taken at its own magnitude. Estimating this direction unifies the architecture: rotational dynamics give rotary encodings, robust estimation gives attention, normalization enforces the spherical geometry, and the residual connection steps toward the estimate. This reconciles normalized queries and keys with unnormalized values as opposite assumptions on whether token magnitudes are independent or share a common scale. Finally, the \emph{Polar Transformer} restores three elements standard blocks drop: rotating values alongside keys, using key magnitudes as confidence, and stepping toward the estimate rather than adding it.
