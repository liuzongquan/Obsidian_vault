---
title: "Complementary Geometry in Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29236"
tags: ["REVEAL", "高斯泼溅", "深度精修"]
---

# Complementary Geometry in Gaussian Splatting

提出REVEAL利用不同视角深度预测的互补误差精修新视角几何，并提出RIG真实基准，在6个高斯骨干上提升深度精度。

[阅读原文](https://arxiv.org/abs/2611.29236)

## 内容

arXiv:2611.29236v1 Announce Type: new
Abstract: Gaussian Splatting has achieved high visual quality in novel view synthesis, but the accuracy of its rendered geometry remains a challenge. In particular, the rendered depth is computed as an opacity-weighted average along each ray, which may not correspond to the actual scene surface. In this paper, we observe that depth predictions from different views of the same frozen Gaussian representation exhibit complementary errors, allowing us to improve novel-view geometry using information from other views without modifying the original representation. Based on this observation, we propose REVEAL, a general framework that selectively refines novel-view depth using complementary geometric information. Specifically, we first reproject depth predictions from source views to the target view and combine them using robust multi-view consensus. We then introduce a learned selection mechanism to determine whether the candidate depth is more accurate than the original prediction, based on the expected reduction in depth error. In addition, we introduce RIG, a real-world benchmark captured with synchronized RGB-D cameras, which provides ground-truth depth for evaluating both static and dynamic reconstruction models. Experiments on 6 Gaussian Splatting backbones across 3 benchmarks show that REVEAL consistently improves depth accuracy while maintaining comparable rendering quality.
