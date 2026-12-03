---
title: "PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03160"
tags: ["异常检测", "PCA残差", "少样本"]
---

# PRESS-AD: PCA Residuals for Encoder Supervision and Scoring in Few-Shot Industrial Anomaly Detection

提出PRESS-AD用PCA残差监督编码器，MVTec-AD图像级AUROC达99.18%。

[阅读原文](https://arxiv.org/abs/2612.03160)

## 内容

arXiv:2612.03160v1 Announce Type: cross
Abstract: Anomaly supervised few shot industrial anomaly detection aims to detect and localize defects from scarce normal images and pixel-annotated anomalies. With limited supervision, neural detection heads risk overfitting to observed defects, whereas frozen-feature statistical detectors cannot adapt their representations to defect annotations. We propose PCA Residuals for Encoder Supervision and Scoring (PRESS-AD), which uses a principal component analysis (PCA) residual score fitted to normal features as a shared criterion for supervised feature adaptation and anomaly detection, without a separate learned detection head. Regularized residual whitening provides variance-aware scores and feature gradients for mask-supervised low-rank adaptation with fixed PCA statistics, while normal-only PCA refitting updates the reference as features evolve. Extensive experiments on MVTec-AD and VisA demonstrate that PRESS-AD achieves state-of-the-art detection and localization under matched few-shot supervision budgets, attaining image-level/pixel-level AUROCs of 99.18\%/99.33\% and 98.53\%/99.75\%, respectively.
