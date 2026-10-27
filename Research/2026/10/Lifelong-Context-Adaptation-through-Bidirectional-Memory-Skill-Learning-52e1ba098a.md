---
title: "Lifelong Context Adaptation through Bidirectional Memory-Skill Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32295"
tags: ["MemCryst", "记忆技能", "ALFWorld"]
---

# Lifelong Context Adaptation through Bidirectional Memory-Skill Learning

论文提出 MemCryst，在冻结语言模型下让记忆与技能双向互促，ALFWorld 上联合服务成功率 63.17%，高于仅记忆的 59.83%。

[阅读原文](https://arxiv.org/abs/2610.32295)

## 内容

arXiv:2610.32295v1 Announce Type: new
Abstract: Lifelong LLM agents must learn from an expanding history of interactions while making each decision within a bounded context window. Memory makes past experience available, but the agent may still need to infer how to solve each new task from the retrieved records. Skills provide reusable procedures, yet may omit the task-specific facts needed to apply them. Because retrieved memory and skills shape the agent's behavior, they also influence the experience available for future learning. We introduce MemCryst, a framework for lifelong context adaptation through bidirectional learning of memory and skills with a frozen language model. Recurring episodes stored in memory support skill creation and revision, and the interactions guided by those skills supply new memory for subsequent learning. Facts retrieved from memory and learned skills jointly form the agent's context, while task outcomes adjust the future retrieval influence of the records actually served without rewriting their content. Across ten settings spanning embodied control, long-document reading, conversation, mathematics, and code, MemCryst leads seven reported comparisons. On ALFWorld, joint serving achieves 63.17% success, compared with 59.83% for memory-only and 50.50% for skill-only serving. Code is available at https://github.com/tianyi0216/Memcryst.git
