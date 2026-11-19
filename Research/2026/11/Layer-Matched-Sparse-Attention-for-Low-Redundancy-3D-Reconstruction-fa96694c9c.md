---
title: "Layer-Matched Sparse Attention for Low-Redundancy 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23554"
tags: ["LMSA", "稀疏注意力", "3D重建"]
---

# Layer-Matched Sparse Attention for Low-Redundancy 3D Reconstruction

提出层匹配稀疏注意力LMSA，按层选择稀疏估计器以加速VGGT式3D重建并保持位姿精度。

[阅读原文](https://arxiv.org/abs/2611.23554)

## 内容

arXiv:2611.23554v1 Announce Type: new
Abstract: VGGT reconstructs cameras and geometry from unposed images in one pass, but its global attention grows quadratically with the number of views. Training-free accelerators thin this attention and work well on redundant video, but lose pose accuracy when views share little geometry. This paper traces these losses to two kinds of cross-view information that a uniform sparse approximation can fail to preserve together: diffuse layers aggregate distributed context, whereas matching layers depend on query-specific interactions that carry little attention mass. A per-layer statistic measures the log-mass missed by a mean token. Its row-free proxy is the logit variance, and it selects the estimator for each layer. Diffuse layers use shared, importance-sampled hub keys, with log-weights that make the softmax numerator and denominator unbiased. Matching layers stay exact: every aggressive thinning tested cost accuracy. At equal cost, the selected layers outperform the four shifted windows tested. On 13 unseen low-redundancy scenes with 32 views, LMSA stays within 1.4 AUC@5 of dense attention, compared with 10.3 for AVGGT and 4.5 for SAF3R; its difference from contemporaneous GPA-VGGT is not significant, and only its gains over AVGGT pass both scene-level tests. With 100 views, it stays within 1.9 AUC@5 while its aggregator runs $2.0\times$ faster. Used post hoc to choose the layers GPA-VGGT protects, the statistic improves it by 1.2 AUC@5 for 5% more FLOPs. Applied untuned to $\pi^3$, it beats AVGGT but remains further from dense accuracy.
