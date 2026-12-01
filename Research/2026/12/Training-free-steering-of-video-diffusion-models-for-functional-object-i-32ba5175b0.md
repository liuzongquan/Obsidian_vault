---
title: "Training-free steering of video diffusion models for functional object interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41195"
tags: ["Steer2Flow", "视频扩散", "物体交互"]
---

# Training-free steering of video diffusion models for functional object interaction

提出Steer2Flow，免训练引导视频扩散模型，使指定物体按空间参考产生功能交互运动。

[阅读原文](https://arxiv.org/abs/2611.41195)

## 内容

arXiv:2611.41195v1 Announce Type: new
Abstract: Video diffusion models (VDMs) can turn an image and a task description into a video whose 3D object flow can be converted into robot actions for functional interaction. Yet when a spatial reference identifies the target among distractors, e.g. "open the middle drawer of the cabinet", they often move the wrong object or several at once. We observe that a small set of attention heads, which we call motion heads, reveals early in the denoising process whether and in which direction the target will move. We build on this in Steer2Flow, a training-free method that steers a VDM by first segmenting candidate instances and selecting the target with Set-of-Mark prompting. It then probes the motion heads after 15% of denoising and restarts from new noise if the target shows no coherent motion. Lastly, a latent lock freezes the scene to the starting image and lets only the target move along the probed direction. On FunFlow, a benchmark we built with 178 spatial interactions in 63 indoor SceneFun3D scenes and ground-truth 3D object flows, Steer2Flow raises the whole-image object flow F1 score of HunyuanVideo over Dream2Flow from 13.4 to 27.3, above the 21.7 of the proprietary Omni-Flash, and comes within 2.6 points of it within the target mask.
