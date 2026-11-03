---
title: "Architecting Fairness-Aware LLM Interactions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00723"
tags: ["公平性", "LLM交互", "多智能体"]
---

# Architecting Fairness-Aware LLM Interactions

提出基于三种设计模式的公平保障架构，多智能体迭代优化LLM响应，在八种配置中识别并修复公平违规。

[阅读原文](https://arxiv.org/abs/2611.00723)

## 内容

arXiv:2611.00723v1 Announce Type: cross
Abstract: Large Language Models (LLMs) are increasingly used as decision-support tools but may generate stereotypical, discriminatory, or unfair responses. As LLMs become embedded in decision-critical software systems, fairness can no longer be treated as a downstream evaluation step, but must become an architectural concern of the interaction itself. Yet current fairness approaches operate as standalone evaluation techniques, lacking a reusable mechanism to verify and mitigate violations at runtime. We propose a fairness-assurance architecture grounded in three reusable design patterns, instantiated as a multi-agent framework that evaluates and iteratively refines LLM responses before delivery. A preliminary evaluation across eight configurations involving different LLM families shows that the architecture identifies fairness violations and iteratively produces compliant responses in all configurations, with behavior differing depending on the model-family composition. These results provide initial evidence for the joint instantiation of the proposed patterns and a first step toward architecting non-functional properties into LLM-based systems.
