---
title: "Constrained Code Generation with Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16829"
tags: ["扩散语言模型", "约束代码生成", "CDC"]
---

# Constrained Code Generation with Diffusion Language Models

提出推理时神经符号框架CDC，将约束满足融入扩散去噪过程，在功能正确性、安全与语法约束满足上优于扩散与自回归基线。

[阅读原文](https://arxiv.org/abs/2605.16829)

## 内容

arXiv:2605.16829v2 Announce Type: replace
Abstract: Diffusion language models (DLMs) are a powerful, emerging paradigm for code generation. They construct programs through iterative refinement of partially corrupted token sequences and enable parallel token refinement. Importantly, this paradigm exposes a global program state at each denoising step, which provides a natural intervention point for enforcing program-level functionality and security constraints, guiding the generation before the final code is committed. Building on this observation, the paper introduces Constrained Diffusion for Code (CDC), an inference-time neurosymbolic framework that integrates constraint satisfaction directly into the reverse denoising process without retraining the base diffusion model. CDC augments the base diffusion sampler with constraint-aware denoising operators that combine mathematical optimization with program analysis to identify constraint-relevant regions of the intermediate program state and locally adjust the denoising trajectory, steering generation toward feasible programs while remaining close to the base model. Across code generation benchmarks, CDC consistently improves constraint satisfaction in functional correctness, security, and even syntax, outperforming diffusion and autoregressive baselines with less corrective computation and more localized edits.
