---
title: "A Few More Tokens Ahead: Reinforcing Parallelism in Diffusion LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18200"
tags: ["RePara", "扩散LLM", "并行生成"]
---

# A Few More Tokens Ahead: Reinforcing Parallelism in Diffusion LLMs

提出RePara用组相对策略优化强化短连续token块，在更低去噪预算下提升GSM8K与MATH-500。

[阅读原文](https://arxiv.org/abs/2610.18200)

## 内容

arXiv:2610.18200v1 Announce Type: cross
Abstract: Parallel generation is widely regarded as an inherent advantage of diffusion large language models. Yet our fixed-quota evaluation of four representative models reveals severe degradation across mathematics and code, with all scores below 15% at 16 tokens per step. Token-level probes identify local predictive potential near the observed prefix, especially in mathematical text. We propose RePara, which reinforces short consecutive token blocks through group-relative policy optimization and reduces rollout and log-probability recomputation costs. On LLaDA and SDAR, \ours improves GSM8K and MATH-500 accuracy over JustGRPO under reduced denoising budgets, with a 1.96x training-step speedup in our LLaDA/MATH setup.
