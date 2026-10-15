---
title: "VGM-VS: Rethinking Visual Geometry Model for High-Precision Visual Servoing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.28312"
tags: ["VGM-VS", "视觉伺服", "视觉几何模型"]
---

# VGM-VS: Rethinking Visual Geometry Model for High-Precision Visual Servoing

论文提出VGM-VS，基于预训练前馈视觉几何模型估计相对位姿并用于闭环视觉伺服，在USB-C和RAM插拔任务达到亚毫米精度。

[阅读原文](https://arxiv.org/abs/2609.28312)

## 内容

arXiv:2609.28312v2 Announce Type: replace-cross
Abstract: We present VGM-VS, a visual servoing method built on a pretrained feed-forward visual geometry model. Given the current view and a reference image captured at the target configuration, we estimate the relative camera pose with a visual geometry model and apply it iteratively as the pose increment of a closed-loop pose-based visual servoing (PBVS) scheme. The geometry-aware representation acquired from large-scale pretraining keeps this estimate reliable when the target is occluded, weakly textured, or covers only a small part of the image. However, the scale ambiguity inherent to these models leaves the predicted translation defined up to an unknown scale, while the pose increment must be metric for robot control. We close this gap with a scene-specific metric adaptation: the robot autonomously records image--pose pairs along a predefined motion starting from the target pose, and we fine-tune the camera head on these data, jointly learning the hand--eye transform and thus removing the need for a dedicated calibration process. We evaluate our method on three real-world assembly tasks with demanding tolerances: USB-C cable picking, cable insertion, and RAM insertion. Running in real time at 30Hz, VGM-VS converges to submillimeter terminal accuracy on the cable tasks, and reaches success rates of 90--100\% when the target is moved during servoing. It converges in all trials under initial displacements of up to 30cm from the reference pose and with 50\% of the target object occluded, outperforming the compared visual servoing baselines.
