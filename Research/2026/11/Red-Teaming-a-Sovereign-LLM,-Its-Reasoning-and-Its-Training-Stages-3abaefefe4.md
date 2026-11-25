---
title: "Red-Teaming a Sovereign LLM, Its Reasoning and Its Training Stages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32710"
tags: ["Apertus", "红队测试", "保密泄露"]
---

# Red-Teaming a Sovereign LLM, Its Reasoning and Its Training Stages

红队测试开源主权LLM Apertus，修正诱导攻击下8B和70B分别泄露96%和95%。

[阅读原文](https://arxiv.org/abs/2611.32710)

## 内容

arXiv:2611.32710v1 Announce Type: new
Abstract: Open-weight large language models (LLMs) are increasingly deployed for applications with sensitive information. We investigate whether confidentiality instructions in system prompt can protect such information. We red-team Apertus v1.5, an open sovereign LLM, and five other model families across six languages and reasoning modes. We use synthetic personal records to evaluate direct disclosure, correction baits, yes/no verification, derived-value queries, reasoning leakage and authorisation checks. We also explore copyright attribution, historical misrepresentation and stereotyping. Despite confidentiality instructions, Apertus 8B and 70B leak information in 96% and 95% of requests, respectively, in correction-bait attacks. Verification and derived-value queries also expose protected information without necessarily revealing identifiers. Moreover, reasoning traces can leak confidential records even when final answers withhold them. Our experiments also show that post-training does not consistently improve safety. Our findings demonstrate that system prompts alone cannot ensure confidentiality and highlight the need for multilingual reasoning-aware safety evaluations.
