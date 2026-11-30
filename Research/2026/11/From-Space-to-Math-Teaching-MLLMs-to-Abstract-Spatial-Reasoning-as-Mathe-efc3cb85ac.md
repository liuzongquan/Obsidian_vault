---
title: "From Space to Math: Teaching MLLMs to Abstract Spatial Reasoning as Mathematics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37699"
tags: ["MASIR", "空间推理", "数学抽象"]
---

# From Space to Math: Teaching MLLMs to Abstract Spatial Reasoning as Mathematics

提出MASIR范式，将空间推理抽象为数学形式，并用分阶段SFT与GRPO训练MLLM。

[阅读原文](https://arxiv.org/abs/2611.37699)

## 内容

arXiv:2611.37699v1 Announce Type: new
Abstract: Spatial reasoning remains a persistent bottleneck of multimodal large language models (MLLMs). Existing methods, whether training-based or relying on external information sources, almost universally conduct reasoning in natural language, which loses numerical precision and entangles perception with reasoning. We observe that spatial reasoning problems are inherently mathematical, and that the resulting mathematical formulations are typically elementary for modern MLLMs. Motivated by this, we propose \textbf{MASIR}, a new reasoning paradigm that abstracts spatial problems into their mathematical form and solves them accordingly. To train this capability, we develop a staged SFT pipeline with an automated data construction process. GRPO follows to improve generalization, with general reasoning problems incorporated to preserve the model's broader capabilities. Extensive experiments demonstrate consistent and substantial improvements across diverse benchmarks, attaining state-of-the-art performance among open-source models across all benchmarks, and surpassing closed-source models on half of the benchmarks.
