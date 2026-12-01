---
title: "Shared Perception, Individual Decisions: A Controllable and Scalable Financial Market Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18613"
tags: ["SUM", "市场仿真", "语义效用"]
---

# Shared Perception, Individual Decisions: A Controllable and Scalable Financial Market Simulation

提出SUM语义效用模型，分离群体级语义感知与个体效用决策，A股仿真中行为控制更单调且推理成本更低。

[阅读原文](https://arxiv.org/abs/2611.18613)

## 内容

arXiv:2611.18613v2 Announce Type: replace
Abstract: Large language models(LLMs) have recently been used to construct generative agents for financial market simulation. Existing approaches typically prompt each agent separately with public market information and a private investor profile, and ask the model to directly generate trading actions. In this agent-wise design, the model repeatedly interprets information shared across the population, while individual behavior is controlled through textual descriptions of investor preferences and traits. This creates two structural difficulties: continuous traits such as risk sensitivity do not reliably induce ordered behavioral changes, and repeatedly processing the same public information causes inference costs to grow with the number of agents. We propose \textbf{SUM}, a Semantic-Utility Model that separates cohort-level semantic perception from agent-level utility-based decision-making. A language model interprets public market information for each investor type and produces semantic signals shared within the corresponding cohort. Individual agents then combine these signals with their private states, preferences, and constraints to generate orders through utility-based decisions. Experiments in an A-share limit-order-book market show that \textbf{SUM} provides more stable and monotonic behavioral control than prompt-based agents while substantially reducing repeated language-model inference as the population grows. Closed-loop simulations further reproduce directional market responses, volatility persistence, differentiated investment styles, and persistent wealth heterogeneity. These results establish \textbf{SUM} as a controllable, scalable, and semantically informed framework for financial market simulation.
