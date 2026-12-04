---
title: "ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06315"
tags: ["ControlEarth", "4K遥感生成", "可控生成"]
---

# ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation

提出可控4K对地观测图像生成框架ControlEarth，用内存高效区域混合注意力，构建161,012张4K语义配对数据集，12项指标中10项最优。

[阅读原文](https://arxiv.org/abs/2612.06315)

## 内容

arXiv:2612.06315v1 Announce Type: new
Abstract: Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. Against 26 competing methods, ControlEarth achieves the best results on 10 of 12 generation metrics. With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation. Our project homepage is available at https://conquer997.github.io/ControlEarth/.
