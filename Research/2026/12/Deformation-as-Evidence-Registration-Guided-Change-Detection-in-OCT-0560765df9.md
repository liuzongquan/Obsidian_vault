---
title: "Deformation as Evidence: Registration-Guided Change Detection in OCT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05801"
tags: ["配准引导", "OCT变化检测", "视网膜影像"]
---

# Deformation as Evidence: Registration-Guided Change Detection in OCT

提出将配准得到的形变位移与散度图作为变化证据的双流分类框架，用于纵向视网膜OCT活动性变化判定，公共数据集宏平均F1为0.86，外部验证0.73与0.63。

[阅读原文](https://arxiv.org/abs/2612.05801)

## 内容

arXiv:2612.05801v1 Announce Type: cross
Abstract: Detecting change between images acquired at two time points requires separating changes of interest from pseudo-changes introduced by differences in acquisition and alignment. In longitudinal retinal optical coherence tomography, this challenge arises when determining whether disease activity has decreased, remained stable, or worsened between two examinations: differences in retinal orientation, visible area, and local alignment coexist with, and can obscure, pathological change. Direct image-pair classifiers must resolve this ambiguity implicitly, whereas registration is conventionally used only to align images before comparison. We propose a registration-guided framework that addresses geometric variation explicitly and uses the estimated intervisit deformation as evidence of change. Anatomical standardization first flattens each scan and masks nonretinal background; an unsupervised registration network then estimates dense intervisit deformation; and a dual-stream classifier combines image features with displacement and divergence maps to predict the direction of activity change. Under a unified training protocol, the framework outperformed five reproduced baselines on a public longitudinal dataset for neovascular age-related macular degeneration, achieving a macro-averaged F1 score of 0.86. Without any retraining or fine-tuning, external validation on an in-house central serous chorioretinopathy cohort and a public dataset containing diabetic retinopathy and diabetic macular edema achieved macro-averaged F1 scores of 0.73 and 0.63, respectively. These results indicate that registration-derived geometry provides evidence of change that complements image appearance, beyond its conventional role in alignment.
