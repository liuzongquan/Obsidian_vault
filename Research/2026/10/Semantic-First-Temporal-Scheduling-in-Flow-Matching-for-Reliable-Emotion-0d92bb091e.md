---
title: "Semantic-First: Temporal Scheduling in Flow Matching for Reliable Emotional Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33460"
tags: ["语义优先调度", "Flow Matching", "情感图像生成"]
---

# Semantic-First: Temporal Scheduling in Flow Matching for Reliable Emotional Image Generation

提出语义优先的时间调度策略，将随机探索与GRPO优化限制在低噪声后段，提升情感图像生成的语义保真并省41.1%训练时间。

[阅读原文](https://arxiv.org/abs/2610.33460)

## 内容

arXiv:2610.33460v2 Announce Type: replace
Abstract: Affect-controlled image generation should change how a scene feels while preserving what the prompt specifies. We study the temporal allocation of stochastic exploration and policy optimization in flow-matching models as a means of controlling this balance. During RL training, our semantic-first schedule uses deterministic ordinary differential equation (ODE) sampling during the high-noise phase and confines stochastic differential equation (SDE) exploration and group relative policy optimization (GRPO) to a late window. Controlled experiments separate exploration location, optimization location, and terminal-step sampling, showing distinct semantic benefits from late exploration and late updates. On FLUX.1-dev, semantic-first improves prompt faithfulness, independently evaluated affect accuracy, and human-rated semantic preservation and overall preference. The expanded semantic audit records 2.7% subject drift, while GRPO training time decreases by 41.1% relative to original full-path Flow-GRPO. Window-width experiments characterize the affect-semantic and computational trade-offs, and replication on SD3.5-Medium reproduces the scheduling advantage. These results establish denoising time as a practical control dimension for reliable emotional image generation.
