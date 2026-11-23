---
title: "Unsatz: Evaluating Scientific Discovery Without a Given Ansatz"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03713"
tags: ["Unsatz", "方程发现", "LLM Agent"]
---

# Unsatz: Evaluating Scientific Discovery Without a Given Ansatz

提出Unsatz基准，让LLM智能体自行构建ansatz，在20领域80系统评测9个模型。

[阅读原文](https://arxiv.org/abs/2611.03713)

## 内容

arXiv:2611.03713v2 Announce Type: replace
Abstract: Before a scientist fits any parameter, they must decide what the model contains: which quantities exist, which are hidden, how they interact, and how they are measured. Physicists call such a trial form an ansatz. Benchmarks for automated equation discovery mostly supply it, by fixing the variables, a library of candidate terms, or a law to be modified. We introduce Unsatz, a benchmark in which an LLM agent must construct the ansatz itself. Each task is a simulated system, generated from a private seed as a program in a small modeling language: ordinary, delay, or partial differential equations, discrete maps, static and causal models, or stochastic processes, possibly with latent states, distorted sensors, and uninformative measurement channels. The agent buys experiments within a budget, writes candidate programs in the same language, obtains their coefficients from the benchmark's fitter, and is scored only on how its final program predicts experiments it never saw: conditions outside the ordinary ranges, interventions, and longer runs. Across 80 systems in 20 domains, nine language models solve between 21% and 60%. On the 64 deterministic systems, the two strongest agents solve 39 and 31, and classical and neural baselines together 14. The difficulty lies in finding the structure, not in the data: in 55% of the agents' failed investigations, the experiments they bought suffice once the true program is given with unknown coefficients. We also start agents on a related system from the program of a first system, either the one they discovered or the true one; agents holding a correct program solve the related system in 15 of 42 investigations, and agents without one in 5 of 64. Stronger agents make fewer unscientific errors; beyond these, agents that find a system's variables still miss how they act, and prefer revisions that lower the training error to ones that predict better.
