---
title: "3DTexMOR: 3D Gaussian Multi-Object Removal via Texture-Space Inpainting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11198"
tags: ["3DTexMOR", "3DGS", "物体移除"]
---

# 3DTexMOR: 3D Gaussian Multi-Object Removal via Texture-Space Inpainting

3DTexMOR在统一纹理空间补全多视角缺失区域，监督3D高斯场景完成多物体移除。

[阅读原文](https://arxiv.org/abs/2610.11198)

## 内容

arXiv:2610.11198v2 Announce Type: replace
Abstract: 3D object removal aims to remove target objects from reconstructed scenes and recover the geometry and appearance of occluded regions. Existing methods based on Neural Radiance Fields (NeRF) or 3D Gaussian Splatting (3DGS) typically inpaint 2D views to supervise 3D scene completion. In complex multi-object scenes, each view provides limited context, leading to inpainting artifacts. Inconsistencies across inpainted views can also produce conflicting supervision and blurry reconstructions. We propose 3D Gaussian Multi-Object Removal via Texture-Space Inpainting (3DTexMOR). Our method aggregates complementary observations from multiple views into a unified texture space, inpaints the missing regions, and reprojects the completed maps into camera views to supervise 3D Gaussian scene completion. To handle view-dependent reflections on glossy surfaces, we decompose appearance and aggregate view-independent intrinsic attributes. We further regularize Gaussian completion to encourage plausible geometry in the recovered regions. 3DTexMOR achieves state-of-the-art performance on multi-object removal. On the Syn-Diffuse dataset, it improves full-image PSNR by 6.27 dB and reduces LPIPS by 58.6% relative to the strongest baseline.
