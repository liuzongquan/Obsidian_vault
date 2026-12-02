---
title: "Fire-Bust3r: Learning to Reconstruct and Resimulate Fire from a Single Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01843"
tags: ["Fire-Bust3r", "3D火焰重建", "可微渲染"]
---

# Fire-Bust3r: Learning to Reconstruct and Resimulate Fire from a Single Video

提出Fire-Bust3r，从单段真实火焰视频恢复可编辑的3D火焰场并支持重仿真。

[阅读原文](https://arxiv.org/abs/2612.01843)

## 内容

arXiv:2612.01843v1 Announce Type: new
Abstract: We present Fire-Bust3r, a method that recovers an editable 3D fire from a single video of a real fire. It outputs the fields of a production fire solver (flame, temperature, smoke density, velocity and source region), so the fire can be rendered from novel viewpoints, edited and simulated further. No previous method recovers such a solver state from a single video: single-view methods reconstruct smoke and accurate fire capture so far required several calibrated cameras. Reconstructing fire in 3D is severely underconstrained, because flames are emissive, translucent and turbulent. A single image leaves their depth unobserved. We learn the missing depth from the solver's output fields themselves. We simulated 400 fires (100,000 states) and train a generative model on their compressed fields. Conditioned on image features lifted along the camera rays, it generates the full 3D state of the fire, including the depth that the camera never saw. At test time, a fire-specific differentiable renderer guides the sampler towards the input view while the learned prior fills in the unseen depth. In an inverse simulation step, we drag the flame back along the predicted velocity into the source region to improve the predicted source. We then estimate the solver parameters from the video's motion and shape. Fire-Bust3r outperforms single-view smoke reconstruction and image-to-3D baselines and it resimulates fires from stock footage. The result is either the 3D fields of every frame or a full simulation that is ready to be used and edited.
