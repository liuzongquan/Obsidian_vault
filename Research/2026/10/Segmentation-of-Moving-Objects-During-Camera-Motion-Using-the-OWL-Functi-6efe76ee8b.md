---
title: "Segmentation of Moving Objects During Camera Motion Using the OWL Function"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33789"
tags: ["OWL函数", "运动分割", "多刚体"]
---

# Segmentation of Moving Objects During Camera Motion Using the OWL Function

基于OWL感知函数解析推导各点相对平移方向并聚类，分割相机运动下多个独立运动刚体，无需训练数据。

[阅读原文](https://arxiv.org/abs/2610.33789)

## 内容

arXiv:2610.33789v1 Announce Type: new
Abstract: We present a principled, analytical framework for segmenting multiple independently moving rigid objects during single camera motion, built directly upon the OWL perception function. OWL encodes two fundamental visual motion cues, perceived looming $L$ and perceived rotation $\omega$, into a single closed-form representation of relative 3D structure. A key consequence of this structure is that the unit direction of relative translation $\hat{t}$ is analytically recoverable per image point from $L$ and $\omega$ alone. All points belonging to a non-rotating rigid body share the same $\hat{t}$, whereas points on different rigid bodies generally yield distinct values. This furnishes a natural segmentation criterion: clustering per-point $\hat{t}$ estimates partitions the visible scene into independently moving rigid bodies. Building on the 2D complex form of OWL, we derive the framework in 3D using quaternions, for a single moving camera. The approach is parallel, camera rotation-invariant, and requires no training data, no depth information, and no semantic priors.
