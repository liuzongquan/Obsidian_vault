---
title: "TKRL: Targeted Knowledge Rectification Learning Against Teacher-Originated Defects in Domain Continual Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01292"
tags: ["TKRL", "持续分割", "知识蒸馏"]
---

# TKRL: Targeted Knowledge Rectification Learning Against Teacher-Originated Defects in Domain Continual Segmentation

提出TKRL框架，通过探针增强类蒸馏与方差引导掩码自编码器纠正教师模型的知识缺口与偏差，缓解域持续分割中的灾难性遗忘。

[阅读原文](https://arxiv.org/abs/2612.01292)

## 内容

arXiv:2612.01292v1 Announce Type: new
Abstract: Knowledge distillation can mitigate catastrophic forgetting in domain continual segmentation by transferring knowledge from the older model to the newer model. However, existing distillation-based methods primarily emphasize knowledge retention while overlooking inherent defects in the older teacher models. As a result, these teacher-originated defects, such as knowledge gaps or biases, are propagated and exacerbate forgetting. To address this challenge, we propose a Targeted Knowledge Rectification Learning framework (TKRL) to probe and correct teacher-originated defects. TKRL consists of two modules: 1) Probe-augmented Class Distillation, which generates gradient-driven probes to uncover underrepresented features in the older model, thereby bridging knowledge gaps by distilling hidden information into the new model; 2) Variance-guided Masked Autoencoder, which selectively masks and reconstructs critical high-uncertainty patches across multi-level semantic regions, thereby correcting biases inherited from the older model. Our experimental results show that TKRL effectively rectifies knowledge gaps and biases, thereby mitigating catastrophic forgetting and enhancing performance in domain continual segmentation.The source code is publicly available at: https://github.com/PerceptionComputingLab/TKRL\_DCMIS .
