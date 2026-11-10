---
title: "SierpinskiCam: Camera-Controlled Video Retaking with Sierpinski Triangle Pattern Cues"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.17310"
tags: ["SierpinskiCam", "视频重拍", "相机控制"]
---

# SierpinskiCam: Camera-Controlled Video Retaking with Sierpinski Triangle Pattern Cues

提出SierpinskiCam，用Sierpinski圆顶纹理线索增强视频重拍的相机控制。

[阅读原文](https://arxiv.org/abs/2606.17310)

## 内容

arXiv:2606.17310v2 Announce Type: replace
Abstract: Generating novel renderings of a scene along user-defined camera trajectories from a single monocular video, dubbed video retaking, is a compelling but difficult problem in content creation and visual effects. Existing geometry-guided approaches reconstruct a 4D representation from the source video and render it along the target trajectory to condition video diffusion models. However, this guidance degrades as the target camera departs from the source trajectory, leaving newly revealed regions sparse or entirely missing. We propose SierpinskiCam, which addresses this limitation by augmenting geometry-based guidance with Sierpinski dome texture cues that contains rich trackable features even under large viewpoint changes. We further introduce a reference video conditioning mechanism that appends source-video tokens to the target-token sequence and separates the two streams with negative RoPE indices, enabling appearance grounding without architectural modification or per-video adaptation. Extensive experiments show that SierpinskiCam achieves significant gains in camera controllability, geometric consistency, and video quality across diverse and challenging retaking scenarios. Project page: https://hyelinnam.github.io/SierpinskiCam/.
