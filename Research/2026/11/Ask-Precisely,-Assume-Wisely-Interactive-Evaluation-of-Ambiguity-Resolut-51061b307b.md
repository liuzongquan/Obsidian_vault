---
title: "Ask Precisely, Assume Wisely: Interactive Evaluation of Ambiguity Resolution in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18905"
tags: ["歧义消解", "多轮交互", "评估框架"]
---

# Ask Precisely, Assume Wisely: Interactive Evaluation of Ambiguity Resolution in Large Language Models

构建偏好约束的模拟用户框架，多轮评估LLM歧义消解并定义三类不满信号。

[阅读原文](https://arxiv.org/abs/2611.18905)

## 内容

arXiv:2611.18905v1 Announce Type: new
Abstract: Ambiguity is a core challenge in human--AI interaction, where models must decide when to make assumptions and when to seek clarification. Existing approaches to ambiguity evaluation largely focus on coverage over multiple interpretations using static metrics, offering limited insight into how efficiently a model converges toward a single user-intended interpretation through interaction. We introduce a preference-grounded simulated user framework for controlled, multi-turn evaluation of ambiguity resolution, grounding simulator responses strictly in user disambiguation preferences to avoid hallucination and over-disclosure. Alongside this, we define three observable dissatisfaction signals --- incorrect assumptions, repeating clarifications, and irrelevant clarifications --- that characterize interaction quality beyond task accuracy. Our analysis reveals a clear trade-off: models that frequently seek clarification tend to over-clarify and prolong interactions, while assumption-driven models are more prone to misaligning with user intent. We demonstrate that system prompts optimized on these dissatisfaction signals achieve a Pareto-optimal balance across all three metrics, reducing overall error rates by up to 7.65%, underscoring the value of our framework in designing agents that ask precisely and assume wisely.
