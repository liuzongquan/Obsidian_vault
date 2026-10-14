---
title: "SAT-RL: Training Language Models for Logical Reasoning with Symbolic Solvers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14402"
tags: ["SAT-RL", "符号求解器", "强化学习"]
---

# SAT-RL: Training Language Models for Logical Reasoning with Symbolic Solvers

论文提出SAT-RL，通过多轮工具调用让LLM与Z3等符号求解器交互，用可验证合成数据与求解器奖励提升逻辑推理。

[阅读原文](https://arxiv.org/abs/2610.14402)

## 内容

arXiv:2610.14402v1 Announce Type: new
Abstract: Large language models (LLMs) have achieved strong performance in mathematical and logical reasoning, yet they still suffer from the curse of complexity and struggle as problem difficulty increases with the number of constraint interactions and the size of the search space. In contrast, satisfiability solvers such as Z3 provide scalable and verifiable reasoning through constraint solving under formal theories, but lack the flexibility to interpret natural-language problem descriptions. In this work, we propose SAT-RL, a reinforcement-learning (RL) framework that trains LLMs to interact with symbolic solvers through multi-turn tool execution. SAT-RL leverages synthetic data generation with verifiable solutions, supervised warm-up on solver-augmented traces, and solver-grounded reinforcement learning with tool-aware rewards. Experiments show that SAT-RL substantially improves symbolic reasoning with tools on both in-domain and out-of-domain logic tasks. Our code is available on https://github.com/sunjia72/SAT-RL.
