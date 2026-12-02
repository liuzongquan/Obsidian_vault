---
title: "Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01982"
tags: ["僧伽罗语", "RAG", "混合检索"]
---

# Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering

评估僧伽罗语问答的稀疏、稠密与混合检索，混合检索整体最佳但仍逊于oracle检索。

[阅读原文](https://arxiv.org/abs/2612.01982)

## 内容

arXiv:2612.01982v1 Announce Type: new
Abstract: Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense, and hybrid retrieval strategies for Sinhala question answering across three datasets: SQAD, SiQuAD, and SinhalaMMLU. We compare BM25, dense retrieval using BGE-M3, and hybrid retrieval, alongside no-retrieval and oracle conditions where applicable, and evaluate downstream generation using three language models. On SQAD and SiQuAD, BGE-M3 substantially outperformed BM25, while hybrid retrieval achieved the strongest overall retrieval performance. Hybrid retrieval also generally achieved the best non-oracle generation performance across all three datasets. Paired bootstrap analysis found that 87 of 126 generation-level comparisons were statistically significant, with hybrid retrieval outperforming the no-retrieval baseline in all 27 comparisons. Oracle retrieval significantly outperformed hybrid retrieval in 16 of 18 comparisons where available, indicating that retrieval errors remain an important limitation. Human evaluation further highlighted the limitations of automatic lexical metrics for Sinhala answers. These findings demonstrate the importance of retrieval quality for Sinhala RAG.
