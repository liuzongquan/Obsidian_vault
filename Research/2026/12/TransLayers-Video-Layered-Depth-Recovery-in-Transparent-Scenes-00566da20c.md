---
title: "TransLayers: Video Layered Depth Recovery in Transparent Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01792"
tags: ["TransLayers", "透明场景", "分层深度"]
---

# TransLayers: Video Layered Depth Recovery in Transparent Scenes

提出透明场景视频分层深度恢复任务与TransLayers方法，并构建多层几何数据集TransLayers-Vid。

[阅读原文](https://arxiv.org/abs/2612.01792)

## 内容

arXiv:2612.01792v1 Announce Type: new
Abstract: Transparent-scene geometry requires recovering both transparent interfaces and the structures behind them. Image-based multilayer depth estimation leaves deeper geometry ambiguous and predictions unstable as viewpoints change. We define Video Layered Depth Recovery to jointly predict the depth and existence of successive surface intersections throughout a video. We introduce TransLayers-Vid, to our knowledge the first transparent-scene video dataset with synchronized multilayer geometry, intersection validity, and camera motion, constructed through an agentic generate-inspect-repair loop. We present TransLayers, a video diffusion framework whose shared-to-specific prediction backbone reuses common scene features while distinguishing transparent interfaces and the geometry behind them. Its memory reuses reliable historical features to guide deeper-surface prediction, given that a surface seen in a nearer layer can appear in a deeper layer with viewpoint changes. On complete video trajectories, TransLayers reduces REL and RMSE by 48.7% and 36.7% over SeeGroup. Across eight benchmark settings, its first-surface REL and RMSE are on average 55.3% and 47.4% lower than Depth Anything 3, demonstrating state-of-the-art multilayer accuracy and broad first-surface generalization. Code and datasets will be made publicly available.
