---
title: "PanDWM: Panoramic 4D Driving World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19857"
tags: ["PanDWM", "全景世界模型", "4D生成"]
---

# PanDWM: Panoramic 4D Driving World Models

PanDWM将六路相机拼成360度全景带，用因果学生生成与4D高斯提升驾驶世界模型效率。

[阅读原文](https://arxiv.org/abs/2611.19857)

## 内容

arXiv:2611.19857v1 Announce Type: new
Abstract: Driving world models usually generate videos from six pinhole cameras with separate optical centres and small overlaps, and must learn to keep these views consistent. We present PanDWM, which stitches them into one $360^\circ$ panoramic band. Camera boundaries then fall inside one image, so keeping the views consistent means keeping the image continuous, and each pixel still records its camera ray. Conditioned on layouts, a causal student generates the band window by window in four steps; it is distilled from a causal teacher and trained on its own rollouts. A feed-forward decoder lifts each frame along these rays into 3D Gaussians, and static Gaussians from neighbouring frames complete them into 4D scenes. On nuScenes, scored in one stitched $360^\circ$ view, PanDWM has lower FID and FVD than the multi-camera baselines at $8$-$46\times$ their speed, and keeps its 50-step teacher's FID while lowering FVD by 22-25%.
