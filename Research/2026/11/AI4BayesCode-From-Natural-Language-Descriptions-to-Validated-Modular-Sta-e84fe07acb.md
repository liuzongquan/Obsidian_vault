---
title: "AI4BayesCode: From Natural Language Descriptions to Validated Modular Stateful Bayesian Samplers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18476"
tags: ["AI4BayesCode", "MCMC采样器", "自然语言生成代码"]
---

# AI4BayesCode: From Natural Language Descriptions to Validated Modular Stateful Bayesian Samplers

提出将自然语言贝叶斯模型转为经校验模块化MCMC采样器的LLM系统，并配套生成基准。

[阅读原文](https://arxiv.org/abs/2605.18476)

## 内容

arXiv:2605.18476v3 Announce Type: replace-cross
Abstract: Coding and computation remain major bottlenecks in Markov chain Monte Carlo (MCMC) workflows, especially as modern sampling algorithms have become increasingly complex and existing probabilistic programming systems remain limited in model support, extensibility, and composability. We introduce AI4BayesCode, an extensible LLM-driven system that translates natural-language Bayesian model descriptions into runnable, validated MCMC samplers. To improve reliability, AI4BayesCode adopts a modular design that decomposes models into modular sampling blocks and maps each block to a built-in sampling component, reducing the need to implement complex sampling algorithms from scratch. Reliability is further improved through pre-generation validation of model specifications and post-generation validation of generated sampler code. AI4BayesCode also introduces a novel recursively stateful coding paradigm for MCMC, allowing modular sampling components, potentially developed by different contributors, to be composed coherently within larger MCMC procedures. We develop a benchmark suite to evaluate AI4BayesCode for sampler-generation. Experiments show that AI4BayesCode can implement a wide range of Bayesian models from natural-language descriptions alone. As an open-ended system, its capability can continue to expand with improvements in the underlying AI agent and the addition of new built-in blocks. The software is available at https://ai4bayescode.com/.
