---
title: "Seeing vs. Knowing: Counterfactual Supervision and Correction for 3D-Aware Object Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29542"
tags: ["3D对象编辑", "反事实监督", "图像编辑"]
---

# Seeing vs. Knowing: Counterfactual Supervision and Correction for 3D-Aware Object Editing

论文提出反事实状态监督与对称校正，让图像编辑器在旋转等操作中兼顾未见内容与原始外观。

[阅读原文](https://arxiv.org/abs/2611.29542)

## 内容

arXiv:2611.29542v2 Announce Type: replace-cross
Abstract: Rotating, translating, or rescaling an object in a photograph requires revealing unseen surfaces, preserving visible appearance, and updating shadows and reflections. Reconstructed 3D assets, rendered at the target pose as a 3D state, provide explicit geometric guidance, but their imperfect textures may conflict with the photograph, while standard paired training does not explicitly teach the editor which source to trust. To address this, we propose counterfactual state supervision, which constructs controlled photo--state conflicts through hidden-surface repainting, hidden geometry with re-rendered shadows and reflections, and visible-surface texture replacement. This teaches the editor to follow the 3D state for unseen content while preserving photograph-visible appearance. However, learning this distinction does not ensure that it is maintained during sampling. We therefore introduce symmetric counterfactual correction, which uses state-side and photo-side twins, which share the photograph and the state respectively, to construct directed latent perturbations toward condition-inconsistent targets and train recovery toward the target specified by the current condition. Both strategies operate only during training, requiring no architectural changes or additional inference steps. Experiments on OBJect and SpatialEdit-Bench demonstrate strong spatial editing performance and content preservation, while controlled ablations show improved source selection and sustained responsiveness to conditioning during sampling.
