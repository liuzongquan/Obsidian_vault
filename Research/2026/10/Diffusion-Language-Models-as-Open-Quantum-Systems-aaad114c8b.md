---
title: "Diffusion Language Models as Open Quantum Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21672"
tags: ["扩散语言模型", "开放量子系统", "重掩码"]
---

# Diffusion Language Models as Open Quantum Systems

将扩散语言模型的连续时间动力学嵌入开放量子系统框架，构造τ跳跃模拟并实现提示叠加与量子启发重掩码。

[阅读原文](https://arxiv.org/abs/2610.21672)

## 内容

arXiv:2610.21672v1 Announce Type: cross
Abstract: Diffusion language models generate text by reversing a classical diffusion process over token sequences. We show that their continuous-time forward and reverse dynamics can be embedded in the framework of open quantum systems, which describes quantum systems interacting with their environment. This connection provides a basis for extending diffusion sampling to superpositions of sentence states and for modifying the underlying generation dynamics. We construct a $\tau$-leaping unraveling scheme that simulates stochastic trajectories of these states while updating multiple token positions at each step. This enables generation conditioned on superposed prompts or thoughts, which we call Superposition of Prompts (SoP) and Superposition of Thoughts (SoT). The same formulation yields Quantum-Inspired Remasking (QIR): perturbing the masked-diffusion dynamics produces a confidence-based rule for revising previously generated tokens. Experiments with pretrained diffusion language models show that superposition-based generation can retain information from conditioning components not selected at the final measurement, while QIR improves LLM-assessed text quality when applied at an appropriate stage of generation.
