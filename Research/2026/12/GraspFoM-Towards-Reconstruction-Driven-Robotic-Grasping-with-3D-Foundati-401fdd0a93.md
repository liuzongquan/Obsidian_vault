---
title: "GraspFoM: Towards Reconstruction-Driven Robotic Grasping with 3D Foundation Priors"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08440"
tags: ["GraspFoM", "3D基础先验", "机器人抓取"]
---

# GraspFoM: Towards Reconstruction-Driven Robotic Grasping with 3D Foundation Priors

提出GraspFoM，将3D基础先验适配为共享物体潜表征，联合预测抓取位姿并重建高质量网格与3D高斯。

[阅读原文](https://arxiv.org/abs/2606.08440)

## 内容

arXiv:2606.08440v2 Announce Type: replace-cross
Abstract: Robotic grasping is a fundamental capability in robotic manipulation. Single-view RGB-D observations provide incomplete object geometry, making reliable grasp prediction depend on both visible contact cues and global shape context. Existing geometry-aware grasping methods recognize the value of reconstruction, but they typically treat geometry as an intermediate prediction rather than a reusable object prior for grasping. We present GraspFoM, a unified framework that adapts 3D foundation priors into a shared object latent for reconstruction and grasp prediction. An anchor-conditioned pose diffuser generates continuous grasp poses through truncated denoising. A reconstruction-aware point scorer grounds grasp selection in object geometry, while a residual updater refines the shared latent through grasp supervision. GraspFoM jointly predicts grasp poses and reconstructs high-fidelity 3D assets as meshes and 3D Gaussian representations. Experiments demonstrate state-of-the-art grasp prediction and reconstruction on GraspNet-1B, superior zero-shot ACRONYM transfer from single-view observations, and higher execution success in FetchBench and Astribot tasks, with additional grasping demonstrations on AgileX. Input-perturbation tests further show that latent refinement improves reconstruction under incomplete observations. Notably, these improvements require only a lightweight trainable grasp head. ```
