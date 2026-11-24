---
title: "PINE: Point, Instance and Normal Estimation in One-Step Diffusion Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29389"
tags: ["PINE", "单步扩散", "点图估计"]
---

# PINE: Point, Instance and Normal Estimation in One-Step Diffusion Model

提出PINE单步Omni扩散Transformer一次前向同时预测点图、法线与实例图，几何仅用13.9万合成图训练，比MoGe-3+SAM快5.7倍。

[阅读原文](https://arxiv.org/abs/2611.29389)

## 内容

arXiv:2611.29389v1 Announce Type: new
Abstract: Understanding a scene requires both geometry and semantics: geometry recovers its spatial structure, and semantics separates it into objects. Current models obtain the two from separate networks or separate passes. We present PINE, a one-step Omni Diffusion Transformer that predicts the point map, the surface normals, and the instance map of an image in one forward pass. PINE treats each map as a token stream, and a stream mask decides which streams interact. A camera-aware ray encoding positions every token by its camera ray rather than its pixel. Grounding attention adds the affinity of pretrained DINOv3 features to the attention logits. Trained on only 139K synthetic images for geometry, PINE achieves state-of-the-art point maps whether or not intrinsics are given and the best average rank on surface normals. It also exceeds SAM on large objects with less than 1 percent of its training images, and it predicts all three maps 5.7x faster than MoGe-3 with SAM.
