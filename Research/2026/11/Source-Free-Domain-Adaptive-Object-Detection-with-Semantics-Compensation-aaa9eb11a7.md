---
title: "Source-Free Domain Adaptive Object Detection with Semantics Compensation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.05557"
tags: ["WSCo", "无源域适配", "目标检测"]
---

# Source-Free Domain Adaptive Object Detection with Semantics Compensation

提出弱到强语义补偿WSCo，用弱增强语义补偿强增强丢失的类别信息，可插入现有SFOD流程。

[阅读原文](https://arxiv.org/abs/2410.05557)

## 内容

arXiv:2410.05557v4 Announce Type: replace
Abstract: Strong data augmentation is a fundamental component of state-of-the-art mean teacher-based Source-Free domain adaptive Object Detection (SFOD) methods, enabling consistency-based self-supervised optimization along weak augmentation. However, our theoretical analysis and empirical observations reveal a critical limitation: strong augmentation can inadvertently erase class-relevant components, leading to artificial inter-category confusion. To address this issue, we introduce Weak-to-strong Semantics Compensation (WSCo), a novel remedy that leverages weakly augmented images, which preserve full semantics, as anchors to enrich the feature space of their strongly augmented counterparts. Essentially, this compensates for the class-relevant semantics that may be lost during strong augmentation on the fly. Notably, WSCo can be implemented as a generic plug-in, easily integrable with any existing SFOD pipelines. Extensive experiments validate the negative impact of strong augmentation on detection performance, and the effectiveness of WSCo in enhancing the performance of previous detection models on standard benchmarks.
