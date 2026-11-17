---
title: "Match the Amplitude, Not the Layout: Phase-Aware Distillation from RGB Foundation Models to Infrared Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 67
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.11572"
tags: ["相位感知蒸馏", "红外检测", "DINOv2"]
---

# Match the Amplitude, Not the Layout: Phase-Aware Distillation from RGB Foundation Models to Infrared Detection

将RGB教师到红外学生的蒸馏分解为相位与幅度分量，低频按复数特征、高频只对齐幅度，KAIST提升2.4 mAP50。

[阅读原文](https://arxiv.org/abs/2606.11572)

## 内容

arXiv:2606.11572v2 Announce Type: replace
Abstract: Cross-modal distillation measures a single similarity per frequency band, observes that the high band is near zero, and concludes that it should be aligned loosely. That inference conflates the kind of disagreement with its degree. We decompose the agreement between a frozen RGB foundation teacher and an infrared (IR) student into two components that a scalar similarity confounds: phase, which encodes the spatial position of structure, and amplitude, which encodes its magnitude. Measured on several hundred registered pairs prior to any training, the two components diverge: for periods finer than 60 px amplitude agreement remains at 0.52, while phase coherence falls to 0.06, indistinguishable from chance. What ceases to transfer at fine scales is spatial location, not magnitude. The high band, therefore, requires a different quantity rather than a smaller weight: we supervise the low band as a complex-valued feature and the high band in amplitude alone. The cut-off is not tuned on accuracy but derived as the radius at which teacher content ceases to be linearly recoverable from the student, yielding rc=0.47. A single distilled IR backbone, reused without re-distillation, attains 64.1 mAP50 on KAIST Person (+2.4 over the DINOv2 baseline) and initializes FLIR detection (+2.1 mAP50) and MFNet segmentation (+1.85 mIoU); the same objective also improves a ResNet-50 student (+1.0 mAP50). All reported results use a DINOv2 ViT-Large teacher. Code and the distilled backbone are available at github.com/tkeval/freq\_decoupled\_kd.
