---
title: "BFA-WAM: Bridging Future Motion and Robot Action Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38496"
tags: ["BFA-WAM", "世界动作模型", "光流监督"]
---

# BFA-WAM: Bridging Future Motion and Robot Action Generation

提出BFA-WAM以显式未来运动监督加世界条件调制改进动作生成，推理时单次世界模型前向复用缓存。

[阅读原文](https://arxiv.org/abs/2611.38496)

## 内容

arXiv:2611.38496v1 Announce Type: new
Abstract: World action models (WAMs) use predictive world representations to guide robotic action generation. However, appearance-oriented prediction supervises motion only indirectly, while token-wise attention does not explicitly turn world information into shared modulation of action-layer updates. We introduce BFA-WAM, a framework that combines explicit future-motion supervision with world-conditioned action refinement. RGB-flow fusion (RFF) allows action queries to attend jointly to current RGB features and flow-supervised future features, linking anticipated displacement to visible objects and their spatial context. The world model jointly learns future RGB and optical-flow prediction, with an additional one-step flow reconstruction objective supervising future-motion features under the input conditions used at deployment. Complementing token-wise feature retrieval, world-conditioned modulation (WCM) uses separate observation and motion branches to summarize observed RGB and future-flow features. These summaries produce layer-wise shifts, scales, and gates shared across action positions, conditioning action refinement on the observed scene and anticipated motion. At inference, a single world-model pass supplies both the attention cache and modulation residuals, which are reused throughout action denoising without decoding future frames or estimating optical flow online. Extensive experiments across multiple benchmarks demonstrate the strong performance of BFA-WAM. Code is available at https://bfa-wam.github.io/.
