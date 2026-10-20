---
title: "ExMR: Extremity Motion Refinement for Monocular Human Motion Capture"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 63
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26213"
tags: ["ExMR", "手部重建", "足部重建"]
---

# ExMR: Extremity Motion Refinement for Monocular Human Motion Capture

论文提出ExMR在整体人体运动估计后用手/足细化模块回顾局部证据，MOYO上手的顶点误差与踝关节角误差分别降19%和18%。

[阅读原文](https://arxiv.org/abs/2610.26213)

## 内容

arXiv:2610.26213v1 Announce Type: new
Abstract: Detailed hand and foot articulation is important for animation and motion analysis, yet remains challenging to recover from monocular video. Recent expressive video methods infer hand articulation from shared whole-body representations. Our conference work suggests that this underexploits local evidence: the Foot Motion Refinement (FootMR) module refines ankle rotations from foot keypoints, improving reconstruction even when the initial estimator receives the same keypoints. We extend this principle to hands with the Hand Motion Refinement (HandMR) module. Because 2D finger keypoints are often missing or unreliable, HandMR combines image features of a pretrained hand reconstruction model with initial arm and hand rotations to refine elbows, wrists, and fingers. We integrate FootMR and HandMR into ExMR (Extremity Motion Refinement), a system for reconstructing 3D body, hand, and foot motion from monocular video. An initial temporal estimator predicts whole-body motion, after which both refiners revisit local evidence to predict residual joint rotations. Experiments on ARCTIC, MOYO, RICH, and MOOF show that ExMR outperforms state-of-the-art methods in hand and foot reconstruction, reducing hand per-vertex error and ankle joint angle error on MOYO by 19% and 18%, respectively, relative to the strongest competitor. Code will be made available for research purposes. Project page: https://twehrbein.github.io/exmr-website/
