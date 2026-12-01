---
title: "Anchor the Man, Move the Camera"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41760"
tags: ["AnchorMan", "相机控制", "视频生成"]
---

# Anchor the Man, Move the Camera

以人体为几何锚点做相机控制视频生成，在相机、主体与画质联合成功率上最优。

[阅读原文](https://arxiv.org/abs/2611.41760)

## 内容

arXiv:2611.41760v1 Announce Type: new
Abstract: Existing camera-controlled video generation methods often fail when a person is the main subject. Due to the ambiguous implicit camera representation or inaccurate explicit geometry estimation, the generated video often displays incoherent camera changes between the
human and the background, as well as distorted human structure or motion. We introduce AnchorMan, a video-to-video method that uses the human body as a geometric anchor for camera control. Given a source video and a target camera trajectory, we reconstruct a body mesh
from the first frame and render it along the estimated source trajectory and the requested target trajectory. The paired renderings specify the viewpoint change relative to the subject, independent of the unknown scene scale, and supply body geometry for sides the
source never shows. Replacing the fixed mesh with a sequence of posed meshes extends the same condition to motion control. We train a bidirectional model on synthetic renderings and real captures, and distill a causal variant that accepts updated camera commands as it
generates successive chunks. On an extensive camera-control benchmark, AnchorMan achieves the highest joint success rate across camera, subject, and image-quality checks and the lowest body-orientation error on orbit trajectories. We plan to release the model weights
and source code. Project page: https://kytttt.github.io/AnchorMan/
