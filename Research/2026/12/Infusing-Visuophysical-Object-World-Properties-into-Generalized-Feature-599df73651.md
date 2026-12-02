---
title: "Infusing Visuophysical Object-World Properties into Generalized Feature Extraction Image Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01326"
tags: ["灌注学习", "物理属性", "机器人抓取"]
---

# Infusing Visuophysical Object-World Properties into Generalized Feature Extraction Image Encoders

提出灌注学习范式，将可变形DETR编解码器接在冻结RGBD骨干上提取物体位置、尺度、点云与体积等物理属性，提升抓取与操作成功率。

[阅读原文](https://arxiv.org/abs/2612.01326)

## 内容

arXiv:2612.01326v1 Announce Type: new
Abstract: Pretrained vision encoders excel at semantic discrimination but systematically lack physically grounded object representations: metric depth, complete 3D shape including occluded geometry, and object-level properties such as center of mass are absent from their latent spaces because these concepts were never part of their training objective. Motivated by WYSIATI (What You See Is All There Is), we investigate whether dedicated property supervision can make such information deliberately more accessible to downstream models to guide model decision making and increase performance and robustness. We introduce infusion learning, a modular pretraining paradigm that attaches a hierarchical Deformable DETR encoder-decoder to a frozen RGBD backbone and trains it via dedicated geometric objectives to extract per-instance visuophysical properties (visually inferable physical properties): 3D position, scale, visibility, surface point cloud, and volume. On zero-shot GraspNet evaluation, object tokens increase grasp-pose Close\% from $3.98\% \to 6.11\%$, a gain of $2.13\,$pp. With the encoder stack frozen, only policy heads trained supervised on ManiSkill demonstrations achieve a mean success rate of $38.28\%$ across three reported tasks, a $20.95\,$pp gain compared with $17.33\%$ for the DINOv2-RGB baseline. Our ablation signals that the geometric scaffold provided by the object-property head is correlated with zero-shot transfer improvement, while leaving in-distribution performance unchanged.
