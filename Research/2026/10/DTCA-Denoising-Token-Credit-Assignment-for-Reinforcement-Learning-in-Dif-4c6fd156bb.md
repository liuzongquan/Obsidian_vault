---
title: "DTCA: Denoising Token Credit Assignment for Reinforcement Learning in Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35201"
tags: ["DTCA", "扩散语言模型", "信用分配"]
---

# DTCA: Denoising Token Credit Assignment for Reinforcement Learning in Diffusion Language Models

提出扩散语言模型RL训练的token级信用分配框架DTCA，按词性分组并校准熵变，LLaDA-8B上MATH500提升9.0分、GSM8K提升5.3分。

[阅读原文](https://arxiv.org/abs/2610.35201)

## 内容

arXiv:2610.35201v1 Announce Type: new
Abstract: Diffusion language models (DLMs) generate text through iterative denoising, enabling bidirectional context modeling and parallel token refinement. Recent studies have applied reinforcement learning (RL) to DLMs and improved their reasoning performance. However, the iterative denoising process makes credit assignment more challenging, as final outcome rewards provide limited information about how different tokens contribute to the final output. In this paper, we propose Denoising Token Credit Assignment (DTCA), a framework for token-level credit assignment in reinforcement learning for diffusion language models. DTCA estimates token contributions by measuring the improvement in prediction confidence of remaining masked positions after token commitment and groups these signals according to part-of-speech (POS) categories. These contribution weights are used to select informative denoising timesteps and assign token-level learning signals during RL training. DTCA further calibrates these learning signals according to token-level entropy changes induced by policy updates. Experiments on LLaDA-8B-Instruct show that DTCA consistently improves mathematical reasoning performance across different generation budgets, with gains of up to 9.0 points on MATH500 and 5.3 points on GSM8K over the base model.
