---
title: "Probing Persona-Dependent Preferences in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.13339"
tags: ["人格偏好", "线性探针", "Gemma-3"]
---

# Probing Persona-Dependent Preferences in Language Models

在Gemma-3-27B与Qwen-3.5-122B上定位可跨人格迁移并因果操控选择的偏好向量。

[阅读原文](https://arxiv.org/abs/2605.13339)

## 内容

arXiv:2605.13339v4 Announce Type: replace
Abstract: Large language models (LLMs) can be said to have preferences: they reliably pick certain tasks and outputs over others, and preferences shaped by post-training and prompting appear to influence much of their behaviour. But models can also adopt different personas which have radically different preferences. How is this implemented internally? Does each persona use its own preference representations, or are some representations shared? We train linear probes on residual-stream activations of Gemma-3-27B and Qwen-3.5-122B to predict revealed pairwise task choices, and identify a genuine preference vector: it tracks the model's preferences as they shift across a range of prompts and situations, and on Gemma-3-27B steering along it causally controls pairwise choice. Some preference information transfers across the prompted personas we test: a probe trained on the helpful assistant predicts and steers the choices of qualitatively different personas, including an evil persona whose preferences anti-correlate with the Assistant's.
