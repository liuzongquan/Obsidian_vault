---
title: "Explainable Diabetic Retinopathy Classification Using Vision Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.28207"
tags: ["糖网分类", "DINOv2", "可解释性"]
---

# Explainable Diabetic Retinopathy Classification Using Vision Foundation Models

基于DINOv2等基础模型做糖网分类，并量化Grad-CAM与病灶标注重叠度。

[阅读原文](https://arxiv.org/abs/2608.28207)

## 内容

arXiv:2608.28207v3 Announce Type: replace
Abstract: Diabetic retinopathy (DR) is a leading cause of preventable blindness, and automated screening must be both accurate and trustworthy. We study an explainable DR classification framework built on vision foundation models and three transfer learning strategies. Three backbones, DINOv2, CLIP, and Vision Transformer (ViT), were adapted by full fine-tuning, linear probing, and Low-Rank Adaptation (LoRA). Models were trained and internally evaluated on the ODIR dataset and externally evaluated on APTOS to assess generalization. DINOv2-LoRA achieved the highest internal AUROC (0.758), whereas DINOv2 and ViT full fine-tuning achieved the highest external AUROC (0.920). Probability calibration was assessed with reliability analysis after isotonic regression. For explainability, Grad-CAM and HiResCAM maps were compared with expert-annotated lesion masks from the IDRiD dataset using Dice, Intersection over Union (IoU), and Pointing Game metrics. The results show that foundation models, particularly DINOv2, provide strong predictive performance, and that LoRA is a parameter-efficient alternative to full fine-tuning. Spatial overlap between explanation maps and annotated lesions was limited (mean Dice of about 0.13 for the combined lesion mask), which highlights the value of quantitatively testing whether model attention corresponds to clinically relevant retinal lesions.
