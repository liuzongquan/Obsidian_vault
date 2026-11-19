---
title: "Unlocking Continuous Diffusion Language Models via Discrete Stochastic Localization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.16169"
tags: ["DSL", "扩散语言模型", "随机局部化"]
---

# Unlocking Continuous Diffusion Language Models via Discrete Stochastic Localization

提出离散随机局部化DSL，结合连续扩散与单位球token嵌入得到无需时间步条件的贝叶斯最优去噪器，微调MDLM提升MAUVE。

[阅读原文](https://arxiv.org/abs/2602.16169)

## 内容

arXiv:2602.16169v3 Announce Type: replace-cross
Abstract: Continuous diffusion is a natural framework for non-autoregressive generation but has generally lagged behind masked discrete diffusion models (MDMs) on discrete sequence generation. We argue that continuous diffusion can effectively model discrete sequences through the joint design of noise parameterization and token representation geometry. We introduce \emph{Discrete Stochastic Localization} (DSL), a continuous-state framework that combines a stochastic localization channel with unit-sphere token embeddings, resulting in a Bayes-optimal denoiser that depends only on the noisy state, without additional timestep conditioning. A single trained denoising network then supports multiple sampling methods, from continuous denoising to masked diffusion, random-order autoregressive generation and hybrid continuous-then-discrete generation. Parallel generation in this continuous-state framework, therefore, need not imply synchronized denoising: some tokens can establish context earlier while others remain open to refinement. Fine-tuning a pretrained MDLM checkpoint with DSL substantially improves generation quality, as measured by MAUVE, on OpenWebText across all step budgets from $T{=}128$ to $T{=}1024$. The same checkpoint supports random-order autoregressive sampling, and a hybrid continuous-then-discrete sampler using as few as $T=48$ total steps, without distillation or further training.
