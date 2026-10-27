---
title: "Adaptive Retrieval, Selective Answers: Evaluating Conformal Factuality in Agentic RAG"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34872"
tags: ["Agentic RAG", "保形预测", "事实性"]
---

# Adaptive Retrieval, Selective Answers: Evaluating Conformal Factuality in Agentic RAG

在自适应检索的Agentic RAG中评估claim级保形事实性，95%目标下非空回答覆盖率17.23%-60.17%，完全支持率89.14%-95.56%。

[阅读原文](https://arxiv.org/abs/2610.34872)

## 内容

arXiv:2610.34872v1 Announce Type: new
Abstract: Retrieval-augmented generation (RAG) can improve factual grounding without guaranteeing that every generated claim is supported. Previous work has studied claim-level conformal factuality in single-stage RAG and, more recently, multi-hop RAG. We examine its behavior in agentic RAG, where a language-model policy adaptively issues follow-up retrieval queries or terminates retrieval before response generation. We retain the retrieval-based relevance-scoring formulation and post-generation conformal filtering and evaluate six model-dataset configurations: GPT-6 Luna and Llama 3.1 8B on HotpotQA, Natural Questions, and TriviaQA. Each configuration uses 60 fixed questions, 100 seeded 30/30 calibration-test partitions, five conformal target levels, and a no-conformal-prediction baseline. Across the six configurations, higher target levels are accompanied by higher observed full-support rates and reduced answer availability. At the 95% target, non-empty response coverage ranges from 17.23% to 60.17%, claim retention from 10.72% to 43.16%, and full support among non-empty outputs from 89.14% to 95.56%. We formulate the adaptive retrieval trajectory explicitly and characterize the reliability-informativeness trade-off when conformal factuality is applied after agent termination.
