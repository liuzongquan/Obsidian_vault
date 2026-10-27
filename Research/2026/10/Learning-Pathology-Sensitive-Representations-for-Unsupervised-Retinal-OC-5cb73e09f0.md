---
title: "Learning Pathology-Sensitive Representations for Unsupervised Retinal OCT Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33143"
tags: ["视网膜OCT", "无监督异常检测", "解剖感知"]
---

# Learning Pathology-Sensitive Representations for Unsupervised Retinal OCT Anomaly Detection

提出面向视网膜OCT的无监督异常检测框架，通过解剖感知重建与合成结构扰动引导的对比学习适配预训练表示，并比较多种异常打分机制。

[阅读原文](https://arxiv.org/abs/2610.33143)

## 内容

arXiv:2610.33143v1 Announce Type: new
Abstract: Deep learning approaches for retinal optical coherence tomography (OCT) predominantly rely on predefined disease categories, limiting their ability to detect rare or previously unseen abnormalities. While visual foundation models provide transferable representations, their effectiveness in identifying pathological deviations from normal retinal anatomy remains insufficiently understood. In this work, we introduce an unsupervised framework for retinal OCT anomaly detection and localization that adapts pretrained visual representations to normal retinal anatomy through anatomy-aware reconstruction and contrastive triplet learning guided by synthetic structural perturbations, without requiring disease-specific annotations. We systematically investigate the influence of pretraining strategies, anatomy-aware representation adaptation, and anomaly scoring mechanisms on the detection and localization of unseen retinal abnormalities. Our findings demonstrate that adapting pretrained representations to normal retinal structure improves anomaly sensitivity, while pixel-space reconstruction errors and feature-space deviations provide complementary signals for identifying pathological changes. These findings underscore the importance of anatomy-aware representation learning and offer insights into developing generalizable retinal anomaly detection frameworks beyond predefined disease categories.
