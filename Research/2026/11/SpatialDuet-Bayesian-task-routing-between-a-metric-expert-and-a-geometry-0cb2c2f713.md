---
title: "SpatialDuet: Bayesian task routing between a metric expert and a geometry expert for spatial intelligence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29168"
tags: ["SpatialDuet", "空间推理", "贝叶斯路由"]
---

# SpatialDuet: Bayesian task routing between a metric expert and a geometry expert for spatial intelligence

提出SpatialDuet，用贝叶斯任务路由在小尺寸空间VLM间分配任务，VSI-Bench超最佳小模型3.17%，无需训练权重。

[阅读原文](https://arxiv.org/abs/2611.29168)

## 内容

arXiv:2611.29168v1 Announce Type: new
Abstract: Embodied assistants and wearable devices need 3D spatial reasoning, and their limited hardware restricts them to small vision-language models (VLMs). Small spatial VLMs acquire different abilities from their training: a model trained on large spatial question sets estimates object and room sizes well, whereas a model with a 3D geometry encoder is better at relative directions and absolute distances. Instead of training a single model for all spatial tasks, as published methods do, we build one system that uses each frozen model for the tasks it handles best. We propose SpatialDuet, which pairs a metric expert with a geometry expert under a Bayesian task router. The metric expert is a data-driven spatial VLM run with three training-free modules: training-aligned sampling, metric-aware minimum Bayes risk decoding and per-type metric calibration. The geometry expert is a VLM with a 3D geometry encoder. For each question type, the router estimates from labelled development questions how likely each expert is to be better, and pools their answers with that probability as weight, in log space for numeric answers and over the option distributions for multiple-choice answers. Extensive experiments on four spatial benchmarks covering video and single images validate SpatialDuet; it outperforms the best published small VLMs by 3.17% on VSI-Bench and, excluding a model trained on CV-Bench-style data, by 1.44% on CV-Bench, without training any model weight.
