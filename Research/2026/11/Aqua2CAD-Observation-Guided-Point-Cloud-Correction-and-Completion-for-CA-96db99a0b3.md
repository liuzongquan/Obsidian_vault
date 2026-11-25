---
title: "Aqua2CAD : Observation-Guided Point Cloud Correction and Completion for CAD Reconstruction from Underwater Stereo Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32835"
tags: ["Aqua2CAD", "水下CAD", "点云补全"]
---

# Aqua2CAD : Observation-Guided Point Cloud Correction and Completion for CAD Reconstruction from Underwater Stereo Images

提出Aqua2CAD利用多视角观测校正和补全水下点云，以重建可编辑CAD模型。

[阅读原文](https://arxiv.org/abs/2611.32835)

## 内容

arXiv:2611.32835v1 Announce Type: new
Abstract: Recovering editable computer-aided design (CAD) models from underwater stereo images requires accurate and complete geometry, yet stereo reconstruction produces displaced points and missing regions. The original views retain cross-view disagreement and ray evidence lost during point-cloud fusion. Aqua2CAD exploits this evidence in two stages: view-conditioned correction and quality filtering establish reliable geometric support, while multi-view observations condition a learned shape prior to infer missing surfaces in the original metric frame. The recovered points support surface fitting and solid assembly with manually revised face groups. On an OceanSim-based synthetic benchmark, Aqua2CAD reduces point-cloud Chamfer distance by 60% relative to the stereo reconstruction. Compared with a matched point-only completion backbone, it improves missing-region recovery at 5,mm from 16.27% to 24.16%. With a shared CAD backend, exterior acceptance increases from 6/19 to 14/19. Qualitative results on selected real underwater captures demonstrate recovery of the main structures of six 3D-printed objects.
