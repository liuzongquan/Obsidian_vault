---
title: "Beyond the Training Cameras: Coverage-Controlled Probes of Viewing Direction in Frozen Vision Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19642"
tags: ["视角方向", "冻结视觉模型", "隐藏表征"]
---

# Beyond the Training Cameras: Coverage-Controlled Probes of Viewing Direction in Frozen Vision Models

研究冻结视觉模型隐藏特征是否编码相机相对视角，发现八模型中存在共享二维平面表征。

[阅读原文](https://arxiv.org/abs/2611.19642)

## 内容

arXiv:2611.19642v1 Announce Type: new
Abstract: Vision models are trained on 2D images of a 3D world. Do their hidden features encode the direction from which the camera views a scene, and if so, in what form? We study the relative viewing direction $\alpha$ of two objects in rendered scenes where both object centres stay at fixed pixels while the camera moves, so that perspective, shading and shadows change but the projected layout does not. In eight pretrained models, from diffusion models to self-supervised and image-text encoders, $\alpha$ is encoded in a strikingly simple form: a single two-dimensional plane in the hidden space, shared across scenes, in which the difference between the two objects' features traces $(\cos\alpha, \sin\alpha)$. The plane keeps its orientation when lighting, colours, floors and object shapes change. This encoding is more than a summary of a few visible measurements: readouts fitted on one set of camera paths stay accurate at camera positions outside their range in seven of the eight models, whereas decoders of the measured object and shadow geometry, equally accurate within that range, fail there. In the diffusion transformer PixArt-$\alpha$, the plane forms abruptly at a single block and carries direction information to later blocks, yet editing it changes the objects rather than the generated viewpoint. We also examine how this encoding carries over to scanned real objects.
