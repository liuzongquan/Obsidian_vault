---
title: "ProSG: Learning Progressive Structural Guidance for 3D Human Pose Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08806"
tags: ["ProSG", "3D人体姿态", "结构引导"]
---

# ProSG: Learning Progressive Structural Guidance for 3D Human Pose Estimation

提出渐进结构引导框架ProSG，聚合并重组中间姿态表示，在Human3.6M与MPI-INF-3DHP上达SOTA。

[阅读原文](https://arxiv.org/abs/2605.08806)

## 内容

arXiv:2605.08806v3 Announce Type: replace
Abstract: For 3D human pose estimation from detected 2D joint locations, depth ambiguity remains a fundamental challenge. Even when two connected joints are accurately localized in the image, their relative depth along the camera axis can remain uncertain. Existing methods progressively refine pose representations through successive stages, with early stages emphasizing local 2D skeletal geometry and joint relationships and deeper stages developing increasingly depth-related representations. However, early-stage structural cues remain overlooked despite their importance for subsequent 3D inference. Our findings reveal that reusing such information provides complementary geometric guidance, particularly improving joint position estimation along the camera-space depth axis. We propose ProSG, a progressive structural guidance framework that preserves and aggregates intermediate pose representations from preceding stages to guide subsequent 3D pose refinement. Specifically, Structure Guided Accumulation (SGA) maintains a pool of these representations and adaptively retrieves relevant information for each joint and frame, enabling deeper stages to revisit early structural cues. Structural Context Reorganization (SCR) further reorganizes intermediate representations before they enter the representation pool, using compact structural contextual tokens to facilitate the effective integration of structural information across stages. Extensive experiments on Human3.6M and MPI-INF-3DHP demonstrate the effectiveness of ProSG, achieving state-of-the-art performance.
