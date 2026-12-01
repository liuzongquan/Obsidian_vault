---
title: "ADAPT: Adapting Vision Foundation Models to Dermatology on a Single GPU"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38005"
tags: ["ADAPT", "皮肤科影像", "自监督适配"]
---

# ADAPT: Adapting Vision Foundation Models to Dermatology on a Single GPU

提出ADAPT单卡皮肤科自监督域适应框架，用SwinV2师生与单全局单局部裁剪，预训练时间比iBOT少4.4倍。

[阅读原文](https://arxiv.org/abs/2611.38005)

## 内容

arXiv:2611.38005v1 Announce Type: new
Abstract: Models pretrained on natural images often transfer poorly to visually distinct domains, and adapting them with masked self-distillation is costly because of multi-crop training. We introduce ADAPT, an efficient self-supervised domain adaptation pretraining framework, using dermatology imaging as a challenging testbed for domain shift. ADAPT uses a SwinV2 teacher-student architecture: the student learns from masked and augmented views, and an EMA teacher provides stable targets from an unmasked view. With only one global and one local crop and no projection heads, the objective combines masked token-level distillation with global representation alignment, enabling the model to learn from unlabeled dermoscopic and clinical images. Pretrained on a curated corpus of over 121,000 images from the ISIC Archive, ADAPT yields transferable representations. Compared with supervised ImageNet initialization and self-supervised baselines including SimMIM, iBOT, and DINOv3, ADAPT achieves the best average linear probing rank and fine-tuning Macro F1, and its representations transfer to lesion segmentation. It also reduces pretraining time by 4.4x relative to iBOT with the same backbone and 3.0x relative to DINOv3. Code will be made publicly available.
