---
title: "Enhancing Medical Lesion Segmentation via Several Simple Modules"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41652"
tags: ["病灶分割", "DT-Morph", "增量学习"]
---

# Enhancing Medical Lesion Segmentation via Several Simple Modules

提出三个轻量模块用于医学病灶分割，分别优化拓扑边界、引入3D组提示并支持低成本增量学习。

[阅读原文](https://arxiv.org/abs/2610.41652)

## 内容

arXiv:2610.41652v1 Announce Type: cross
Abstract: This work introduces three lightweight enhancement modules for medical lesion segmentation to improve clinical applicability, particularly under data-scarce and computationally constrained environments. Current mainstream methods struggle with the lack of high-quality annotations for rare pathologies, which often leads to severe morphological distortions during inference, despite achieving seemingly ideal DSC scores. Furthermore, the isolated development of individual segmentation tasks restricts cross-domain methodological innovation, underscoring the need for leveraging shared knowledge across different lesions within the same anatomical region. However, constrained access to historical data and annotations hinders efficient knowledge extraction and triggers catastrophic forgetting when adapting to new classes. To address these challenges, we first propose DT-Morph Combined Loss with continuous spatial pooling to optimize differentiable topological structures and boundary continuity. Second, we introduce 3D Group Prompt, which extracts domain-universal knowledge via curated volumetric image-mask alignment prompts together with text prompts built on SAT baseline. Finally, we replace conventional output layers with Many-to-One Conditional Segmentation Head equipped with synonym-resolved routing, which brings negligible computational cost and enables fast incremental learning for new categories without sacrificing performance on old tasks. Ablation studies on abdominal and extra-abdominal datasets covering both organ and lesion segmentation verify the efficacy of our modules.
