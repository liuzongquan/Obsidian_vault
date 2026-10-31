---
title: "DINOv2 for PET: A Pre-Training Domain Benchmark Across Classification, Segmentation, and Prognosis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40018"
tags: ["PET-DINOv2", "自监督", "医学影像"]
---

# DINOv2 for PET: A Pre-Training Domain Benchmark Across Classification, Segmentation, and Prognosis

提出首个2D PET预训练DINOv2模型，在分类、分割和预后任务上验证迁移。

[阅读原文](https://arxiv.org/abs/2610.40018)

## 内容

arXiv:2610.40018v1 Announce Type: new
Abstract: DINO (self-DIstillation with NO labels) has become a stan- dard for self-supervised pre-training, producing features that generalise across datasets and downstream tasks. In medical imaging it has been adopted mainly for radiology (X-ray, CT and MRI), where even natural- image DINO features transfer well. In the literature, these features have been reported to transfer worse to functional imaging such as PET. Yet PET-specific DINO models have barely been introduced, and even less validated across multiple tasks and datasets. We present PET-DINOv2-2D, the first DINOv2 model pre-trained on 2D PET, and benchmark it against open-source encoders: the origi- nal DINOv2 (pre-trained on the LVD-142M natural-image dataset) and OmniRad (pre-trained on CT, MRI and ultrasound). Using the same lightweight heads for every backbone, and despite far less pre-training data, PET-DINOv2-2D matches or outperforms both on three down- stream PET tasks: normal/abnormal classification, lesion segmentation and recurrence-free survival prognosis. Its advantage is largest when few labels are available, suggesting that PET pre-training gives more transferable, label-efficient features. Code is made available at https://github.com/nuclivision/pet-dinov2-2d/.
