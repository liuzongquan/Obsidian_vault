---
title: "Shifting Focus by Reliability: Geometric Fusion Modulation for Robust RGB-T Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41204"
tags: ["PG-FM", "RGB-T检测", "特征调制"]
---

# Shifting Focus by Reliability: Geometric Fusion Modulation for Robust RGB-T Detection

提出按估计的损坏类型与程度自适应调制RGB-T检测器特征，FLIR与KAIST上mAP50分别最高提升20.8与19.9点。

[阅读原文](https://arxiv.org/abs/2610.41204)

## 内容

arXiv:2610.41204v1 Announce Type: new
Abstract: RGB-thermal (RGB-T) object detectors combine visible and thermal imagery for robust detection, but signal corruption in either stream can substantially degrade accuracy. Restoration-based methods incur significant latency and do not consistently improve downstream accuracy, raising a more direct question: rather than restoring corrupted inputs, can we efficiently adapt the detector to their varying signal quality? Conventional PEFT offers an efficient route, but its input-independent corrections cannot track diverse test-time corruptions. Our controlled corruption sweeps show that corruption types have similar effects near clean conditions but diverge increasingly with severity, motivating corruption-aware, per-input adaptation. We therefore propose PG-FM (Prompt-Guided Feature Modulation), which adapts RGB-T object detectors to the estimated corruption type and severity of each modality. Under controlled RGB-T corruption simulations, PG-FM preserves clean-set performance, improves mAP50 by up to 20.8 points on FLIR and 19.9 points on KAIST, and transfers without retraining to unmodified, naturally acquired external RGB-T datasets.
