---
title: "Are Vision Foundation Models Foundational for Electron Microscopy Image Segmentation?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08505"
tags: ["视觉基础模型", "电镜分割", "LoRA"]
---

# Are Vision Foundation Models Foundational for Electron Microscopy Image Segmentation?

评测DINOv2、DINOv3与OpenCLIP在电镜线粒体分割的迁移能力，发现跨数据集性能显著退化。

[阅读原文](https://arxiv.org/abs/2602.08505)

## 内容

arXiv:2602.08505v2 Announce Type: replace
Abstract: Although vision foundation models (VFMs) are increasingly reused for biomedical image analysis, it remains unclear whether the latent representations they provide are general enough to support effective transfer and reuse across heterogeneous microscopy image datasets. Here, we study this question for the problem of mitochondria segmentation in electron microscopy (EM) images, using two popular public EM datasets (Lucchi++ and VNC) and three recent representative VFMs (DINOv2, DINOv3, and OpenCLIP). We evaluate two practical model adaptation regimes: a frozen-backbone setting in which only a lightweight segmentation head is trained on top of the VFM, and parameter-efficient fine-tuning (PEFT) via Low-Rank Adaptation (LoRA) in which the VFM is fine-tuned in a targeted manner to a specific dataset. Across all backbones, we observe that training on a single EM dataset yields good segmentation performance (quantified as foreground Intersection-over-Union), and that LoRA consistently improves in-domain performance. In contrast, training on multiple EM datasets leads to severe performance degradation for all models considered, with only marginal gains from PEFT. Exploration of the latent representation space through various techniques (PCA, Fr\'echet Dinov2 distance, and linear probes) reveals a pronounced and persistent domain mismatch between the two considered EM datasets in spite of their visual similarity, which is consistent with the observed failure of paired training. These results suggest that, while VFMs can deliver competitive results for EM segmentation within a single domain under lightweight adaptation, current PEFT strategies are insufficient to obtain a single robust model across heterogeneous EM datasets without additional domain-alignment mechanisms.
