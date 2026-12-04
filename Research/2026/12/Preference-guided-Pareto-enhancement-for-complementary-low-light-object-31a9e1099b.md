---
title: "Preference-guided Pareto enhancement for complementary low-light object detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06155"
tags: ["帕累托增强", "低光检测", "多目标优化"]
---

# Preference-guided Pareto enhancement for complementary low-light object detection

提出检测器感知多目标框架，用偏好引导帕累托探索生成多幅互补增强图像，在ExDark、DarkFace、LLVIP上提升融合YOLO11n检测mAP。

[阅读原文](https://arxiv.org/abs/2612.06155)

## 内容

arXiv:2612.06155v1 Announce Type: new
Abstract: Low-light image enhancement usually produces single enhanced images, although different enhancement trade-offs may preserve complementary object information. We propose a detector-aware multiobjective framework that formulates a lightweight zero-reference light- and contrast-enhancement (LE-CE) network as a six-objective problem and uses preference-guided Pareto exploration to generate multiple representations of the same low-light image. Rather than combining the objectives through fixed scalarization and varying only the target exposure, as in the matched multi-exposure baseline, our framework retains the objectives separately and varies their prioritization while preserving detection as a common objective across representations. We additionally introduce a validation-guided procedure for selecting a compact, dataset-specific subset of the Pareto representations. Experiments on ExDark, DarkFace, and LLVIP show that the Pareto family achieves higher beyond-Raw and family-exclusive object recovery than the Exposure family and produces higher fused YOLO11n $\mathrm{mAP}\_{50}$ and $\mathrm{mAP}\_{50:95}$, while evaluation with RT-DETR-L further shows that the representations retain utility beyond the detector architecture used to guide enhancement. Although improvements over Raw-only detection are dataset-dependent, the results demonstrate that preference-directed multiobjective enhancement provides complementary object information for low-light object detection.
