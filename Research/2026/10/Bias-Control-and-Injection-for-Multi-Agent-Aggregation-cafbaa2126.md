---
title: "Bias Control and Injection for Multi-Agent Aggregation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21290"
tags: ["多智能体聚合", "偏差控制", "测试时"]
---

# Bias Control and Injection for Multi-Agent Aggregation

提出无需验证数据的测试时聚合框架，通过偏差控制与偏差注入在多智能体聚合与辩论中提升准确率与token效率。

[阅读原文](https://arxiv.org/abs/2610.21290)

## 内容

arXiv:2610.21290v1 Announce Type: new
Abstract: Multi-agent reasoning with large language models (LLMs) raises a central question for collective decision-making: when agents disagree, whose decision should be trusted? Resolving such disagreements is difficult because agents' decisions are susceptible to non-semantic biases such as majority pressure and response-style preferences, which can obscure the quality of the underlying reasoning. Our analysis shows how bias can be both mitigated and exploited: bias control improves initial answer selection, while bias injection elicits decision instability that serves as a reliability signal. Building on these findings, we introduce a test-time aggregation framework that requires neither validation data nor prior knowledge of relative model strength. The framework implements bias control by presenting one style-normalized reasoning trace per distinct answer, and bias injection by placing each aggregating agent's initially selected answer in the minority. Overall, our framework achieves higher average accuracy and better token efficiency than competing non-oracle aggregation methods across three mathematical reasoning benchmarks and four heterogeneous LLM combinations. It also improves final-answer accuracy when applied to multi-agent debate and Mixture-of-Agents, without modifying their interaction or synthesis processes.
