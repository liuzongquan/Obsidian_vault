---
title: "DCMIL: Progressive Representation Learning of Whole Slide Images for Cancer Prognosis Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.14403"
tags: ["DCMIL", "全切片图像", "癌症预后"]
---

# DCMIL: Progressive Representation Learning of Whole Slide Images for Cancer Prognosis Analysis

提出双课程对比多示例学习，无需密集标注即可从全切片图像预测癌症预后，在12种癌症5709名患者上稳定领先。

[阅读原文](https://arxiv.org/abs/2510.14403)

## 内容

arXiv:2510.14403v3 Announce Type: replace
Abstract: The burgeoning discipline of computational pathology shows promise in harnessing whole slide images (WSIs) to quantify morphological heterogeneity and develop objective prognostic models for human cancers. However, progress is impeded by the computational bottleneck of gigapixel-size inputs and the scarcity of dense manual annotations. Current methods often overlook fine-grained information across multi-magnification WSIs and variations in tumor microenvironments. Here, we propose an easy-to-hard progressive representation learning framework, termed dual-curriculum contrastive multi-instance learning (DCMIL), to efficiently process WSIs for cancer prognosis. The model does not rely on dense annotations and enables the direct transformation of gigapixel-size WSIs into outcome predictions. Extensive experiments on twelve cancer types (5,709 patients and 12.54 million tiles) demonstrate consistently strong prognostic performance of DCMIL compared with standard WSI-based prognostic models. Additionally, DCMIL identifies fine-grained prognosis-salient regions, provides robust instance uncertainty estimation, and captures morphological differences between normal and tumor tissues. All codes have been made publicly accessible at https://github.com/tuuuc/DCMIL.
