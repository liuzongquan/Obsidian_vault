---
title: "Benchmarking Corruption Robustness for Feed-forward 3D Reconstruction Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02105"
tags: ["Degrade3D", "鲁棒性基准", "前馈3D重建"]
---

# Benchmarking Corruption Robustness for Feed-forward 3D Reconstruction Models

提出Degrade3D基准，用物理光线追踪构造退化视图，量化前馈3D重建模型在退化下的性能下降。

[阅读原文](https://arxiv.org/abs/2612.02105)

## 内容

arXiv:2612.02105v1 Announce Type: new
Abstract: Feed-forward 3D reconstruction models have made rapid progress in camera pose estimation, depth prediction, and scene reconstruction, yet their robustness to degradations encountered during real-world capture remains unclear. A key obstacle is that paired clean and degraded views with reliable 3D ground truth are difficult to collect, making the effects of such degradations on models hard to quantify. To this end, we introduce Degrade3D, a degradation-robustness benchmark for feed-forward 3D reconstruction models. Built on standard 3D evaluation datasets (ScanNet++, Replica, and HM3D), Degrade3D leverages their ground-truth meshes to render paired clean and degraded views through a physically based ray-tracing pipeline. We evaluate feed-forward models on pose, depth, and reconstruction and uncover substantial performance drops for all tested models, with the magnitude of these drops varying by task and degradation type. Controlled mixed-view experiments further reveal that, unlike distractor views from other scenes, degraded views can still provide useful geometric evidence. We also find that confidence scores become increasingly unreliable indicators of prediction error as degradation severity increases. Finally, we explore ways to enhance corruption robustness and find that using image restoration as preprocessing often worsens downstream 3D performance despite improving image quality. We hope that Degrade3D and its findings will stimulate future research toward developing more robust feed-forward 3D reconstruction models.
