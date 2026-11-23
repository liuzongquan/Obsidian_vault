---
title: "Autoregressive View Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23417"
tags: ["AVM", "自回归视图生成", "场景重建"]
---

# Autoregressive View Model

提出Autoregressive View Model，将场景生成为视图流而非显式3D；训练约800万场景/片段，在相机控制与4D重建等基准评估。

[阅读原文](https://arxiv.org/abs/2611.23417)

## 内容

arXiv:2611.23417v2 Announce Type: replace
Abstract: We present the Autoregressive View Model (AVM), which generates a scene as a stream of views without constructing an explicit 3D representation. Through a unified in-context interface, AVM conditions on images or videos to generate short clips along a requested camera path. Visual context grounds reconstruction and interpolation, while a learned prior enables extrapolation into unseen regions. AVM retrieves relevant views from inputs and generated history to form a bounded active context. We fine-tune a pretrained bidirectional video diffusion transformer with flow matching in an N-in-1-out formulation. We then tune a causal model on its own rollouts to improve photorealism, reduce denoising steps, and limit long-horizon drift. We scale training to approximately 8M scenes and video clips. We evaluate generation capacity and scene persistence across benchmarks for camera control, text control, visual quality, dynamics, sparse and 4D reconstruction, and long-horizon consistency. The results demonstrate that AVM adapts to diverse input and output settings through one in-context interface.
