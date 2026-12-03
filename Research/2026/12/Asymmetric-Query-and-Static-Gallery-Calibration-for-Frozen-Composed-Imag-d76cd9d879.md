---
title: "Asymmetric Query and Static Gallery Calibration for Frozen Composed Image Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03666"
tags: ["RGCC", "组合图像检索", "冻结模型"]
---

# Asymmetric Query and Static Gallery Calibration for Frozen Composed Image Retrieval

提出RGCC两阶段校准框架，在保持静态索引下校准查询与图库，CIRR R@1提升1.12点至54.73。

[阅读原文](https://arxiv.org/abs/2612.03666)

## 内容

arXiv:2612.03666v1 Announce Type: cross
Abstract: Frozen composed image retrieval (CIR) presents asymmetric adaptation conditions: queries observe a reference image and modification text at request time, whereas gallery vectors must remain static for pre-indexed search. We introduce Ranking-Gradient Complementary Calibration (RGCC), a budgeted two-stage framework that calibrates both sides while preserving the native static index. Query-difference-text calibration (QDT) combines composed, reference-difference, and text cues into a low-rank query residual under a gallery score-perturbation budget. With QDT frozen, cross-query listwise gradients are aggregated per image, projected into its orthogonal complement, and bounded to form reusable regression targets. An image-only predictor learns these targets and folds its corrections offline into original-dimensional gallery vectors. On a task-adapted 2.13B Qwen3-VL host, RGCC improves CIRR test R@1 by 1.12 points to 54.73, FashionIQ validation Mean by 1.04 to 65.31, and zero-tuning Qwen CIRR-to-CIRCO test mAP@10 by 0.53 to 43.73. It outperforms reproduced post-hoc adapters and improves 15 of 16 frozen retriever-dataset pairs, with gains up to 5.4 points without target-CIR visual fine-tuning. Query and gallery calibration work independently or together, with zero online candidate computation for folded gallery corrections. At fixed query and Task-SVD geometry, regression achieves similar measured source quality to direct listwise ranking, improves transfer on the evaluated Qwen CIRR-to-CIRCO route, and accelerates resident-feature three-rate gallery sweeps by 2.1-5.2 times at half the peak VRAM. Ablations, ANN evaluations, and latency measurements characterize mechanism and deployment boundaries. Code will be released at https://github.com/Xuanzikun/RGCC.
