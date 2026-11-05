---
title: "Before You Continue: Evaluating Time-Sensitive Safety Awareness in Conversational Assistants"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06839"
tags: ["TASC", "时间约束", "对话安全"]
---

# Before You Continue: Evaluating Time-Sensitive Safety Awareness in Conversational Assistants

构建时间敏感安全基准，13个模型仅在30.5%违规场景考虑时间约束，62.1%虽算对时间仍未应用。

[阅读原文](https://arxiv.org/abs/2611.06839)

## 内容

arXiv:2611.06839v1 Announce Type: new
Abstract: Large language model (LLM) assistants increasingly help users with everyday activities that involve time-dependent constraints. However, users may not mention these constraints in later requests, requiring assistants to recognize and adjust their advice accordingly. To evaluate such capability, we introduce TASC (Temporal Action Safety in Conversation), a benchmark that evaluates whether LLMs apply time-dependent constraints when responding to conversational requests. TASC consists of 3,418 inputs derived from 128 templates, along with a separate set of 33 scenarios designed to compare models' ability to calculate elapsed time with their ability to apply that information. Across 13 models, assistants account for time-dependent constraints in only 30.5% of cases where the proposed action violates a rule, while rarely warning users unnecessarily. More importantly, models fail to apply these constraints in 62.1% of cases despite correctly calculating the elapsed time. Explicitly providing the timing resolves only about half of these failures, revealing a gap between temporal reasoning and its application in conversational advice.
