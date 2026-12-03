---
title: "Contact-WAM: Unifying Geometry and Touch in World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01086"
tags: ["Contact-WAM", "视觉触觉", "世界动作模型"]
---

# Contact-WAM: Unifying Geometry and Touch in World Action Models

论文提出 105 亿参数 Contact-WAM，联合预测外观、几何、语义与触觉，USB 插接成功率达 90%。

[阅读原文](https://arxiv.org/abs/2612.01086)

## 内容

arXiv:2612.01086v2 Announce Type: replace-cross
Abstract: World action models learn how the world responds to a robot's motion by generating future observations together with actions. Most of them, however, predict only future camera images, while contact-rich manipulation also depends on the 3D geometry needed to align parts and on contact that only touch reveals. We present Contact-WAM, a 10.5B-parameter unified world action model that jointly predicts the future appearance, 3D geometry, semantic features and touch of a scene together with actions. To give touch its own capacity, a tactile expert is connected to a shared transformer through a Mixture of Transformers, and touch remains an optional input. To train it at scale, we curate visuotactile demonstrations from open-source datasets through our filtering pipeline, mid-train Contact-WAM on 1,354 hours of multi-embodiment data, and continue training it on contact-rich data with diverse tactile sensors. To reduce the latency of generating actions, Contact-WAM is trained with an ODE decoder that generates each action chunk in a single forward pass, 4.3x faster than few-step flow decoding. With a single checkpoint for all tasks, Contact-WAM reaches 90.3% on UniVTAC and 77.1% on OpenViTac, outperforming prior methods that train a separate policy for each task. On UniVTAC, the ODE decoder also raises success over flow decoding of the same model from 82.2% to 90.3%. In the real world, Contact-WAM succeeds in 90% of USB and 80% of Ethernet insertions against 23% and 13% for $\pi\_{0.5}$, and removing touch lowers its success to 30% and 27%.
