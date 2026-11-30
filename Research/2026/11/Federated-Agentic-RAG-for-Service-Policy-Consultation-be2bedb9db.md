---
title: "Federated Agentic RAG for Service Policy Consultation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35738"
tags: ["FARAG", "联邦RAG", "策略咨询"]
---

# Federated Agentic RAG for Service Policy Consultation

提出联邦智能体RAG框架FARAG，分解策略咨询流程并减少约35%每轮token消耗。

[阅读原文](https://arxiv.org/abs/2611.35738)

## 内容

arXiv:2611.35738v1 Announce Type: cross
Abstract: Policy consultation is conditional generation over a dialogue state, retrieved policy evidence, and user attributes. In centralized agentic Retrieval-Augmented Generation (RAG), the same inference context is often used for domain routing, evidence extraction, query-history use, user-attribute release, and answer synthesis. This couples inputs with different roles and risks. It also makes each turn process evidence from domains that the question may not need. We propose FARAG, a Federated Agentic RAG framework for service policy consultation under constrained context sharing. FARAG decomposes each turn into domain selection, history-aware typed evidence construction, controlled attribute release, and cited answer synthesis. Each domain agent retrieves only from its own policy corpus and returns structured evidence. The user-side persona agent keeps user attributes local and releases only attributes required by the evidence. Across closed and open models at two sizes, comprehensive experiments show that FARAG matches the answer quality of centralized agentic RAG while using about 35% fewer tokens per turn. Typed privacy transmission keeps answer quality close to that of plain FARAG, and drives audited raw sensitive-value exposure to zero across the evaluated models.
