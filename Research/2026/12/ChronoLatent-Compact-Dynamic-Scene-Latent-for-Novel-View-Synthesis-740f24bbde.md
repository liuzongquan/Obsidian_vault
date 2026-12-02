---
title: "ChronoLatent: Compact Dynamic Scene Latent for Novel View Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27604"
tags: ["ChronoLatent", "动态新视角合成", "场景隐变量"]
---

# ChronoLatent: Compact Dynamic Scene Latent for Novel View Synthesis

提出ChronoLatent紧凑时空场景隐变量，在RE10K与Waymo上取得SOTA。

[阅读原文](https://arxiv.org/abs/2610.27604)

## 内容

arXiv:2610.27604v3 Announce Type: replace
Abstract: Dynamic novel view synthesis (NVS) from sparse posed RGB observations requires integrating geometry, appearance, and motion across views and time. Although recent methods consolidate these cues into compact scene representations, faithfully synthesizing time-varying scene content remains challenging. We present ChronoLatent, a generative framework combining compact spatio-temporal scene encoding with pixel-space image synthesis. The encoder uses Temporal-Projective RoPE (TP-RoPE) to incorporate spatial, temporal, and camera context into geometry and appearance features. Learnable scene queries aggregate these features into a compact scene latent, supervised by auxiliary Gaussian reconstruction and reused across camera-time queries. A scene-guided pixel diffusion transformer (DiT) cross-attends to this latent and generates RGB images via rectified flow, conditioned on the target camera pose and timestamp. ChronoLatent achieves state-of-the-art performance on static indoor (RE10K) and dynamic outdoor (Waymo) benchmarks, with substantial gains in dynamic regions. With scaled training data, \method further demonstrates effective zero-shot generalization to general dynamic scenes, as evaluated on DyCheck and TUM datasets.
