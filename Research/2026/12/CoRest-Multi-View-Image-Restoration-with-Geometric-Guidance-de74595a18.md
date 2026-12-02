---
title: "CoRest: Multi-View Image Restoration with Geometric Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02445"
tags: ["CoRest", "多视图修复", "几何引导"]
---

# CoRest: Multi-View Image Restoration with Geometric Guidance

提出CoRest，借用同场景清晰视图作为参考并做几何关联，恢复退化图像且提升深度一致性。

[阅读原文](https://arxiv.org/abs/2612.02445)

## 内容

arXiv:2612.02445v1 Announce Type: new
Abstract: Multi-view image collections often contain both sharp and degraded observations of the same scene. Restoring each image independently overlooks details visible in other views, while generative restoration may introduce plausible content that does not match the scene. Using complementary views is challenging because viewpoint changes, partial overlap, and varying image quality make useful reference content difficult to associate with the target. We propose CoRest, a reference-conditioned restoration method that adapts a pretrained video generative model to recover degraded images using same-scene observations. During training, a frozen VGGT encoder associates target and reference regions. We use these associations to retrieve appearance features from the restoration model's conditioning pathway, providing geometric guidance. At inference, CoRest restores targets using reference conditioning, without running VGGT. Restored views become references for subsequent targets, allowing the method to progressively update the available scene evidence. Experiments on DL3DV, ScanNet++, and ETH3D demonstrate strong perceptual restoration, and the restored images also improve consistency with depth predictions from clean images and increase feature-matching support, showing their utility beyond visual appearance. Project page: https://liagm.github.io/CoRest/
