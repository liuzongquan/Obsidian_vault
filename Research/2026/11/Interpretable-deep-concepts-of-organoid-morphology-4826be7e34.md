---
title: "Interpretable deep concepts of organoid morphology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20840"
tags: ["类器官", "稀疏自编码器", "DINOv3"]
---

# Interpretable deep concepts of organoid morphology

用DINOv3与ViTAMIn-O特征训练稀疏自编码器学习可解释类器官形态概念，按空间标签过滤提升AUROC。

[阅读原文](https://arxiv.org/abs/2611.20840)

## 内容

arXiv:2611.20840v1 Announce Type: new
Abstract: Image-based classification of organoid morphologies can indicate drug response, viability, or successful differentiation. In recent work, learned representations outperform handcrafted features as the basis for downstream classifiers. However, their black-box nature hides the morphological cues a classifier relies on. Based on the foundation models DINOv3 (general-purpose) and ViTAMIn-O (organoid-specific), we train sparse autoencoders (SAEs) to learn interpretable concepts related to distinct organoid morphologies. We annotate concepts with spatial labels (organoid, organoid wall, background) and compute their dataset specificity and task relevance across five tasks. The spatial labels of DINOv3 concepts yield coarse organoid segmentations on out-of-domain datasets. Filtering concepts by spatial label in the DINOv3-SAE improves downstream AUROC for three of the five tasks. Qualitative analysis of the most relevant concepts further reveals a confounding factor introduced by our preprocessing in one task. Through such insights, interpretable concepts could help improve the reliability of classifiers and guide the future development of organoid representation models. The trained SAEs will be made available upon publication.
