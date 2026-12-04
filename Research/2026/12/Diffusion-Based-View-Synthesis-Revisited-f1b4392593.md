---
title: "Diffusion-Based View Synthesis Revisited"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06207"
tags: ["ViewNeXt", "新视角合成", "相机控制"]
---

# Diffusion-Based View Synthesis Revisited

提出ViewNeXt，保留冻结视频扩散主干并只训练相机条件路由，统一稀疏视图与连续轨迹合成，训练仅需650 GPU小时即达领先感知质量。

[阅读原文](https://arxiv.org/abs/2612.06207)

## 内容

arXiv:2612.06207v1 Announce Type: new
Abstract: Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.
