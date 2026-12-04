---
title: "Generative Markov Modeling Framework for Distributed Computing Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03061"
tags: ["生成式马尔可夫", "分布式计算", "协同推理"]
---

# Generative Markov Modeling Framework for Distributed Computing Systems

提出按系统状态分解的生成式马尔可夫模型，用于分布式计算建模与协同AI推理调度。

[阅读原文](https://arxiv.org/abs/2606.03061)

## 内容

arXiv:2606.03061v2 Announce Type: replace-cross
Abstract: Emerging distributed computing paradigms, such as the computing continuum, are inherently heterogeneous, stochastic, and complex. Efficiently and effectively utilizing all available resources across the continuum demands a unified formal model of the system. To address this gap, we propose a general framework for modeling distributed computing systems as a generative Markov model, factorized over a structured system state. In our model, the state decomposes into high-dimensional variables, each further factorized over its elements, reflecting the sparse dependency structure inherent to distributed systems. This yields a tractable model that enables simulation, inference, and policy learning over otherwise intractable system states, bridging distributed computing, Markov chain theory, and reinforcement learning (RL). We demonstrate our framework through a case study of collaborative artificial intelligence (AI) inference, in which a dedicated server combines resources with those volunteered by service users. Our results show that centralized scheduling becomes a bottleneck at scale, while distributing computation across user devices reduces both latency and server resource consumption. These findings demonstrate the framework's utility for modeling, simulation, and optimization and highlight the value of adaptive decision-making in distributed computing systems.
