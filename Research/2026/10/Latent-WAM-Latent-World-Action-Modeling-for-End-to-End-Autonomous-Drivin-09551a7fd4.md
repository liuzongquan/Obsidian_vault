---
title: "Latent-WAM: Latent World Action Modeling for End-to-End Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.24581"
tags: ["Latent-WAM", "世界模型", "端到端驾驶"]
---

# Latent-WAM: Latent World Action Modeling for End-to-End Autonomous Driving

Latent-WAM用空间压缩世界编码器与动态潜世界模型，NAVSIM v2 EPDMS达89.3，参数量仅104M。

[阅读原文](https://arxiv.org/abs/2603.24581)

## 内容

arXiv:2603.24581v2 Announce Type: replace
Abstract: We introduce Latent-WAM, an efficient end-to-end autonomous driving framework that achieves strong trajectory planning through spatially-aware and dynamics-informed latent world representations. Existing world-model-based planners suffer from inadequately compressed representations, limited spatial understanding, and underutilized temporal dynamics, resulting in sub-optimal planning under constrained data and compute budgets. Latent-WAM addresses these limitations with two core modules: a Spatial-Aware Compressive World Encoder (SCWE) that distills geometric knowledge from a foundation model and compresses multi-view images into compact scene tokens via learnable queries, and a Dynamic Latent World Model (DLWM) that employs a causal Transformer to autoregressively predict future world status conditioned on historical visual and ego status representations. Extensive experiments on NAVSIM v2 and HUGSIM demonstrate new state-of-the-art results: 89.3 EPDMS on NAVSIM v2 and 28.9 HD-Score on HUGSIM, surpassing the best prior perception-free method by 3.2 EPDMS with significantly less training data and a compact 104M-parameter model. The code and model weights have been open-sourced at https://github.com/yukki555/Latent-WAM.
