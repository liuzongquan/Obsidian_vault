---
title: "QAPT: Question-Aware Path Tracing for Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06237"
tags: ["QAPT", "路径追踪", "VLM渲染"]
---

# QAPT: Question-Aware Path Tracing for Vision-Language Models

提出问题感知路径追踪QAPT，按问题相关性分配采样预算，每像素每帧仅0.8样本，在RTX 4090上实现约10fps并提升VLM答题成功率。

[阅读原文](https://arxiv.org/abs/2612.06237)

## 内容

arXiv:2612.06237v1 Announce Type: new
Abstract: Vision-language models (VLMs) are widely applied and evaluated on rendered images inside embodied-AI or agentic loops, where they serve as a reward or critic model. Recently, physically based path tracing (PT) is increasingly adopted in such pipelines for higher-fidelity rendering, but at considerable sampling cost, especially for difficult light transports. We observe that a visually satisfying full rendering is not always necessary for a VLM to answer the question, and not all pixels and samples contribute equally to the answer accuracy. We propose QAPT, a question-aware PT pipeline that allocates samples with emphasis on the regions and path components that are most relevant to the question. We first introduce a relevance module that predicts the significance of each pixel and path component to the question, and a budget module that predicts the sampling budget. We allocate the samples according to the question relevance. After that, our renderings allow for a fine-tuned sample-aware VLM that ignores regions without useful samples to answer the question more efficiently and accurately. In evaluations on our controlled synthetic VQA dataset, QAPT achieves higher VLM accuracy than rendering and VLM acceleration baselines, using only 0.8 samples per pixel per frame on average. QAPT enables PT with VLM in the loop at an interactive frame rate ($\sim$10 frames per second) on an NVIDIA RTX 4090 GPU, with $\sim$+20/54 p.p. success rates and $\sim$1.6-2.8$\times$ end-to-end speedup, compared to other rendering baselines in two agentic scenarios.
