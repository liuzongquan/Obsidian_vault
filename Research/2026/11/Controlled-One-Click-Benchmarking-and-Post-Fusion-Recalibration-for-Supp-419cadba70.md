---
title: "Controlled One-Click Benchmarking and Post-Fusion Recalibration for Support-Conditioned Medical Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28890"
tags: ["SAR", "医学分割", "重校准"]
---

# Controlled One-Click Benchmarking and Post-Fusion Recalibration for Support-Conditioned Medical Segmentation

提出支持感知后融合重校准模块SAR，配合受控一键评测协议比较稀疏提示医学分割方法。

[阅读原文](https://arxiv.org/abs/2611.28890)

## 内容

arXiv:2611.28890v1 Announce Type: new
Abstract: Sparse-prompt medical segmentation is hard to compare when prompts, supports, thresholds, and splits differ. This paper uses a controlled one-click protocol: each test image receives one positive foreground click, training-only support, validation-only checkpoint selection, and no test-time threshold tuning. We propose {Support-Aware Recalibration (SAR)}, a late post-fusion recalibration block for MultiverSeg that combines large-kernel spatial gating with squeeze-and-excitation channel recalibration after support--query fusion. BUSI, NerveUS-BP-present, and Kvasir-SEG are evaluated with matched 697 foreground-present sample budgets, shared splits/clicks, and threshold-free Dice-AUC/IoU-AUC. Compared with a protocol-matched raw-support MultiverSeg baseline, the main SAR configuration shows favorable mean Dice-AUC/IoU-AUC performance on BUSI, NerveUS-BP-present, and Kvasir-SEG, while reducing logged training time in this implementation. These controlled results indicate that late post-fusion recalibration is useful under a leakage-controlled one-click protocol.
