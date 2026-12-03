---
title: "Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02676"
tags: ["物理对抗补丁", "驾驶感知", "多任务攻击"]
---

# Investigating the Robustness of Multi-Model Driving Perception to a Joint Physical Patch

论文展示单一可打印路面对抗补丁可同时干扰光流、单目深度与语义分割三类感知模型，并搭建实车演示系统。

[阅读原文](https://arxiv.org/abs/2612.02676)

## 内容

arXiv:2612.02676v1 Announce Type: new
Abstract: Camera-based autonomous systems rely on dense perception models that jointly estimate motion, geometry, and semantics from video. This demo presents a live physical adversarial-patch system showing that a single printed road artifact can simultaneously disrupt optical flow, monocular depth estimation, and semantic segmentation. The patch is optimized in the latent space of a diffusion model, encouraging a visually plausible and printable appearance while preserving cross-task adversarial effect. In the demonstration, a camera-equipped robot car drives through a miniature road scene and streams video to a GPU server running RAFT, Depth-Anything-v2, and PSPNet. Attendees observe the RGB input together with the three model outputs in real time, revealing synchronized perception failures as the patch enters view. The demo highlights the need to evaluate physical adversarial robustness at the level of multi-task perception pipelines rather than isolated models.
