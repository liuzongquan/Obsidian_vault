---
title: "LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39353"
tags: ["LIFE-VLR", "视觉潜推理", "多模态"]
---

# LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning

系统研究视觉潜推理的形成、演化与读出，提出统一训练流程，在54项比较中51项提升准确率最高17.35点。

[阅读原文](https://arxiv.org/abs/2611.39353)

## 内容

arXiv:2611.39353v1 Announce Type: new
Abstract: Visual latent reasoning uses continuous hidden states as intermediate representations and has shown promising gains on multimodal tasks. However, existing systems rely on untested assumptions about where latent states should be extracted, whether they need to change across steps, and what information the model can utilize from them. We systematically examine these assumptions across the three stages of a latent state's lifecycle: formation, evolution, and readout. Specifically, we find that (1) during formation, earlier decoder layers retain stronger visual alignment and often outperform the default final layer as state sources; (2) during evolution, cross-step state variation is not required, whereas preserving visual focus improves accuracy even as state diversity decreases; and (3) during readout, task information is retained in latent states yet underutilized for answer prediction, creating a critical bottleneck alongside visual recovery. Guided by these findings, we propose a unified training procedure that combines visually aligned layer selection, visual subspace grounding, and a staged curriculum for visual and task readout. Across nine benchmarks, two frameworks (LVR and MONET), and three backbones spanning 3B to 27B parameters, our approach improves accuracy in 51 of 54 comparisons by up to 17.35 percentage points and maintains gains after reinforcement learning.
