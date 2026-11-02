---
title: "Language Models Show Conformity Bias in RAG: When the Majority Endorses a Poisoned Claim"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41012"
tags: ["RAG", "从众偏差", "Gemma-3-12b"]
---

# Language Models Show Conformity Bias in RAG: When the Majority Endorses a Poisoned Claim

研究RAG中多数一致投毒文档的影响，Gemma-3-12b毒害检测率从少数条件25%降至多数条件10%，呈从众偏差。

[阅读原文](https://arxiv.org/abs/2610.41012)

## 内容

arXiv:2610.41012v1 Announce Type: new
Abstract: Retrieval-augmented generation (RAG) can expose language models to misleading evidence in retrieved documents. We investigate whether increasing the number of mutually agreeing poisoned documents affects a model's ability to detect misinformation. We evaluate 200 randomly selected questions from SciFact (random seed 38), comparing contexts with one poisoned and six healthy documents against contexts with six mutually agreeing poisoned documents and one healthy document. For Gemma-3-12b, poison-detection rates decrease from 25% (50/200) in the minority condition to 10% (20/200) in the majority condition. Among the 38 questions with different outcomes across conditions, 34 change from detected to undetected, while only four change in the opposite direction (exact McNemar test, p = 6.04e-7). This pattern is consistent with a conformity-like response to a majority of mutually agreeing poisoned documents. Our results provide initial evidence of conformity bias in RAG-based misinformation detection: Gemma-3-12b is substantially less likely to detect poisoned claims when they dominate the retrieved evidence.
