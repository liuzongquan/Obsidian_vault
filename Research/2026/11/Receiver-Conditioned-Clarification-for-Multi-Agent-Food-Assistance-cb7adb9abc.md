---
title: "Receiver-Conditioned Clarification for Multi-Agent Food Assistance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23572"
tags: ["澄清框架", "多智能体", "食物援助"]
---

# Receiver-Conditioned Clarification for Multi-Agent Food Assistance

论文提出接收方条件化澄清框架，在食物援助多智能体场景中保留共享前提并减少不确定性丢失。

[阅读原文](https://arxiv.org/abs/2611.23572)

## 内容

arXiv:2611.23572v1 Announce Type: new
Abstract: Food insecurity creates a pressing need for guidance that helps households find usable food resources and assess food choices in light of their circumstances. Such guidance must connect eligibility requirements, practical access constraints, and dietary needs rather than return isolated listings or generic nutritional advice. Multi-agent food assistants can coordinate these tasks, with uncertainty indicating when clarification or verification is needed before a recommendation. However, uncertainty can be lost across agent handoffs, allowing tentative interpretations to propagate as facts and obscuring opportunities for correction. Moreover, confidence that a service requirement has been interpreted correctly is not confidence that a recommendation satisfies the user's needs; local confidence cannot simply be reused as downstream reliability. We introduce an inference-time, receiver-conditioned clarification framework that preserves shared premise identities and replays consistent interpretations across dependent agents. Each receiver exposes admissible decisions and remaining evidence obligations, so question relevance reflects both decision changes and missing support. Information questions and user-confirmable fallback adjustments are evaluated together with their anticipated follow-up interactions under shared budgets. This structure connects clarification to jointly supported plans for resource navigation, nutritional reasoning, and supply-side planning.
