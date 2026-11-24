---
title: "Training-Free Entity-Level Few-Shot Segmentation of Remote Sensing Images with Advection Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29278"
tags: ["ELFSS-AR", "SAM3", "少样本分割"]
---

# Training-Free Entity-Level Few-Shot Segmentation of Remote Sensing Images with Advection Refinement

基于SAM3实体原语与平流方程语义精修的免训练少样本遥感分割方法。

[阅读原文](https://arxiv.org/abs/2607.29278)

## 内容

arXiv:2607.29278v2 Announce Type: replace
Abstract: Existing cross-domain few-shot segmentation approaches suffer from high training costs due to source-domain episodic training and pixel-wise dense prediction, while often producing fragmented and noisy predictions in remote sensing images. To overcome these issues, we propose ELFSS-AR, a training-free entity-level few-shot segmentation method with advection refinement. Specifically, ELFSS-AR first leverages SAM3's generic geometric priors to generate category-agnostic entity primitives, and reformulates few-shot inference from pixel-level prediction to entity-level reasoning. Subsequently, foreground and background prototypes are constructed and combined with dense textual semantic responses from SAM3 to build a multi-modal semantic potential field. An advection equation-based semantic refinement mechanism is then introduced to propagate category-aware information across both feature and multi-source response spaces, further enhancing semantic continuity and suppressing local texture noise. Extensive experiments on multiple remote sensing datasets demonstrate that ELFSS-AR effectively mitigates domain shift and local noise, substantially improving SAM3's adaptation capability for remote sensing few-shot segmentation without additional training. The code is publicly available at https://github.com/yu-ni1989/ELFSS-AR.
