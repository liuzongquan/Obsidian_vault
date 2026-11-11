---
title: "LookThere! Sparse Vision by Reinforced Selection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.04698"
tags: ["LookThere", "稀疏视觉", "强化学习选择"]
---

# LookThere! Sparse Vision by Reinforced Selection

提出LookThere端到端强化学习框架联合训练输入选择器与特征提取器，仅用0.2%输入仍保持识别精度。

[阅读原文](https://arxiv.org/abs/2609.04698)

## 内容

arXiv:2609.04698v2 Announce Type: replace
Abstract: Vision transformers typically treat every image token as equally important, yet for most tasks in computer vision only a fraction are needed. Adaptive computation methods accelerate inference by choosing which tokens to process, but existing methods struggle at extreme sparsity and require heuristics that may not generalize like token diversity and attention scores. We address these limitations with LookThere, achieving a new pareto frontier in performance-compute trade-offs through an end-to-end reinforcement learning framework that jointly trains a shallow input selector and a deep representation extractor. The selector learns where to look and the extractor learns what to see, together saving computation by selecting only what is worth processing for a given task without relying on auxiliary signals. We show that LookThere only selects the task-specific input, excelling at sparse recognition in high-resolution settings (traffic signs, billiards), and maintaining accuracy with as little as 0.2% of the input. It generalizes across tasks and models, including global recognition (ImageNet classification), local recognition (ADE20K segmentation), zero-shot classification (by distillation), and regression (counting). Across all settings, LookThere surpasses state-of-the-art selection to provide a general and scalable framework for specialized and efficient adaptive computation.
