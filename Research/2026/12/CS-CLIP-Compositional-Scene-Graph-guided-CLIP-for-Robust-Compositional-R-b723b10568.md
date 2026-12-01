---
title: "CS-CLIP: Compositional Scene Graph-guided CLIP for Robust Compositional Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.08242"
tags: ["CS-CLIP", "场景图", "组合推理"]
---

# CS-CLIP: Compositional Scene Graph-guided CLIP for Robust Compositional Reasoning

提出场景图引导的CS-CLIP，用选择性掩码构造结构化负样本，在组合推理基准达SOTA并保留通用视觉语言能力。

[阅读原文](https://arxiv.org/abs/2609.08242)

## 内容

arXiv:2609.08242v2 Announce Type: replace-cross
Abstract: Vision-language models (VLMs) demonstrate strong performance across compositional reasoning benchmarks, which require reasoning over semantic perturbations of objects, attributes, relations, and their interactions. However, our controlled analysis reveals that existing compositionality-aware VLMs exhibit element-specific biases, often underperforming vanilla CLIP on certain compositional elements. To address this, we propose Compositional Scene Graph-guided CLIP (CS-CLIP), which uses scene graphs to identify compositional elements and construct structured negatives via selective masking. We further retain negatives that are most contradictory to the original caption, forcing the model to rely on compositional structure rather than surface cues. CS-CLIP achieves state-of-the-art compositional reasoning with robust performance across compositional elements. It also preserves general vision-language capabilities such as cross-modal retrieval and downstream visual reasoning, while requiring fewer training samples than prior methods.
