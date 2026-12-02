---
title: "DACA-GRPO: Denoising-Aware Credit Assignment for Reinforcement Learning in Diffusion Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16342"
tags: ["DACA-GRPO", "扩散语言模型", "信用分配"]
---

# DACA-GRPO: Denoising-Aware Credit Assignment for Reinforcement Learning in Diffusion Language Models

DACA-GRPO为扩散语言模型RL加入去噪进度信用分配与分层掩码似然，代码生成提升7.4个百分点。

[阅读原文](https://arxiv.org/abs/2605.16342)

## 内容

arXiv:2605.16342v2 Announce Type: replace-cross
Abstract: Diffusion large language models are a compelling alternative to autoregressive models, and recent work adapts GRPO-style reinforcement learning to train them. The resulting methods share two weaknesses: they lack temporal credit assignment, treating all denoising steps as equally important, and they optimize the policy with biased mean-field likelihood estimates. To address these, we propose Denoising-Aware Credit Assignment for GRPO (DACA-GRPO), a lightweight, plug-and-play enhancement for any GRPO-style trainer. DACA-GRPO introduces two complementary mechanisms: Denoising Progress Scores, which extract per-token importance weights from intermediate predictions at no additional forward cost, and Stratified Masking Likelihood, which partitions token positions into strata so that each token is predicted with most of the sequence as context, reducing the mean-field bias. Applied on top of three GRPO-style base methods, DACA-GRPO improves results on seven benchmarks in mathematical reasoning, code generation, constraint satisfaction (DPS only), and constrained generation. The largest improvements are 4.8 percentage points (pp) on mathematical reasoning, 7.4pp on code generation, 36.3pp on constraint satisfaction, and 14.1pp on JSON schema adherence. These results show that the intermediate predictions existing methods discard carry a useful training signal.
