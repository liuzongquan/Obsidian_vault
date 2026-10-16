---
title: "EvalBuilder: Can LLMs Build Efficient Benchmarks?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20099"
tags: ["EvalBuilder", "基准构建", "元评估"]
---

# EvalBuilder: Can LLMs Build Efficient Benchmarks?

提出把自动基准构建作为元评估问题的 EvalBuilder，从保真度、效率与鲁棒性三维度评估。

[阅读原文](https://arxiv.org/abs/2610.20099)

## 内容

arXiv:2610.20099v1 Announce Type: new
Abstract: Large language model (LLM) agents are increasingly used for long-horizon research and engineering, yet evaluating these capabilities remains expensive, time-consuming, and heavily dependent on human expertise. This motivates a natural question: can LLM agents themselves construct efficient benchmarks that preserve the conclusions of costly reference evaluations? We study this capability by formulating automatic benchmark development as a meta-evaluation problem, where an agent is given a task and an expensive reference benchmark and requested to construct a lower-cost proxy benchmark that faithfully distinguishes among candidate models and solutions. Based on this formulation, we introduce EvalBuilder, a framework for evaluating such benchmark-generation capabilities along three key dimensions: fidelity, efficiency, and robustness. Specifically, we assess whether generated benchmarks preserve model rankings, generalize to held-out models and freshly collected responses, and provide well-calibrated and discriminative scores while substantially reducing evaluation cost. We further provide an iterative environment in which agents can refine their benchmarks under a fixed time budget. Our framework provides a systematic testbed and benchmark for understanding when current LLM agents can develop useful evaluators and how benchmark construction itself can be increasingly automated.
