---
title: "Diff Diffusion: Predicting Edit Paths with Diffusion Models for Efficient Code Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17831"
tags: ["Diff Diffusion", "代码编辑", "扩散LLM"]
---

# Diff Diffusion: Predicting Edit Paths with Diffusion Models for Efficient Code Editing

提出Diff Diffusion按编辑路径生成代码，推理快2.78倍，生产环境P50延迟降39%。

[阅读原文](https://arxiv.org/abs/2610.17831)

## 内容

arXiv:2610.17831v1 Announce Type: cross
Abstract: Diffusion large language models (dLLMs) are appealing for code generation because they can update many tokens in parallel, yet many are optimized for sequence synthesis rather than edit prediction. This setting is poorly matched to modern AI-assisted IDEs, where edit prediction must infer the next code change from recent edits, the current file, and cursor-local context. Such changes are usually sparse and preserve most source tokens, so regenerating a full code segment wastes computation. We propose Diff Diffusion, a diffusion-inspired LLM framework for code editing that predicts edit paths from an original snippet to its revised form. Diff Diffusion represents denoising as structured edit operations, and combines this formulation with multi-stage training and efficient parallel decoding. By focusing computation on changed regions, Diff Diffusion supports accurate low-latency edits and multi-position parallel modification. Across public edit-completion benchmarks, edit-prediction evaluations, and online validation, Diff Diffusion matches or leads autoregressive baselines while delivering 2.78 times faster inference on public edit-completion benchmarks and a 39.0% P50 model-latency reduction in production. This work provides a new modeling perspective for AI applications that require high accuracy and low latency.
