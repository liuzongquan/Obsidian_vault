---
title: "UA-Depth: Uncertainty-Aware Depth Restoration for Material-Agnostic Object Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01645"
tags: ["UA-Depth", "深度修复", "不确定性感知"]
---

# UA-Depth: Uncertainty-Aware Depth Restoration for Material-Agnostic Object Manipulation

提出UA-Depth，迭代联合精化深度与像素级不确定性；八数据集零样本基准平均排名最佳，并提升6D位姿与抓取。

[阅读原文](https://arxiv.org/abs/2611.01645)

## 内容

arXiv:2611.01645v2 Announce Type: replace
Abstract: Robotic manipulation requires accurate metric depth, yet commodity RGB-D cameras often fail on non-Lambertian objects such as transparent, reflective, and translucent materials, producing holes, structured noise, and biased depth. Most restoration methods produce only a single depth map, treating noisy and reliable regions uniformly for downstream tasks while ignoring regional uncertainty. We present UA-Depth, an uncertainty-aware depth restoration framework that iteratively co-refines depth and pixel-wise uncertainty, and uses uncertainty-gated features to suppress unreliable cues for stable updates. To strengthen zero-shot behavior, UA-Depth leverages a frozen depth foundation model as a prior to initialize missing or unreliable depth, and applies two-stage MAD-weighted log-depth scale normalization to reduce outlier bias in relative-to-metric alignment. We introduce an eight-dataset zero-shot benchmark across diverse scenes, materials, and sensors. Across these benchmarks, UA-Depth achieves the best mean rank among representative baselines, with particularly strong gains on datasets dominated by transparent and reflective objects. Beyond depth metrics, we demonstrate downstream improvements in category-level 6D pose estimation and 6D grasp synthesis by exploiting the predicted uncertainty. \emph{Code, models, and data for training and evaluation will be released upon publication.}
