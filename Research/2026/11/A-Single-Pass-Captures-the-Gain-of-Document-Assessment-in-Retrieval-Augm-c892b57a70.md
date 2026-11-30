---
title: "A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37839"
tags: ["RAG", "文档评估", "单次评估"]
---

# A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation

在固定检索器与生成器的匹配协议下发现单次文档评估即可获得文档评估收益，重复判断与额外角色无可靠额外增益。

[阅读原文](https://arxiv.org/abs/2611.37839)

## 内容

arXiv:2611.37839v1 Announce Type: new
Abstract: Retrieval-augmented generation gives a large language model (LLM) only a few retrieved documents, so outdated or misleading passages can displace useful evidence. Document assessment scores the candidates before generation, and recent systems spend extra LLM calls on repeated judgments or specialized assessor roles. However, it is unclear how much of this work a system with a fixed retriever and answer generator needs. To answer this question, we compare assessment recipes under a matched protocol that fixes the questions, candidate pools, answer generator, and context budget. Across conflicting, entity-ambiguous, and open-domain question answering with five open-weight LLMs, we find that a single assessment pass, such as one relevance judgment for each document, captures the gain of assessment, whereas repeated judgments, extra roles, and answer voting multiply the calls without a reliable further gain. The gain comes chiefly from which documents enter the context and tends to be largest under tight budgets. For new retrieval settings without answer labels, we propose a score-entropy pilot that recommends which recipe to validate first, and on two held-out benchmarks it recommends the most accurate recipe or one nearly tied with it.
