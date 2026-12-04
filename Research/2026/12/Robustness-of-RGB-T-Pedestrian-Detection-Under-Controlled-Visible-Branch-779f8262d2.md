---
title: "Robustness of RGB-T Pedestrian Detection Under Controlled Visible-Branch Degradation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04661"
tags: ["RGB-T检测", "可见光退化", "LLVIP"]
---

# Robustness of RGB-T Pedestrian Detection Under Controlled Visible-Branch Degradation

在LLVIP上控制可见光分支退化，发现RGB-T融合几乎保持干净性能，鲁棒训练令纯RGB提升0.154 mAP。

[阅读原文](https://arxiv.org/abs/2612.04661)

## 内容

arXiv:2612.04661v1 Announce Type: new
Abstract: Pedestrian detection in low-light scenes is vulnerable to degradations of the visible image, including sensor noise, blur, reduced contrast, and partial sensor failure. RGB-thermal detection can mitigate this problem because thermal imagery remains informative when visible evidence becomes unreliable. This paper investigates how robust RGB-T pedestrian detection remains when only the visible branch is progressively degraded. A controlled robustness study is conducted on the LLVIP dataset using TFDet with a YOLOv5 detection backbone. RGB-only, thermal-only, and RGB-T detectors are compared under clean training, shared visible-branch robust training, and RGB-T-specific blackout-aware training. The degradation protocol includes low-light sensor noise, motion and defocus blur, haze-like contrast veiling, and structured visible-branch blackout while preserving image geometry, annotations, and RGB-thermal alignment. The results show that RGB-only detection degrades strongly under severe visible corruptions, whereas RGB-T models retain nearly all clean-domain performance. Shared robust training substantially improves RGB-only robustness, increasing mean corrupted mAP at IoU 0.5 by 0.154, but provides only marginal gains for RGB-T fusion because the thermal modality already acts as a strong robustness anchor. Blackout-aware training mainly improves the stricter localization metric. These findings suggest that, in LLVIP-like low-light settings, modality complementarity is the dominant source of robustness, while corruption-aware training is most valuable when RGB is the only sensing modality.
