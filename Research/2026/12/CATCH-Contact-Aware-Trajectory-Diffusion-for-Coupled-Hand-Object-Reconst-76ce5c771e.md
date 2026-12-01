---
title: "CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40662"
tags: ["CATCH", "手物重建", "扩散先验"]
---

# CATCH: Contact-Aware Trajectory Diffusion for Coupled Hand-Object Reconstruction from Egocentric Video

提出CATCH，用扩散先验从第一视角视频联合重建双手与物体轨迹，HOT3D位姿达SOTA。

[阅读原文](https://arxiv.org/abs/2611.40662)

## 内容

arXiv:2611.40662v1 Announce Type: new
Abstract: Reconstructing how two hands and a manipulated object move together in 3D is central to understanding hand-object interaction (HOI) and to transferring human manipulation to robots. For robots learning from human videos, the object trajectory is particularly important. While hand estimators already perform well, the object is often occluded by the hands and remains hard to track. Single-frame methods lose consistency when chained over a video. Generative trajectory priors keep the interaction plausible over time, but rely on separate object pose estimators or external contact labels to locate the object. These estimators ignore how hands and objects move together and often fail under such occlusion. We propose CATCH, a diffusion prior that locates the object in egocentric video without an object pose estimator, given the object template, camera trajectory and visible masks. Conditioned on frozen 3D geometry and appearance features from visual foundation models, CATCH refines an off-the-shelf hand track while jointly generating the 6-DoF object trajectory and per-hand contact. A short refinement guided by the sampled contact then aligns this initial estimate with the masks, without an external contact model. CATCH achieves state-of-the-art object pose accuracy on HOT3D while improving its input hand track, and transfers to H2O without fine-tuning. We further demonstrate that its object trajectories more than double the success rate of physics-based robot retargeting over a dedicated object pose estimator. Project page: https://dinnno.github.io/catch
