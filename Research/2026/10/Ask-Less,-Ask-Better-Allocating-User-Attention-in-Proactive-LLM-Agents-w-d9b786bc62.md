---
title: "Ask Less, Ask Better: Allocating User Attention in Proactive LLM Agents with Interruption Budgets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24411"
tags: ["打断预算", "主动Agent", "用户注意力"]
---

# Ask Less, Ask Better: Allocating User Attention in Proactive LLM Agents with Interruption Budgets

论文提出区分提问频率与提问质量的评估协议，将 Agent 提问限制在 1-3 次可在保留 86-94% 任务奖励的同时降低 36-73% 注意力成本。

[阅读原文](https://arxiv.org/abs/2610.24411)

## 内容

arXiv:2610.24411v1 Announce Type: new
Abstract: LLM agents can ask clarifying questions to complete tasks, but answering each question demands users' time and effort. Existing evaluations typically measure this burden by counting questions, treating necessary and avoidable questions equally. We propose an evaluation protocol that distinguishes how often agents ask from how well they ask. An interruption budget limits the number of questions, while a user-attention cost charges extra for questions that are hard to read or not worth asking, as rated by a human-validated LLM judge. Beyond question counts, this cost captures perceived effort: on conversation pairs with the same number of questions, human annotators agreed with the cost on which conversation required more effort 75% of the time. Across eight LLMs and four customer-service domains, limiting agents to one to three questions reduces user-attention cost by 36-73% while keeping 86-94% of the task reward they earn with unlimited questions. At the same budget, reviewing each question against the memory of users' earlier answers cuts attention cost by another 13% with little reward loss and yields more valuable questions. Models also differ sharply in how well they ask: at the same user-attention cost, the most efficient models gain more than twice as much reward from their questions as the others. These results show that asking less and asking better are distinct goals, and that evaluations of proactive agents should measure both.
