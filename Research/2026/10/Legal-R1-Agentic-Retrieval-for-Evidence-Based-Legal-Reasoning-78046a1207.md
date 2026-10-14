---
title: "Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18611"
tags: ["Legal-R1", "法律推理", "智能体检索"]
---

# Legal-R1: Agentic Retrieval for Evidence-Based Legal Reasoning

提出Legal-R1智能体检索框架，分解法律推理，通过律师、助手和法官智能体提升中文法律基准表现。

[阅读原文](https://arxiv.org/abs/2610.18611)

## 内容

arXiv:2610.18611v1 Announce Type: new
Abstract: Legal question answering requires answers that are not only plausible, but also grounded in legally valid and citable evidence. Standard retrieval-augmented generation often relies on one-shot semantic matching, which is insufficient when legal evidence must be selected according to authority, applicability, and diversity across heterogeneous sources. We introduce Legal-R1, an agentic retrieval framework for evidence-based legal reasoning. Legal-R1 decomposes legal reasoning into a multi-agent workflow, where a Lawyer agent learns when to retrieve, which legal source to query, what evidence to seek, and when the collected evidence is sufficient. A Legal Assistant agent retrieves from normative legal sources and precedent cases with authority-aware and diversity-aware selection, while a Judge agent generates the final answer from the complete evidence trajectory. We post-train only the Lawyer agent with masked supervised fine-tuning and trajectory-aware reinforcement learning. Experiments on multiple Chinese legal benchmarks show that Legal-R1 improves over general-purpose, legal-specific, and retrieval-augmented baselines.
