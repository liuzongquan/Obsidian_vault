---
title: "CamCanvas: Absolute Camera Placement in Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36476"
tags: ["CamCanvas", "视频世界模型", "相机定位"]
---

# CamCanvas: Absolute Camera Placement in Video World Models

CamCanvas把已生成世界存为全景与点云画布，实现视频世界模型中绝对相机放置和重访一致性。

[阅读原文](https://arxiv.org/abs/2611.36476)

## 内容

arXiv:2611.36476v1 Announce Type: new
Abstract: Interactive video world models generate a world chunk by chunk as camera commands arrive. A command should place the camera at the requested pose at once, and a revisited place should look as it did. Current models meet neither requirement: they follow small camera steps but execute only a fraction of a large jump, and a camera commanded back to a place visited long ago shows a different view. We trace this failure to relative pose encodings and a finite attention window, and show that such a generator cannot recover a first visit that has left the window. Our key insight is that returning to a visited pose is a matter of retrieving content rather than executing a motion. We present CamCanvas, which stores the model's own generated world outside the attention window, as a panorama under rotation and a point cloud under translation, keeping the first observation of each location. For every chunk, it renders this canvas at the commanded pose and supplies the view as a noise-free condition bound to each frame. To evaluate this capability, we introduce the return test, which commands the camera away and back and measures, from the frames alone, the viewing-angle difference between the return and the model's own first visit. CamCanvas raises the return AUC from 0 to 94.7 on $90^\circ$ jump returns, from 0.5 to 96.2 on real video, and from 0 to 96.3 in real indoor scenes, and transfers to SANA-WM, a world model with a different architecture.
