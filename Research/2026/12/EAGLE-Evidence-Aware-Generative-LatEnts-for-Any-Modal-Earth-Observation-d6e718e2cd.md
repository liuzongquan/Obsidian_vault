---
title: "EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39279"
tags: ["EAGLE", "地球观测", "多模态融合"]
---

# EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation

提出EAGLE将光学、SAR和高程特征建模为共同潜变量噪声视图，闭式融合缺失观测，重建误差低于Transformer融合。

[阅读原文](https://arxiv.org/abs/2611.39279)

## 内容

arXiv:2611.39279v1 Announce Type: new
Abstract: Earth observation sensors measure different properties of a scene, but their availability varies across locations and dates. Reconstructing missing observations requires combining the available evidence while accounting for information that remains uncertain. We introduce Evidence-Aware Generative LatEnts (EAGLE) for generation and scene understanding from incomplete observations. EAGLE models encoded optical, SAR and elevation features as noisy linear views of a common latent, so any subset of sensors can be fused in closed form through a linear-Gaussian posterior. From this posterior, a deterministic predictor estimates the latent that the full sensor set would yield, and a conditional flow samples the remaining residual. Modality decoders reconstruct missing observations, while task-specific heads support scene understanding. The fusion model achieves lower reconstruction error than the tested transformer fusion with approximately 56 times fewer fusion parameters. Across four translation tasks, our deterministic predictor followed by the flow network reduces continuous ranked probability score (CRPS) by 6-37% compared with a flow network without a preceding deterministic predictor. Trained on TerraMesh, EAGLE achieves lower mean absolute error (MAE) than COP-GEN and TerraMind on every optical, radar and elevation target in our main comparison across 3,037 MajorTOM scenes, with scores averaged over 20 generated samples. The representation also supports missing-band reconstruction, hyperspectral adaptation, cross-sensor change detection and scene question answering, demonstrating its broader utility across generation and scene understanding.
