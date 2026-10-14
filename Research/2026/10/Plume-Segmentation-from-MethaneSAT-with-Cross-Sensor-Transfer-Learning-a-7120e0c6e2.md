---
title: "Plume Segmentation from MethaneSAT with Cross-Sensor Transfer Learning and Physics-Informed Postprocessing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.24273"
tags: ["MethaneSAT", "甲烷羽流", "迁移学习"]
---

# Plume Segmentation from MethaneSAT with Cross-Sensor Transfer Learning and Physics-Informed Postprocessing

提出MethaneSAT甲烷羽流检测框架，用跨传感器迁移与物理后处理提升精度。

[阅读原文](https://arxiv.org/abs/2605.24273)

## 内容

arXiv:2605.24273v2 Announce Type: replace
Abstract: Automated detection and masking of individual methane plumes from satellite imagery is important for operational emission attribution and quantification. We present a machine learning framework for plume detection from MethaneSAT retrieved column-averaged dry-air mole fractions of methane. We address two core challenges: the scarcity of labeled MethaneSAT data and the need for inference reliability across diverse atmospheric and surface conditions. We first demonstrate that Mask R-CNN with a ResNet-50 backbone outperforms a U-Net semantic segmentation baseline on both MethaneAIR (an airborne version of MethaneSAT) and MethaneSAT data, with pixel-level F1 score gains of 10.49 and 5.48 percentage points respectively. To address MethaneSAT data scarcity, we evaluate three cross-sensor transfer strategies leveraging MethaneAIR flights and synthetic plumes. Mask R-CNN with ResNet-50 fine-tuned from MethaneAIR pre-trained weights is the most effective strategy, achieving instance-level precision of 0.60 and recall of 0.98 at the baseline operating point. A physics-informed post-processing pipeline converts detections into two operationally distinct modes. The first is a high-sensitivity mode that applies morphological filtering and proximity-based merging for comprehensive emission screening, achieving precision of 0.71 and recall of 0.94. The second is a high-precision mode that additionally applies a distribution-based classifier for confident source attribution, achieving precision of 0.92 and recall of 0.70. Manual review of detections classified as false positives against our wavelet-based reference plume mask labels shows that some correspond to real methane enhancements... Our data and code used in this work are publicly available at: https://doi.org/10.7910/DVN/FR959H
