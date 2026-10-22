---
title: "Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28957"
tags: ["长文档RAG", "证据覆盖", "检索策略"]
---

# Scan or Index? large Evidence Coverage, Answer Quality, and Cost in Long-Document RAG

比较11种长文档RAG检索配置，发现全扫描证据覆盖不一定带来更好答案，且延迟和成本更高。

[阅读原文](https://arxiv.org/abs/2610.28957)

## 内容

arXiv:2610.28957v1 Announce Type: new
Abstract: Scanning every passage in a long document seems thorough, but does it preserve more useful evidence or produce better answers? We compare 11 retrieval configurations spanning lexical and dense search, hybrid reranking, and full-document scanning with Jev, OpenAI Decisions, and Cloudflare Clef. Our evaluation uses 396 QASPER questions and 80 questions from eight complete textbooks, with common passages, a five-passage limit, and a fixed answer generator. On books, Hybrid + Jev achieves the highest observed evidence coverage (94.1%), compared with 88.7% for Jev full scan and 81.3\% for OpenAI dense retrieval. Full scans examine every passage initially, yet later reduction steps can discard relevant evidence. Higher evidence coverage also does not consistently produce better answers: Hybrid + Decisions achieves the highest observed book Answer Accuracy among retrieval methods (0.892), despite recovering less reference evidence. Full scanning incurs substantially higher latency on books under the tested deployments, while reusable dense retrieval has lower projected API cost than paid decision-based methods as queries accumulate. Most QASPER articles already fit within the hybrid candidate pool, limiting the benefit of scanning. These results highlight evidence retention, answer quality, and reuse cost as complementary criteria for choosing a long-document retrieval strategy.
