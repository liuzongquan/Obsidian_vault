---
title: "Retrieval Augmented Generation Compositionality"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29722"
tags: ["LASAGNA", "RAG组合性", "450配置"]
---

# Retrieval Augmented Generation Compositionality

开源LASAGNA框架，在8个基准上测试450种RAG配置，发现单项技术增益组合后大幅缩水。

[阅读原文](https://arxiv.org/abs/2610.29722)

## 内容

arXiv:2610.29722v1 Announce Type: cross
Abstract: Retrieval Augmented Generation (RAG) grounds large language models in external knowledge. Modern pipelines combine embedding, chunking, retrieval, reranking, query augmentation, context compression, and agentic verification, yet these techniques are typically evaluated one at a time. It remains unclear whether their isolated gains survive composition, whether retrieval quality and answer faithfulness favor the same design choices, and whether conclusions from small corpora hold at large scale. We pre-declare three hypotheses and introduce LASAGNA, an open-source framework for controlled RAG evaluation. We test 450 configurations across eight benchmarks and corpora ranging from 5K to 200K documents. Three findings emerge. First, individually strong techniques from different phases of a RAG pipeline do not necessarily compose: three retrieval techniques predict a +47% combined improvement but deliver only +17% when used together. Second, component gains stack differently for retrieval and faithfulness, and optimizing one can hurt the other. Third, the best composition changes as the corpus grows: the combination that wins on a small corpus may not remain best at large scale. These findings show that gains measured in isolation are not reliable predictors of realistic performance, and that new RAG techniques should be tested with the full surrounding stack. We call on researchers to do so and supply LASAGNA to simplify these experiments.
