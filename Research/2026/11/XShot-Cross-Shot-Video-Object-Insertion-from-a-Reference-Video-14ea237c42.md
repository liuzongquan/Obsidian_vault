---
title: "XShot: Cross-Shot Video Object Insertion from a Reference Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28942"
tags: ["XShot", "跨镜头视频插入", "对极几何"]
---

# XShot: Cross-Shot Video Object Insertion from a Reference Video

提出XShot，从另一镜头参考视频读取物体外观与位置，用几何感知跨镜头注意力实现无掩码的跨镜头物体插入。

[阅读原文](https://arxiv.org/abs/2611.28942)

## 内容

arXiv:2611.28942v1 Announce Type: new
Abstract: We present XShot, a framework for cross-shot video object insertion, which adds objects to a shot by watching another shot of the same scene. Video productions show a scene through many shots, and objects added to one shot must appear consistently in the others. Most video editors take the appearance of new objects from reference images and their location from a text prompt, a mask or an edited keyframe, leaving this consistency to the user. XShot reads both from a reference video of another shot, which need not be aligned with the target, and needs no mask, box or camera pose. We build on a video Diffusion Transformer and formulate the task as in-context generation over the reference video, a few images of the objects and the target video. A geometry-aware cross-shot attention estimates the epipolar geometry between the two shots from the model's own correspondences and uses it to guide where the target reads the reference and the exemplars. We train XShot with an erase-and-restore data engine: objects are erased from one shot of a film or a multi-camera recording and restored from another shot of the scene. Experiments show that XShot places objects more accurately and renders them more faithfully than open-source and commercial video editors, while leaving the rest of the shot intact.
