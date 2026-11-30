---
title: "Evolve in Panorama, Render in View: Panoramic World State Evolution for Video World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22733"
tags: ["PanoEvo", "全景世界模型", "视角渲染"]
---

# Evolve in Panorama, Render in View: Panoramic World State Evolution for Video World Models

提出在全景潜空间演化世界状态、再以透视渲染器出图，在WRBench与STEVO-Bench取得最佳成绩。

[阅读原文](https://arxiv.org/abs/2611.22733)

## 内容

arXiv:2611.22733v2 Announce Type: replace
Abstract: Video world models should maintain a world that keeps evolving as the viewpoint changes. Yet when the camera turns away and returns, current models often freeze the unobserved scene, lose objects, or change their appearance, because content outside the view has no representation that keeps changing. We present PanoEvo, which uses a Panoramic Evolver to evolve the world state in the latent space of a panoramic video diffusion model, where every viewing direction is present at every time step, so the scene evolves whether or not it is observed. Existing panoramic video models are not trained to evolve a scene from a single image or the objects within it, so we build PanoEvo-Data, an event-centric dataset from real 360{\deg} videos, and train the Panoramic Evolver coarse-to-fine as an image-to-panoramic-video model. Since each view covers only a small part of the low-resolution panorama, directly projected views are blurry and often show low-quality details or structural errors. A Perspective Renderer, built on a perspective video diffusion model, reads this state via latent-space projection and direction-restricted cross-attention to render sharp, high-quality views. PanoEvo achieves the best overall score among 23 publicly evaluated models on WRBench and the highest total score on STEVO-Bench. Code, models, and data will be released.
