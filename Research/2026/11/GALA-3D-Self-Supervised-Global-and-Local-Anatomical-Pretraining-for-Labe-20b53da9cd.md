---
title: "GALA-3D: Self-Supervised Global and Local Anatomical Pretraining for Label-Efficient 3D Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37515"
tags: ["GALA-3D", "3D医学分割", "自监督预训练"]
---

# GALA-3D: Self-Supervised Global and Local Anatomical Pretraining for Label-Efficient 3D Medical Image Segmentation

提出GALA-3D无教师自监督预训练框架，用解剖感知多视图和稠密分支提升3D医学分割。

[阅读原文](https://arxiv.org/abs/2611.37515)

## 内容

arXiv:2611.37515v1 Announce Type: new
Abstract: Annotating three-dimensional medical images for segmentation is labour-intensive, and self-supervised pretraining on unlabelled images can reduce this burden. However, existing objectives either reconstruct voxel intensities, favouring local appearance over anatomical semantics, or rely on momentum teachers and other anti-collapse mechanisms that add training complexity. We propose GALA-3D, a teacher-free framework that extends the joint-embedding objective of LeJEPA to 3D images with two components. First, anatomy-aware multi-view sampling draws global and local views from a shared foreground-anchored region, so that positive views depict related anatomy. Second, a dense branch predicts the latent representations of masked patches from their visible context. Because teacher-free dense prediction is prone to collapse, we stabilize it with a patch-level isotropic Gaussian regularizer. The dense branch adds only 5% to the computational cost. Pretrained on a single GPU with 25,414 abdominal CT images disjoint from all evaluation datasets, GALA-3D obtains the highest mean Dice among state-of-the-art methods on seven public CT segmentation datasets at every label budget, and GALA-B exceeds the strongest external model by 2.2 to 3.1 Dice points from one labelled case to 10% of the labels. A masked autoencoder pretrained on the same images with the same encoders trails GALA-3D by 2.3 to 5.8 points at these budgets, which attributes the gain over masked reconstruction to the pretraining framework rather than to the data. Pretrained on a head CT cohort, GALA-3D also becomes the best method on an intracerebral haemorrhage dataset with limited labels. Code and weights will be released at https://github.com/aloyspx/GALA-3D.
