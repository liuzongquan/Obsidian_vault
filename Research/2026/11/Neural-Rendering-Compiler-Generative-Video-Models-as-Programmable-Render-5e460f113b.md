---
title: "Neural Rendering Compiler: Generative Video Models as Programmable Renderers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34680"
tags: ["NeurCo", "视频生成", "VComBench"]
---

# Neural Rendering Compiler: Generative Video Models as Programmable Renderers

提出Neural Rendering Compiler，先探测冻结视频模型能力再编译执行策略，VComBench上需求满足率由46.8%升至52.3%（Wan）。

[阅读原文](https://arxiv.org/abs/2611.34680)

## 内容

arXiv:2611.34680v1 Announce Type: cross
Abstract: Generative video models are becoming powerful renderers, yet lack the predictable control interfaces of conventional systems such as HTML/CSS engines or Blender. Their capabilities emerge implicitly from training, making it difficult to determine what they can reliably execute. We present Neural Rendering Compiler (NeurCo), which automatically probes frozen video models to construct model-specific capability manuals describing which semantic requirements they can reliably satisfy. NeurCo represents user intent in a model-agnostic intermediate representation of objects, constraints, events, and cameras, then compiles it into model-specific execution strategies. Reliable requirements remain unchanged, while unreliable ones are selectively rewritten or compiled into alternative execution strategies. We introduce VComBench, a benchmark of 380 compositional, multi-requirement tasks spanning text-to-video, image-to-video, and reference-to-video generation. NeurCo improves requirement satisfaction from 46.8% to 52.3% on Wan and from 66.5% to 69.3% on Minimax H3, and achieves further gains when combined with prompt enhancers, including on Seedance 2.5. Our analysis reveals model-specific differences in control capabilities and trade-offs between controllability and photorealism, highlighting capability-guided compilation as a promising approach to programmable generative video rendering.
