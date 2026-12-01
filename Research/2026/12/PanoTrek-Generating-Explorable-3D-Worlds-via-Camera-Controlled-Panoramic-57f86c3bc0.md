---
title: "PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39370"
tags: ["PanoTrek", "全景视频", "3D世界生成"]
---

# PanoTrek: Generating Explorable 3D Worlds via Camera-Controlled Panoramic Video

提出PanoTrek生成相机可控全景视频作为多视图观测，结合3DCache重建可探索3D高斯场景，提升渲染质量。

[阅读原文](https://arxiv.org/abs/2611.39370)

## 内容

arXiv:2611.39370v1 Announce Type: new
Abstract: Creating high-fidelity, explorable 3D worlds from a single panorama offers a promising route to immersive content creation. However, a panorama captures the scene from one position, while reconstruction requires detailed, camera-aligned, geometrically consistent views of unobserved regions. Learning to generate such views is constrained by the scarcity of high-resolution, high-quality panoramic videos spanning diverse scenes. We present PanoTrek, a framework that generates panoramic videos as multi-view observations for explicit 3D reconstruction. We construct PanoTraj, a rendered panoramic video dataset spanning indoor and outdoor environments, with calibrated camera trajectories and resolutions up to $2880 \times 1440$. Using these data, our two-stage training adapts pretrained video priors to panoramic video generation, then learns camera control from coarse geometric renderings and their confidence maps. To maintain consistency across video chunks, 3DCache retains and reprojects previously generated scene content to guide subsequent synthesis. The generated observations and prescribed camera poses are then used to reconstruct a 3D Gaussian scene for novel-view rendering. Experiments demonstrate state-of-the-art panoramic video fidelity and camera controllability, with reconstructed scenes exhibiting substantially higher rendering quality than those of competing methods.
