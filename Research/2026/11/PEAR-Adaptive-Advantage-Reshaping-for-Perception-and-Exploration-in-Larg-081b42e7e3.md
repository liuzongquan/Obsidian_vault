---
title: "PEAR: Adaptive Advantage Reshaping for Perception and Exploration in Large Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32216"
tags: ["PEAR", "视觉语言模型", "优势重塑"]
---

# PEAR: Adaptive Advantage Reshaping for Perception and Exploration in Large Vision-Language Models

提出PEAR自适应优势重塑，融合视觉依赖与高熵位置的探索增益，提升多模态推理性能。

[阅读原文](https://arxiv.org/abs/2610.32216)

## 内容

arXiv:2610.32216v2 Announce Type: replace
Abstract: Effective multimodal reasoning requires a model to reliably utilize visual information while sufficiently exploring diverse reasoning paths. To achieve this goal, prior work combines visual dependency and token entropy to reshape sequence-level advantages, but scaling the contribution of token entropy by visual dependency can leave high-entropy tokens with low visual dependency underweighted, despite their important role in reasoning exploration. To address this limitation, we propose PEAR, an adaptive advantage reshaping method for improving perception and exploration in multimodal reasoning. PEAR retains visual dependency as the base signal and adds an entropy-based exploration gain only at high-entropy positions, with lower visual dependency leading to a larger additional gain. The fused signal is then mapped to positive token-level weights that reshape the sequence-level advantage. Experiments on Qwen2.5-VL-3B/7B show that PEAR achieves the highest average performance among evaluated baselines across multimodal reasoning benchmarks, alongside leading results on textual reasoning and general multimodal benchmarks.
