---
title: "AI-Enabled Question-Answering for Chartered Accountancy: A Retrieval-Augmented Reasoning Framework"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.00257"
tags: ["CA-ThinkFlow", "RAG框架", "会计问答"]
---

# AI-Enabled Question-Answering for Chartered Accountancy: A Retrieval-Augmented Reasoning Framework

基于14B量化推理模型与Docling的RAG框架，在CA-Ben基准上可靠性达GPT-4o约68.75%水平。

[阅读原文](https://arxiv.org/abs/2605.00257)

## 内容

arXiv:2605.00257v2 Announce Type: replace-cross
Abstract: The inception of Large Language Models (LLMs) has catalyzed AI adoption in the finance sector, yet their reliability in complex, jurisdiction-specific tasks like Indian Chartered Accountancy (CA) remains limited. The models display difficulty in executing numerical tasks which require multiple steps while also needing advanced knowledge about legal regulations and the method of scaling their operations is not feasible in settings which have limited access to resources. We present CA-ThinkFlow as a parameter-efficient Retrieval-Augmented Generation (RAG) framework which operates with a 14B, 4-bit-quantized reasoning model, 14B-DeepSeek-R1, and a layout-aware Docling extraction system which maintains document structure during extraction. CA-ThinkFlow uses a basic RAG method which automatically adds retrieved information into the prompt, while it depends on the model's built-in Chain-of-Thought (CoT) functions to create context and produce correct answers. The system we developed system operates at performance levels which match large proprietary models when we tested it on the multi-level CA-Ben benchmark, achieving Scholastic Reliability Coefficient (SRC) results which equal 68.75\% of GPT-4o and Claude 3.5 Sonnet. The framework shows high efficiency and strength in handling parameters, but essential reasoning abilities fail to process complex regulatory texts which exist in fields such as Taxation.
