---
title: "Social Bias Neurons in Multilingual Language Models: A Mechanistic Interpretability Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32685"
tags: ["社会偏见神经元", "多语言模型", "机制可解释性"]
---

# Social Bias Neurons in Multilingual Language Models: A Mechanistic Interpretability Analysis

用激活概率熵和集成梯度定位多语言模型社会偏见神经元，发现多集中于深层。

[阅读原文](https://arxiv.org/abs/2611.32685)

## 内容

arXiv:2611.32685v1 Announce Type: new
Abstract: Multilingual models exhibit social bias when processing inputs pertaining to societal stereotypes. We adapt emerging mechanistic interpretability methods to pinpoint and characterize model components that encode this bias. We conduct our analysis across three instruction-tuned models, four languages, and seven bias dimensions. Specifically, we leverage multilingual bias benchmarks in implementing two methods for identifying social bias neurons: activation probability entropy and integrated gap gradients. We find the latter method to be more effective, as the neurons it isolates (which are largely concentrated at the model's deepest layers) lead to sharper decreases in model bias when suppressed. Further analysis reveals neuron distribution patterns differ between high- and low-resourced languages, suggesting that a language's representation in pretraining data influences how its biases are represented within model internals. Our results also indicate that neurons linked to gender, nationality, and social class biases overlap the most with neurons related to other bias dimensions, pointing to the pivotal role these three dimensions play in how models learn and handle bias.
