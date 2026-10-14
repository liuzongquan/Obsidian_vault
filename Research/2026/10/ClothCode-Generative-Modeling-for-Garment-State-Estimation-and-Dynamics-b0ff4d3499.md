---
title: "ClothCode: Generative Modeling for Garment State Estimation and Dynamics Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14200"
tags: ["ClothCode", "布料状态估计", "动力学预测"]
---

# ClothCode: Generative Modeling for Garment State Estimation and Dynamics Prediction

提出统一生成框架ClothCode，状态估计与动力学预测误差降低26.6%与37.0%。

[阅读原文](https://arxiv.org/abs/2610.14200)

## 内容

arXiv:2610.14200v1 Announce Type: cross
Abstract: We introduce ClothCode, a unified generative framework for garment state estimation and action-conditioned dynamics prediction in a shared discrete configuration space. A material-aligned tokenizer encodes garment configuration as residual vector-quantized patch tokens, while task-specific Masked Generative Transformers predict these tokens through parallel confidence-guided refinement. Across three garment templates, ClothCode reduces mean displacement error by 26.6% for state estimation and 37.0% for dynamics prediction relative to the strongest baselines. Dynamics prediction requires only 16.7 ms per window, compared with 556.2 ms for diffusion. Integrated into the same model-predictive controller, ClothCode improves real-world folding and flattening success from 56.7% to 78.9%. Further results and videos are available at: https://anonymous.4open.science/r/ClothCode-DE32
