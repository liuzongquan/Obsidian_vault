---
title: "RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02450"
tags: ["RoCoCo", "双人交互", "视频3D动作"]
---

# RoCoCo: Role-Controllable Co-Generation of Video and 3D Motion for Two-Person Interactions

提出RoCoCo，从图像与分工指令联合生成双人交互的视频与3D动作，并通过接触物理后训练提升真实感。

[阅读原文](https://arxiv.org/abs/2612.02450)

## 内容

arXiv:2612.02450v1 Announce Type: new
Abstract: Animation of human characters and control of humanoid robots both require generative models of interaction. Generated interactions should adhere to input instructions, scene context, social norms and physical plausibility. While recent work has made great progress in human motion generation, generation of interactions remains agnostic to scene context and person-specific instructions. To address this problem, we introduce RoCoCo, a model that jointly generates video and 3D motion for two interacting humans from an image and a caption. Individual prompts specify which human performs each action, while joint processing allows both motions and the video to inform each other. We further improve physical plausibility through post-training based on body contacts and penetration, and reduce motion jitter through smoothing during denoising. Experiments on Inter-X and unseen interactions show improved text alignment and motion quality over motion-only methods and two-stage baselines. Our approach also improves video consistency over the base video model and assigns actions to the intended humans more reliably. We will release code and models.
