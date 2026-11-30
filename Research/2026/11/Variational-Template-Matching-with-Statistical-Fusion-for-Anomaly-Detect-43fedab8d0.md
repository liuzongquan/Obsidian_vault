---
title: "Variational Template Matching with Statistical Fusion for Anomaly Detection in Patterned Structures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.13298"
tags: ["模板匹配", "异常检测", "KDE融合"]
---

# Variational Template Matching with Statistical Fusion for Anomaly Detection in Patterned Structures

结合变分归一化互相关模板匹配与半变差函数引导的KDE，实现无梯度训练的可解释缺陷检测，5%-20%标注数据下F1达0.912-0.938。

[阅读原文](https://arxiv.org/abs/2609.13298)

## 内容

arXiv:2609.13298v2 Announce Type: replace-cross
Abstract: Reliable detection of debris and structural defects in patterned images is challenging when anomaly shapes vary and labeled examples are scarce. We develop an interpretable detection framework integrating variational normalized cross-correlation (NCC) template matching and a semivariogram-guided kernel-density estimation (KDE). Detector-specific scores can be combined through image-adaptive fusion of calibrated signed margins, without gradient-based neural-network training. We distinguish the expanded tri-modal formulation from the currently available biological-image experiments, which evaluate NCC--KDE fusion, and retain earlier geometric-matching results under their original evaluation protocol. Across training fractions, the two-detector fusion achieves F1 scores of 0.912--0.938 at 5--20\% labeled data, although these operating points exceed the specified 5\% false-positive-rate (FPR) limit. At 50\% training, fusion achieves F1=0.924 and FPR=0.039, compared with F1=0.992 and FPR=0.010 for a selected ResNet-50 checkpoint. Fusion also exceeds the CNN's F1 after one epoch across the reported fractions, illustrating early-training competitiveness rather than superiority at matched FPR. The study characterizes the benefits and limits of complementary, calibration-based detectors and identifies the controlled experiments needed to evaluate tri-modal fusion conclusively.
