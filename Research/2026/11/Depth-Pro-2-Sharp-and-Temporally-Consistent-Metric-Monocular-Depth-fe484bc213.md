---
title: "Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26603"
tags: ["Depth Pro 2", "单目深度", "时序一致"]
---

# Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth

Apple发布Depth Pro 2，单模型同时支持图像与视频原生分辨率度量深度，并开源代码与权重。

[阅读原文](https://arxiv.org/abs/2611.26603)

## 内容

arXiv:2611.26603v1 Announce Type: new
Abstract: We present Depth Pro 2, an approach to estimating dense metric depth for images and video at full resolution. By analyzing prior methods for monocular depth estimation, we find that they commonly trade off temporal consistency and boundary sharpness: multi-frame methods favor consistency, single-frame methods favor sharpness. To overcome this trade-off, we train a single, scalable network that processes both images and video and predicts depth maps at native resolution. Depth Pro 2 produces depth maps that are metrically accurate, sharp, and temporally consistent all at once, outperforming prior work in all of these dimensions. We release a family of models that define a new Pareto frontier in terms of metric accuracy, sharpness, temporal consistency, and runtime. We release code and weights at https://apple-aiml-research.github.io/ml-depth-pro-2/
