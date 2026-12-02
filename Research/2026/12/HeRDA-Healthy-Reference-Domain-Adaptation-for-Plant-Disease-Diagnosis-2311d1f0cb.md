---
title: "HeRDA: Healthy-Reference Domain Adaptation for Plant Disease Diagnosis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01158"
tags: ["HeRDA", "植物病害", "域适应"]
---

# HeRDA: Healthy-Reference Domain Adaptation for Plant Disease Diagnosis

提出HeRDA，仅用少量目标域健康图像估计参考向量做域适应，茄子病害数据集macro F1由66.95%升至71.34%。

[阅读原文](https://arxiv.org/abs/2612.01158)

## 内容

arXiv:2612.01158v1 Announce Type: new
Abstract: Image-based plant disease diagnosis using mobile devices has attracted increasing attention as a practical tool for crop management. However, diagnostic models trained in one environment often perform poorly in unseen fields due to variations in imaging conditions and cultivation environments. Collecting labeled diseased images from each new field is costly and difficult, limiting practical deployment. To address this challenge, we propose Healthy-Reference Domain Adaptation (HeRDA), which adapts a diagnostic model using only a small number of healthy images from the target domain. HeRDA represents image features relative to domain-specific healthy reference vectors (HRVs), aiming to reduce the influence of domain-dependent components shared between healthy and diseased images while emphasizing disease-related deviations. For target-domain inference, the HRV is estimated from healthy target-domain images, enabling adaptation without collecting diseased target samples or updating model parameters. Experiments on a three-class eggplant disease dataset collected from eight fields demonstrated that HeRDA improved the macro F1-score from 66.95\% to 71.34\% using only 30 healthy target-domain images. These results suggest the potential of HeRDA for mobile-based plant disease diagnosis across diverse agricultural environments.
